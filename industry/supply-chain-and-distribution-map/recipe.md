# Recipe — Supply Chain & Distribution Map (Industry)

> **State: RECIPE COMPLETE (§1 2026-11-15 Step 3a · §2–§8 2026-11-15 Step 3b).**
> Market US-California · English only · read-only · house vanilla pattern · port 8141. No old recipe exists
> (the old project's folder is empty), so nothing is archived or salvaged. **Self-contained:**
> builds with `strata/`, `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md` only.

**Template:** `insets-grid` — a main network map plus one inset per node (≤ 6, "+N more"); the insets are SVG node cards, not maps (§2).

**Published brief** (category "Industry"): "Plants, depots, routes and coverage against demand" ·
Standard: Logistics network practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a shipper's own network of plants and distribution centres, if one node closes, several
> consolidate into one, or a new cross-dock opens, how many demand points and households fall outside the
> stated service band, and which node absorbs each — so the supply-chain lead can bring the network review
> a before/after option sheet whose method is on the page.**

The published line is answered literally for three of its four nouns and honestly for the fourth:
*plants* and *depots* are the customer's nodes across two echelons (plant → DC, DC → demand); *coverage
against demand* is the share of demand inside the service band of its nearest open node, before and after
a scenario. **"Routes" are answered as truck-network corridors and straight assignment lines — never a
computed route** (no vehicle, no stop sequence, no road path). The protagonist is the **band ledger**:
"outside the band — before X → after Y", with one inset per node showing what it lost or absorbed.

### 1.1 The decision it drives, and who makes it

- **Decision:** which scenario goes to the network review — and to the optimisation study — as the option
  to cost: close this DC, fold these five into that one, add a cross-dock here, or none of them. The app
  narrows the candidates and shows what each does to service; **the solver or the consultant prices it**.
- **Who decides:** the **network review** (VP / SVP Supply Chain, with finance and operations) at a
  grocery or foodservice distributor, a food producer, a CPG manufacturer or a 3PL running a dedicated
  network for one shipper. The **user** is their network-strategy analyst or GIS lead, who is asked
  "which stores lose next-morning service if we do this, and who picks them up?"
- **Cadence:** per network event — a lease expiry, a consolidation programme, a plant closure, a new
  build — monthly to quarterly; and again whenever the solver returns an option the operations floor
  cannot read.
- **Buyer evidence is the weakest in the sector**: the buying signals
  are trade-press reports of California network changes, not a published budget line.

### 1.2 How the market does this today — benchmarks read 2026-11-15

Each page was opened and read on that date (vendor's own words). Pages that refused: Coupa's product pages
(HTTP 403, two URLs) — its 2025 network-optimisation datasheet downloaded but its text is not extractable
here, so Coupa is described from search-result excerpts only and marked so; Blue Yonder's network-design
page (404); the Census NAICS page (403).

| Product / practice | What it does for network design (as read) | Open/close scenario? | Service band on the page? | Source (page date) |
|---|---|---|---|---|
| **Esri ArcGIS Pro — Network Analyst location-allocation** | problem types incl. "Maximize Coverage" — "as many demand points as possible are allocated to solution facilities within the impedance cutoff" — and "Minimize Weighted Impedance (P-Median)"; facilities are "Candidate", "Required", "Competitor", and become "Chosen" when the solver picks them; "the solver will stop searching for demand points that lie beyond this impedance cutoff" | **Yes, as solver inputs** — required / candidate / excluded facilities | Yes — the impedance cutoff | doc.esri.com …/location-allocation-analysis-layer.html (undated, read via 301 from pro.arcgis.com) |
| **Optilogic Cosmic Frog** | "Model, optimize, and simulate even the most complex supply chains at scale"; trade off "cost, service, risk, and sustainability"; "What-if agents run hundreds of scenarios on your live model" | Yes (what-if) | Not stated on the page | optilogic.com (© 2026) |
| **anyLogistix (AnyLogic)** | "combines supply chain optimization and simulation" for network design, inventory and capacity; names "Greenfield Analysis"; "a visual map-based interface" | Implied (greenfield) | Not stated | anylogistix.com (undated) |
| **Coupa Supply Chain Optimization** (ex-Supply Chain Design & Planning, ex-LLamasoft) — *search excerpts only* | network optimisation inside the "Supply Chain Modeler"; Greenfield analysis, flow optimisation, cost-to-serve; "a digital twin of your supply chain" to test disruption scenarios; service-level optimisation sits on the inventory side | Yes (as modelled scenarios) | Not confirmed | coupa.com product pages 403; search results 2026-11-15 |
| **project44** | "Optimizes shipments and orders on every mode and node, with AI agents to resolve disruptions"; "predictive ETAs across the network" | No — execution / visibility | No | project44.com (© 2026) |
| **FourKites** | "The AI execution platform for supply chain" — tracking, carriers, appointments, risk on the network it already runs | No — execution / visibility | No | fourkites.ai (© 2026, 301 from fourkites.com) |

**What the benchmarks teach the design.**

1. **Optimisation is solved and sold.** Every network-design product finds an optimum or runs hundreds of
   scenarios; Esri's own location-allocation does maximum coverage with a cutoff. This app **must not
   compete there** — it computes no optimum, chooses no facility and never says "best" (R2).
2. **The gap is the readable before/after, not the computation.** The solvers' pages talk about cost,
   service and risk trade-offs; none shows, on a map a network review can read, *which demand moved, which
   node absorbed it, by what method, on what vintage*. The ledger + per-node insets + method chip is that
   sheet. Esri can compute the same coverage — this app is the **one-page answer beside it**, and its
   export speaks the solver's language: open → *Required*, closed → *excluded*, new → *Candidate* or
   *Required* (the location-allocation facility types), so a scenario can be handed to the solver as-is.
3. **Visibility platforms are a different job.** project44 and FourKites run today's shipments; they are
   not network design. The app shows no live position, ETA or shipment.
4. **Distance must be named.** The solvers use road networks they own or license; this app has no
   truck-profile engine bound (the public OSRM demo is car-only — probed 2026-11-12), so **every band is straight-line
   and says so**; a time figure appears only if a named, precomputed truck-profile engine is added later.

### 1.3 The standards and practice it answers — read 2026-11-15

The published standard is "Logistics network practice", which is a practice, not a document. What the app
actually binds, with what was read:

| Rule / practice | What it says (as read) | Design consequence |
|---|---|---|
| **23 CFR §658.19 — reasonable access for STAA vehicles** (read on law.cornell.edu) | (a) no State may deny "reasonable access" between the National Network and "terminals and facilities for food, fuel, repairs, and rest"; (d) no State may deny "access within 1 road-mile from the National Network", by "the most reasonable and practicable route available" | Each node carries a **truck-access chip**: straight-line distance to the STAA network with the network's date of record. Beyond 1 mi the chip says "more than 1 mi straight-line from the STAA network — reaching it needs a terminal-access or local truck route (23 CFR §658.19); not checked here". The chip never claims a road-mile (no engine) |
| **Caltrans California Truck Network** (truck-network-map page, © 2026) | route classes: green "Primarily interstates" and blue state routes — open to STAA and California Legal trucks; black-dashed — closed to STAA, open to California Legal; yellow KPRA advisory — closed to STAA; red — restrictions that "may or may not apply to you" | The corridor layer keeps **STAA vs California-Legal-only** visible (not one grey line); access is measured to the STAA classes only. The page names no GIS date — the bound layer's own edit date is the vintage (catalog `caltrans-truck-network`) |
| **CARB Advanced Clean Fleets** (CARB program page, read) | the regulation now "requires State and Local Government Agency fleets" to move to zero-emission vehicles; 2025 amendments, compliance supported "case-by-case" | **Not a hook** for a private shipper's network. Named in About only as out of scope; no scenario depends on it |
| **ACS 5-year B11001 Households** (bulk summary file 2019–2023, probed 2026-11-12) | households by tract, with margins of error | Demand = **households**, a measured base with a vintage — not orders, not sales. Tracts with 0 households render "no households", never 0 % |
| **NAICS 2022 — 493 Warehousing and Storage · 4244 Grocery merchant wholesalers** | census.gov NAICS page refused (403) — **named, not read** | Labels the node class in the export only; no logic depends on it |
| **ISO 55001 §6.2.2 (asset objectives)** | not re-read here (paywalled) — **named as practice** | The export can feed an asset plan; never a conformance claim |

**Sector rules restated as they bind here (the category's sector rules):** SR-1 footer *"Draft network
option — your ERP / WMS / TMS and your network-design study are the record"*; SR-2 the method is config —
band distance(s), assignment rule (nearest open node), distance method — shown as a chip; SR-3 *inside /
outside the band*, never *optimal, efficient, compliant*; SR-4 straight-line by default, no car profile;
SR-5 nodes **SYNTHETIC-DEMO** on real warehouse buildings, customer files load locally; SR-6 vintage per
layer, synthetic nodes stamped "generated <date>"; SR-7 the rows above.

### 1.4 Honest scope

- **Not of record.** A draft network option for the network review — **not an optimisation, not a
  network-design study, not a route plan, not an ERP, WMS or TMS, not a delivery-coverage promise.** Screen
  words only: *inside / outside the band*, *absorbed by*; never *optimal, best, efficient, compliant*.
- **Read-only (the write rule).** Public registers plus the customer's own node, store and demand files,
  loaded locally. The scenario (each node open / closed / new), the band and the method are **local — not
  shared**, exported as an option sheet (PDF + CSV `scenario,node_id,state,demand_points,households,
  reassigned_to` + GeoJSON) titled *"draft for the network review"*. Writing the scenario nodes to the
  customer's own authenticated ArcGIS is documented as optional and never required. **No shared write is
  needed — the pick survives the write rule.**
- **SYNTHETIC-DEMO, under constraint 7's four conditions.** The demo DCs (and the optional plant) are
  **seeded**, placed on **real warehouse buildings** from a public footprint register (OSM
  `building=warehouse`, 18,194 ways in the four counties — 2026-11-12), **filtered** to the demo counties, and
  **labelled** on the layer, legend, every derived figure and every export filename. Demand is measured.
  The store universe is a **public brand's outlets as a labelled stand-in** (Stater Bros., Wikidata
  Q7604016 — 15 / 71 / 142 stores within 10 / 25 / 50 mi of Rancho Cucamonga, 2026-11-12). **The stand-in rule
  this read adds:** the synthetic DCs are **not that brand's DCs** and the screen says so ("stores: public
  stand-in · DCs: SYNTHETIC-DEMO — not the brand's network"), so no figure can be read as a fact about a
  real company's distribution.
- **What the record cannot show — one horizon line under the ledger:** order volumes, delivery windows and
  service promises (households are a proxy for demand); a DC's capacity (the app re-assigns without a cap
  and says "capacity not modelled"); road distance and drive time (straight-line only); which public
  warehouse building a real company occupies.
- **Echelons, kept small.** Plant → DC lines are straight lines with distances; DC → demand is the band.
  The app does not model flows, volumes or costs on either echelon.
- **Market: US-California, Inland Empire + LA basin** (Los Angeles, Orange, Riverside, San Bernardino —
  4,096 tracts, 5,895,146 households, ACS 2019–2023; 1,070 branded supermarkets). The market is where the
  data is verifiable, not necessarily where the buyer is.
- **English only.** The category's published roster carries an Arabic name; a second-language audience is
  an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Folding these five DCs into Rancho Cucamonga moves N stores and X households outside the D-mile
> band (straight-line, nearest open node); the receiving DC absorbs A of the rest. Opening one cross-dock
> at <place> brings Y stores and Z households back inside."** — with the method chip (band D mi ·
> straight-line · nearest open node), the vintages (ACS 2019–2023 · OSM extract date), the SYNTHETIC-DEMO
> badge on every figure, and the horizon line.

What makes it this app's number: the **before → after on the same page**, the **receiving node per moved
store** (each inset counts up or greys out), and the **method and vintage stamped on it** — the readable
sheet the solvers do not print. **Measured in §4.5 (literal output) on the seeded network, band D = 50 mi: N = 9, X = 1,213,551,
A = 91, Y = 5, Z = 137,541, the cross-dock in Menifee.** At 25 mi the move is larger (65 stores); at 100 mi
no store moves — a designed state, not a failure.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **siting app** reads one candidate site against statutory setback rings and a rule-version
divider. This app has **no parcel, no setback, no rule version and no divider**; it reads many existing
nodes against demand. Both read the truck network, for different questions.

The category's **mine-compliance app** narrows a register rung by rung on an elimination rail, and its
haul check draws one straight-line ring around one public-works job. This app has **no elimination rail
and no single-job ring**; its rings belong to the customer's nodes and move when a node opens or closes.

The transportation sector's **last-mile coverage app** (allocated 2026-11-12, read here 2026-11-15) sells
a **carrier** a delivery-promise check on its station network *as it stands*, measuring the same network
straight-line on one side of a divider and by road on the other, ending in a ZIP hand-off list; it has no
node toggles, no before/after and no insets. This app therefore draws **no straight-vs-road method
divider and no ZIP hand-off list**, and sells to the **shipper**, not the carrier. Its sibling **fleet
coverage app** reads a fleet's own vehicle traces over a time window; this app has **no traces, no
vehicles and no time window**.

A **marketing territory app** compares current and proposed panes with ZIP-by-ZIP reassignment and a rep
balance strip. Here **nodes open and close and demand follows by a named rule** — no reps, no workload
balance, no hand-editing of areas. A **financial-services routing app** owns stop sequences and
replenishment calendars; this app draws **no route and no calendar**. An **emergency-management
critical-infrastructure board** reads lifelines for the public sector; different buyer, different question.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it and the transportation sector's plan confirms the
line (it took the method divider and left node toggles here). Reading the benchmarks and rules **reshapes
four design details** for §2–§8: (1) **no time figure in v1** — the method selector shows *straight-line*
and "truck-profile engine: none bound", because no keyless truck-profile engine exists in the catalog;
(2) every node gets a **truck-access chip** against the STAA classes of the Caltrans network, with the 23 CFR
§658.19 one-road-mile line as a horizon note, never a road-mile figure; (3) the store stand-in carries the
**"not the brand's network"** label beside the SYNTHETIC-DEMO badge; (4) the export adds a
**`solver_facility_type`** column (Required / Candidate / excluded) so a scenario hands straight to a
location-allocation study — coexistence, not competition. Capacity is not modelled and says so.

---


## 2. UI design spec

`Template: insets-grid` — **one main network map plus a rail of per-node insets**, one inset per node, ≤ 6
visible, the rest behind an explicit **"+N more"** chip. Family: **multi-map grid**. **Dark "operations
network" theme by default** (the network review's wall screen; the category's other two apps are light) —
pair `vt-gray-dark` / `vt-gray`, to be confirmed or reversed by screenshot in the build.

**The signature loop.** Load the network (the SYNTHETIC-DEMO DCs, or the customer's node file) → pick a band
(25 · **50** · 100 mi) → click a node on the main map or its inset and set it **open / closed / new** (or
pick a named scenario) → demand re-assigns to the **nearest open node, straight-line** → the closed node's
inset greys with "N stores → <node>", receiving insets count up, the main map draws straight assignment
lines for the stores that moved → the **band ledger** reads "outside the D-mile band — before → after,
stores and households" with the method chip → **Export ▾** writes the option sheet.

**Insets are SVG node cards, not maps — decided here (the template allowed either).** Every map must
carry the full standard cluster (constraint 11). Measured on `@strata/map-controls` 1.0.4: the cluster is
7 buttons × 32 px plus borders and the group gap ≈ **240 px tall**, and its drawers open **274 px** (layers
320 px) wide. An inset in a 6-up rail is ≈ 240 × 170 px, so a cluster would cover the whole inset and its
drawer could not open inside it; six extra WebGL contexts would also cost every laptop the network review
uses. So each inset is a **non-map node card**: an inline SVG drawn from the same extract (the node, its
band circle, its assigned stores, the county outlines and the STAA lines, projected with one
equirectangular scale), with no pan, zoom, basemap or tiles. **The app therefore has exactly one map, and it
carries the one cluster.** The rail keeps the template's silhouette (a grid of small geographic panels
beside the main map). Recorded as a library gap (§7): the cluster has no compact form for inset maps.

**The three demo moments this must make possible** (measured on the seeded network, §4.5):

1. *Orient* — the map opens on the four-county frame with **six SYNTHETIC-DEMO DCs** on real warehouse
   buildings (Rancho Cucamonga · Victorville · Perris · Commerce · Irvine · unincorporated Riverside County
   near Beaumont), **149 stand-in stores** (Stater Bros., OSM), households by tract (ACS 2019–2023, 4,096
   tracts, 5,895,146 households), the STAA / California-Legal truck classes and 7 intermodal facilities; the
   50-mi band rings; six cards; the ledger reads **"outside the 50-mi band today: 1 store · 47,967
   households"**. Badge: *stores: public stand-in · DCs: SYNTHETIC-DEMO — not the brand's network*.
2. *The number* — pick **"Fold five into Rancho Cucamonga"**: five cards grey ("Victorville CLOSED → 9 to
   Rancho Cucamonga", …), Rancho Cucamonga counts 48 → 149, assignment lines draw, and the ledger reads
   **"outside the 50-mi band: before 1 store · 47,967 households → after 10 stores · 1,261,518 households —
   9 stores and 1,213,551 households moved outside; Rancho Cucamonga absorbs 91 inside the band"** · chip
   *band 50 mi · straight-line · nearest open node · capacity not modelled*. Then **"+ cross-dock Menifee"**
   (state *new*): the Menifee card appears with 40 stores, Rancho Cucamonga drops to 109, and the ledger
   reads **"5 stores and 137,541 households back inside"** (after: 5 stores · 1,123,977 households outside).
   The rail now holds 7 nodes: 6 cards and a **"+1 more"** chip (Victorville). The horizon line names what
   the record cannot show.
3. *The export* — "Network option sheet — draft for the network review" (PDF + CSV + GeoJSON), filename
   `option-sheet_SYNTHETIC-DEMO_fold-5-plus-menifee.*`, every figure with band, method, vintage and the
   `solver_facility_type` column.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable. Optional write-back
> goes only to the customer's own authenticated ArcGIS and is never required. **Not a CEQA document, not an
> AB 98 or zoning compliance determination, not a Rule 2305 report, not a SMARA lead-agency determination
> or the AB 3098 List, not a Phase I ESA or survey, not an S-K 1300 statement, not an ERP, WMS, TMS, EAM or
> plant control system, not a route plan.** **Every threshold is config** — statute, section, value,
> effective date and source — shown as a rule chip beside the result and carried into every export; a
> change of rule is a config edit. **Screening, never determination** — inside / outside the screen, on /
> off the List as flagged on a date; never "compliant", "eligible", "entitled", "buildable", "approved",
> "permitted", "safe", "optimal"; every result carries a line naming what the public record cannot show.
> **Truck reality** — access is measured to the designated truck network; distance is straight-line unless
> a routing engine with a truck profile, and where it runs, are named; a car time is never truck access.
> **The customer's file stays on this machine** — no row is sent to a geocoder, router or tile host; any
> layer with no open source is **SYNTHETIC-DEMO**, placed only on real public geometry, labelled on the
> layer, legend, every derived figure and every export. **Every figure shows its vintage**; a runtime fetch
> shows its fetch time and keeps the last good copy on failure; a draft dataset is labelled draft and never
> preferred over the adopted one. **Never truncate silently** ("+N more"; page past the server cap).
> **Keyless only**: a gated feed is labelled, never substituted. **English only.** **Every map** carries the
> standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen, top-right,
> never reordered or hidden), the full keyless basemap catalog through the gallery (Follow the theme ·
> Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint shading — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <audience>".

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **Not of record** | Footer, always visible: *"Draft network option — your ERP / WMS / TMS and your network-design study are the record. Not an optimisation, not a route plan, not a delivery-coverage promise."* | Sheet title *"Network option sheet — draft for the network review"*; the footer sentence on every PDF page; a `not_of_record` column in the CSV |
| **Method as config** | One method config (§2.7): band distance(s), assignment rule, distance method, tie-break, demand point. A **method chip** beside every figure: *band 50 mi · straight-line (haversine) · nearest open node · capacity not modelled*. No statute sets the band — the chip says *"band set by you"* | CSV columns `band_mi, method, assignment, tie_break, demand_point` on every row |
| **Screening, never determination** | Words: *inside / outside the band*, *moved outside*, *absorbed by*, *back inside*, *assigned to*. Never *optimal, best, efficient, compliant, recommended*, or *served* standing alone — asserted on rendered text and the PDF text layer. **Horizon line** under the ledger (§2.7) | Horizon line printed under the ledger; banned-word list asserted on the PDF text |
| **Truck reality** | Every band and assignment distance says *straight-line*; the method menu shows *"Truck-profile engine: none bound"* (disabled). Each node card carries a **truck-access chip**: straight-line distance to the STAA classes (National Network + Terminal Access) of the Caltrans truck network, with the layer and fetch time; beyond 1 mi the chip adds *"more than 1 mi straight-line from the STAA network — reaching it needs a terminal-access or local truck route (23 CFR §658.19); not checked here"*. Never a road-mile, never a car time | `method = straight-line`, `staa_mi`, `staa_route`, `truck_network_fetched` per node row |
| **The network stays inside · SYNTHETIC-DEMO** | Demo DCs carry the **SYNTHETIC-DEMO** badge on the layer, the legend, every node card, every ledger figure derived from them, and the header badge *"stores: public stand-in · DCs: SYNTHETIC-DEMO — not the brand's network"*. A customer node / store / demand file loads through the browser only (parsed locally, `FileDataSource`-shaped) and replaces the demo set; the badge then reads *"your file — stays on this machine"*. **Zero outbound requests carry a row** (asserted in the browser suite) | Filenames carry `SYNTHETIC-DEMO` while demo nodes are loaded; a `node_source` column (`synthetic-demo generated 2026-11-15` / `customer file`) |
| **Vintage per layer** | Chips: households *ACS 2019–2023 (5-year), file 2024-10-31*; tracts *Census 2020*; stores *OSM extract <timestamp_osm_base>*; warehouse footprints *OSM extract <timestamp_osm_base>*; truck network / rail / intermodal *fetched hh:mm* (no edit date in the services); synthetic nodes *generated 2026-11-15*. Runtime fetches keep the last good copy on failure | `vintage` and `fetched_at` per layer in a *Sources* block and per row |
| **Standards spoken** | About panel: 23 CFR §658.19 · Caltrans California Truck Network classes · ACS B11001 · NAICS 2022 493 / 4244 (node class labels only) · Esri location-allocation facility types (export vocabulary only) · ISO 55001 §6.2.2 named as a place the sheet can feed, never conformance · CARB Advanced Clean Fleets named **out of scope** (government fleets only) | A "Standards named" block on the sheet |

**Sibling devices this design must not use (prose).** The category's siting app owns a rule-version swipe
divider and a setback envelope over one footprint — here there is no divider, no parcel and no rule
version; the unit is a node and the variable is open / closed / new. The category's mine-compliance app
owns an elimination rail that narrows a register rung by rung, and a straight-line haul ring around one
public-works job — here there is no rail and no single-job ring; rings belong to the customer's nodes and
move when a node changes. A marketing territory app owns current-and-proposed panes with ZIP-by-ZIP
reassignment and a rep balance strip — here there is one map, no ZIP editing, no reps and no workload
balance; demand follows a named rule. A financial-services routing app owns stop sequences and
replenishment calendars, and the transportation sector's coverage apps own delivery routes and windows, a
straight-line-versus-road method divider and a ZIP hand-off list — this app draws **no route, no stop, no
window, no method divider and no ZIP list**, and sells to the shipper, not the carrier. An emergency-management
infrastructure board owns public lifelines — different buyer, different question.

### 2.1 The skeleton

**Desktop (≥ 1100 px)** — written out; the build follows it:

```
┌ HEADER ────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Supply Chain & Distribution Map · scenario: [Fold five into Rancho Cucamonga ▾] · band [25|50|100] mi ·             │
│ method: straight-line ▾ (truck-profile engine: none bound) · [Load file…] [Reset] [Export ▾] [◐]                     │
│ [SYNTHETIC-DEMO] stores: public stand-in · DCs: SYNTHETIC-DEMO — not the brand's network · local — not shared ·      │
│ your file stays on this machine · ACS 2019–2023 · OSM 2026-11-15                                                    │
├ MAIN MAP (the one map) ───────────────────────────────── [cluster ▸] ┬ NODE RAIL (≤ 6 cards, then "+N more") ───────┤
│  households by tract (faint, vt-gray-dark), stand-in stores ●,      │ ┌ Rancho Cucamonga ── OPEN ─┐ ┌ Victorville ─┐ │
│  nodes ◆ open / ◇ closed / ✚ new with SYNTHETIC-DEMO halo,          │ │ [svg: node, ring, stores] │ │ CLOSED       │ │
│  50-mi band rings, STAA + CA-Legal truck classes, intermodal ▲,     │ │ 48 → 149 stores           │ │ 9 → Rancho C.│ │
│  straight assignment lines for moved stores                         │ │ STAA 0.73 mi (I-15)       │ │ STAA 2.40 mi │ │
│  click a node → [open | closed | new] menu                           │ └───────────────────────────┘ └──────────────┘ │
│                                                     [scale, mi]     │   … 4 more cards …   [+1 more ▾]             │
├═════════════════════════════════════════════════════════════════════╧══════════════════════════════════════════════┤
│ BAND LEDGER  outside the 50-mi band · before 1 store · 47,967 hh → after 10 stores · 1,261,518 hh ·                 │
│   moved outside 9 · 1,213,551 hh · absorbed by Rancho Cucamonga 91 · [band 50 mi · straight-line · nearest open ·   │
│   capacity not modelled] [SYNTHETIC-DEMO]   ▸ rows: one per moved store (click → flash)                             │
│ HORIZON  Households stand in for demand (not orders); no capacity, volume, cost or delivery window is modelled; …   │
├────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Draft network option — your ERP / WMS / TMS and your network-design study are the record. …                │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- Node rail: a resizable panel (`panel` node, 280–560 px, opens at 400 px; two cards per row ≥ 380 px, one
  below). Card order (§2.7): nodes that **gained** stores first (new, then receiving, by gain), then
  **closed** nodes by stores lost, then unchanged nodes by store count; ties by node id. Cards 7+ fold into
  **"+N more ▾"**, which opens a list (name · state · stores · → receiving node). Never silently dropped.
- Ledger: a fixed strip under the map (min 96 px, expands to 40 % height to show the moved-store rows).

**Phone (≤ 640 px):** the header collapses to *scenario ▾ · band · Export ▾* with the badges on a second
line; the map takes the first screen below them (min 55 vh); the ledger's headline sits directly under the
map; the node rail becomes a horizontal scroll strip of cards **below** the ledger (still ≤ 6 + "+N more");
the footer stays. No sideways page scroll at 390 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "id": "supply-chain-and-distribution-map",
  "title": "Supply Chain & Distribution Map",
  "theme": { "$ref": "§2.4" },
  "pages": [{
    "id": "network",
    "root": { "kind": "column", "mode": "fixed", "children": [
      { "kind": "widget", "id": "header", "widget": "app-header" },
      { "kind": "row", "mode": "fixed", "grow": 1, "children": [
        { "kind": "widget", "id": "map", "widget": "map", "grow": 1,
          "props": { "layers": "layers.mjs", "mapControls": { "$ref": "§2.5" } } },
        { "kind": "panel", "id": "rail", "width": 400, "minWidth": 280, "maxWidth": 560, "resizable": true,
          "children": [ { "kind": "widget", "id": "insets", "widget": "custom:node-rail" } ] } ] },
      { "kind": "widget", "id": "ledger", "widget": "custom:band-ledger" },
      { "kind": "widget", "id": "footer", "widget": "app-footer" } ] }
  }],
  "connections": [ { "$ref": "§2.6" } ]
}
```

`custom:node-rail` and `custom:band-ledger` are app modules (§2.9), not registry widgets; the registry has
no inset-card or before/after ledger widget.

### 2.3 The scenario arithmetic — the computation rules

All in `network.mjs` (pure, no DOM), on the build-time extract or the customer's file:

| Rule | Value |
|---|---|
| Demand points | **Stores**: OSM features with `brand:wikidata=Q7604016` in the four counties, `out center` (ways and relations reduced to their centre), **de-duplicated within 250 ft** (a store mapped as a node and as a building) — 152 raw → **149**. **Households**: ACS 2019–2023 B11001 `E001` per tract, placed at the tract's **TIGERweb internal point** (`INTPTLAT`/`INTPTLON`) — the chip says "tract internal point". 37 tracts with 0 households are drawn "no households", never 0 %, and carry no weight |
| Distance | Great-circle (haversine) miles, Earth radius 3,958.7613 mi — **straight-line**. Turf's `distance` (miles) agrees within 0.01 mi at these lengths (asserted offline) |
| Assignment | Each demand point → the **nearest node whose state is open or new**. Tie (equal distance to 1e-9 mi) → lower node id. Closed nodes take nothing |
| Band | A point is **inside** when its assigned distance ≤ D (inclusive); **outside** otherwise. D ∈ {25, 50, 100} mi (config; the customer may add values) |
| Ledger terms | **before** = the baseline (every node at its loaded state); **after** = the current scenario. **moved outside** = inside before and outside after. **absorbed by X** = assigned to X after, assigned elsewhere before, and inside after. **back inside** (after a node is set *new*) = outside under the previous step, inside now. Each counted in stores and in households |
| Capacity | **Not modelled.** A receiving node takes every point nearest to it; the chip says so. No volume, cost, throughput or fleet |
| Truck access chip | Straight-line distance from the node point to the nearest segment of the Caltrans truck network with `DESIG` ∈ {`NN`, `TA`} (STAA access); route = that segment's `RT`. California-Legal-only (`CL`) and advisory (`A`) segments are drawn but not measured to |
| Echelons | A row with `role=plant` is drawn ■ with a straight line to every open DC and its distance; plants take no demand. The demo loads **no plant** (no public source places one honestly) |
| Seeding (SYNTHETIC-DEMO) | Nodes sit on **real OSM `building=warehouse` ways** in the four counties with perimeter > 1,200 m, **excluding any way that carries `name`, `operator` or `brand`** (so no synthetic node sits on a named company's building); the node point is the footprint's vertex centroid. Generated 2026-11-15; deterministic from the way ids in §4.4 |

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** An operations wall: near-black ground, cool ink, one cyan accent; the loud things are node
state (green open, coral closed, violet new) and the amber *outside the band*. Tabular numerals in the
ledger and the cards. Light mode is the print / document variant.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#5cc8e0", "secondary": "#a3adb8", "success": "#7fd38a", "info": "#5cc8e0",
              "warning": "#f2b84b", "danger": "#ff8f7a", "light": "#f2f4f6", "dark": "#0f1215" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The theme switch gets `initial: "dark"` (matching `theme.mode`). House tokens (`[data-theme=dark]` default,
`[data-theme=light]`). Every state is **text plus colour** ("OPEN", "CLOSED", "NEW", "outside the band").
**Measured** 2026-11-15 (WCAG 2.x relative luminance, §4.6):

| Token | Role | Dark | on panel `#171b20` | on bg `#0f1215` | Light | on panel `#ffffff` | on bg `#f2f4f6` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#e9edf1` | 14.70 | 15.97 | `#1a1f24` | 16.60 | 15.05 |
| `--muted` | vintages, "local — not shared" | `#a3adb8` | 7.60 | 8.26 | `#56606b` | 6.40 | 5.80 |
| `--accent` | primary, method chip, focus | `#5cc8e0` | 8.89 | 9.66 | `#0b6178` | 7.01 | 6.36 |
| `--open` | "OPEN" | `#7fd38a` | 9.54 | 10.37 | `#2b6a2f` | 6.55 | 5.94 |
| `--closed` | "CLOSED" | `#ff8f7a` | 7.79 | 8.47 | `#a33221` | 6.92 | 6.27 |
| `--new` | "NEW" | `#c9a6ff` | 8.55 | 9.29 | `#5b3f99` | 8.03 | 7.28 |
| `--outside` | "outside the band" | `#f2b84b` | 9.66 | 10.50 | `#8a5a00` | 5.93 | 5.38 |
| `--synthetic` | SYNTHETIC-DEMO badge text | `#ff9bd6` | 8.99 | 9.76 | `#8a2a6b` | 8.00 | 7.26 |
| `--horizon` | "what the record can't show" | `#d8bf8a` | 9.67 | 10.50 | `#6a4e1f` | 7.71 | 7.00 |
| `--draft` | Export ▾, draft tag | `#e59ad5` | 8.17 | 8.87 | `#7a2e6b` | 8.64 | 7.84 |
| footer | `--fg` on `--footer-bg` | `#e9edf1` on `#2a2418` | 13.09 | | `#1a1f24` on `#fff4dc` | 15.19 | |
| ledger strip | `--fg` / `--outside` on `#1f252c` | 13.13 / 8.63 | | | (light: panel values) | | |

**Worst case 5.38:1** (light `--outside` on the light background); every pair clears 4.5:1 in both modes.
The build re-measures in the browser (paint each pair into a 1×1 canvas) and fails below 4.5:1.

**Data colours.** Households by tract: sequential 5-class fill (quantiles of households per sq mi), alpha
≤ 56/255, no outline; "no households" tracts hatched `#868e96` alpha 40. Stores: `esriSMSCircle` 5 px
`#e9edf1` (dark) / `#1a1f24` (light) with a 1 px halo; outside the band → `#f2b84b` 6 px. Nodes:
`esriSMSDiamond` 14 px — open `#7fd38a`, closed `#ff8f7a` hollow, new `#c9a6ff` with a cross; a dashed
2 px `#ff9bd6` halo ring marks SYNTHETIC-DEMO. Band rings: 1.5 px `--accent` dashed, no fill. Assignment
lines: 1 px `#5cc8e0` alpha 160, only for moved stores. Truck network: STAA (`NN`, `TA`) 2.5 px `#3bc9db`;
California Legal (`CL`) 1.5 px `#868e96` dashed; advisory (`A`) 1 px `#f2b84b` dotted. Rail lines
(BNSF / UPRR) 1 px `#adb5bd` alpha 120; intermodal `esriSMSTriangle` 9 px `#ffd43b`. Counties 1 px
`#adb5bd`. No `esriSMSPath`.

### 2.5 Map controls — **mandatory** (one map)

The app has **exactly one map** (the insets are SVG cards, above); it carries the standard controls.

```jsonc
"mapControls": {
  "scale": { "units": "imperial" },
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery", "vt-colorful"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-15), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app dir>`; `check-drift.mjs <app dir>` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. *Home* frames the four counties. The node menu opens beside the node, never under the cluster |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `usgs-imagery` — check that a node sits on a real warehouse roof (public domain, commercial-safe); `vt-colorful` — read the road and place context the network review asks about |
| Theme pair | **`vt-gray-dark` / `vt-gray`** — a faint household choropleth, small store dots and thin truck lines need a quiet ground. **To be confirmed by screenshot in the build** against `osm-dark` / `osm`. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme; the swap never enters the saved scenario |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** No draw (nodes come from the file or the demo, not a sketch — a drawn DC would be invented geometry), no measure (every distance the reader needs is printed with its method), no search (an address would go to a geocoder — the customer's file stays local), no locate, no print (the sheet is the print product) |
| Scale bar | **On, imperial**, bottom-left — the bands are miles and the review reads them off the map |
| Interaction mode | Stays `identify`; the node menu is an app step, not a tool |
| Drawer | Resizable (260–520 px), arrow-key operable; the node rail is a separate resizable panel |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: close the node menu → close the "+N more" list → clear the flashed stores → collapse the ledger rows. Esc **never** changes a node's state or the scenario |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`: nodes (SYNTHETIC-DEMO) · assignment lines · stores (stand-in) · band rings · intermodal · STAA truck network · California-Legal / advisory truck routes · rail lines · households by tract · counties. One **cited absence** row: *"Drive time — no keyless truck-profile engine bound (the public OSRM demo is car-only)"*. `topLayers: ["node-hit", "flash-ring"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false` (the SVG cards share the main map's north-up frame); `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 9, scale: { units: "imperial" } } })` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `map` (nodes) | `featureSelect` | node menu (app-local) | open menu | `{ key: "node_id" }` | *open / closed / new* menu at the node | the map is a bus sink; app-local |
| 2 | node menu / card button | state change | `network`, `map`, `insets`, `ledger` | re-assign (app-local) | `{ node_id, state }` | Assignment recomputes; cards re-order and count; lines draw; ledger updates | app-local |
| 3 | `scenario` select | `filterChange` | all of #2 | apply preset (app-local) | `{ preset }` | Nodes take the preset's states in one step | app-local |
| 4 | `band` | `filterChange` | `map`, `insets`, `ledger` | recompute (app-local) | `{ bandMi }` | Rings resize on the map and every card; outside counts change | app-local |
| 5 | `insets` (card) | `rowSelect` | `map` | `zoomTo` | the node + its assigned stores' extent | Map frames that node's catchment | dispatcher ships |
| 6 | `insets` ("+N more" row) | `rowSelect` | `map` | `zoomTo` + `flash` | the folded node | Map frames it; the list stays open | dispatcher ships |
| 7 | `ledger` (moved-store row) | `rowSelect` | `map` | `flash` | `{ layerId: "stores", ids }` | That store rings amber; its line to the new node highlights | dispatcher ships |
| 8 | `ledger` (headline "moved outside") | click | `map` | `flash` | all moved stores | Every moved store rings | dispatcher ships |
| 9 | `map` (store / tract) | `featureSelect` | popup | show `popupInfo` | store: name, city, assigned node, distance, inside/outside, OSM id + extract date · tract: GEOID, households ± MOE, assigned node, distance | Popup | identify → popup |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "network-option-sheet" }` | PDF + CSV + GeoJSON download | `export` has no dispatcher; app-local |
| 11 | scenario / band | change | — | `setUrlParam` | `{ keys: ["band", "closed", "new", "preset"] }` | `?band=50&closed=DC-VV,DC-PR,DC-LA,DC-OC,DC-BM&new=XD-MN&preset=fold-5-plus-menifee` round-trips; a custom scenario keeps its **base** preset in `preset` (so a reloaded link still reads *"custom (from Fold five …)"*), and `closed` / `new` override it (demo node ids only; a customer file's ids — and its `closed` / `new` / `preset` — are **never** put in the URL; the band alone is) | dispatcher ships |

**Keyboard.** `1` `2` `3` band 25 / 50 / 100 · `S` the scenario menu · on a focused node card `O` / `C` / `N`
set open / closed / new · `Enter` on a card = row 5 · `L` `B` `G` `F` the map keys · `Esc` unwinds one step
per press (§2.5). The theme switch is built in (the basemap follows).

### 2.7 The method config, the ledger, the cards and the designed states

**`method.json`** (the method-as-config rule — shown as the chip and carried into every export):

```json
{
  "id": "nearest-open-straight-line-v1",
  "bands_mi": [25, 50, 100],
  "default_band_mi": 50,
  "distance": { "method": "straight-line", "formula": "haversine", "earth_radius_mi": 3958.7613,
                "engine": null, "engine_note": "Truck-profile engine: none bound" },
  "assignment": "nearest node with state open or new",
  "tie_break": "lower node_id",
  "capacity": "not modelled",
  "demand": { "stores": "OSM brand:wikidata=Q7604016, de-duplicated within 250 ft",
              "households": "ACS 2019-2023 B11001_E001 at the TIGERweb 2020 tract internal point" },
  "truck_access": { "layer": "Caltrans Truck Network", "classes": ["NN", "TA"], "horizon_mi": 1,
                    "horizon_rule": "23 CFR 658.19(d)" }
}
```

**Named scenarios (demo presets):** *Today — six DCs open* (baseline) · *Fold five into Rancho Cucamonga*
(DC-VV, DC-PR, DC-LA, DC-OC, DC-BM closed) · *Fold five + cross-dock Menifee* (the same, XD-MN new). Any
manual change after a preset makes the scenario *"custom (from <preset>)"*.

**Ledger** (one headline + rows): *"outside the {D}-mi band · before {s0} stores · {h0} households → after
{s1} stores · {h1} households · moved outside {n} · {x} households · absorbed by {node} {a}"* + method chip
+ SYNTHETIC-DEMO badge whenever any node is synthetic. The absorbed line carries households too (*"absorbed
by Rancho Cucamonga 91 stores · 3,975,003 households"* on the fold at 50 mi). On a preset whose `previous` is
not Today (the fold + Menifee), the headline adds the net change from Today (§4.5). Rows: one per moved store (store, city, was → now,
distance before → after). Over 200 rows: the first 200 and *"+N more — all rows are in the CSV"*.

**Node card** (SVG + text): name · state word · SYNTHETIC-DEMO tag · stores before → after (and households) ·
"N → <node>" lines for a closed node (split by receiving node; outside ones counted separately) ·
truck-access chip · footprint sq ft (from the OSM geometry) · "generated 2026-11-15".

**Horizon line (always under the ledger):** *"What this cannot show: households stand in for demand — not
orders, volumes or delivery windows; no DC capacity, cost or fleet is modelled; distances are straight-line,
not road miles or drive time; a SYNTHETIC-DEMO DC is placed on a public warehouse building and says nothing
about who uses it; households count all four counties, not the stand-in chain's customers."*

**Designed states** (each reachable and rendered through the real UI — preset select, node menu, card keys, the file loader, a blocked host; the app has no state-forcing URL flags, only `?offline=1`):

| State | What shows |
|---|---|
| Nothing changed yet | Ledger: *"Today — no node changed. Set a node closed or new, or pick a scenario."* with the baseline outside counts |
| All nodes closed | Ledger: *"No open node — every store and household is unassigned."* Cards all grey; Export disabled with the reason |
| No move at this band | e.g. 100 mi on the fold: *"No store moves outside the 100-mi band in this scenario (households outside: 8,567 → 15,304)."* — a result, not an error |
| "+N more" | 7+ nodes: 6 cards + the chip; the list names every folded node |
| Customer file loaded | Badge flips to *"your file — stays on this machine"*; SYNTHETIC-DEMO disappears from figures that no longer depend on demo nodes; row count and rejected rows (bad lon/lat, outside California) listed, never dropped silently |
| File with no stores | Households-only ledger; *"no store file — households only"* |
| Truck network fetch failed | Last good copy from the snapshot with *"truck network: last good copy, fetched <time>"*; the access chips say the same; never a blank map |
| Tract with 0 households | Hatched; popup *"no households (ACS 2019–2023)"* |
| A node beyond 1 mi of STAA | The §658.19 horizon note on its card and in the CSV |
| Truck-profile time asked for | Method menu item disabled: *"Truck-profile engine: none bound — straight-line only"* |

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Map + standard controls | Yes | §2.5 |
| Layer list, legend, basemap gallery | Yes | through the cluster |
| Identify → popup (`popupInfo`) | Yes | stores, tracts, nodes, intermodal, truck segments |
| Data-action bus / connections | Yes | 11 rows (§2.6); dispatcher rows use `zoomTo`, `flash`, `setUrlParam` |
| Filter / `definitionExpression` | No | the scenario is client-side arithmetic over an extract; nothing is filtered server-side |
| Charts | No | the ledger and cards are counts; a chart would add no reading |
| Attribute table | No | the moved-store rows are the table; the CSV holds everything |
| Time slider | No | no time dimension (network design, not operations) |
| Drawing / sketch | No | a drawn node would be invented geometry |
| Measure | No | every distance is printed with its method |
| Search / geocoder | No | the customer's file stays local |
| Export | Yes | option sheet PDF + CSV + GeoJSON (§5.7) |
| Local state | Yes | scenario + band in the URL (demo ids only) and `localStorage` (try/catch), labelled "local — not shared" |
| Optional write-back | Documented, never required | §5.8 |
| Editing | No | read-only; not a system of record |
| "Ask the map" AI | No | off in this release |
| i18n / bilingual | **Deliberately not used** | English-only product decision |

### 2.9 New-widget blocks — each ships with its fallback

| Block | What it is | Fallback if it cannot be built as specified |
|---|---|---|
| `node-rail` | Resizable panel of SVG node cards (§2.7), ≤ 6 + "+N more", ordered by the §2.1 rule | A plain list of nodes with the same text (state, stores before → after, receiving node, truck chip) — the figures stay, only the mini-geography goes |
| `band-ledger` | Headline + moved-store rows + method chip + horizon line | The headline text alone, with the CSV for the rows |
| node menu | Small popover at the node (open / closed / new) | The same three buttons on each card |

## 3. Data sources

Seven bound ArcGIS layers, two OSM extracts, one Census file — all keyless. Every ArcGIS layer answered with
CORS for `Origin: http://localhost:8141` (§4.1), so `server.mjs` is a static server and opens no upstream
sockets. **Demand, stores and node footprints are build-time extracts** (`data/network-demo.json`): the
Census file has no CORS, and Overpass is intermittent and must never be called live. **The truck network,
rail and intermodal layers are fetched at runtime** (one page each), with *"fetched hh:mm"*, and the
build-time copy in the extract is the **last good copy** if a fetch fails. "OID" is what each layer reports —
**never assumed**.

| # | Role | Authority | URL (layer) | Fields used | OID | Vintage shown | Cadence | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|---|
| D1 | Demand frame — tracts (internal points; generalised polygons for the choropleth) | US Census Bureau (TIGERweb, public domain) | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/10` | `GEOID, COUNTY, INTPTLAT, INTPTLON, AREALAND` | layer `objectIdField` **null**; ids say `OBJECTID` | Census 2020 tracts | decennial | — | T1 OID null; build-time only |
| D2 | Demand — households | US Census Bureau, ACS 2019–2023 5-year summary file, table B11001 | `www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData/acsdt5y2023-b11001.dat` | `GEO_ID`, `B11001_E001`, `B11001_M001` | — (file) | "ACS 2019–2023 (file 2024-10-31)" | annual | 37 tracts "no households" | T2 no CORS, 45.7 MB → build-time; the ACS API is key-gated (labelled, not used) |
| D3 | Store universe (stand-in) | OpenStreetMap contributors (ODbL) via Overpass | `overpass-api.de/api/interpreter` — `nwr["brand:wikidata"="Q7604016"](area of the 4 counties); out center tags;` | `name, addr:city, shop` | — (`type/id`) | `osm3s.timestamp_osm_base` | live, extracted per build | — | T3 502 at capacity → retry; T4 node + building duplicates → 250 ft de-dupe |
| D4 | Node geometry (SYNTHETIC-DEMO seats) | OpenStreetMap contributors (ODbL) via Overpass | same endpoint — `way["building"="warehouse"](if:length()>1200)(area); out geom tags;` | geometry, `name`, `operator`, `brand` (to exclude) | — | `osm3s.timestamp_osm_base` | per build | — | T5 named buildings excluded |
| D5 | Truck network — STAA and California Legal classes | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Truck_Network/FeatureServer/0` | `RT, DESIG, CNY` | `OBJECTID` | "fetched hh:mm" — no edit date in the service | irregular | — | T6 the route field is `RT` (a guessed `RTE` fails with a bare 400); ACAO echoes the Origin; 825 rows, one page |
| D6 | Rail lines (corridors) | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Rail_Lines_BNSF_UPRR/FeatureServer/0` | `ROW_OWNER, FREIGHT_OP, SUBDIVISIO, STATUS` | `OBJECTID` | "fetched hh:mm" | irregular | — | 1,871 rows — query the 4-county envelope, page past 2,000 if needed |
| D7 | Freight intermodal facilities | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Freight_Intermodal_Facilities/FeatureServer/0` | `NAME, IF_NAME, CITY, CO` | `OBJECTID` | "fetched hh:mm" | irregular | — | T7 the CHrailroad services can take ~25 s cold — show a loading chip, never a blank |
| D8 | Classification yards (context, off by default) | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Freight_Classification_Yards/FeatureServer/0` | `NAME, CO` | `OBJECTID` | "fetched hh:mm" | — | — | 3 rows statewide; T7 |
| D9 | Counties (frame, home extent) | California State Geoportal | `services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `POLYGON_NM` | `OBJECTID` | — | — | — | T8 the name field is `POLYGON_NM` (a guessed `NAME` 400s) |
| D10 | Cities (node labels only) | CAL FIRE / CA incorporated cities | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` | `CITY` | `OBJECTID` | edit 2025-02-26 | — | "unincorporated <county>" | point-in-polygon at build time only |

**Recorded absent (cited absences in the Layers list):** drive time by truck — the public OSRM demo is
**car-only** (`/route/v1/driving/…` returns a car duration; never shown as truck time) and no keyless
truck-profile engine is in the catalog; the stand-in brand's own DC locations — deliberately not used (the
demo network is synthetic so no figure describes a real company); order volumes, delivery windows, DC
capacities — no public source.

## 4. Verify — commands and literal responses

All requests from Node 20 `fetch` with `Origin: http://localhost:8141` and `User-Agent:
strata-in12-probe/1.0`, 2026-11-15 07:31–07:41 UTC. Every line below is verbatim as printed; the only edits
are omitted lines and long rows cut with `…`.

### 4.1 Every bound ArcGIS layer — count, OID, page size, CORS

```
caltrans-truck-network  HTTP 200 · 2440 ms · ACAO http://localhost:8141 · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 2000 · count(1=1) 825 · lastEdit none
tigerweb-tracts-census2020  HTTP 200 · 1724 ms · ACAO http://localhost:8141 · objectIdField null · idsField OBJECTID · maxRecordCount 100000 · count(STATE='06' AND COUNTY IN ('037','059','065','071')) 4096 · lastEdit none
ca-counties  HTTP 200 · 2020 ms · ACAO http://localhost:8141 · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 1000 · count(POLYGON_NM IN ('Los Angeles','Orange','Riverside','San Bernardino')) 4 · lastEdit none
ca-incorporated-cities  HTTP 200 · 1370 ms · ACAO * · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 2000 · count(1=1) 483 · lastEdit 2025-02-26
caltrans-intermodal  HTTP 200 · 25384 ms · ACAO http://localhost:8141 · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 2000 · count(CO IN ('LA','ORA','RIV','SBD')) 7 · lastEdit none
caltrans-rail-bnsf-uprr  HTTP 200 · 1701 ms · ACAO http://localhost:8141 · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 2000 · count(1=1) 1871 · lastEdit none
caltrans-class-yards  HTTP 200 · 25049 ms · ACAO http://localhost:8141 · objectIdField OBJECTID · idsField OBJECTID · maxRecordCount 2000 · count(1=1) 3 · lastEdit none
```

Field lists of the other bound layers, and the four-county intermodal rows (2026-11-15T07:47Z):

```
caltrans-rail-bnsf-uprr fields: OBJECTID BEGIN_MP END_MP ROW_OWNER FREIGHT_OP SUBDIVISIO SHRTLN_NAM SHRTLN_COD PASS_OP PASS_NETWO COMM_OP COMM_NETWO RECR_OP RECR_NETWO STATUS RR_CLSS TRK_CLSS PASS_SPEED FRT_SPEED FRT_DNS NUM_TRACK STRACNET CR63 SHAPE_LENG SHAPE_Le_1 Shape__Length
caltrans-intermodal fields: OBJECTID NAME IF_NAME ST_NUM PREFIX ST_NAME SUFFIX TYPE CITY ZIP DIST CO
caltrans-class-yards fields: OBJECTID NAME DIST CO
ca-incorporated-cities fields: OBJECTID COUNTY CITY Shape__Area Shape__Length
intermodal 4 counties: ICTF - UP (Long Beach, LA) · LATC - UP (Los Angeles, LA) · East LA - UP (City of Commerce, LA) · Hobart - BNSF (Los Angeles, LA) · On-Dock Intermodal - PHL (Wilmington, LA) · City of Industry - UP (City of Industry, LA) · San Bernandino - BNSF (San Bernardino, SBD)
```

> The publisher's own spelling *"San Bernandino - BNSF"* is shown as published (popup), never corrected in
> the data.

The truck network, full read and field list:

```
GET …/Truck_Network/FeatureServer/0/query?where=1%3D1&outFields=OBJECTID,DESIG,RTE&outSR=4326&orderByFields=OBJECTID&f=json
  {"error":{"code":400,"extendedCode":-2147467259,"message":"Unable to complete operation.","details":[]}}
GET …/Truck_Network/FeatureServer/0?f=json -> fields
  OBJECTID:OID RT:String DT:String CNY:String BEG_PP:String BEG_PM:String EQ:String END_PP:String END_PM:String SEGMENT_MI:String SP_RESTR:String RESTR_TYPE:String DESIG:String KPRA:String BEGIN_LOCA:String END_LOCATI:String COMMENT:String Shape__Length:Double  OBJECTID 2000 (editingInfo undefined)
GET …/query?where=1%3D1&outFields=OBJECTID,DESIG,RT,CNY&outSR=4326&orderByFields=OBJECTID&f=json
2026-11-15T07:36:46.928Z truck 200 19253ms ACAO http://localhost:8141 rows 825 exceeded false oid OBJECTID
DESIG {"TA":315,"CL":168,"A":200," ":15,"NN":127}
```

### 4.2 The two OSM extracts (Overpass)

```
area["wikidata"~"^(Q108111|Q108053|Q104994|Q5925)$"]->.c;   (Los Angeles · Orange · Riverside · San Bernardino counties)
2026-11-15T07:33:52.523Z staterbros attempt 1 200 45444ms ACAO *        nwr["brand:wikidata"="Q7604016"](area.c); out center tags;
2026-11-15T07:34:33.882Z warehouses_big attempt 1 200 34829ms ACAO *    way["building"="warehouse"](if:length()>1200)(area.c); out geom tags;
stater 152 { supermarket: 152 }
osm3s.timestamp_osm_base 2026-11-15T07:31:45Z (stores) · 2026-11-15T07:32:51Z (warehouses)
stores raw 152 deduped(250 ft) 149 types { n: 67, w: 83, r: 2 }
wh 156 · unnamed 105 of 156   (unnamed = no name, operator or brand tag)
```

> Wikidata `Q7604016` is **Stater Bros.** ("American supermarket chain", Special:EntityData read
> 2026-11-12). The earlier 4-county count of 103 (2026-11-12) was low; radius counts from Rancho Cucamonga
> the same week (15 / 71 / 142 within 10 / 25 / 50 mi) match today's 152 — the build reads its own extract.

### 4.3 Households — the ACS file joined to the tracts

```
GET https://tigerweb.geo.census.gov/…/MapServer/10/query?where=STATE='06' AND COUNTY IN ('037','059','065','071')&outFields=GEOID,COUNTY,INTPTLAT,INTPTLON,AREALAND&returnGeometry=false&orderByFields=OBJECTID&f=json
2026-11-15T07:34:35.962Z tracts 200 2079ms ACAO http://localhost:8141 rows 4096 exceeded undefined
curl https://www2.census.gov/…/acsdt5y2023-b11001.dat  -> 200 45754553 40.344600   (bytes, seconds; no Access-Control-Allow-Origin — build-time only)
head: GEO_ID|B11001_E001|B11001_M001|B11001_E002|B11001_M002|B11001_E003|B11001_M003|B11001_E004|B11001_M004|B11001_E005|B1100…
tracts 4096 joined 4096 hh sum 5895146 zero 37 unjoined 0
```

### 4.4 The seeded network — SYNTHETIC-DEMO nodes on real warehouse buildings

Node = vertex centroid of the OSM way; city and county by point-in-polygon (D10, D9); STAA = straight-line
to the nearest `NN`/`TA` segment of D5; footprint area from the OSM geometry. Each line joins three printed
outputs of the same run (the legs script, the county lookup `POLYGON_NM`, the area script) — values verbatim.

```
DC-RC way 723536564 34.09659 -117.52572 | city Rancho Cucamonga | county San Bernardino | STAA (NN/TA) 0.73 mi NN rte 15 oid 124 | 1,036,126 sq ft
DC-VV way 783771426 34.57452 -117.36670 | city Victorville      | county San Bernardino | STAA (NN/TA) 2.40 mi NN rte 395 oid 668 | 1,060,652 sq ft
DC-PR way 1150568936 33.83928 -117.22179 | city Perris          | county Riverside      | STAA (NN/TA) 1.50 mi NN rte 215 oid 763 | 1,707,355 sq ft
DC-LA way 429205840 34.01561 -118.18933 | city Commerce         | county Los Angeles    | STAA (NN/TA) 0.31 mi NN rte 5 oid 73    | 885,086 sq ft
DC-OC way 265883935 33.65625 -117.71919 | city Irvine           | county Orange         | STAA (NN/TA) 1.20 mi NN rte 5 oid 72    | 972,537 sq ft
DC-BM way 1148017847 33.97136 -117.02119 | city {} (unincorporated) | county Riverside   | STAA (NN/TA) 0.66 mi NN rte 10 oid 109  | 1,004,868 sq ft
XD-MN way 1490454030 33.73789 -117.14772 | city Menifee         | county Riverside      | STAA (NN/TA) 2.40 mi NN rte 215 oid 763 | 1,217,918 sq ft
RC -> DC-VV 34.2 mi · RC -> DC-PR 24.9 mi · RC -> DC-LA 38.4 mi · RC -> DC-OC 32.4 mi · RC -> DC-BM 30.2 mi · RC -> XD-MN 32.9 mi
```

> DC-BM is labelled **"Riverside County (unincorporated, near Beaumont)"** — the city query returned no
> polygon. Four nodes (DC-VV, DC-PR, DC-OC, XD-MN) are more than 1 mi straight-line from the STAA network
> and carry the §658.19 horizon note.

### 4.5 The headline — scenarios at three bands (the aha)

```
band 25: before out 13 st / 623338 hh  per {"DC-RC":48,"DC-VV":9,"DC-PR":20,"DC-LA":23,"DC-OC":24,"DC-BM":25}  after(5->1) out 78 st / 4810110 hh; moved outside N=65 X=4186772; absorbed inside A=23
  +XD 1490454030 (33.7379,-117.1477): out 55 st / 4486452 hh -> Y=23 Z=323658 per {"DC-RC":109,"XD":40}
band 50: before out 1 st / 47967 hh  per {"DC-RC":48,"DC-VV":9,"DC-PR":20,"DC-LA":23,"DC-OC":24,"DC-BM":25}  after(5->1) out 10 st / 1261518 hh; moved outside N=9 X=1213551; absorbed inside A=91
  +XD 1490454030 (33.7379,-117.1477): out 5 st / 1123977 hh -> Y=5 Z=137541 per {"DC-RC":109,"XD":40}
band 100: before out 0 st / 8567 hh  per {"DC-RC":48,"DC-VV":9,"DC-PR":20,"DC-LA":23,"DC-OC":24,"DC-BM":25}  after(5->1) out 0 st / 15304 hh; moved outside N=0 X=6737; absorbed inside A=101
  +XD 1490454030 (33.7379,-117.1477): out 0 st / 14112 hh -> Y=0 Z=1192 per {"DC-RC":109,"XD":40}
```

Per node at 50 mi (the cards):

```
today   {"DC-RC":"48 st (48 in band) · 658,625 hh","DC-VV":"9 st (9 in band) · 196,350 hh","DC-PR":"20 st (20 in band) · 341,219 hh","DC-LA":"23 st (23 in band) · 3,393,009 hh","DC-OC":"24 st (24 in band) · 933,875 hh","DC-BM":"25 st (24 in band) · 372,068 hh"}
fold    {"DC-RC":"149 st (139 in band) · 5,895,146 hh"}
fold+XD {"DC-RC":"109 st (106 in band) · 5,044,589 hh","XD-MN":"40 st (38 in band) · 850,557 hh"}
fold+XD DC-VV 9 -> {"DC-RC":8,"DC-RC (outside)":1}
fold+XD DC-PR 20 -> {"XD-MN":18,"DC-RC":2}
fold+XD DC-LA 23 -> {"DC-RC":21,"DC-RC (outside)":2}
fold+XD DC-OC 24 -> {"DC-RC":19,"XD-MN":5}
fold+XD DC-BM 25 -> {"XD-MN":15,"XD-MN (outside)":2,"DC-RC":8}
--- band 50 mi
DC-VV  before   9 stores ( 0 outside) -> after 5->1: all to DC-RC, 8 inside, 1 outside
DC-PR  before  20 stores ( 0 outside) -> after 5->1: all to DC-RC, 20 inside, 0 outside
DC-LA  before  23 stores ( 0 outside) -> after 5->1: all to DC-RC, 21 inside, 2 outside
DC-OC  before  24 stores ( 0 outside) -> after 5->1: all to DC-RC, 24 inside, 0 outside
DC-BM  before  25 stores ( 1 outside) -> after 5->1: all to DC-RC, 18 inside, 7 outside
moved outside: node/1105779359 Yucca Valley 63.4mi(was DC-BM 36.0); node/1455156391 La Quinta 75.4mi(was DC-BM 45.4); node/5874297077 Santa Clarita 57.7mi(was DC-LA 31.1); node/9291373845 Lancaster 52.2mi(was DC-VV 42.2); node/12385691158 74.0mi(was DC-BM 43.8); node/12403594000 77.9mi(was DC-BM 47.8); node/13629221035 59.6mi(was DC-BM 29.9); way/132270300 Lancaster 54.1mi(was DC-LA 44.6); way/312212610 Palm Springs 59.8mi(was DC-BM 29.7)
back inside with XD-MN: node/1105779359 Yucca Valley 49.5mi; node/1455156391 La Quinta 49.1mi; node/12385691158 48.8mi; node/13629221035 40.0mi; way/312212610 Palm Springs 36.4mi
still outside: 5
farthest store from DC-RC 81.8 mi
```

**Read as the demo numbers (band D = 50 mi, the default):** folding five DCs into Rancho Cucamonga moves
**N = 9 stores and X = 1,213,551 households** outside the band (outside: 1 → 10 stores, 47,967 → 1,261,518
households); Rancho Cucamonga **absorbs A = 91** stores inside the band (149 assigned − 48 its own − 10
outside); a cross-dock in **Menifee** brings **Y = 5 stores and Z = 137,541 households** back inside. At
25 mi the move is larger (65 stores; the cross-dock restores 23); at 100 mi no store moves — the designed
"no move at this band" state. The household figures are dominated by the Los Angeles basin's far tracts
(the stand-in chain's stores are mostly inland) — that is why the horizon line says households count all
four counties.

**Derived from the figures above, not printed by the probe (assert them in the suites):** on the fold at 50 mi
Rancho Cucamonga absorbs **3,975,003 households** inside the band beside its 91 stores (5,895,146 − 1,261,518
− its own 658,625); the fold + Menifee
headline also reads the net change **from Today** — **4 stores · 1,076,010 households** moved outside
(= 9 − 5 and 1,213,551 − 137,541; outside 1 → 5 stores, 47,967 → 1,123,977 households), Rancho Cucamonga
absorbs **58** (106 inside − 48 its own).

### 4.6 Theme contrast (measured, §2.4)

```
token | dark | on panel #171b20 | on bg #0f1215 | light | on panel #ffffff | on bg #f2f4f6
fg | #e9edf1 | 14.70 | 15.97 | #1a1f24 | 16.60 | 15.05
muted | #a3adb8 | 7.60 | 8.26 | #56606b | 6.40 | 5.80
accent | #5cc8e0 | 8.89 | 9.66 | #0b6178 | 7.01 | 6.36
open | #7fd38a | 9.54 | 10.37 | #2b6a2f | 6.55 | 5.94
closed | #ff8f7a | 7.79 | 8.47 | #a33221 | 6.92 | 6.27
new | #c9a6ff | 8.55 | 9.29 | #5b3f99 | 8.03 | 7.28
outside | #f2b84b | 9.66 | 10.50 | #8a5a00 | 5.93 | 5.38
synthetic | #ff9bd6 | 8.99 | 9.76 | #8a2a6b | 8.00 | 7.26
horizon | #d8bf8a | 9.67 | 10.50 | #6a4e1f | 7.71 | 7.00
draft | #e59ad5 | 8.17 | 8.87 | #7a2e6b | 8.64 | 7.84
footer dark #e9edf1 on #2a2418 13.09 · light #1a1f24 on #fff4dc 15.19
ledger strip dark #e9edf1 on #1f252c 13.13 · outside on strip 8.63
worst 5.38 outside light bg
```

### 4.7 Traps (numbered; §5 and §6 refer to them)

| # | Trap | What to do |
|---|---|---|
| T1 | TIGERweb tracts report `objectIdField: null`; `returnIdsOnly` says `OBJECTID` | Order and page on `OBJECTID` as read from the ids response; never assume |
| T2 | The ACS bulk file has no CORS and is 45.7 MB; the ACS API returns an HTML *"Missing Key"* page with HTTP 200 | Build-time only; a 200 with HTML is a failure, not data |
| T3 | Overpass answers **502 "server is currently at capacity"** within 0.4 s, then clears | Retry with backoff (5 s × attempt, 6 attempts); the app never calls Overpass |
| T4 | A store is often mapped twice (a node and its building) | De-duplicate within 250 ft (152 → 149) |
| T5 | Big OSM warehouse ways are often **named after the company using them** | Seed SYNTHETIC-DEMO nodes only on ways with no `name`, `operator` or `brand` (105 of 156) |
| T6 | The truck network's route field is **`RT`**; a guessed `RTE` in `outFields` returns a bare `400 "Unable to complete operation."` | Read the field list first; an `error` object must never read as "no segments" |
| T7 | The Caltrans CHrailroad services took **~25 s** to answer a cold request (intermodal, classification yards) | Fetch after first paint, show "loading…", keep the extract's copy as last good |
| T8 | The counties layer's name field is `POLYGON_NM` | Read the field list; a guessed `NAME` 400s |
| T9 | The public OSRM demo is a **car** profile | Never offered; the method menu says "truck-profile engine: none bound" |
| T10 | Households at a tract internal point move a whole tract across a band edge at once | Say "tract internal point" in the chip; the count is a screen, not a delivery promise |

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8141**
(browser suite CDP port 9141).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Network | SYNTHETIC-DEMO: six DCs + one cross-dock candidate (§4.4) |
| Demand | Stand-in stores (149) + households by tract (4,096) |
| Band | 50 mi (25 · 50 · 100 offered) |
| Method | straight-line · nearest open node · ties → lower id |
| Scenario on open | *Today — six DCs open* |
| Theme | dark; pair `vt-gray-dark` / `vt-gray` |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`; vendor `@strata/map-controls` with
`node packages/map-controls/scripts/vendor.mjs <path-to>/app` — the script takes the **app directory** and
writes `app/map-controls/` itself; prove it with `check-drift.mjs <path-to>/app`. MapLibre GL JS **4.7.1**
from a pinned CDN build (unpkg); Turf **7.2.0** vendored to `app/vendor/turf.min.js` (only for the
cross-check of the haversine and for `bbox`). No PDF library — the sheet's PDF is written by a small
dependency-free writer (text + one embedded JPEG of the map).

### 5.2 Build-time extract (`tools/extract.mjs`, run once per vintage)

1. **Stores** — the D3 Overpass query with T3 retry; de-duplicate (T4); keep `type/id, name, addr:city,
   lon, lat`; record `timestamp_osm_base`.
2. **Node seats** — the D4 query; drop named ways (T5); for the demo ids of §4.4 keep the footprint polygon
   (EPSG:4326, 6 decimals), vertex centroid, area; assert all seven ids are still present and still unnamed
   — **fail the build** if one was renamed or deleted (a synthetic node must never land on a named building).
3. **Households** — download D2 (T2), filter `1400000US06{037,059,065,071}…`, join to D1 by `GEOID`; keep
   internal point, households and MOE; assert 4,096 tracts, 0 unjoined.
4. **Tract polygons** — D1 with `returnGeometry=true&maxAllowableOffset=0.001&geometryPrecision=5`, paged on
   `OBJECTID` (T1), for the choropleth only.
5. **Last-good copies** — D5, D6 (4-county envelope), D7, D8, D9 one read each, stamped `fetched_at`.
6. Write `data/network-demo.json` (`generated`, `osm_timestamp`, `acs_vintage`, `stores[]`, `nodes[]` with
   `node_source:"synthetic-demo"`, `tracts[]`) and `data/tracts-4co.geojson`, `data/lastgood-*.json`.

### 5.3 Files

Everything — server, suites and build tools — lives **inside `app/`**:

```
app/
  index.html          shell (header + badges, map, node rail, ledger, horizon, footer); one inline module → globalThis.__app
  styles.css          tokens (§2.4), skeleton (§2.1), phone layout
  layers.mjs          LayerDescriptors for 10 layers + 1 cited absence, MAP_CONTROLS_SPEC (§2.5)
  method.json         §2.7 method config · scenarios.json — the three presets
  network.mjs         pure: nodes + states + demand + band → assignment, ledger, per-node cards (§2.3)
  fetch-layers.mjs    runtime reads of D5–D9, paged on the recorded OID, error ≠ empty (T6), last good copy
  rail.mjs            node cards (SVG) + "+N more" (§2.9) · ledger.mjs — band ledger + rows
  fileload.mjs        the customer's node / store / demand CSV or GeoJSON, parsed in the browser only
  sheet.mjs · pdf.mjs export: PDF + CSV + GeoJSON (§5.7)
  server.mjs          static server on 8141 only (no upstream proxy)
  test-render.mjs     offline suite · test-network.mjs live suite · drive.mjs browser suite (CDP 9141)
  tools/extract.mjs   build-time extract (§5.2)
  map-controls/       vendored 1.0.4, never edited · vendor/turf.min.js
  data/               network-demo.json · tracts-4co.geojson · lastgood-*.json
  shots/              screenshots + the demo PDF
  README.md           building-apps.md §5
```

### 5.4 `network.mjs` — the domain (pure, no DOM)

`assign({ nodes, states, stores, tracts, bandMi, method })` → `{ perPoint[], perNode{}, outside:{stores,
households}, inside:{…} }`; `compare(before, after)` → `{ movedOutside[], absorbed{node:n}, backInside[] }`;
`cardOrder(before, after)` (§2.1 rule); `staaChip(node, truckSegments)` (§2.3). No floating "best" anywhere:
the module has no function that chooses a node. Every return value carries `method.id` and the vintages.

### 5.5 `layers.mjs` — the map spec

Ten `LayerDescriptor`s (top first) as listed in §2.5, each with `about`, `services`, legend HTML and
`zoomTo()`; `MAP_CONTROLS_SPEC` exactly as the §2.5 block. Popups as ESRI `popupInfo` (§2.6 row 9). Node
layer symbol: diamonds by state with the SYNTHETIC-DEMO halo (§2.4).

### 5.6 The rail, the ledger and the node menu

Cards per §2.7, projected with one equirectangular scale per card (the node's band circle fills 80 % of the
card), redrawn on every state or band change; the "+N more" list per §2.1. The ledger per §2.7, rows capped
at 200 on screen with "+N more — all rows are in the CSV". The node menu is a popover anchored at the node;
it is the only way (with card buttons) to change state.

### 5.7 The export — the network option sheet

Title *"Network option sheet — draft for the network review"*; filename
`option-sheet_<SYNTHETIC-DEMO_>?<scenario-slug>.{pdf,csv,geojson}`.

- **PDF**: page 1 — map snapshot, ledger headline, method chip, horizon line; page 2 — node table (state,
  stores before → after, households, receiving node, STAA chip, `solver_facility_type`); page 3 — moved
  stores; Sources and Standards blocks; the footer sentence on every page.
- **CSV** (UTF-8 with a byte-order mark so Excel reads the ≥ and → signs; CRLF; `row_type` first —
  `node`, then `moved-store` / `back-inside-store`): `scenario, node_id, state,
  demand_points, households, reassigned_to, solver_facility_type, staa_mi, staa_route, band_mi, method,
  assignment, tie_break, demand_point, node_source, vintage, fetched_at, not_of_record`.
  `solver_facility_type`: open → `Required`, new → `Candidate` (the user may switch it to `Required`),
  closed → `excluded` — the location-allocation facility types, so the scenario can be handed to a solver
  as-is. **Store rows reuse the node columns** (no dedicated store columns): `node_id` = the node it was
  assigned to, `reassigned_to` = the node it is assigned to now, `demand_points` = *"store <osm id> · name ·
  city · before → after mi straight-line"*, `fetched_at` = the OSM extract time. The §658.19 note sits in
  `staa_route` beside the route name. A customer node file's export drops `SYNTHETIC-DEMO` from the names and
  writes `node_source = customer file` (its only preset is *"Your file — as loaded"*).
- **GeoJSON**: nodes (with state and `node_source`) + moved stores (with was / now) + assignment lines,
  properties as the CSV.

### 5.8 Local state, and the optional write-back

Scenario, band and card order live in the page, the URL (demo ids only, §2.6 row 11) and `localStorage`
(try/catch; the page renders correctly without it), labelled *"local — not shared"*. **Optional, never
required:** the scenario's nodes may be written as a point layer to the **customer's own** writable,
authenticated ArcGIS service via `@strata/auth-arcgis` (`assertEsriBackend`; short-lived, referer-bound
token; never store or print a password). The signature loop never depends on it; without it the app is
read-only.

### 5.9 Run

`node tools/extract.mjs` (once per vintage) → `node server.mjs 8141` → `http://localhost:8141/`.
`?offline=1` boots from the extract and last-good copies only (fixed demo figures).

## 6. Verify the app

The three harnesses of building-apps.md §3, and the build gate of §7. Each check below is a named
assertion.

**Offline (`test-render.mjs`, deterministic, on the extract):** `network.mjs` reproduces §4.5 exactly —
band 50: today outside 1 store / 47,967 households; fold outside 10 / 1,261,518, moved 9 / 1,213,551,
absorbed 91; fold + Menifee outside 5 / 1,123,977, back inside 5 / 137,541; per-node counts as §4.5; band 25:
65 moved, 23 back; band 100: 0 moved and the "no move at this band" state; ties → lower id (a constructed
tie); a closed node takes nothing; all-closed → the designed state; card order puts Menifee, Rancho
Cucamonga first and folds Victorville into "+1 more" on the fold + Menifee preset; STAA chips 0.73 · 2.40 ·
1.50 · 0.31 · 1.20 · 0.66 · 2.40 mi ±0.02 and the §658.19 note on exactly DC-VV, DC-PR, DC-OC, XD-MN; Turf
distance agrees with the haversine within 0.01 mi; 37 zero-household tracts render "no households"; the
banned-word list (*optimal, best, efficient, compliant, recommended*, "served" standing alone) never
appears in rendered text or the PDF text layer; every figure has a method chip and a vintage; T6 — a fetch
returning `{error}` renders "query failed", never "no segments"; every §3 OID read, never assumed;
`check-drift.mjs` prints OK; no `openfreemap` string in the app; CSV columns exactly as §5.7.

**Live (`test-network.mjs`, against the services):** D1, D5–D10 answer 200 with ACAO for
`http://localhost:8141`; counts, OIDs and `maxRecordCount` as §4.1 (drift reported, not failed); the truck
network read returns 825 rows in one page with `DESIG` ∈ {NN, TA, CL, A, blank}; a deliberate bad field
returns an `error` object and the reader reports it (T6); the 4-county intermodal count is 7; the extract's
seven node ways still exist and are still unnamed (Overpass, with T3 retry — reported SKIPPED, never a pass,
if Overpass stays at capacity).

**Browser (`drive.mjs`, headless Chrome over CDP 9141) — general checks:** first paint from the extract
within 3 s **warm** (a cold first load takes longer — MapLibre from unpkg and the 1.6 MB tract file;
print it, do not assert it), then "fetched hh:mm" on the truck layers; map-controls conformance (§2.5 Conformance row) green;
the node rail never covers the cluster or its open drawer; Esc order popup → tool → drawer → node menu →
"+N more" list → flashed stores; the Layers/Basemap drawer and the node rail are resizable by drag and
arrow keys; light ↔ dark swaps `vt-gray-dark` ↔ `vt-gray` and an explicit basemap pick survives a theme
change; no request to OpenFreeMap, a geocoder, a router or Overpass in the network log; no sideways scroll
at 390 px; contrast re-measured ≥ 4.5:1 in both modes; every designed state of §2.7 reachable and rendered;
one truck-network fetch blocked → the last good copy and its label; screenshots of first paint, the fold,
the fold + Menifee, dark and light, and phone width are **looked at**, and the `vt-gray-dark` vs `osm-dark`
choice is made on them.

**Sector checks:** the footer sentence on screen and on every PDF page; the horizon line under the ledger;
"straight-line" on every distance; the SYNTHETIC-DEMO badge on the node layer, legend, every card, the
ledger and every export filename while demo nodes are loaded; the header badge *"stores: public stand-in ·
DCs: SYNTHETIC-DEMO — not the brand's network"*; a loaded customer file never leaves the browser (**no
request carries a row** — the suite loads a 20-row test file and inspects every request body and URL);
export titles carry "draft for the network review"; `solver_facility_type` present on every node row.

**Demo path (the three moments, in the browser):** (1) open `/?offline=1` → six DCs, 149 stores, tracts,
truck classes, intermodal, six cards, ledger *"outside the 50-mi band today: 1 store · 47,967 households"* —
screenshot; (2) pick *Fold five into Rancho Cucamonga* → five cards grey, Rancho Cucamonga 48 → 149, lines
draw, ledger *9 stores · 1,213,551 households moved outside · absorbed 91* — screenshot; pick *Fold five +
cross-dock Menifee* → Menifee card 40, *5 stores · 137,541 households back inside* (and from Today *4 ·
1,076,010 moved outside · absorbs 58*), the "+1 more" chip —
screenshot; click a moved-store row → it flashes; (3) Export ▾ → three files download with `SYNTHETIC-DEMO`
in the names; the PDF text contains the title, the footer, the horizon line and the method chip (the PDF is
saved to `shots/` and opened by hand — headless Chrome has no PDF viewer).

**Watch-points:** at 390 px the header badges wrap to several lines — keep them compact so the map and the
ledger headline stay on the first screen; a store / tract popup can draw over an open node menu (Esc must still
close the popup first, then the menu); the 3 s first paint applies warm only; MapLibre is loaded from unpkg
(pinned 4.7.1), so a first load needs the network even with `?offline=1`. On a slow load the map resizes after
`load` and MapLibre re-opens the compact attribution — collapse it again on `resize` (while compact) and at the
first `idle`.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe): **T6** (a wrong
`outFields` name returns a bare `400 "Unable to complete operation."` — read the field list; never treat an
`error` object as an empty result); **T5** (seeding synthetic nodes on public building footprints — exclude
ways that carry `name`, `operator` or `brand`); **T7** (cold Caltrans CHrailroad services ~25 s); **T4**
(OSM brand stores double-mapped as node + building — de-duplicate by distance). Already harvested in this
sector and referenced here: T1, T2, T3, T8, T9. **Library gap noted:** `@strata/map-controls` has **no
compact cluster** for inset maps — the cluster (≈ 240 px tall, drawers 274–320 px wide) cannot fit a
240 × 170 px inset, so an `insets-grid` app with many insets must render the insets as non-map cards
(this recipe) or carry a cluster per inset that covers it. Reported for the library, not built here.

## 8. Sources

**Data** — every layer in §3 is in `.private/data_sources/data_sources_ca.md` (*Recipe-verified external
feeds — California-operated*) after the sector merge: the Caltrans truck network (D5), rail lines (D6),
intermodal facilities (D7), classification yards (D8), counties (D9) and cities (D10) under their 2026-11-12
/ 2026-11-15 entries; the OSM Overpass extracts (D3, D4), TIGERweb tracts (D1) and the ACS B11001 summary
file (D2) in `.private/data_sources/data_sources_national.md`.

**Rules and practice (read 2026-11-15):** 23 CFR §658.19 (reasonable access, law.cornell.edu); Caltrans
California Truck Network map page (route classes); CARB Advanced Clean Fleets program page (government
fleets — out of scope); US Census Bureau ACS 5-year summary file documentation (B11001); NAICS 2022 493 /
4244 (named, not read — census.gov refused); Esri ArcGIS Pro location-allocation documentation
(facility types Required / Candidate / Competitor and the impedance cutoff — export vocabulary only).

**Library:** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` §3b (map controls) and
§6c (theme basemap) · `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
`strata/docs/troubleshooting.md` · `strata/packages/map-controls` README (secondary maps, conformance).
