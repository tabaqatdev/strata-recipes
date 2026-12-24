# Recipe — Network Operations Map (Utilities)

> **Built and verified (v2, current).** §1/§1.1 written from research 2026-10-27 (Step 3a); §2–§8 written and
> every bound source re-probed 2026-10-28 (Step 3b); built U.19–U.21 and corrected at U.22 (2026-10-28,
> handback §6.1). This is a rebuild: the loops, copy and honest limits
> of the earlier version that still hold are restated here; the structure is new. Market US-California ·
> English only · read-only · house vanilla pattern (not React) · port 8104.

**Template:** `open-design`, silhouette "operating-picture" (re-implemented in full; MODE=CREATE).

**Published brief**, verbatim from tabaqat.net/solutions (category "Utilities"):

> **Network Operations Map** · Status: **LIVE**
> EN: "Live asset status and connectivity view for operations and partners"
> Standard: IEC 61968 CIM naming

**Allocation ruling:** KEEP-RESHAPED (protected). The usage, wording and exports change. The silhouette and its
four devices stay: the condition strip, the stress watch rail, the containment lens and the feed bar.

---

## 1. Study *(Step 3a — written 2026-10-27)*

> Markers: **[V]** = the page, file or layer was opened and read on 2026-10-27 (or in the 2026-10-25 data
> probes, re-used here) · **[S]** = seen only in a search result or in a citation inside another document;
> the page itself refused a machine fetch · **[L]** = lead, not verified. The market is where the data can be
> verified, which is not necessarily where the buyer is.

### 1.0 The one business question

> *"Right now, across every utility's territory, where is the grid out or under fire-weather stress, how
> fresh is each report, and what sits inside a reported outage or de-energization area: dependent residents,
> water systems, critical facilities, our own sites?"*

This is the allocation question, unchanged. The study sharpens it in two places.

1. **Who is asking.** The utility's control room already has its OMS/ADMS. The person without that picture
   is the **partner**: a water or wastewater operator, a wireless carrier, a county or tribal emergency
   manager, a utility contractor. A partner who depends on more than one electric utility has no single
   view across them.
2. **What "inside" can mean.** Today the public outage feed publishes **areas for one utility only**. Every
   other utility publishes **points**. So "inside a reported area" is a PG&E-territory answer. Elsewhere the
   honest answer is "a reported outage point near it, no area published" (§1.4).

### 1.0b The decision, and who makes it

**The decision.** What the partner desk watches, pre-positions and briefs **this shift**: which of its sites
need a generator, a crew or a call, and what goes into the shift's partner brief. Every one of these sits
beside the utility's OMS and the EOC, never inside them.

**Who makes it (by role).** The emergency-preparedness or operations manager at a water utility that depends
on the electric grid, a wireless carrier's regional network-operations or emergency manager, and an electric
utility's public-safety-partner liaison who has to brief partners without opening the OMS. Second: a utility
contractor's storm or mutual-aid coordinator, and a county OES duty officer. The public-sector user is
already served by the category's emergency apps (§1.1).

### 1.2 The standards that govern it (read)

- **CPUC D.21-06-034** (Phase 3 PSPS guidelines, R.18-12-005, issued 2021-06-29), adopted guidelines,
  Appendix A **[V]** (decision PDF, 195 pp., text extracted and read pp. 46–54 and 175–195):
  - IOUs "must include lists on their PSPS secure web portal of all critical facilities and infrastructure
    customers and update these lists … at least monthly" (PDF p. 179).
  - Each IOU "must … establish a portal for public safety partners to view information as well as provide
    an Application Programming Interface (API) for public safety partners to automatically export data"
    (PDF p. 188).
  - Access requests are answered "within one business day" (PDF p. 188).
  - The decision limits the critical-facility lists to "their secure PSPS web portals and not in any other
    format" (PDF p. 54).
  - The 2019 review it recounts lists "the accuracy of online maps" and "the accessibility of the secure
    data transfer portals" among the failures (PDF p. 19).
- **CPUC PSPS reporting page** **[V]**: post-event reports are filed under D.19-05-042 OP 1. Post-season
  reports follow the SED template (D.21-06-034). Pre-season reports must carry a "critical facilities plan
  (B.2)". The page itself cites "D.21-06-014" once, where D.21-06-034 is meant: a CPUC typo, recorded.
- **CPUC High Fire-Threat District** (D.17-12-024; GO 95/165/166) **[V]** (category page read 2026-10-25;
  the layer was re-probed in U.06: HFTD Tier 2/Tier 3 in field `HFTD`). It is context only. Tiers are shown
  as published.
- **IEC 61968 / 61968-11 CIM** **[S]** (titles and editions only; the text is paywalled). The published
  standard line is "IEC 61968 CIM naming", and the app claims nothing more than naming: no CIM model, no
  connectivity.
- **D.20-07-011** (wireless 72-hour backup power in Tier 2/3 HFTD) **[S]**. Buyer evidence, not an app
  standard.

**What the standards add up to.** The regulation already builds the partner picture **inside each
utility**: a secure portal per IOU, an export API and monthly critical-facility lists. Each portal stops at
its own utility's territory and sits behind a login. The lists may not leave the portal in any other
format. So the app must **not** rebuild a portal, re-publish a critical-facility list, or pose as either.
What is left open is the cross-utility, keyless picture of the **public** feeds, together with the
partner's **own** sites, each labelled with how fresh it is.

### 1.3 Benchmarks (read — not only Esri)

| Benchmark | What it is | Read |
|---|---|---|
| **Utility public-safety-partner portals** (PG&E PSPS Portal / Outage Portal / Microgrid Portal; SCE Public Safety Partner Portal) | Per-utility secure portals required by D.21-06-034. PG&E's April 2026 fact sheet: "Our secure portals provide planning information and updates"; "PSPS Portal displays maps, data and other planning and event resources"; registration through the utility's data-portals site. Users per PG&E's 2022 CPUC briefing: first responders; water, wastewater and communication providers; CCAs; POUs; CPUC, Cal OES, CAL FIRE (≈ 950 partners) | PG&E fact sheet **[V]** (PDF text read, created 2026-04-13); SCE portal page **[S]** (DNS failure from this host); 2022 briefing **[S]** |
| **Esri ArcGIS Utility Network** | "Manage a connected network with a single unified model". Never mentions SCADA or outage management; "real-time" appears only as "real-time collaborative workflows" | **[V]** product overview |
| **GE Vernova GridOS** (and the ADMS/OMS field: Schneider EcoStruxure ADMS, Oracle NMS, Survalent, Siemens, Hitachi) | "The first software portfolio designed specifically for grid orchestration"; "GridOS ADMS", "GridOS DERMS". Licensed control-room software inside one utility's perimeter | GridOS **[V]**; Oracle NMS **[S]** (403); others **[S]** (v1 study) |
| **Kubra Storm Center** · utility public outage maps | Per-utility public outage map, the "Modelled on" pattern | **[S]** (403) |
| **PowerOutage.us** | Aggregated US outage counts by utility and county | **[S]** (403) |
| **gridstatus.io** · EIA-930 · CAISO Today's Outlook | Grid-condition data. EIA needs an API key (U.04 probe: `403 API_KEY_MISSING`); CAISO was DNS-unreachable from this host 3 times (U.04) | gridstatus **[S]** (403); EIA/CAISO **[V]** as probes |
| **Cal OES Statewide Power Outages** (the free baseline) | /0 incidents, /1 areas, /2 by county; OID `OBJECTID`; edited 2026-10-27 14:41:11Z (`Last-Modified` identical on /0 and /1) | **[V]** probe 14:44–14:48Z |

**What the benchmarks leave open.** Every rich picture is **per utility and behind a login** (the portals,
the OMS, the ADMS). Every public picture is **per utility or a count** (Kubra-type maps, PowerOutage.us).
Nothing a partner can open without a login shows **all** utilities' reported outages beside **the partner's
own sites**, with how fresh each lane is and an honest word for what "inside" means. The old v1 study called
this "the empty intersection". It still holds, but the buyer is now the partner, not the EOC.

### 1.4 Honest scope

The app is read-only and sits beside the record. It is **never** the utility's OMS, ADMS, SCADA or GIS of
record, **never** an outage or restoration time of record, **never** a de-energization decision, **never** a
customer PSPS notification or public warning, and **never** a utility's public-safety-partner portal or its
critical-facility list. Workflow state is local and propose-only, labelled "local — not shared": posture
confirm/override per stress row, the imported partner sites, and the brief text. The one export is
**"Draft partner brief — not a customer notification, not a filing"** (PDF + CSV), with freshness per lane,
the method line and the not-of-record line.

- **Containment, not connectivity.** Something "inside the reported area" is co-located, nothing more. The
  method line reads "area containment, not connectivity". The 14:41Z feed shows why: a **1-customer**
  outage area intersects a city water system's boundary (the Fresno, Sunnyvale and Woodland systems each
  touch 1-customer areas). Every lens row carries the area's own customer count and a confidence tag.
- **Areas exist for one utility only.** On 2026-10-27 14:41Z: /0 had **59 incidents · 3,998 customers**
  (PG&E 37 · SCE 16 · SDG&E 6; 36 not planned, 23 planned). /1 had **38 areas, all PG&E** (1,228
  customers; 8 with no restoration estimate). This is the U.03/U.04 trap, confirmed again. Outside PG&E
  territory the lens says *"reported as a point — no outage area published"* and never draws a buffer or
  an invented area.
- **No live public PSPS polygon.** The statewide Active layer is frozen (2021-04-14) and Current is gated
  (499). The only live PSPS signal is the Cal OES county status layer (≈ 15-min rewrite, all "No"
  off-event). PSPS is a designed empty state at county level, never a polygon.
- **Grid condition has no keyless source** (EIA keyed, CAISO unreachable). This is a ruling (§1.6).
- **Substations.** CEC is gated (499) and the OSM Overpass mirrors are overloaded. This is a ruling (§1.6).
- **The stress index is a heuristic.** The v1 weights `0.45 · weather + 0.35 · HFTD + 0.20 · dependents`
  are kept as a labelled composite. Step 3b found the statewide NDFD wind layer carries no values (§4.4,
  T7), so the weather leg is the NWS Red Flag Warning as issued (§2.6): "heuristic — not a tier, not a risk model". Dependent counts come from emPOWER
  ZIP aggregates, never summed across overlapping territories.
- **No Medical Baseline, AFN or critical-facility customer data.** Those are the utility's record behind its
  portal. The public dependents are emPOWER ZIP counts, SABL water systems, the six critical wastewater
  plants and HCAI facilities.

### 1.5 The new number — what the app says that the benchmarks cannot

Live on 2026-10-27, `Last-Modified` 14:41:11Z (07:41 PDT), fetched 14:48Z, every 15 min:

> **23 public water systems lie (in part) inside a reported outage area, 6 of them inside an area with no
> published restoration estimate.** For the category's 37-system demo portfolio (the same PWSIDs as the
> service-line app), **2 of 37 are inside a reported area right now**: Los Altos Suburban (an area of 14
> customers) and Stockton (an area of 4), both with a restoration estimate. **Every other utility's 21
> incidents (SCE 16, SDG&E 6) have no area to be inside.**

No benchmark can say this sentence. A utility's portal knows only its own territory and does not know the
partner's sites. The public maps don't know about water systems. PowerOutage.us counts customers. The number
is live and **will differ at every fetch**, so the recipe fixes its **shape** ("N of 37 inside · M with no
estimate · K incidents with no area"), and the demo asserts that shape against the feed at demo time. On a
quiet day the honest number is small. On a wind day it is the demo. The aha is the honesty of the lens
(inside, with the area's own customer count and its freshness), not the size of the number.

### 1.6 What is reused, and the rulings this study asks for

**What v1 got right (kept).**

- The operating-picture silhouette, and the decision not to imply SCADA or invent topology. v1 rejected a
  "console wall" and a one-line diagram for that reason.
- The live Cal OES feed as headline. The territory stress rail with toggle-select and zoom/flash. Strip KPIs
  that re-scope to the selected territory. Layer-named popups. The control-room palette (amber accent,
  suggested-outline / confirmed-solid).
- The honest-scope paragraph: "situational awareness, not SCADA control".

**What v1 got wrong (changed).**

- The shipped bundle **never contained the lens, sketch, notice, feed bar or grid chip**. They lived only in
  a standalone prototype, so the v2 rebuild implements the design in full.
- "Who loses power … before we pull the switch" failed SR-7 and SR-4. It becomes "inside the reported
  area", and the switch line is struck.
- The "PSPS notice" becomes a draft partner brief. The posture `updateRecord` write leaves the loop and is
  local only.
- An OpenFreeMap basemap was kept through an alias re-key hack. A React build existed only to work around
  registry widgets that couldn't fetch. An EN+AR note. No test suites.
- v1 assumed outage areas everywhere. v2 states that areas are PG&E-only.

**What v1 did that v2 does not, each with its reason** (found by the U.21 old-vs-new run, settled at U.22).

1. **A live outage-areas table with Cause.** v2 has no statewide table: the map, the strip and the rail
   already carry every area, and the lens lists what lies inside the one selected. The **Cause (as
   reported)** column is kept, in the area popup, the area lens and the incident point lens (added U.22).
2. **Five KPI cards, incl. Peak wind and statewide transmission miles.** The strip carries the operating
   figures (customers out, areas, PSPS, Red Flag). **Peak wind**: no keyless wind value (A4, NDFD every
   `Value` null, T7). **Transmission miles**: shown *in view* (drawn geometry), because a statewide total is a
   static number that answers no operating question.
3. **Hazard / Muted themes.** v2 has dark (default) and light with the basemap following the theme (the
   house standard). A third palette would need its own measured ramp. HFTD and Red Flag already carry the
   hazard.
4. **Scale bar.** Off (§2.4): the lens is containment and no distance is read.
5. **The rail's wind-mph badge.** No keyless wind value (A4). The weather leg is Red Flag presence (ruling
   4), stated in each rail row.
6. **Legend click-hide / shift-isolate.** That is the standard `@strata/map-controls` legend and Layers
   drawer now, and apps never re-implement the cluster.
7. **The intro modal.** Dropped. The first screen answers the question, the notice line is always on screen,
   and a modal hides the map at first paint.
8. **Raw all-attribute popups.** Replaced by curated ESRI `popupInfo` with aliases and a publisher + as-of
   line (house rule).

**What changes for the private buyer.** The partner, not the EOC, is the protagonist of the wording. The
lens counts **the partner's own sites** (a local import, never uploaded). In the demo, those sites are the
37 published water-system boundaries, because no facility point is seeded.

**Rulings this study asked for (each changed the data or write ruling):**

1. **Grid-condition chip.** There is no keyless source. **(a)** Omit the chip, or **(b)** show it as a cited
   absence: "grid condition: no keyless public source (EIA needs a key; CAISO unreachable)". Proposed: (b),
   matching SR-3.
2. **Substations.** **(a)** Pre-extract OSM `power=substation` once at build time (ODbL, attributed and
   dated) if a mirror answers during U.18/U.19; otherwise **(b)** omit the layer, with a cited absence.
   Proposed: try (a), fall back to (b), and never live-query.
3. **Partner-portal export as an import.** D.21-06-034 gives partners an API to "automatically export data"
   from each IOU portal. Should the import lane also accept a file **the partner exported from a utility's
   portal**? It would stay local, never be uploaded, and carry the label "from <utility>'s partner portal —
   the utility's record, not shared". Or should the lane stay at the partner's own sites only? Proposed:
   **own sites only**. The portal data is the utility's record, its critical-facility lists may not leave
   the portal in another format (PDF p. 54), and the app has no sample file to test against.

**Rulings (user, in chat 2026-10-28):** (1) grid condition = **cited absence** (b); (2) substations =
**pre-extract OpenStreetMap once at build time** if a mirror answers, else the cited absence (a → b); (3)
import lane = **the partner's own sites only**. **Ruling (user, in chat 2026-10-28 10:37, from Step 3b):** (4)
the rail's weather leg (0.45) = **NWS Red Flag Warning / Fire Weather Watch presence, as issued**; the NDFD
wind layer stays a cited absence (A4, T7).

**Verdict:** the pick survives, and nothing invalidates it. Two findings reshape it. (1) "Inside" is
PG&E-only for areas, so the lens has a designed point-only state. (2) The buyer is the partner, and the
regulation already gives that buyer a per-utility portal, so the app is the **cross-utility, keyless**
view and never a portal. Rulings 1–3 settle the chip, substations and import lane before Step 3b.

## 1.1 Sibling collisions (standalone prose)

An emergency lifelines board keeps an eight-lifeline ledger, colours each lifeline suggested-then-confirmed,
traces cascades and writes a lifeline briefing. This app shows what lies inside a reported area and never
what fails next. It colours no lifeline and has no ledger of lifelines.

An emergency watch wall rotates unattended views and breaks in on escalation. This app is an attended desk
tool. It does not rotate and has no break-in.

An emergency operating picture has an incident rail and writes a situation report. This app's rail ranks
utility territories by a labelled heuristic stress index. Its one export is a draft partner brief, never a
situation report.

An emergency continuity app gives each of a company's own sites an inset and a plan card. Here the partner's
sites are an imported overlay counted by the lens, and the grid stays the protagonist. There are no per-site
insets and no plan cards.

The wildfire and PSPS exposure app in this category steps through the season just ended from filed reports,
with a circuit ledger and a post-season draft. This app is now: it shows no filed-history ledger, no repeat
counts and no season time bar.

The service-line inventory app in this category reads lead-service-line inventories per water system. This
app shows water systems only as dependents inside reported areas. It never shows their service-line
material, unknowns or the 2027 rule.

---

## 2. UI design spec

`Template: open-design` — silhouette **"operating-picture"** (a condition strip over a full-bleed map, a
ranked watch rail on the left, a non-modal containment lens docked on the map, a feed bar along the
bottom). Family: **map-first, live**. Control-room dark by default (a desk that runs through a night
shift), light available. Not a tile wall and not a one-line diagram: nothing here implies SCADA or a
network model.

**The signature loop.** The app opens statewide on the live public outage feed → the **condition strip**
states the picture with its freshness ("customers out · outage areas · PSPS state · Red Flag Warnings ·
transmission in view · grid condition") → the **stress watch rail** ranks utility territories by a
labelled heuristic → select a rail row, an outage area, or **sketch an area** → the map frames it and the
**containment lens** lists what lies inside, with the area's own customer count, its restoration estimate
(or "none published"), the lane's freshness and a confidence tag → the partner loads **their own sites**
(local import) and the lens counts them too → confirm or override a rail row's posture (local) → **Draft
partner brief** exports the lens, the freshness per lane, the method line and the not-of-record line. The
feed refreshes on a stated cadence; a failed refresh keeps the last good picture and only the chip
degrades.

**The three demo moments this must make possible.**
(1) *Orient*: statewide, dark. The strip reads the live feed with its time of record and fetch (shape:
*"N customers out (as of 07:41 · fetched 07:48 · updated every 15 min by Cal OES) · M outage areas (PG&E
only — other utilities report points)"*). PSPS reads *"no active PSPS de-energization reported (county
status, as of …)"*. The feed bar shows every lane's chip, including *"grid condition: no keyless public
source"* and *"substations: …"* (§3). Territories, transmission, HFTD (as published) and live outages are
on the map; each legend entry gives publisher and vintage.
(2) *The number*: the demo portfolio (the 37 water systems of §3, loaded as **published boundaries**, not
seeded points) is the partner's site list. The lens lands the shape **"N of 37 of your systems lie (in
part) inside a reported outage area as of <time> · M of them inside an area with no published
restoration estimate · K incidents from other utilities have no area to be inside"**. Statewide it adds
*"W public water systems lie (in part) inside a reported area"*. On 2026-10-28 07:26Z the values were 5 ·
0 · 23 and 31 (§4.3; on 2026-10-27 14:41Z they were 2 · 0 · 21 and 23); the demo asserts the **shape**
against the feed at demo time, never a fixed value.
(3) *The export*: select one of those areas → the lens lists the system with that area's customer count
and estimate → **Draft partner brief** (print sheet + CSV), watermarked, with each lane's freshness, the
method line *"area containment, not connectivity"* and the not-of-record line.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's
> system of record. Optional write-back goes only to the customer's own authenticated ArcGIS and is
> never required. **Seeded state**, if any, meets four conditions: seeded · derived from published records
> or aggregates, never invented geometry · filtered so it cannot attach to the wrong feature · labelled
> generated on screen. It is never mixed into a measured figure. **Vintage** on every figure; "no data
> here" is a designed state with its citation. **Distance, not drive time**, unless a routing engine and
> where it runs are named. **Never truncate silently** ("+N more"). **Keyless only**: a gated feed is
> labelled, never substituted. **English only** (capability sweep row: *i18n / bilingual — deliberately
> not used: English-only product decision*). **Every map** carries the standard map controls (zoom in ·
> zoom out · home | layers · basemap · legend · full screen, top-right, never reordered or hidden), the
> full keyless basemap catalog through the gallery (Follow the theme · Recommended · More basemaps, ≤ 3
> recommended extras), the theme-following pair, tools only where §2 argues for them, and Esc closing popup
> → tool → drawer → app steps. **No OpenFreeMap.** **No hydraulic model, no SCADA, no ADMS function, no
> switching.** **Every export that resembles a regulated artefact is labelled "Draft for <the record>"**
> and carries "DRAFT — not a filing".

This app has **no seeded lane**. The partner's sites are the partner's import or nothing. The demo uses
37 **published** water-system boundaries as the partner's list, labelled *"Demo sites — 37 public water
systems (State Water Board boundaries), chosen by PWSID; replace with yours"*. No facility point is
invented.

**The sector rules, as this app binds them (all seven).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Liveness** | Every live lane shows **time of record, time of fetch and cadence**. Time of record is the response's `Last-Modified` header for the query that carried the rows (the CDN caches `max-age=300`, T3), never the browser clock. "Live" means polling at a stated cadence, not push. The outage lanes are checked **every 5 min** (the CDN window) and the publisher updates them **about every 15 min** (measured, §4) | One chip per lane in the feed bar: *"Outages · as of 07:41 · fetched 07:48 · updated ~15 min · checked every 5 min"*; the strip repeats the outage chip | A freshness table: lane · time of record · time of fetch · cadence · state (fresh / stale since) |
| **Last-good** | A failed or empty-by-error refresh (HTTP error, timeout, a `200` with an `error` body, a sudden null aggregate) **keeps the last good features**; only the chip degrades to *"stale since 07:41 — last good kept (retrying every 5 min)"*. A `200 {features:[]}` with no error is **empty, not failed** | Chip amber at > 2 cadences old, red on a failed fetch; layers stay | The lane row says *"stale since <time>"* |
| **Empty is a state** | No outage rows ⇒ *"no outages reported as of <time>"*. No active PSPS ⇒ *"no active PSPS de-energization reported (Cal OES county status, as of <time>)"*. The statewide **Active** PSPS layer is a frozen 2021-04-14 row and is **never rendered as current**; the **Current** layer is token-gated (499) and is a **cited absence**. An incident with no area ⇒ *"reported as a point — no outage area published"* | Designed states (§2.6) | *"none reported as of …"*, never an omitted lane |
| **Not of record** | *"Not the utility's OMS, ADMS, SCADA or GIS of record; not an outage or restoration time of record; not a de-energization decision; not a customer PSPS notification or public warning. Not a utility's public-safety-partner portal or its critical-facility list."* | Persistent notice bar under the header, never dismissible | First line of the CSV, footer of every printed page |
| **Drafts in the record's shape** | The one export is **"Draft partner brief — not a customer notification, not a filing"** (print sheet + CSV of the lens) | The button says *Draft partner brief* | Watermark *"DRAFT — not a filing"* on every page; first CSV row says it |
| **Standards named, not claimed** | HFTD tiers **as published** (the tier comes from the publisher's field, §4). The stress index is labelled *"heuristic composite (Red Flag × fire-threat × dependents) — not a tier, not a risk model"*. IEC 61968 CIM is named for **naming only** (the lens groups use CIM-style class names in the CSV header, §5.7) — no CIM model, no connectivity | The rail header and every rail row's info tip carry the heuristic label; HFTD legend: publisher + adoption + vintage | The same labels in the brief |
| **Co-location is not dependency** | Anything inside an outage area is **"inside the reported area"**, never "without power", "lost power" or "affected". Method line *"area containment, not connectivity"*. Every lens row carries **the area's own customer count** and a **confidence tag** (§2.6). Water-system population is shown **per system, as reported**, never summed across systems or areas. A ZIP's dependent count is shown per ZIP and never added across overlapping territories | Lens wording, method line under the lens title, confidence chip per row | The same wording, the method line and per-row confidence |

**Sibling devices this app must not carry.** An emergency lifelines board owns an eight-lifeline ledger,
suggested-then-confirmed lifeline colours, a cascade lens and a lifeline briefing: this app shows what lies
inside an area, never what fails next, and colours no lifeline. An emergency watch wall owns unattended
rotation and an escalation break-in: this app is an attended desk tool. An emergency operating picture owns
an incident rail and a situation report: this app's rail ranks utility territories by a labelled
heuristic, and its one export is a partner brief. An emergency continuity app owns per-site insets and plan
cards: here the partner's sites are an imported overlay counted by the lens, never insets. The wildfire
exposure app in this category owns the season time bar, the repeat-exposure ledger by tier and the
post-season draft: this app has no filed-history ledger, no repeat counts and no time bar. The
service-line inventory app owns the inventory: this app shows water systems only as sites inside reported
areas and never their service-line material.

### 2.1 The skeleton

**Desktop (≥ 1280 px).**

```
┌ HEADER: Network Operations Map — California · utility ▾ (all · PG&E · SCE · SDG&E · …) · [Your sites ▾] (import · demo · clear) · [Draft partner brief] · ◐ ┐
├ NOTICE (persistent): Not the utility's OMS, ADMS, SCADA or GIS of record; not an outage or restoration time of record; not a de-energization decision; ┤
│ not a customer PSPS notification or public warning. Not a utility's public-safety-partner portal. Rail posture, your sites, brief text: local — not shared │
├ CONDITION STRIP: 3,998 customers out (59 incidents) · 38 outage areas — PG&E only, other utilities report points · PSPS: none active (county status) · ┤
│ Red Flag Warnings: none in effect (NWS) · transmission in view 1,240 mi · grid condition: no keyless public source      [as of 07:41 · fetched 07:48] │
├──────────────────────────────┬────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ STRESS WATCH RAIL (resizable │ MAP (full-bleed)                                                                            [standard cluster]   │
│ 280–440 px)                  │ outage areas (by customers) · outage incidents (points) · territories · transmission (kV) · HFTD Tier 2/3 ·     │
│ heuristic composite — not a  │ Red Flag Warning areas (NWS) · substations (OSM) · water systems (your sites) · critical WWTP · hospitals     │
│ tier, not a risk model       │                                                                                                              │
│ ▸ PG&E      55  ◌ suggested  │   ┌ CONTAINMENT LENS (non-modal, docked bottom-left, clear of the cluster; resizable 320–520 px) ──────┐   │
│   no RFW · Tier 3 · 18.2k dep│   │ Outage area · PG&E · 14 customers · est. restore 10:30 · as of 07:41                            │   │
│ ▸ SCE       48  ● confirmed  │   │ area containment, not connectivity                                                                │   │
│ ▸ SDG&E     35  ◌            │   │ inside the reported area: 1 of your sites · 0 hospitals · 0 critical WWTP · 2 ZIPs (dependents)  │   │
│ … +47 more ▾                 │   │  CA4310001 (your site) · pop 19,000 as reported · confidence: small area (14 customers)         │   │
│ posture: local — not shared  │   └───────────────────────────────────────────────────────────────────────────────────────────────────┘   │
├──────────────────────────────┴────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FEED BAR: Outages ● 07:41/07:48 ~15 min · Areas ● 07:41 (PG&E only) · PSPS county status ● 07:30 ~15 min · Red Flag ● 07:20 · NWS alerts ● 5 min ·   │
│ Territories ○ static 2024-08-28 · Transmission ○ static · HFTD ○ as published · Substations ○ (§3) · Grid condition ⊘ no keyless public source    │
└ STATUS (transient only) ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The figures in the sketch are illustrative of the shape; the live values are whatever the feed says at
the time of fetch.

**Rail and lens widths.** The rail opens at **280 px** at every desktop width and resizes to 440. The lens
opens at 360 and resizes from 320 to 520. **1280 × 800.** The rail is 280 px; the strip wraps to two lines; the lens docks bottom-left at 360 px and
never covers the cluster or the map's credits (its bottom clears the real credit height). **Phone
(≤ 640 px).** The header wraps; the notice wraps and is never hidden; the strip becomes a three-number
band (customers out · areas · PSPS) with "details ▾"; the map takes 55 vh; the rail and the lens become
tabs **Rail · Lens** below the map; the feed bar becomes a "Feeds ▾" disclosure that opens the full chip
list (never cut); the map's compact attribution first paints **collapsed** (ⓘ reopens it). MapLibre opens it
expanded, and on a phone it covers the map's foot.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "ops", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Network Operations Map — California" } } },
      { "kind": "widget", "widget": { "id": "utility", "type": "filter", "props": { "field": "UtilityCompany", "label": "Utility" } } },
      { "kind": "widget", "widget": { "id": "sites", "type": "button", "props": { "label": "Your sites ▾" } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "button", "props": { "label": "Draft partner brief", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not the utility's OMS, ADMS, SCADA or GIS of record; not an outage or restoration time of record; not a de-energization decision; not a customer PSPS notification or public warning. Not a utility's public-safety-partner portal. Rail posture, your sites, brief text: local — not shared." } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "children": [
        { "kind": "widget", "widget": { "id": "k-out",   "type": "kpi", "props": { "label": "Customers out (Cal OES incidents)" } } },
        { "kind": "widget", "widget": { "id": "k-areas", "type": "kpi", "props": { "label": "Outage areas (PG&E only)" } } },
        { "kind": "widget", "widget": { "id": "k-psps",  "type": "kpi", "props": { "label": "PSPS (county status)" } } },
        { "kind": "widget", "widget": { "id": "k-rfw",   "type": "kpi", "props": { "label": "Red Flag Warnings in effect (NWS)" } } },
        { "kind": "widget", "widget": { "id": "k-tx",    "type": "kpi", "props": { "label": "Transmission in view (mi)" } } },
        { "kind": "widget", "widget": { "id": "k-grid",  "type": "text", "props": { "content": "Grid condition: no keyless public source" } } } ] },
      { "kind": "row", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "panel", "dock": "left", "width": 280, "minWidth": 280, "maxWidth": 440, "title": "Stress watch — heuristic composite, not a tier, not a risk model", "children": [
          { "kind": "widget", "widget": { "id": "rail", "type": "placeholder", "props": { "label": "stress-rail (§2.8 — fallback: table)" } } } ] },
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.4" } } } },
        { "kind": "widget", "widget": { "id": "lens", "type": "placeholder", "props": { "label": "containment-lens (§2.8 — fallback: table + text)" } } } ] },
      { "kind": "widget", "widget": { "id": "feeds", "type": "placeholder", "props": { "label": "feed-bar (§2.8 — fallback: text chips)" } } } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A night desk: graphite ground, one electric-amber accent, tabular numerals. Red is kept for
customers out; amber-yellow for stress; lavender for anything local. Light mode is a day desk on cool paper.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#f5a623", "secondary": "#a6b1bc", "success": "#7fd18b", "info": "#7cc4f5",
              "warning": "#f5c542", "danger": "#ff8a7a", "light": "#f3f5f7", "dark": "#0f141a" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Every state is **text plus colour**, never colour alone ("suggested" / "confirmed (local)", "stale since",
"inside the reported area"). Suggested posture is an **outlined** chip; a confirmed or overridden posture
is **solid** (local). **Measured** 2026-10-28 (WCAG 2.x relative luminance, text on the opaque panel and on
the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f3f5f7` | Dark | on panel `#171e26` | on bg `#0f141a` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#141b22` | 17.36 | 15.89 | `#e8edf2` | 14.26 | 15.70 |
| `--muted` | secondary, "local — not shared" | `#4b5866` | 7.27 | 6.66 | `#a6b1bc` | 7.71 | 8.49 |
| `--accent` | primary, selection, Draft | `#8a5300` | 6.33 | 5.79 | `#f5a623` | 8.29 | 9.13 |
| `--out` | customers out, outage areas | `#b3261e` | 6.54 | 5.98 | `#ff8a7a` | 7.33 | 8.08 |
| `--stress` | stress score, Red Flag | `#6e5300` | 7.24 | 6.63 | `#f5c542` | 10.36 | 11.40 |
| `--ok` | fresh chip, "none reported" | `#2f6b3a` | 6.39 | 5.85 | `#7fd18b` | 9.12 | 10.04 |
| `--info` | your sites, water systems | `#0b5c7a` | 7.43 | 6.80 | `#7cc4f5` | 8.86 | 9.75 |
| `--local` | posture (local), import | `#6b3fa0` | 7.38 | 6.76 | `#d4b0ff` | 9.16 | 10.09 |
| `--stale` | stale chip text | `#9a3412` | 7.31 | 6.69 | `#ffb37a` | 9.58 | 10.55 |
| notice | `--fg` on `--notice-bg` | `#141b22` on `#fff4dc` | 15.89 | | `#e8edf2` on `#2a2214` | 13.33 | |
| chip | white on `--accent` / bg on dark accent | `#ffffff` on `#8a5300` | 6.33 | | `#0f141a` on `#f5a623` | 9.13 | |
| stale chip | white on `--stale` / bg on dark stale | `#ffffff` on `#9a3412` | 7.31 | | `#0f141a` on `#ffb37a` | 10.55 | |

**Worst case 5.79:1** (light `--accent` on the background). Every pair clears 4.5:1 in both modes. The
build re-measures in the browser by painting each pair into a 1 × 1 canvas and fails below 4.5:1.

**Data colours (genuine ESRI `drawingInfo`; identical in both themes, halos change).**
- **Outage areas** (`/1`): `classBreaksRenderer` on the customer field, fill `#e5484d`, alpha 40 / 70 / 110
  (≤ 10 · 11–500 · > 500 customers), outline `#e5484d` 1.2 px. An area with no restoration estimate gets
  a 2 px dashed outline (`esriSLSDash`) and the legend entry *"no restoration estimate published"*.
- **Outage incidents** (`/0`): `esriSMSCircle` sized by customers (visual variable 5–16 px), fill
  `#e5484d` alpha 200, 1 px white / `#0f141a` stroke; planned incidents `esriSMSSquare` `#f5a623`.
- **Territories**: IOU outline 1.6 px `#a6b1bc`, POU 0.8 px `#6b7785` dashed, no fill; labels at z ≥ 6.
- **Transmission**: `#7cc4f5`, width by kV class as published (string kV parsed only for width, the label
  shows the value verbatim): < 115 kV 0.6 px · 115–230 1.2 px · > 230 2 px.
- **HFTD** (as published): Tier 2 `#f5c542` alpha 40, Tier 3 `#e8590c` alpha 50, outline none; legend
  *"CPUC High Fire-Threat District, as published (D.17-12-024; map adopted 19 Jan 2018)"*.
- **Red Flag Warning areas** (NWS, CAL FIRE copy): `esriSFSBackwardDiagonal` hatch `#f5c542` alpha 90,
  outline 1.4 px `#f5c542`; legend *"NWS Red Flag Warning, as issued — <Updated>"*. Usually empty (§2.6).
- **No wind wash.** The statewide NDFD maximum-wind layer carries no values (§4.4, T7): it is a cited
  absence in the layer list, never drawn.
- **Your sites**: water-system boundaries 1.6 px `--info` outline + alpha 30 fill; imported points
  `esriSMSDiamond` 9 px `--local` with 1 px stroke; inside an area ⇒ 3 px `--accent` halo.
- **Critical WWTP**: `esriSMSTriangle` 8 px `#7cc4f5`; **hospitals**: `esriSMSCross` 8 px `#e8edf2` /
  `#141b22`; **substations** (if extracted): `esriSMSSquare` 5 px `#a6b1bc`, z ≥ 9.
- **Sketch** (the draw tool's own graphics) and the lens's flash ring stay on top (`topLayers`).

### 2.4 Map controls — **mandatory**

One map.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["osm", "usgs-imagery", "usgs-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": { "draw": { "filename": "sketch-area.geojson" } }
  // search, locate, measure, print: off · scale: false (the default — omitted)
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-10-28), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app>`; `check-drift.mjs <app>` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The lens docks bottom-left and the rail sits outside the map, so neither covers the cluster |
| Basemap catalog | The **full keyless catalog** through the gallery: *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `osm`: streets, because a partner places a site by its street. `usgs-imagery`: to see what a sketched area covers on the ground. `usgs-topo`: fire weather follows terrain (passes, canyons). All keyless; USGS public domain; OSM `commercial-ok` with credit |
| Theme pair | **`vt-gray` / `vt-gray-dark`**, initial **`vt-gray-dark`** (the app opens dark). Red outage areas and thin transmission lines need a quiet ground; chosen against `osm-dark` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **`draw` only.** Reason: the lens's what-if — *"what lies inside this area I am worried about?"* — needs a hand-drawn polygon, and the standard draw tool is the sketch (§2.6). The sketch is labelled *"your sketch — not a reported area"* everywhere it is counted. **No search** (a partner's unit is their own site list, not a place name; no geocoder is called), no locate, measure or print (the brief's print sheet is the print product) |
| Scale bar | **Off.** No distance is read: the lens is containment |
| Drawer | Resizable 260–520 px, arrow-key operable; the lens and the drawer never overlap (the lens sits left, the drawer right) |
| Esc | `if (controls.escape()) return;` first (popup → draw tool → drawer), then the app's steps: close the lens → clear the selection (rail row / area / sketch) → close the "Your sites" menu → close the brief's "N rows, P pages" confirm step. Esc never clears the imported sites, the posture marks or the sketch history |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage or "live, as of" · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The gated PSPS Current layer and the absent grid-condition lane are **cited absences** in the list (no toggle). `topLayers: ["flash", "selected", "smc-draw-fill", "smc-draw-line", "smc-draw-pt"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the brief's print sheet embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { draw: true }, expect: { minLayers: 8, scale: false } })`; its counts go into the browser total |

### 2.5 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `rail` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "territories", where: "Name = '…'" }` | The map frames the territory and flashes its outline | `zoomTo`/`flash` dispatchers ship |
| 2 | `rail` | `rowSelect` | `lens`, `strip` | open territory (app-local) | `{ territory }` | The lens lists what lies inside that territory's reported areas; the strip re-scopes to the territory ("in PG&E: …") | app-local |
| 3 | `map` | `featureSelect` (outage area) | `lens` | recompute (app-local) | `{ areaOid }` | The lens lists what lies inside that area, with its customers and estimate | app-local |
| 4 | `map` | `featureSelect` (incident point) | `lens` | point state (app-local) | `{ incidentOid }` | *"Reported as a point — no outage area published"* + the incident's customers, cause and estimate; nothing counted as inside | app-local |
| 5 | `map` | `sketchComplete` (draw tool) | `lens` | what-if (app-local) | `{ polygon }` | The lens counts what lies inside the sketch, titled *"your sketch — not a reported area"*; the reported areas it overlaps are listed with their customers | `sketchComplete` is a typed trigger with no emitter yet: the app reads the draw tool's source (§5.6) |
| 6 | `lens` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId, oid }` | The map frames the site, hospital or plant | dispatchers ship |
| 7 | `utility` | `filterChange` | `map`, `strip`, `rail` | `filter` | `definitionExpression` on the utility field of `/0` and `/1` | Only that utility's incidents and areas; the strip and rail follow | `filter` dispatcher ships |
| 8 | `map` | `extentChange` | `strip` | recompute (app-local) | `{ bbox }` | *"Transmission in view"* and *"in view: N incidents · M customers"* re-scope; the statewide figures stay beside them | app-local |
| 9 | `timer` | `timer` (5 min) | every live lane | `refresh` with last-good (app-local) | `{ lanes: ["outages", "areas", "psps", "alerts"] }`; Red Flag areas hourly | Chips update; on a failure the chip degrades and the features stay | `TimerSource` exists; mounting from a connection is pending — app-local |
| 10 | `sites` | import / demo / clear | `lens`, `map` | recompute (app-local) | `{ sites }` | The lens recounts *"your sites inside"*; *"local — not shared"* | app-local |
| 11 | `rail` | posture change | `brief` | recompute (app-local) | `{ territory, posture }` | Outline → solid; *"confirmed (local)"*; the brief lists it | app-local |
| 12 | `draft` | `buttonClick` | — | `export` (app-local) | `{ shape: "partner-brief" }` | Print sheet + CSV, watermarked | `export` has no dispatcher; app-local |
| — | `utility`, `rail`, lens selection | change | — | `setUrlParam` | `{ keys: ["utility", "territory", "area"] }` | `?utility=PGE&territory=…&area=<IncidentId>` round-trips — `area` carries the `IncidentId` of a selected outage area **or a selected incident point** (both are keyed on it), keyed on `IncidentId`, never the OID, which is re-issued every cycle (T4); an area that no longer exists says so) | dispatcher ships |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray-dark` ↔ `vt-gray` | built in (§6c) |

**Not wired, deliberately.** No connection writes to any service. The lens never drives the rail order
(the rail is the heuristic; the lens is the record). No time control (the app is now; the filed season
belongs to a sibling).

**Keyboard.** `[` / `]` previous / next rail row · `Enter` opens the focused row in the lens · `D` starts
the draw tool on Polygon (the kind is set through a handle the package does not document — §7) · `S` opens "Your sites" · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per press
(§2.4).

### 2.6 The rail, the lens, the live lanes and the designed states

**The live lanes and their clock.** Outages (`/0` incidents, `/1` areas) and the PSPS county status are
fetched on load and **checked every 5 minutes** (the CDN's `max-age=300`); Red Flag alerts every 5
minutes (NWS CAP count); the Red Flag Warning areas **hourly** (their copy is cached `max-age=3600`). Each lane keeps `{ asOf, fetchedAt, cadence, state, lastGood }`. `asOf` is
the `Last-Modified` header of the response that carried the rows (T3); `fetchedAt` is the local clock at
receipt. The chip reads *"as of 07:41 · fetched 07:48 · updated ~15 min"*. It turns **amber** when `asOf`
is more than 2 × 15 min old (*"no new data from the publisher since 07:41"*) and **red** on a failed fetch
(*"stale since 07:41 — last good kept, retrying every 5 min"*). A response whose aggregate comes back null
while rows exist (the county roll-up flicker, T5) is a failure for that lane, not a zero. The incidents
strip figure is always the **sum over `/0` rows**, never the `/2` roll-up.

**The stress watch rail (heuristic).** One row per territory (IOU and POU, §3), ordered by
`index = 0.45 · rfwN + 0.35 · hftdN + 0.20 · depN`, each in 0–1: `rfwN = 1` if an NWS Red Flag Warning
area intersects the territory, `0.5` if a Fire Weather Watch does, `0` otherwise (the warning as issued;
the statewide NDFD wind layer that v1 used carries no values, T7); `hftdN = 1` if the territory intersects HFTD Tier 3,
`0.6` if Tier 2 only, `0` otherwise (as published, never a share the app invents); `depN = dep / max(dep)`
over the rows, where `dep` = the emPOWER electricity-dependent device count summed over the ZIPs **whose
point lies in the territory** (one ZIP counts in one territory only when its point falls in one; a ZIP
point in two overlapping territories counts in each row, and rows are **never added**). Displayed 0–100.
Each row: name · index · Red Flag (in effect / watch / none) · tier present · dependents (with the emPOWER vintage) · posture.
**Posture**: *suggested* (outlined chip, from the index: ≥ 66 watch, 40–65 elevated, < 40 nominal) →
the user may **confirm** or **override** (solid chip, *"confirmed (local) — 07:52"*). Posture is local,
in the browser, labelled, and goes into the brief. The rail header always reads *"heuristic composite
(Red Flag × fire-threat × dependents) — not a tier, not a risk model"*. ≤ 12 rows visible, *"+N more ▾"* lists
every one. A second click on the selected row releases it.

**The containment lens.** Opened by a rail row (all reported areas inside that territory), an outage area,
an incident point, or a sketch. Title = the subject + its own facts: *"Outage area · PG&E · 14 customers
· est. restore 10:30 · as of 07:41"*. Under it, always: *"area containment, not connectivity"*; for an
outage area, also *"cause (as reported): <Cause>"*, or *"not reported"* when the publisher left it blank. Groups,
each a count and a list:
- **Your sites** (imported points, or the demo boundaries): *"inside the reported area"*; a boundary
  counts when it **intersects** the area (*"in part"* when not wholly inside).
- **Public water systems** (statewide boundaries): count + list; population **per system, as reported**,
  never summed.
- **Hospitals** (licence type "Hospital", 544 open and closed as listed — the status is shown, §3) and **critical wastewater plants**: count + list.
- **Dependent ZIPs** (emPOWER): ZIPs whose **build-time point** (point-on-surface of the ZIP polygon, §5.2)
  lies inside, each with its device count and vintage, never added across overlapping areas. This is
  point-in-polygon, **not polygon intersection**, so it counts far fewer than §4.3's probe (51 polygons
  intersect; 1 point inside at U.20). A ZIP that only clips an area's edge is not called "inside".
- **A demo site is also a public water system**, so it is listed in **both** groups: *Your sites* (your
  portfolio) and *Public water systems* (everyone's). The two groups answer different questions, and
  neither is summed with the other. With imported sites the overlap disappears unless a site sits inside a
  system boundary.
**Confidence tag per row**, from the area itself: *"small area (≤ 10 customers) — a touch, not a
service"* · *"partial overlap"* · *"wholly inside"*. An area with no estimate: *"no restoration estimate
published"*. Lists > 25 rows show 25 and *"+N more ▾"*. A sketch adds *"your sketch — not a reported
area"* and lists the reported areas it overlaps.

**Areas exist for one utility only.** When the selected utility, territory or point has no outage areas,
the lens says *"<utility> reports outages as points — no outage area published. Nothing can be counted as
inside."* and lists the incidents with their customers. It never buffers a point or invents an area.

**Your sites (ruling 3: own sites only).** Import a GeoJSON or CSV (lat/lon columns) of the partner's own
sites; parsed in the browser, **never uploaded or saved**, labelled *"your sites — local, not shared"*. A
portal export from a utility is **not** an accepted input: the import note says *"Load your own sites.
A utility's partner-portal data is that utility's record and stays in its portal."* The **demo sites** are
the 37 public water-system boundaries (§3), loaded by PWSID from the published layer and labelled as such.

**Designed states.**

| State | Copy |
|---|---|
| No outages | *"No outages reported as of 07:41 (Cal OES, fetched 07:48)."* |
| No outage areas for the selection | *"<utility> reports outages as points — no outage area published."* |
| No active PSPS | *"No active PSPS de-energization reported (Cal OES county status, 58 counties, as of 07:30)."* |
| PSPS Current layer | Layer list only: *"Statewide PSPS current outage areas (Cal OES): token-gated (499) — not shown."* |
| PSPS Active layer | Never shown. Layer list: *"Statewide PSPS active areas: a 2021-04-14 snapshot — not current, not shown."* |
| Grid condition | Chip ⊘ *"Grid condition: no keyless public source (EIA requires a key; CAISO did not answer from the build host)."* |
| Substations, not extracted | Chip ⊘ *"Substations: not shown — the State's layer is token-gated and no OpenStreetMap mirror answered at build time (<date>)."* |
| Substations, extracted | Chip ○ *"Substations: OpenStreetMap contributors (ODbL), extracted <date> — not the utility's record"* |
| Lane stale | *"stale since 07:41 — last good kept, retrying every 5 min"* |
| Publisher quiet | *"no new data from the publisher since 07:41"* |
| Your sites empty | *"Load your sites (GeoJSON or CSV with lat/lon) — held in this browser, never uploaded."* |
| Nothing inside | *"Nothing from your sites, water systems, hospitals or critical wastewater plants lies inside this area."* |
| Red Flag none | *"No Red Flag Warning in effect for California (NWS, as of 07:20)."* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `map` + `mapControls` | One map; §2.4 |
| Live polling (stated cadence) | Outages, areas, PSPS county status, NWS alerts every 5 min; Red Flag areas hourly; last-good on failure |
| `kpi` | The condition strip |
| Containment (`pointsWithin` / polygon intersect, in the browser) | The lens; method line on screen |
| `draw` tool | The lens what-if sketch; labelled "not a reported area" |
| Weighted overlay (heuristic) | The stress rail; labelled heuristic |
| `filter` | Utility ▾ |
| `legend` (a list) | Publisher · vintage or live "as of" per layer |
| `table` | The lens lists, the "+N more" lists |
| `panel` (resizable) | Rail (280–440 px) and lens (320–520 px) |
| `theme-switch` | Dark / light; the basemap follows |
| Upload (local import) | Your sites, browser only |
| Export / report | The draft partner brief: print sheet + CSV (§5.7) |
| `setUrlParam` / deep link | `?utility=&territory=&area=` |
| `text` | Notice bar, method line, designed states, feed chips |
| `chart` / `sparkline` | Not used. A customers-out trend would need history the feed does not keep; the app keeps no history (it would be a record) |
| `gauge` | Not used. A gauge implies a threshold of record |
| Time slider / replay | Not used. The app is now; the filed season belongs to a sibling |
| `swipe` / `compare` / insets | Not used. One live picture |
| `search` / geocoding | Not used. No geocoder is called |
| Routing / isochrones / buffer | **Never.** No distance or drive time; no point is buffered into an area |
| `data-actions` | Not used. The lens holds the actions |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | **Not in the loop and not documented** (the posture write is local only) |
| Network topology / connectivity / CIM model | **Never.** Containment only |
| Arcade | Not used. Classes are field-based on published values; the index is computed in the domain module |
| `views` / `autoPlay` / wall mode | Not used. Unattended rotation is a sibling's |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`condition-strip`**: a row of live KPIs, each with its lane's freshness, re-scoping to a selection
   and to the view. **Fallback:** a `row` of `kpi` + `text`. The vanilla build implements it app-locally.
2. **`containment-lens`**: a non-modal docked card that lists what lies inside a polygon, grouped, with a
   method line and per-row confidence. **Fallback:** a `table` grouped by layer + a `text` method line.
3. **`feed-bar`**: one freshness chip per lane (fresh / publisher quiet / stale / absent). **Fallback:**
   `text` chips refreshed by the app's timer.
4. **`stress-rail`**: a ranked list with a suggested / confirmed (local) posture chip per row.
   **Fallback:** a sorted `table` with a posture column.

## 3. Data sources

Eleven bound lanes, one build-time extract and five cited absences, all keyless. Every ArcGIS layer
answered CORS for `Origin: http://localhost:8104` on 2026-10-28 (§4), so `server.mjs` opens no sockets.
"OID" is what each layer declares, never assumed, and **never a join key across fetches**: the outage
layers and the water-system layer re-issue their OIDs (T4). Every query asks `outSR=4326`. **Never put a
contact or creator column in `outFields`** (T10).

| # | Role (layer id) | Authority | URL | Fields bound | Vintage / cadence | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Outage incidents** (`incidents`, points): customers out, the headline | Cal OES (statewide outage feed, utilities' reports) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0` | `UtilityCompany` `StartDate` `EstimatedRestoreDate` `Cause` `ImpactedCustomers` `County` `OutageStatus` `OutageType` `IncidentId` · OID `OBJECTID` · 78 / 77 rows · wkid 102100 | live; edited every 15 min (06:56:12 · 07:11:10 · 07:26:10Z); CDN `max-age=300` | `200 {features:[]}` ⇒ "no outages reported as of …" | T1 T2 T3 T4 T6 |
| D2 | **Outage areas** (`areas`, polygons): the lens's subject | Cal OES | `…/Power_Outages_%28View%29/FeatureServer/1` | as D1 + `IncidentId` (alias "Indicent ID", sic) · OID `OBJECTID` · 56 → 54 → 53 rows, **PG&E only** | live, same edit time as D1 | no area for a utility ⇒ the point state | T1 T2 T4 T5 |
| D3 | **PSPS county status** (`psps-status`, strip + layer list) | Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Counties_Potentially_Impacted_by_PSPS_Events/FeatureServer/2` | `CountyName` `Impacted` · OID `OBJECTID` · 58 | live; whole layer rewritten (07:02:45Z) | all "No" ⇒ "no active PSPS de-energization reported" | T8 |
| D4 | **Utility territories** (`territories-iou`, `territories-pou`): rail rows | Cal OES export of CEC territories | IOU `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` · non-IOU `…/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | IOU `Name` (6) · non-IOU `Acronym` `Utility` `Type` (53) · OID `OBJECTID` | static, edited 2024-08-28 | — | T9 |
| D5 | **HFTD** (`hftd`) | CPUC (High Fire-Threat District, D.17-12-024) | `https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/CPUC_High_Fire_Threat_District/FeatureServer/0` | `HFTD` (the tier, as published: "Tier 2", "Tier 3") · OID `OBJECTID` · 2 rows · wkid 3310 | layer edited 2026-02-23; map version in the layer name (`…V3_08_19_2021r`) | — | T11 |
| D6 | **Transmission** (`transmission`) | California Energy Commission | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2` | `Name` `kV` (string) `Owner` `Status` `Length_Mile` · OID `OBJECTID` · 6,839 | edited 2025-07-10 | — | T12 |
| D7 | **Red Flag Warning areas** (`red-flag`) + **NWS active alerts** (count only) | NWS (CAL FIRE's copy for the polygons) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/NWS_Red_Flag_Warning_CAL_FIRE_Public/FeatureServer/0` · `https://api.weather.gov/alerts/active?area=CA` | `Event` `Severity` `Updated` `Start` `End_` `Affected` · OID `OBJECTID` · 0 rows on 2026-10-28 · CAP: `event` `sent` `expires` | polygons cached `max-age=3600`; CAP `max-age=5` | 0 rows ⇒ "No Red Flag Warning in effect" | T13 |
| D8 | **Substations** (`substations`): build-time extract (ruling 2) | OpenStreetMap contributors (ODbL 1.0) | Overpass `https://overpass-api.de/api/interpreter`, once at build time (§5.2) | `name` `operator` `voltage` (verbatim) · 3,986 (340 nodes + 3,646 ways) on 2026-10-28 | the extract date | not extracted ⇒ cited absence | T14 |
| D9 | **Public water systems** (`water-systems`, and the demo sites) | State Water Board (SABL) | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0` | `WATER_SYSTEM_NUMBER` `WATER_SYSTEM_NAME` `BOUNDARY_TYPE` `POPULATION` · OID `OBJECTID_1` · 5,078 polygons | no edit date published | — | T4 T15 |
| D10 | **Electricity-dependent residents by ZIP** (lens + rail) | HHS emPOWER (Cal OES copy) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/emPOWER_Electrically_Dependent_Benificiaries_Zip_Codes/FeatureServer/0` | `ZIP_CODE` `PO_NAME` `power_dependent_devices_dme` (raw names) · OID `OBJECTID` · 1,758 polygons | edited 2025-09-11 | null count ⇒ "no count published" (77 ZIPs) | T16 |
| D11 | **Hospitals** (`hospitals`) | HCAI (Current Healthcare Facility Listing) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` | `FACILITY_NAME` `LICENSE_TYPE_DESC` `LICENSE_CATEGORY_DESC` `FACILITY_STATUS_DESC` `TOTAL_NUMBER_BEDS` `COUNTY_NAME` `LATITUDE` `LONGITUDE` · OID `ObjectId` · `LICENSE_TYPE_DESC='Hospital'` → 544 | edited 2026-10-14 | — | T17 |
| D12 | **Critical wastewater plants** (`wwtp`) | Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CriticalWasteWaterTreatmentPlants/FeatureServer/0` | `CWP_NAME` `CWP_CITY` `CWP_STATUS` · OID **`OBJECTID_1`** (a separate integer column is named `OBJECTID`) · 6 | no edit date published | — | T18 |
| A1 | **PSPS current outage areas**: cited absence | Cal OES | `…/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0` | — | token-gated (499) | never rendered | T8 |
| A2 | **PSPS active outage areas**: cited absence | Cal OES | `…/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0` | — | one frozen row, edited 2021-04-14 | **never rendered as current** | T8 |
| A3 | **State substations**: cited absence | CEC | `…/Substation/FeatureServer/0` | — | token-gated (499) | the OSM extract (D8) is labelled as OSM, never as the State's | T14 |
| A4 | **NDFD maximum wind today**: cited absence | Cal OES copy of NWS NDFD | `…/NDFD_Maximum_Wind_Speed_Today_View/FeatureServer/2` | — | geometry rewritten daily; **`Value` null on all 17,263 cells** | never drawn | T7 |
| A5 | **Grid condition**: cited absence | EIA-930 · CAISO · gridstatus | `api.eia.gov/v2/…` · `www.caiso.com/outlook/…` · `api.gridstatus.io/v1/…` | — | EIA 403 `API_KEY_MISSING` · CAISO DNS failure (3 probes, 3 days) · gridstatus 401 | chip ⊘ (ruling 1) | T19 |

**The demo sites (37 PWSIDs, chosen by PWSID, loaded from D9).** CA0110003 · CA1010024 · CA1500333 ·
CA1500374 · CA1500407 · CA1510003 · CA1510026 · CA1510033 · CA1510039 · CA1510043 · CA1510049 · CA1510055
· CA1510056 · CA1910010 · CA1910033 · CA1910036 · CA1910104 · CA1910134 · CA1910242 · CA1910243 ·
CA2710009 · CA2710010 · CA2710012 · CA2710013 · CA2710019 · CA3910001 · CA4110006 · CA4110007 · CA4110008
· CA4110009 · CA4310001 · CA4810002 · CA4810701 · CA5400935 · CA5410016 · CA5410041 · CA5610016. They are
the published boundaries of one multi-district water operator's systems (the same 37 the category's
inventory demo uses). The screen says *"demo sites"*, never an owner's name, and the user replaces them
with an import.

**Proprietary lane (the partner's own).** The partner's own sites: a local GeoJSON / CSV import, browser
only (ruling 3: own sites only, no utility-portal export). **No seeded lane.**

**Not bound, and why.** D1's county roll-up (`/2`): its aggregate flickers null (T5); the strip sums
`/0`. CEC power plants (2,378, wkid 4269): context the partner question does not ask. The emPOWER `_view`
twin: the same 1,758 rows, fewer capabilities. Utility partner portals: per-utility, behind a login, and
their critical-facility lists may not leave the portal (§1.2). Any Overpass query at runtime.

## 4. Verify — commands and literal responses

Probed **2026-10-28 07:10–07:32Z** (10:10–10:32 local) by a Node 20 `fetch` script with `Origin:
http://localhost:8104`, a browser User-Agent on ArcGIS hosts and a descriptive one on `api.weather.gov`.
For each layer: `?f=json` (identity, OID, geometry, wkid, edit dates, fields), `returnCountOnly` and
`returnIdsOnly`, one page, value statistics, the first row, the extent with `outSR=4326`, and an `OPTIONS`
preflight. Every request line prints `status ms cache-control Last-Modified ACAO`. The outage layers were
fetched again **16 minutes later** (pass 2). Containment ran on the GeoJSON (`outSR=4326`) with shapely
2.1.2. In the identity line, `objectIdFieldName` is the layer JSON's `objectIdField`. Contact and creator
values are redacted. The literal output follows.

### 4.1 The live outage lanes (D1, D2, the roll-up, pass 2)

#### caloes-power-outage-incidents /0  2026-10-28T07:10:29.179Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0
  [meta] 200 660ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
1 identity: {"name":"Power Outage Incidents","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPoint","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-28T06:56:12.669Z","dataLastEditDate":"2026-10-28T06:56:12.669Z","schemaLastEditDate":"2026-10-16T03:09:44.686Z"}
1 fields: OBJECTID:OID, UtilityCompany:String, StartDate:Date(Start Date/Time), EstimatedRestoreDate:Date(Estimated Restoration Date/Time), Cause:String, ImpactedCustomers:Integer(Impacted Customers), County:String, OutageStatus:String(Outage Status), OutageType:String(Outage Type), GlobalID:GlobalID, OutageTypeColor:String, OutageStatusColor:String, IncidentId:String(Indicent ID)
  [count] 200 251ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [ids] 200 226ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
2 count vs ids: {"count":78,"ids":78,"idsField":"OBJECTID"}
  [page] 200 236ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":78,"exceededTransferLimit":null}
  [stat UtilityCompany] 200 230ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [stat OutageType] 200 234ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [stat OutageStatus] 200 496ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
4/5 field population + value shape: {"UtilityCompany":{"distinct":3,"values":["PGE=56","SCE=14","SDGE=8"]},"OutageType":{"distinct":2,"values":["Not Planned=51","Planned=27"]},"OutageStatus":{"distinct":1,"values":["Active=78"]}}
5 first row: {"OBJECTID":43712803,"UtilityCompany":"SDGE","StartDate":1793115060000,"EstimatedRestoreDate":1793406600000,"Cause":"Upgrading the electric system in your area requires us to turn off the power. Our crews are working to safely restore your electric service by the estimated restoration time.","ImpactedCustomers":3,"County":"SAN DIEGO","OutageStatus":"Active","OutageType":"Planned","GlobalID":"a31e3c29-0f30-4281-b537-f2a444315c73","OutageTypeColor":"#a8a800","OutageStatusColor":null,"IncidentId":"1320568"}
  [extent] 200 294ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
6 extent (outSR=4326): [-122.8096,32.6988,-116.348,39.4327]
  [preflight] 200 559ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
  [stats] 200 260ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
per-utility /0: [{"n":48,"customers":572,"UtilityCompany":"PGE","OutageType":"Not Planned"},{"n":3,"customers":30,"UtilityCompany":"SCE","OutageType":"Not Planned"},{"n":8,"customers":49,"UtilityCompany":"PGE","OutageType":"Planned"},{"n":11,"customers":2662,"UtilityCompany":"SCE","OutageType":"Planned"},{"n":8,"customers":449,"UtilityCompany":"SDGE","OutageType":"Planned"}]
  [stats] 200 465ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
/0 totals: [{"n":78,"customers":3762,"newestStart":1793170205000}]
  [stats] 200 260ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
/0 no ETR (EstimatedRestoreDate IS NULL): [{"n":2,"customers":2}]
```

#### caloes-power-outage-areas /1  2026-10-28T07:10:33.423Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/1
  [meta] 200 440ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
1 identity: {"name":"Power Outage Areas","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-28T06:56:12.669Z","dataLastEditDate":"2026-10-28T06:56:04.839Z","schemaLastEditDate":"2026-10-16T03:09:44.686Z"}
1 fields: OBJECTID:OID, UtilityCompany:String, StartDate:Date(Start Date/Time), EstimatedRestoreDate:Date(Estimated Restoration Date/Time), Cause:String, ImpactedCustomers:Integer(Impacted Customers), Shape__Area:Double, Shape__Length:Double, County:String, OutageStatus:String(Outage Status), OutageType:String(Outage type), IncidentId:String(Indicent ID)
  [count] 200 219ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [ids] 200 447ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
2 count vs ids: {"count":56,"ids":56,"idsField":"OBJECTID"}
  [page] 200 464ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":56,"exceededTransferLimit":null}
  [stat UtilityCompany] 200 228ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [stat OutageType] 200 235ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
4/5 field population + value shape: {"UtilityCompany":{"distinct":1,"values":["PGE=56"]},"OutageType":{"distinct":2,"values":["Not Planned=48","Planned=8"]}}
5 first row: {"OBJECTID":11353357,"UtilityCompany":"PGE","StartDate":1793111214000,"EstimatedRestoreDate":1793127600000,"Cause":null,"ImpactedCustomers":1,"Shape__Area":70134.65625,"Shape__Length":1071.920294651852,"County":"CONTRA COSTA","OutageStatus":"Active","OutageType":"Not Planned","IncidentId":"388599"}
  [extent] 200 457ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
6 extent (outSR=4326): [-122.8102,34.9194,-118.9774,39.4336]
  [preflight] 200 207ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
  [stats] 200 230ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
per-utility /1: [{"n":56,"customers":726,"UtilityCompany":"PGE"}]
  [stats] 200 229ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
/1 ETR field = EstimatedRestoreDate · rows with it NULL: [{"n":2,"customers":107}]
```

#### caloes-power-outages-by-county /2  2026-10-28T07:10:36.579Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/2
  [meta] 200 219ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
1 identity: {"name":"Power Outages by County","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-28T06:56:12.669Z","dataLastEditDate":"2026-10-28T06:56:10.646Z","schemaLastEditDate":"2026-10-16T03:09:44.686Z"}
1 fields: OBJECTID:OID, NAME:String, REGION_:Double(Region), ADMREGION:String(Administration Region), MUTREGION:Double(Mutual Aid Region), Number_Impacted_Customers:Integer(Number Impacted Customers), Number_Incidents:Integer(Number Incidents), Impacted_Customers_Planned:Integer(Impacted Customers (Planned Outage)), Impacted_Cutomers_Not_Planned:Integer(Impacted Customers (Non-Planned Outage)), Shape__Area:Double, Shape__Length:Double
  [count] 200 252ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
  [ids] 200 235ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
2 count vs ids: {"count":58,"ids":58,"idsField":"OBJECTID"}
  [page] 200 253ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":58,"exceededTransferLimit":null}
5 first row: {"OBJECTID":6561980,"NAME":"ALAMEDA","REGION_":2,"ADMREGION":"Coastal","MUTREGION":2,"Number_Impacted_Customers":19,"Number_Incidents":3,"Impacted_Customers_Planned":1,"Impacted_Cutomers_Not_Planned":18,"Shape__Area":3082164727.2773438,"Shape__Length":432059.1807122662}
  [extent] 200 255ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
6 extent (outSR=4326): [-124.4083,32.5341,-114.1308,42.0103]
  [preflight] 200 203ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
/2 field names: OBJECTID, NAME, REGION_, ADMREGION, MUTREGION, Number_Impacted_Customers, Number_Incidents, Impacted_Customers_Planned, Impacted_Cutomers_Not_Planned, Shape__Area, Shape__Length
  [stats] 200 230ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 06:56:12 GMT acao=*
/2 sums: [{"cust":3762,"inc":78,"planned":3160,"notPlanned":602}]
```

#### outages-pass-2  2026-10-28T07:27:30.426Z

```
/0
  [meta] ERR 10761ms TypeError: UND_ERR_CONNECT_TIMEOUT
  dataLastEditDate null lastEditDate null
  [stats] ERR 485ms TypeError: ENOTFOUND
  totals []
/1
  [meta] 200 2723ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  dataLastEditDate 2026-10-28T07:26:03.392Z lastEditDate 2026-10-28T07:26:10.991Z
  [stats] 200 448ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  totals [{"n":53,"customers":595,"UtilityCompany":"PGE"}]
/2
  [meta] 200 228ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  dataLastEditDate 2026-10-28T07:26:09.132Z lastEditDate 2026-10-28T07:26:10.991Z
  [stats] 200 262ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  totals [{"cust":3445,"n":58}]
```

#### outages-pass-2-retry (/0 failed at 07:27:30Z: connect timeout + ENOTFOUND, transient DNS)  2026-10-28T07:28:18.995Z

```
/0
  [meta] 200 9508ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  dataLastEditDate 2026-10-28T07:26:10.991Z lastEditDate 2026-10-28T07:26:10.991Z
  [stats] 200 228ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  totals [{"n":54,"customers":606,"UtilityCompany":"PGE"},{"n":14,"customers":2389,"UtilityCompany":"SCE"},{"n":8,"customers":449,"UtilityCompany":"SDGE"},{"n":1,"customers":1,"UtilityCompany":"SMUD"}]
/1
  [meta] 200 29ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  dataLastEditDate 2026-10-28T07:26:03.392Z lastEditDate 2026-10-28T07:26:10.991Z
  [stats] 200 28ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  totals [{"n":53,"customers":595,"UtilityCompany":"PGE"}]
/2
  [meta] 200 25ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  dataLastEditDate 2026-10-28T07:26:09.132Z lastEditDate 2026-10-28T07:26:10.991Z
  [stats] 200 21ms cc=public, max-age=300, s-maxage=300 lm=Wed, 28 Oct 2026 07:26:10 GMT acao=*
  totals [{"cust":3445,"n":58}]
```

### 4.2 Context and PSPS (D3–D7, A1, A2)

#### caloes-iou-service-territories  2026-10-28T07:10:38.229Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
  [meta] 200 278ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
1 identity: {"name":"CAInvestorOwnedUtilityServiceTerritories_ExportFeatures","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2024-08-28T17:16:43.281Z","dataLastEditDate":"2024-08-28T17:16:43.281Z","schemaLastEditDate":"2024-08-28T17:16:43.281Z"}
1 fields: OBJECTID:OID, Name:String, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double
  [count] 200 314ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
  [ids] 200 474ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
2 count vs ids: {"count":6,"ids":6,"idsField":"OBJECTID"}
  [page] 200 228ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":6,"exceededTransferLimit":null}
  [stat Name] 200 231ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
4/5 field population + value shape: {"Name":{"distinct":6,"values":["Bear Valley Electric Service=1","Liberty Utilities=1","Pacific Gas and Electric=1","PacifiCorp=1","San Diego Gas and Electric=1","Southern California Edison=1"]}}
5 first row: {"OBJECTID":1,"Name":"PacifiCorp","GlobalID":"a5273f95-390d-4055-a9b0-d03fca09ad85","Shape__Area":51259679030.078125,"Shape__Length":1500767.8767919042}
  [extent] 200 286ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
6 extent (outSR=4326): [-124.4097,32.5343,-114.1309,42.0095]
  [preflight] 200 189ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:16:43 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### caloes-non-iou-service-territories  2026-10-28T07:10:40.231Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
  [meta] 200 273ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
1 identity: {"name":"CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2024-08-28T17:14:47.158Z","dataLastEditDate":"2024-08-28T17:14:47.158Z","schemaLastEditDate":"2024-08-28T17:14:47.158Z"}
1 fields: OBJECTID:OID, Acronym:String, Utility:String, Type:String, Shape__Area_2:Double, Shape__Length_2:Double, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double
  [count] 200 366ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
  [ids] 200 211ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
2 count vs ids: {"count":53,"ids":53,"idsField":"OBJECTID"}
  [page] 200 245ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":53,"exceededTransferLimit":null}
  [stat Type] 200 455ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
  [stat Utility] 200 417ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
4/5 field population + value shape: {"Type":{"distinct":6,"values":["=44","Co-op=4","Tribal=2","IOU=1","Special=1","CCA=1"]},"Utility":{"distinct":53,"values":["Aha Macav Power Service=1","Alameda Power & Telecom=1","Anza Electric Cooperative, Inc.=1","Azusa Light & Power=1","Biggs Municipal Utilities=1","Burbank Water & Power=1","City and County of San Francisco - Hetch Hetchy Water and Power=1","City of Anaheim Public Utilities Department=1","City of Banning Electric Department=1","City of Cerritos=1","City of Corona Department of Water & Power=1","City of Healdsburg Electric Department=1","City of Industry=1","City of Lompoc Electric Division=1","City of Needles=1","City of Palo Alto=1","City of Pittsburg=1","City of Riverside=1","City of Shasta Lake=1","City of Ukiah Electric Utilities Division=1","City of Vernon Municipal Light Department=1","Colton Electric Utility Department=1","Eastside Power Authority=1","Glendale Water & Power=1","Gridley Electric Utility=1"]}}
5 first row: {"OBJECTID":1,"Acronym":"","Utility":"Surprise Valley Electrification Corporation","Type":"Co-op","Shape__Area_2":17911095159.555023,"Shape__Length_2":705547.8839571996,"GlobalID":"dd2934e4-2900-4a9a-b8db-e54388f9e018","Shape__Area":17911095159.554688,"Shape__Length":705547.8839571998}
  [extent] 200 229ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
6 extent (outSR=4326): [-124.0803,32.6186,-114.4026,41.9951]
  [preflight] 200 195ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Aug 2024 17:14:47 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### cec-transmission-lines  2026-10-28T07:10:42.623Z

```
URL https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2
  [meta] 200 323ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
1 identity: {"name":"TransmissionLine_CEC","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolyline","maxRecordCount":2000,"capabilities":"Query,Extract","wkid":102100,"latestWkid":3857,"lastEditDate":"2025-07-10T17:37:53.225Z","dataLastEditDate":"2025-07-10T17:37:53.225Z","schemaLastEditDate":"2025-07-10T17:37:53.225Z"}
1 fields: OBJECTID:OID, Name:String, kV:String, kV_Sort:Double(kV (Sort)), Owner:String, Status:String, Circuit:String, Type:String, Legend:String, Length_Mile:Double(Length (Mile)), Length_Feet:String(Length (Feet)), TLine_Name:String(TLine Name), Source:String, Comments:String, Creator:String, Creator_Date:Date(Creator Date), Last_Editor:String(Last Editor), Last_Editor_Date:Date(Last Editor Date), GlobalID:GlobalID, Shape__Length:Double
  [count] 200 204ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
  [ids] 200 341ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
2 count vs ids: {"count":6839,"ids":6839,"idsField":"OBJECTID"}
  [page] 200 902ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":2000,"exceededTransferLimit":true}
  [stat kV] 200 310ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
  [stat Status] 200 254ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
4/5 field population + value shape: {"kV":{"distinct":23,"values":["66=1498","60=1466","115=1380","230=1074","69=471","220=262","500=131","92=104","70=104","33=87","138=76","34.5=63","161=26","=23","55=20","34=18","110=11","500DC=7","287=6","null=5","200=3","345=3","250=1"]},"Status":{"distinct":5,"values":["Operational=6796","Unknown=24","Proposed=14","null=4","Closed=1"]}}
5 first row: {"OBJECTID":1,"Name":"AMP 115kV","kV":"115","kV_Sort":115,"Owner":"AMP","Status":"Operational","Circuit":"Single","Type":"OH","Legend":"Other_110_161kV","Length_Mile":2,"Length_Feet":"10879.98077483","TLine_Name":" ","Source":"AMP","Comments":" ","Creator":"FTHONG","Creator_Date":1346371200000,"Last_Editor":"SVC_AGIS_SQLADM","Last_Editor_Date":1461598091000,"GlobalID":"e250d3dd-0564-42f8-822f-73f741c17218","Shape__Length":4198.109678277959}
  [extent] 200 362ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
6 extent (outSR=4326): [-124.2245,32.5167,-113.0341,42.0793]
  [preflight] 200 541ms cc=public, max-age=30, s-maxage=30 lm=Thu, 10 Jul 2025 17:37:53 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### cpuc-hftd-0  2026-10-28T07:10:48.849Z

```
URL https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/CPUC_High_Fire_Threat_District/FeatureServer/0
  [meta] 200 539ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
1 identity: {"name":"CPUC_Fire_Threat_Map_Tiers2_3_V3_08_19_2021r","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query,Extract","wkid":3310,"latestWkid":3310,"lastEditDate":"2026-02-23T16:45:48.485Z","dataLastEditDate":"2025-03-10T23:27:40.194Z","schemaLastEditDate":"2026-02-23T16:45:46.100Z"}
1 fields: OBJECTID:OID, HFTD:String, Shape_Leng:Double, Shape__Area:Double, Shape__Length:Double
  [count] 200 584ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
  [ids] 200 663ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
2 count vs ids: {"count":2,"ids":2,"idsField":"OBJECTID"}
  [page] 200 306ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":2,"exceededTransferLimit":null}
  [stat HFTD] 200 427ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
4/5 field population + value shape: {"HFTD":{"distinct":2,"values":["Tier 2=1","Tier 3=1"]}}
5 first row: {"OBJECTID":1,"HFTD":"Tier 2","Shape_Leng":34052180.1014,"Shape__Area":149984700256.8009,"Shape__Length":34052180.101392366}
  [extent] 200 347ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
6 extent (outSR=4326): [-124.5055,32.5113,-115.5134,41.9848]
  [preflight] 200 763ms cc=public, max-age=30, s-maxage=30 lm=Mon, 23 Feb 2026 16:45:48 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### nws-alerts-cap-ca  2026-10-28T07:10:57.839Z

```
URL https://api.weather.gov/alerts/active?area=CA
  [GET] 200 603ms cc=public, max-age=5, s-maxage=5 lm=- acao=*
content-type application/geo+json · features 8 · updated 2026-10-28T07:05:07+00:00 · events {"Coastal Flood Warning":1,"Coastal Flood Advisory":5,"Frost Advisory":1,"Freeze Warning":1}
Red Flag Warning count 0 · Fire Weather Watch 0
newest: event Coastal Flood Warning · sent 2026-10-27T21:34:00-07:00 · expires 2026-10-28T06:15:00-07:00 · ends 2026-10-29T13:00:00-07:00 · geometry null (zone refs)
with geometry: 0 of 8
```

#### calfire-nws-red-flag-warning  2026-10-28T07:10:58.442Z

```
URL https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/NWS_Red_Flag_Warning_CAL_FIRE_Public/FeatureServer/0
  [meta] 200 445ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
1 identity: {"name":"NWS_RedFlagWarnings","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-28T06:02:31.512Z","dataLastEditDate":"2026-10-28T06:02:31.512Z","schemaLastEditDate":"2025-01-08T00:18:59.975Z"}
1 fields: OBJECTID:OID, Event:String(Type), Severity:String, Summary:String, Link:String(Details), Urgency:String, Certainty:String, Category:String, Updated:Date(Updated (stored in UTC)), Start:Date(Effective (stored in UTC)), End_:Date(Expiration (stored in UTC)), Uid:String(Unique ID), Affected:String(Areas Affected), AreaIds:String(Area Ids Affected), Shape__Area:Double, Shape__Length:Double
  [count] 200 321ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
  [ids] 200 242ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
2 count vs ids: {"count":0,"ids":0,"idsField":"OBJECTID"}
  [page] 200 243ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":0,"exceededTransferLimit":null}
  [stat Event] 200 245ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
4/5 field population + value shape: {"Event":{"distinct":0,"values":[]}}
  [extent] 200 270ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
6 extent (outSR=4326): {"extent":null}
  [preflight] 200 521ms cc=public, max-age=3600, s-maxage=3600 lm=Wed, 28 Oct 2026 06:02:31 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### caloes-psps-active-public  2026-10-28T07:11:00.732Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0
  [meta] 200 526ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
1 identity: {"name":"Statewide_PSPS_Active_Outage_Areas","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2021-04-14T00:50:14.694Z","dataLastEditDate":"2021-04-14T00:50:14.694Z","schemaLastEditDate":"2021-04-14T00:50:14.694Z"}
1 fields: UTILITY:String, OUTAGE_ID:String, COUNTY:String, CITY:String, SF_LOAD_TIMESTAMP:Date, OBJECTID:OID, SHAPE__Area:Double, SHAPE__Length:Double
  [count] 200 661ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
  [ids] 200 528ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
2 count vs ids: {"count":1,"ids":1,"idsField":"OBJECTID"}
  [page] 200 222ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":1,"exceededTransferLimit":null}
  [stat UTILITY] 200 239ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
4/5 field population + value shape: {"UTILITY":{"distinct":1,"values":["SCE=1"]}}
5 first row: {"UTILITY":"SCE","OUTAGE_ID":"BIRCHIM","COUNTY":"Inyo","CITY":null,"SF_LOAD_TIMESTAMP":1618365000000,"OBJECTID":1,"SHAPE__Area":9885542.12890625,"SHAPE__Length":14681.253319271353}
  [extent] 200 285ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
6 extent (outSR=4326): [-118.5422,37.3219,-118.4894,37.3473]
  [preflight] 200 207ms cc=public, max-age=30, s-maxage=30 lm=Wed, 14 Apr 2021 00:50:14 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### caloes-psps-current-public  2026-10-28T07:11:03.402Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0
  [meta] 200 798ms cc=no-cache lm=- acao=*
body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
```

#### caloes-counties-psps-status-2  2026-10-28T07:11:04.200Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Counties_Potentially_Impacted_by_PSPS_Events/FeatureServer/2
  [meta] 200 229ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
1 identity: {"name":"Counties (PSPS Status)","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-28T07:02:45.076Z","dataLastEditDate":"2026-10-28T07:02:45.076Z","schemaLastEditDate":"2026-10-28T07:02:45.076Z"}
1 fields: OBJECTID:OID, CountyName:String(County), Impacted:String(Impacted?), GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double, CreationDate:Date, Creator:String, EditDate:Date
  [count] 200 326ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
  [ids] 200 226ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
2 count vs ids: {"count":58,"ids":58,"idsField":"OBJECTID"}
  [page] 200 227ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":58,"exceededTransferLimit":null}
  [stat Impacted] 200 224ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
4/5 field population + value shape: {"Impacted":{"distinct":1,"values":["No=58"]}}
5 first row: {"OBJECTID":1,"CountyName":"Alameda","Impacted":"No","GlobalID":"154544b8-d05e-4cc6-8428-398cf4d18cb6","Shape__Area":3082164727.2773438,"Shape__Length":432059.1807122662,"CreationDate":1569507615973,"Creator":"Chris.JonesRoberts","EditDate":1793170963767}
  [extent] 200 259ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
6 extent (outSR=4326): [-124.4083,32.5341,-114.1308,42.0103]
  [preflight] 200 214ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
  [stats] 200 254ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 07:02:45 GMT acao=*
EditDate: [{"newest":1793170964919,"oldest":1793170963767}]
```

### 4.3 Dependents and the containment recount (D9–D12)

#### caloes-empower-zip  2026-10-28T07:11:06.161Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/emPOWER_Electrically_Dependent_Benificiaries_Zip_Codes/FeatureServer/0
  [meta] 200 370ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
1 identity: {"name":"emPOWER Electrically Dependent Benificiaries Zip Codes","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query,Extract","wkid":102100,"latestWkid":3857,"lastEditDate":"2025-09-11T22:26:13.838Z","dataLastEditDate":"2025-09-11T22:26:13.838Z","schemaLastEditDate":"2025-09-11T22:26:13.838Z"}
1 fields: OBJECTID:OID, ZIP_CODE:String, PO_NAME:String, STATE:String, POPULATION:Integer(POP2020), POP_SQMI:Double(POP20_SQMI), SQMI:Double, Shape__Area:Double, Shape__Length:Double, GlobalID:GlobalID, athome_dialysis_3mo:Integer(At-Home ESRD Dialysis (3 months)), athome_hospice_3mo:Integer(At-Home Hospice (3 months)), benes_with_home_addresses:Integer(Beneficiary Addresses (Excludes P.O. Boxes and Unknowns)), bipaps_13mo:Integer(BiPAPs (13 months)), zip_county:String(County Name from Zip), county_fips_code:String(ZIP_CODE), electric_beds_13mo:Integer(Electric Beds (13 months)), enteral_feeding_13mo:Integer(Enteral Feeding (13 months)), facility_esrd_dialysis_3mo:Integer(In-Facility ESRD Dialysis (3 months)), fips_code:String(ZIP_CODE), home_health_services_3mo:Integer(Home Health (3 months)), iv_infusion_pumps_13mo:Integer(IV Infusion Pumps (13 months)), mobility_dme_13mo:Integer(new_field_name), o2_concentrators_36mo:Integer(O2 Concentrators (36 months)), o2_services_13mo:Integer(O2 Services-Tanks (13 months)), pa_name:String(ZIP_CODE), power_de_1:Integer, power_dependent_card_dvcs_5yrs:Integer(Cardiac Devices (5 years)), power_dependent_devices_dme:Integer(All Power-Dependent Devices and DME), power_wheelchairs_scooters_13mo:Integer(Motorized Wheelchairs or Scooters (13 months)), state_fips_code:String(ZIP_CODE), suction_pumps_13mo:Integer(Suction Pumps (13 months)), ventilators_13mo:Integer(Ventilators (13 months)), vents_13mo_bipaps_13mo_o2_conc_:Integer
  [count] 200 621ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
  [ids] 200 224ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
2 count vs ids: {"count":1758,"ids":1758,"idsField":"OBJECTID"}
  [page] 200 1098ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":1758,"exceededTransferLimit":null}
  [stat STATE] 200 229ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
4/5 field population + value shape: {"STATE":{"distinct":1,"values":["CA=1758"]}}
5 first row: {"OBJECTID":1,"ZIP_CODE":"00012","PO_NAME":"Mt Meadows Area","STATE":"CA","POPULATION":null,"POP_SQMI":null,"SQMI":30.92,"Shape__Area":137567481.0703125,"Shape__Length":78274.4174853007,"GlobalID":"d65eee3f-bc4b-43b5-aa89-a79bc965d22e","athome_dialysis_3mo":null,"athome_hospice_3mo":null,"benes_with_home_addresses":null,"bipaps_13mo":null,"zip_county":null,"county_fips_code":null,"electric_beds_13mo":null,"enteral_feeding_13mo":null,"facility_esrd_dialysis_3mo":null,"fips_code":null,"home_health_services_3mo":null,"iv_infusion_pumps_13mo":null,"mobility_dme_13mo":null,"o2_concentrators_36mo":null,"o2_services_13mo":null,"pa_name":null,"power_de_1":null,"power_dependent_card_dvcs_5yrs":null,"power_dependent_devices_dme":null,"power_wheelchairs_scooters_13mo":null,"state_fips_code":null,"suction_pumps_13mo":null,"ventilators_13mo":null,"vents_13mo_bipaps_13mo_o2_conc_":null}
  [extent] 200 306ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
6 extent (outSR=4326): [-124.4152,32.5343,-114.1312,42.0095]
  [preflight] 200 187ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
raw field names: OBJECTID, ZIP_CODE, PO_NAME, STATE, POPULATION, POP_SQMI, SQMI, Shape__Area, Shape__Length, GlobalID, athome_dialysis_3mo, athome_hospice_3mo, benes_with_home_addresses, bipaps_13mo, zip_county, county_fips_code, electric_beds_13mo, enteral_feeding_13mo, facility_esrd_dialysis_3mo, fips_code, home_health_services_3mo, iv_infusion_pumps_13mo, mobility_dme_13mo, o2_concentrators_36mo, o2_services_13mo, pa_name, power_de_1, power_dependent_card_dvcs_5yrs, power_dependent_devices_dme, power_wheelchairs_scooters_13mo, state_fips_code, suction_pumps_13mo, ventilators_13mo, vents_13mo_bipaps_13mo_o2_conc_
corrupt aliases (alias ≠ meaning): county_fips_code→"ZIP_CODE", fips_code→"ZIP_CODE", mobility_dme_13mo→"new_field_name", pa_name→"ZIP_CODE", state_fips_code→"ZIP_CODE"
geometry: esriGeometryPolygon (polygon ZIPs — intersectable)
  [sample] 200 231ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
sample (top 3 by power_dependent_devices_dme): [{"ZIP_CODE":"92345","PO_NAME":"Hesperia","zip_county":null,"benes_with_home_addresses":11131,"power_dependent_devices_dme":909,"electric_beds_13mo":97,"ventilators_13mo":44,"o2_concentrators_36mo":754},{"ZIP_CODE":"93257","PO_NAME":"Porterville","zip_county":null,"benes_with_home_addresses":8693,"power_dependent_devices_dme":716,"electric_beds_13mo":102,"ventilators_13mo":87,"o2_concentrators_36mo":598},{"ZIP_CODE":"92545","PO_NAME":"Hemet","zip_county":null,"benes_with_home_addresses":11550,"power_dependent_devices_dme":680,"electric_beds_13mo":83,"ventilators_13mo":13,"o2_concentrators_36mo":551}]
  [stats] 200 213ms cc=public, max-age=30, s-maxage=30 lm=Thu, 11 Sep 2025 22:26:13 GMT acao=*
nulls: [{"n":77}] rows with NULL power_dependent_devices_dme
```

#### swrcb-sabl-water-systems  2026-10-28T07:11:11.985Z

```
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0
  [meta] 200 1312ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
1 identity: {"name":"System Area Boundary Layer","type":"Feature Layer","objectIdFieldName":"OBJECTID_1","oidFieldByType":"OBJECTID_1","geometryType":"esriGeometryPolygon","maxRecordCount":10000,"capabilities":"Query,Extract","wkid":102100,"latestWkid":3857,"lastEditDate":null,"dataLastEditDate":null,"schemaLastEditDate":null}
1 fields: OBJECTID_1:OID, SABL_PWSID:String, BOUNDARY_TYPE:String(Boundary Type), WATER_SYSTEM_NUMBER:String(Water System Number), WATER_SYSTEM_NAME:String(Water System Name), CREATED_USER:String(Created User), CREATED_DATE:Date(Created Date), LAST_EDITED_USER:String(Last Edited User), LAST_EDITED_DATE:Date(Last Edited Date), OBJECTID:Integer, ACTIVITY_STATUS_CD:String(System Activity Status), ACTIVITY_DATE:Date(System Activity Date), OWNER_TYPE_CODE:String(Ownership Type Code), COUNTY:String(County), POPULATION:Integer(Population), REGULATING_AGENCY:String(Regulating Agency), FEDERAL_CLASSIFICATION:String(Federal Classification), STATE_CLASSIFICATION:String(State Classification), ADDR_LINE_ONE_TXT:String(Address Line 1), ADDR_LINE_TWO_TXT:String(Address Line 2), ADDRESS_CITY_NAME:String(City), ADDRESS_STATE_CODE:String(State), ADDRESS_ZIP_CODE:String(Zip Code), SERVICE_CONNECTIONS:Integer(Service Connections), GLOBALID:GlobalID, AC_PHONE_NUMBER:String(Contact Phone Number), AC_EMAIL:String(Contact Email), BOUNDARY_FILETYPE:String(Boundary File Type), DT_VERIFIED:Date(Date Verified), VERIFIED_STATUS:String(Verification Status), VERIFIED_NAME:String(Verified By Name), VERIFIED_TYPE:String(Verifier Type), Shape__Area:Double(SHAPE.AREA), Shape__Length:Double(SHAPE.LEN)
  [count] 200 11525ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
  [ids] 200 8060ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
2 count vs ids: {"count":5078,"ids":5078,"idsField":"OBJECTID_1"}
  [page] 200 3000ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
3 page (asked 5000, outFields=*): {"returned":5000,"exceededTransferLimit":true}
  [stat BOUNDARY_TYPE] 200 10922ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
4/5 field population + value shape: {"BOUNDARY_TYPE":{"distinct":2,"values":["Water Service Area=undefined","Jurisdictional=undefined"]}}
5 first row: {"OBJECTID_1":8968114,"SABL_PWSID":"CA1100445","BOUNDARY_TYPE":"Water Service Area","WATER_SYSTEM_NUMBER":"CA1100445","WATER_SYSTEM_NAME":"ORLAND MOBILE H.P.","CREATED_USER":"SBUCKNAM","CREATED_DATE":1603164027000,"LAST_EDITED_USER":"SBUCKNAM","LAST_EDITED_DATE":1603164027000,"OBJECTID":133,"ACTIVITY_STATUS_CD":"A ","ACTIVITY_DATE":512380800000,"OWNER_TYPE_CODE":"P ","COUNTY":"GLENN","POPULATION":178,"REGULATING_AGENCY":"DISTRICT 21 - VALLEY","FEDERAL_CLASSIFICATION":"COMMUNITY","STATE_CLASSIFICATION":"COMMUNITY","ADDR_LINE_ONE_TXT":"4265 ROAD 99 WEST","ADDR_LINE_TWO_TXT":"P.O. BOX 1721","ADDRESS_CITY_NAME":"ORLAND","ADDRESS_STATE_CODE":"CA  ","ADDRESS_ZIP_CODE":"95963","SERVICE_CONNECTIONS":54,"GLOBALID":"{4E4101DE-6797-46AB-945D-40F5C586FA4D}","AC_PHONE_NUMBER":"<phone redacted>                  ","AC_EMAIL":"<e-mail redacted>","BOUNDARY_FILETYPE":"WBT Tool","DT_VERIFIED":null,"VERIFIE…(+129)
  [extent] 200 11036ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
6 extent (outSR=4326): [-124.3161,32.5342,-114.1686,41.9987]
  [preflight] 200 267ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
7 CORS: {"getACAO":"http://localhost:8104","preflight":{"s":200,"a":"http://localhost:8104","m":"GET,HEAD,POST,OPTIONS"}}
POPULATION field: POPULATION:Integer · WATER_SYSTEM_NUMBER present: true
  [CA1510003] 200 10459ms cc=must-revalidate,max-age=0,public,No-Cache lm=- acao=http://localhost:8104
CA1510003: [{"OBJECTID_1":8975356,"WATER_SYSTEM_NUMBER":"CA1510003","WATER_SYSTEM_NAME":"CWS - BAKERSFIELD","POPULATION":268129}]
```

#### caloes-critical-wwtp  2026-10-28T07:12:08.684Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CriticalWasteWaterTreatmentPlants/FeatureServer/0
  [meta] 200 605ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
1 identity: {"name":"Critical Waste Water Treatment Plants","type":"Feature Layer","objectIdFieldName":"OBJECTID_1","oidFieldByType":"OBJECTID_1","geometryType":"esriGeometryPoint","maxRecordCount":1000,"capabilities":"Create,Delete,Query,Update,Editing,Sync","wkid":102100,"latestWkid":3857,"lastEditDate":null,"dataLastEditDate":null,"schemaLastEditDate":null}
1 fields: OBJECTID_1:OID, OBJECTID:Integer, SOURCE_ID:String, EPA_SYSTEM:String, REGISTRY_I:String, STATUTE:String, CWP_NAME:String, CWP_STREET:String, CWP_CITY:String, CWP_STATE:String, CWP_STATE_:String, CWP_ZIP:String, CWP_COUNTY:String, CWP_EPA_RE:String, CWP_STATUS:String, CWP_INDIAN:String, CWP_TRIBAL:String, CWP_PERMIT:String, CWP_PERM_1:String, CWP_PERM_2:String, CWP_PERM_3:String, CWP_EXPIRA:Date, CWP_FACILI:String, CWP_MAJOR_:String, FAC_FEDERA:String, CWP_CURREN:String, CWP_SNC_EV:String, CWP_CURR_1:Date, CWP_CURR_2:String, CWP_DATE_L:Date, CWP_DATE_1:Date, FAC_US_MEX:String, CWP_IMP_WA:String, FAC_DERIVE:String, FAC_MAP_FL:String, FAC_MAP_IC:String, FAC_FIPS_C:String, CWP_CSO_FL:String, CWP_DATE_2:Date, CWP_DATE_3:Date, CWP_DATE_4:Date, CWP_DATE_5:Date, CWP_DATE_6:Date, CWP_DATE_7:Date, CWP_DATE_8:Date, CWP_DATE_9:Date, CWP_COMPLI:String, FAC_TRI_RE:String, CWP_CURR_3:String, CWP_13QTRS:String, SIC_CODES:String, NAICS_CODE:String, CASE_IDS:String, STATE_WATE:String, STATE_WA_1:String, NEAR_WELL:String, GlobalID:GlobalID
  [count] 200 432ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
  [ids] 200 264ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
2 count vs ids: {"count":6,"ids":6,"idsField":"OBJECTID_1"}
  [page] 200 229ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
3 page (asked 5000, outFields=*): {"returned":6,"exceededTransferLimit":null}
  [stat CWP_COUNTY] 200 381ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
4/5 field population + value shape: {"CWP_COUNTY":{"distinct":3,"values":["Los Angeles=3","Riverside=2","Orange=1"]}}
5 first row: {"OBJECTID_1":1,"OBJECTID":297,"SOURCE_ID":"CA0105694","EPA_SYSTEM":"ICP","REGISTRY_I":"110018977222","STATUTE":"CWA","CWP_NAME":"MWD OF SOUTHERN CA WTP, DIEMER","CWP_STREET":"3972 VALLEY VIEW AVENUE","CWP_CITY":"YORBA LINDA","CWP_STATE":"CA","CWP_STATE_":" ","CWP_ZIP":"926862686","CWP_COUNTY":"Orange","CWP_EPA_RE":"09","CWP_STATUS":"No Violation","CWP_INDIAN":"N","CWP_TRIBAL":" ","CWP_PERMIT":"TRM","CWP_PERM_1":"Terminated","CWP_PERM_2":"NPD","CWP_PERM_3":"NPDES Individual Permit","CWP_EXPIRA":1149120000000,"CWP_FACILI":"NON-POTW","CWP_MAJOR_":"N","FAC_FEDERA":" ","CWP_CURREN":" ","CWP_SNC_EV":" ","CWP_CURR_1":1380499200000,"CWP_CURR_2":" ","CWP_DATE_L":null,"CWP_DATE_1":null,"FAC_US_MEX":"N","CWP_IMP_WA":" ","FAC_DERIVE":"18070106","FAC_MAP_FL":"Y","FAC_MAP_IC":"CWA-IC-MN-N.png","FAC_FIPS_C":"06059","CWP_CSO_FL":"N","CWP_DATE_2":null,"CWP_DATE_3":null,"CWP_DATE_4":null,"CWP_DATE_5":nul…(+334)
  [extent] 200 251ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
6 extent (outSR=4326): [-118.4996,33.5802,-117.0805,34.3088]
  [preflight] 200 578ms cc=public, max-age=0, s-maxage=0 lm=- acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
```

#### hcai-current-healthcare-facility-listing  2026-10-28T07:12:11.425Z

```
URL https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0
  [meta] 200 435ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
1 identity: {"name":"Current_Healthcare_Facility_Listing","type":"Feature Layer","objectIdFieldName":"ObjectId","oidFieldByType":"ObjectId","geometryType":"esriGeometryPoint","maxRecordCount":1000,"capabilities":"Create,Delete,Query,Update,Editing","wkid":102100,"latestWkid":3857,"lastEditDate":"2026-10-14T08:00:39.749Z","dataLastEditDate":"2026-10-14T08:00:39.749Z","schemaLastEditDate":"2026-10-14T08:00:39.749Z"}
1 fields: OSHPD_ID:Integer, PERM_ID:Integer, FACILITY_NAME:String, LICENSE_NUM:String, FACILITY_LEVEL_DESC:String, DBA_ADDRESS1:String, DBA_CITY:String, DBA_ZIP_CODE:String, COUNTY_CODE:Integer, COUNTY_NAME:String, ER_SERVICE_LEVEL_DESC:String, TOTAL_NUMBER_BEDS:Integer, FACILITY_STATUS_DESC:String, FACILITY_STATUS_DATE:String, LICENSE_TYPE_DESC:String, LICENSE_CATEGORY_DESC:String, LATITUDE:Double, LONGITUDE:Double, ObjectId:OID
  [count] 200 402ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
  [ids] 200 338ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
2 count vs ids: {"count":10961,"ids":10961,"idsField":"ObjectId"}
  [page] 200 502ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":1000,"exceededTransferLimit":true}
  [stat LICENSE_TYPE_DESC] 200 305ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
  [stat FACILITY_STATUS_DESC] 200 424ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
4/5 field population + value shape: {"LICENSE_TYPE_DESC":{"distinct":4,"values":["Home Health Agency/Hospice=7039","Clinic=2010","Long Term Care Facility=1368","Hospital=544"]},"FACILITY_STATUS_DESC":{"distinct":3,"values":["Open=10946","Suspense=14","Closed=1"]}}
5 first row: {"OSHPD_ID":106541123,"PERM_ID":null,"FACILITY_NAME":"PORTERVILLE DEVELOPMENTAL CENTER","LICENSE_NUM":"170000837","FACILITY_LEVEL_DESC":"General Acute Care Hospital","DBA_ADDRESS1":"26501 AVENUE 140","DBA_CITY":"PORTERVILLE","DBA_ZIP_CODE":"93257","COUNTY_CODE":54,"COUNTY_NAME":"Tulare","ER_SERVICE_LEVEL_DESC":"None","TOTAL_NUMBER_BEDS":607,"FACILITY_STATUS_DESC":"Open","FACILITY_STATUS_DATE":"1953-06-03","LICENSE_TYPE_DESC":"Hospital","LICENSE_CATEGORY_DESC":"General Acute Care Hospital","LATITUDE":36.0446201,"LONGITUDE":-118.9826387,"ObjectId":1}
  [extent] 200 255ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
6 extent (outSR=4326): [-124.2884,0,0,42.0559]
  [preflight] 200 670ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
  [stats] 200 468ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
hospital types (LICENSE_TYPE_DESC='Hospital') by LICENSE_CATEGORY_DESC: [{"n":42,"LICENSE_CATEGORY_DESC":"Acute Psychiatric Hospital"},{"n":7,"LICENSE_CATEGORY_DESC":"Chemical Dep. Recovery Hospital"},{"n":458,"LICENSE_CATEGORY_DESC":"General Acute Care Hospital"},{"n":37,"LICENSE_CATEGORY_DESC":"Psychiatric Health Facility"}]
  [stats] 200 272ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
hospitals by FACILITY_STATUS_DESC: [{"n":540,"FACILITY_STATUS_DESC":"Open"},{"n":4,"FACILITY_STATUS_DESC":"Suspense"}]
  [stats] 200 253ms cc=public, max-age=0, s-maxage=0 lm=Wed, 14 Oct 2026 08:00:39 GMT acao=*
lat/lon fields: LATITUDE, LONGITUDE (Double) + point geometry; null LATITUDE: [{"n":0}]
```

#### u18-containment

```
PASS 1 (areas fetched 2026-10-28T07:13:36Z)
areas_p1.geojson 200 1.312473s 379025B
Cache-Control: public, max-age=300, s-maxage=300 Last-Modified: Wed, 28 Oct 2026 07:11:10 GMT
sabl.geojson 200 53.074823s 4233363B  (outSR 4326, precision 5, maxAllowableOffset 0.0005)
Cache-Control: must-revalidate,max-age=0,public,No-Cache  (no Last-Modified)
hosp.geojson 200 0.757177s 151741B  (LICENSE_TYPE_DESC='Hospital')
Cache-Control: public, max-age=0, s-maxage=0 Last-Modified: Wed, 14 Oct 2026 08:00:39 GMT
empower.geojson 200 9.185107s 3597009B  (outSR 4326, precision 5, maxAllowableOffset 0.001)
Cache-Control: public, max-age=30, s-maxage=30 Last-Modified: Thu, 11 Sep 2025 22:26:13 GMT
areas 54 (no ETR 1) · utilities ['PGE'] · customers in areas 596
SABL polygons 5078 (null geometry 0) · water systems (distinct WATER_SYSTEM_NUMBER) intersecting an outage area: 31
  of those touching ONLY no-ETR areas: 0 [] · touching ≥1 no-ETR area: 1
  largest by SABL POPULATION (per system, NOT summable): CA0110005 EAST BAY MUD pop 1468000 areas 5 ; CA4310011 SAN JOSE WATER pop 1039920 areas 1 ; CA3810011 SFPUC CITY DISTRIBUTION DIVISION pop 848019 areas 4 ; CA1010007 CITY OF FRESNO pop 545970 areas 2 ; CA1510003 CWS - BAKERSFIELD pop 268129 areas 1 ; CA0710003 CONTRA COSTA WATER DISTRICT pop 210500 areas 2 ; CA2110002 MARIN MUNICIPAL WATER DISTRICT pop 188116 areas 2 ; CA1510031 BAKERSFIELD, CITY OF pop 171108 areas 1
portfolio (37 PWSIDs) inside/intersecting an area:
  CA1510003 CWS - BAKERSFIELD (pop 268129): area OID 11353451 KERN cust 4 ETR 2026-10-28T08:30Z Planned
  CA2710010 CWSC SALINAS (pop 114286): area OID 11353452 MONTEREY cust 96 ETR 2026-10-28T10:00Z Not Planned | area OID 11353459 MONTEREY cust 1 ETR 2026-10-28T08:45Z Not Planned
  CA4110006 CALIFORNIA WATER SERVICE - BEAR GULCH (pop 60382): area OID 11353449 SAN MATEO cust 3 ETR 2026-10-28T10:30Z Not Planned
  CA4110008 CALIFORNIA WATER SERVICE - SAN MATEO (pop 103536): area OID 11353453 SAN MATEO cust 23 ETR 2026-10-28T10:00Z Planned
  CA4310001 CWSC LOS ALTOS SUBURBAN (pop 63559): area OID 11353429 SANTA CLARA cust 1 ETR 2026-10-28T09:30Z Not Planned
  portfolio hits: 5 of 37
HCAI hospitals (LICENSE_TYPE_DESC='Hospital', 544 points) inside an outage area: 0
emPOWER ZIP polygons (1758; geometry present: 1758) intersecting an outage area: 51
  95966 dme 630 areas 1 ; 94509 dme 456 areas 2 ; 93446 dme 424 areas 1 ; 93312 dme 422 areas 1 ; 94558 dme 402 areas 2 ; 95020 dme 333 areas 1 ; 95076 dme 316 areas 2 ; 95361 dme 289 areas 1 ; 94546 dme 279 areas 1 ; 94080 dme 278 areas 2 ; 95695 dme 270 areas 1 ; 93726 dme 236 areas 1 ; 95035 dme 228 areas 2 ; 93706 dme 223 areas 1 ; 93305 dme 213 areas 1

PASS 2
areas_p2.geojson 200 2.168919s 370792B
Cache-Control: public, max-age=300, s-maxage=300 Last-Modified: Wed, 28 Oct 2026 07:26:10 GMT 
areas 53 (no ETR 0) · utilities ['PGE'] · customers in areas 595
SABL polygons 5078 (null geometry 0) · water systems (distinct WATER_SYSTEM_NUMBER) intersecting an outage area: 31
  of those touching ONLY no-ETR areas: 0 [] · touching ≥1 no-ETR area: 0
  largest by SABL POPULATION (per system, NOT summable): CA0110005 EAST BAY MUD pop 1468000 areas 5 ; CA4310011 SAN JOSE WATER pop 1039920 areas 1 ; CA3810011 SFPUC CITY DISTRIBUTION DIVISION pop 848019 areas 4 ; CA1010007 CITY OF FRESNO pop 545970 areas 2 ; CA1510003 CWS - BAKERSFIELD pop 268129 areas 1 ; CA0710003 CONTRA COSTA WATER DISTRICT pop 210500 areas 2 ; CA2110002 MARIN MUNICIPAL WATER DISTRICT pop 188116 areas 2 ; CA1510031 BAKERSFIELD, CITY OF pop 171108 areas 1
portfolio (37 PWSIDs) inside/intersecting an area:
  CA1510003 CWS - BAKERSFIELD (pop 268129): area OID 11353504 KERN cust 4 ETR 2026-10-28T08:30Z Planned
  CA2710010 CWSC SALINAS (pop 114286): area OID 11353505 MONTEREY cust 96 ETR 2026-10-28T10:00Z Not Planned | area OID 11353512 MONTEREY cust 1 ETR 2026-10-28T08:45Z Not Planned
  CA4110006 CALIFORNIA WATER SERVICE - BEAR GULCH (pop 60382): area OID 11353502 SAN MATEO cust 3 ETR 2026-10-28T10:30Z Not Planned
  CA4110008 CALIFORNIA WATER SERVICE - SAN MATEO (pop 103536): area OID 11353506 SAN MATEO cust 23 ETR 2026-10-28T10:00Z Planned
  CA4310001 CWSC LOS ALTOS SUBURBAN (pop 63559): area OID 11353482 SANTA CLARA cust 1 ETR 2026-10-28T09:30Z Not Planned
  portfolio hits: 5 of 37
HCAI hospitals (LICENSE_TYPE_DESC='Hospital', 544 points) inside an outage area: 0
emPOWER ZIP polygons (1758; geometry present: 1758) intersecting an outage area: 51
  95966 dme 630 areas 1 ; 94509 dme 456 areas 2 ; 93446 dme 424 areas 1 ; 93312 dme 422 areas 1 ; 94558 dme 402 areas 2 ; 95020 dme 333 areas 1 ; 95076 dme 316 areas 2 ; 95361 dme 289 areas 1 ; 94546 dme 279 areas 1 ; 94080 dme 278 areas 2 ; 95695 dme 270 areas 1 ; 93726 dme 236 areas 1 ; 95035 dme 228 areas 2 ; 93706 dme 223 areas 1 ; 93305 dme 213 areas 1
```

### 4.4 Substations and the absences (D8, A3, A4, A5)

#### cec-substations  2026-10-28T07:10:48.662Z

```
URL https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Substation/FeatureServer/0
  [meta] 200 187ms cc=no-cache lm=- acao=*
body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
```

#### caloes-ndfd-max-wind-today-2  2026-10-28T07:10:52.478Z

```
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/NDFD_Maximum_Wind_Speed_Today_View/FeatureServer/2
  [meta] 200 699ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
1 identity: {"name":"NDFD_Max_Wind_Speed_Today","type":"Feature Layer","objectIdFieldName":"OBJECTID","oidFieldByType":"OBJECTID","geometryType":"esriGeometryPolygon","maxRecordCount":2000,"capabilities":"Query","wkid":null,"latestWkid":null,"lastEditDate":"2026-10-28T06:21:35.815Z","dataLastEditDate":"2026-10-28T06:21:35.815Z","schemaLastEditDate":"2025-12-10T23:02:25.740Z"}
1 fields: OBJECTID:OID, Id:Integer, grid_id:String, Value:Double, Shape__Area:Double, Shape__Length:Double, GlobalID:GlobalID, CreationDate:Date, Creator:String, EditDate:Date, Editor:String
  [count] 200 393ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
  [ids] 200 689ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
2 count vs ids: {"count":17263,"ids":17263,"idsField":"OBJECTID"}
  [page] 200 655ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
3 page (asked 5000, outFields=*): {"returned":2000,"exceededTransferLimit":true}
5 first row: {"OBJECTID":1,"Id":0,"grid_id":"IU-246","Value":null,"Shape__Area":27861098.58721924,"Shape__Length":19648.275072792043,"GlobalID":"62a65f6f-8eaf-4daf-b555-7adcafc23239","CreationDate":1717102975990,"Creator":"<e-mail redacted>_CalEMA","EditDate":1793168432930,"Editor":"WFTIIC_DM"}
  [extent] 200 1302ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
6 extent (outSR=4326): [-125.0408,31.4039,-113.7812,43.4908]
  [preflight] 200 742ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
7 CORS: {"getACAO":"*","preflight":{"s":200,"a":"*","m":null}}
  [stats] 200 329ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
Value stats: [{"max":null,"min":null,"avg":null,"n":17263,"newestEdit":1793168495661}]
  [stats] 200 278ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
  [stats] 200 251ms cc=public, max-age=30, s-maxage=30 lm=Wed, 28 Oct 2026 06:21:35 GMT acao=*
Value >= 40 mph: [{"n":0}] · >= 25: [{"n":0}]
```

#### osm-substations-overpass  2026-10-28T07:12:16.358Z

```
query [out:json][timeout:60];area["ISO3166-2"="US-CA"]->.a;(node["power"="substation"](area.a);way["power"="substation"](area.a););out count;
https://overpass-api.de/api/interpreter
  [POST] 200 66074ms cc=- lm=- acao=*
  count: {"nodes":"340","ways":"3646","relations":"0","areas":"0","total":"3986"} · osm_base 2026-10-28T07:12:06Z
https://overpass.kumi.systems/api/interpreter
  [POST] ERR 3651ms TypeError: EAI_AGAIN
https://overpass.private.coffee/api/interpreter
  [POST] ERR 43ms TypeError: EAI_AGAIN
https://maps.mail.ru/osm/tools/overpass/api/interpreter
  [POST] 504 2431ms cc=- lm=- acao=*
  body: <html> <head><title>504 Gateway Time-out</title></head> <body> <center><h1>504 Gateway Time-out</h1></center> <hr><center>nginx</center> </body> </html> <!-- a padding to disable MSIE and Chrome friendly error page --> <
https://overpass.osm.jp/api/interpreter
  [POST] ERR 1335ms TypeError: CERT_HAS_EXPIRED
```

#### grid-condition  2026-10-28T07:13:29.896Z

```
EIA v2 no key  https://api.eia.gov/v2/electricity/rto/region-data/data/?frequency=hourly&data[0]=value&facets[respondent][]=CISO&length=1
  [GET] 403 1541ms cc=- lm=- acao=*
  ct application/json · body { "error": { "code": "API_KEY_MISSING", "message": "No api_key was supplied. Please register for one at https://www.eia.gov/opendata/register.php" } }
CAISO outlook current  https://www.caiso.com/outlook/current/
  [GET] ERR 4108ms TypeError: EAI_AGAIN
CAISO demand.csv  https://www.caiso.com/outlook/current/demand.csv
  [GET] ERR 4ms TypeError: EAI_AGAIN
CAISO stats.txt  https://www.caiso.com/outlook/SP/stats.txt
  [GET] ERR 3ms TypeError: EAI_AGAIN
CAISO outlook/current/stats.txt  https://www.caiso.com/outlook/current/stats.txt
  [GET] ERR 3ms TypeError: EAI_AGAIN
CAISO todays-outlook  https://www.caiso.com/todays-outlook
  [GET] ERR 3ms TypeError: EAI_AGAIN
gridstatus api (no key)  https://api.gridstatus.io/v1/datasets
  [GET] 401 705ms cc=- lm=- acao=*
  ct application/json · body {"detail":"Missing API Key."}
gridstatus.io site  https://www.gridstatus.io/live/caiso
  [GET] 403 259ms cc=private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0 lm=- acao=-
  ct text/html; charset=UTF-8 · body <!DOCTYPE html> <!--[if lt IE 7]> <html class="no-js ie6 oldie" lang="en-US"> <![endif]--> <!--[if IE 7]> <html class="no-js ie7 oldie" lang="en-US"> <![endif]--> <!--[if IE 8]> <html class="no-js ie8
```

### 4.5 What §4 shows, as numbers the build asserts

- **Cadence.** D1/D2 `Last-Modified` 06:56:12 → 07:11:10 → 07:26:10Z: **every 15 min**. The CDN holds a
  response 300 s, so checking every 5 min sees each edit within 5 min.
- **Areas are PG&E only.** D2: 56 → 54 → 53 rows, all `PGE`; D1 pass 2: PGE 54 · SCE 14 · SDGE 8 · SMUD 1.
  So **23 incidents** (SCE 14 + SDGE 8 + SMUD 1) **have no area to be inside** at 07:26Z.
- **The new number at 07:26Z:** **5 of 37** demo sites lie (in part) inside a reported area (CA1510003 —
  an area of 4 customers · CA2710010 — areas of 96 and 1 · CA4110006 — 3 · CA4110008 — 23 · CA4310001 —
  1), **0** of them inside an area with no published estimate; **31** public water systems statewide; **0**
  hospitals; **51** emPOWER ZIPs intersect an area. Identical in both passes, although every area's OID
  changed (T4). The 51 is **polygon intersection** (the probe's measure). The app counts a ZIP only when its
  build-time point lies inside an area (§2.6), which gave 1 at U.20. The build asserts the point count and
  never shows 51.
- **No estimate is transient.** D2 rows with `EstimatedRestoreDate` null: 2 (07:10Z) → 1 (07:13Z) → 0
  (07:27Z).
- **Absences hold.** A1 499, A2 the 2021-04-14 row, A3 499, A4 `Value` null ×17,263, A5 no keyless path.
- **Substations.** One of five Overpass mirrors answered (66 s, 3,986); the others failed (DNS ×2, 504,
  expired certificate). Pre-extract once; never at runtime.

### 4.6 Traps

| # | Trap | What to do |
|---|---|---|
| T1 | The outage service is a **View** whose name carries `(View)`: the path must be encoded `%28View%29` | Copy the URL from §3 |
| T2 | `IncidentId` is aliased "Indicent ID" and `/2` has the field `Impacted_Cutomers_Not_Planned` (both sic) | Bind raw names; show your own labels |
| T3 | ArcGIS Online caches each response `max-age=300`; the browser clock is not the time of record | Time of record = the response's `Last-Modified`; poll every 5 min, label the 15-min publisher cadence |
| T4 | **OIDs are re-issued**: every outage cycle (area OID 11353451 → 11353504 for the same area) and in SABL (CA1510003: 8963571 on 2026-10-26 → 8975356) | Key on `IncidentId` and `WATER_SYSTEM_NUMBER`; never keep an OID across fetches or in a deep link |
| T5 | The `/2` county roll-up intermittently returns a null aggregate while rows exist | Never bind it for a figure; the strip sums `/0`. A null aggregate over non-empty rows = a failed fetch (last-good) |
| T6 | A fetch can fail at the network level (pass 2: connect timeout + DNS error, retry 48 s later fine) | One retry, then last-good + the stale chip |
| T7 | The NDFD maximum-wind layer is rewritten daily but **every `Value` is null** (U.03 and 2026-10-28) | Never a wind source; cited absence; the rail's weather leg is the NWS Red Flag Warning (§2.6) |
| T8 | PSPS: Active is a frozen 2021-04-14 row that never empties; Current is token-gated (499); the county status layer is the only live signal and is rewritten whole | Active never rendered; Current a cited absence; the strip reads D3 |
| T9 | Territories overlap (an IOU and a POU, or two POUs, can cover the same place) | Rail rows are never added; a ZIP point in two territories counts in each row |
| T10 | Several layers carry creator e-mail and contact columns (NDFD `Creator` e-mail; SABL `AC_*` contact columns) | Never `outFields=*` in the app; list the bound fields |
| T11 | Two HFTD copies exist; the Cal OES fire-threat copy carries the tier **only in the layer name** | Bind the CPUC layer (D5), whose `HFTD` field holds the tier |
| T12 | CEC `kV` is a string ("115", "500", "60-69"…) | Parse only for line width; show the value verbatim |
| T13 | NWS CAP alerts carry **no geometry** (zone references only); the CAL FIRE copy has polygons but is cached `max-age=3600` | Draw the CAL FIRE polygons (hourly); count CAP alerts (5 min); label both |
| T14 | CEC substations are token-gated (499); Overpass mirrors come and go (U.03/U.04 refused, 2026-10-28 one answered) | Pre-extract once at build time with date and ODbL credit (§5.2); label "OpenStreetMap contributors — not the utility's record" |
| T15 | SABL `POPULATION` is per system; systems overlap and one system may have several polygons | Show per system, never a total; count a system once by `WATER_SYSTEM_NUMBER` |
| T16 | emPOWER's service name is misspelled ("Benificiaries") and five aliases are corrupt (four read "ZIP_CODE", one "new_field_name"); 77 ZIPs have a null device count | Bind raw field names; null = "no count published", never 0 |
| T17 | HCAI has 8 facilities at 0,0 (none is a hospital) and its OID is `ObjectId` | Filter `LICENSE_TYPE_DESC='Hospital'`; drop 0,0 |
| T18 | Critical WWTP's OID is `OBJECTID_1`; a plain integer column is named `OBJECTID` | Read the OID from the layer |
| T19 | Grid condition: EIA needs a key; CAISO's host did not resolve from the build host on three days; gridstatus needs a key | Chip ⊘ with the citation (ruling 1); never a substitute |
| T20 | A 1-customer outage area can touch a city-wide water system (EAST BAY MUD intersects 5 areas) | The confidence tag "small area — a touch, not a service"; the method line |

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1): no React, no bundler, no key, no proxy.
Port **8104** (the sector's range is 8100–8109; 8100 and 8102 are the sector's other apps). The browser
suite's CDP port is **8109**. Every bound layer answers CORS for `Origin: http://localhost:8104` (§4), so
`server.mjs` serves files only and opens no outbound sockets.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Your sites | the demo sites (37 public water-system boundaries by PWSID, §3) — replace with your import |
| Utility | all |
| Opening view | statewide (`[-119.4, 37.2]`, z 5.6) |
| Theme | dark |
| Substations | extracted from OpenStreetMap at build time if a mirror answers (§5.2), else the cited absence |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then `node strata/packages/map-controls/scripts/vendor.mjs
<app>` and `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app
folder; the script writes `<app>/map-controls/` itself).

### 5.2 Build-time extracts (once, dated)

`app/build-static.mjs` (Node 20, no dependencies) writes `app/data/`:
- **`substations.geojson`** — ruling 2: try the public Overpass mirrors of §4 **once**, in order, with the
  count query and then `out center tags;` for `power=substation` inside California. Keep `name`,
  `operator`, `voltage` **verbatim**, nothing else. Write `substations.meta.json` = `{ mirror,
  extractedAt, count, license: "ODbL 1.0", attribution: "© OpenStreetMap contributors" }`. If no mirror
  answers in two tries 10 minutes apart, write `substations.meta.json` with `{ extracted: false, tried:
  [...], at }` and **no** GeoJSON; the app then shows the cited absence (§2.6). **The app never queries
  Overpass at runtime.**
- **`demo-sites.json`** — the 37 PWSIDs of §3 (the IDs only; geometry is fetched live from D9).
- **`zip-points.json`** — the emPOWER ZIP polygons (D10) → one representative point per ZIP, **inside**
  its polygon (point-on-surface, not the centroid), with `ZIP_CODE` and `power_dependent_devices_dme`
  verbatim and the layer's `lastEditDate`. The rail and lens place a ZIP by that point: a ZIP counts in
  one place, and a ZIP that straddles an area edge is not split into invented shares.
It fails if a §4 count moves by more than the tolerance named there, and prints the §4 lines.

### 5.3 Files

```
app/
  index.html          shell: header · notice · condition strip · rail · map · lens · feed bar; tokens §2.3
  netops.mjs          domain, DOM-free: lanes + freshness, last-good, strip, stress index, containment, confidence, sites import, brief
  layers.mjs          ESRI Web Map JSON for every layer (drawingInfo per §2.3), Esri→GeoJSON, LayerDescriptors
  server.mjs          static server, port 8104, opens no sockets
  build-static.mjs    §5.2
  data/               substations.geojson (+ .meta.json) · demo-sites.json · zip-points.json · feed-snapshot/*.json (offline suite only)
  map-controls/       vendored
  test-netops.mjs     LIVE suite
  test-render.mjs     OFFLINE suite
  drive.mjs           BROWSER suite (CDP 8109)
  README.md · shots/
```

### 5.4 `netops.mjs` — the domain

`lane(name, cadenceMin)` → `{ asOf, fetchedAt, cadence, state, lastGood }` · `fetchLane(lane, url)` (reads
`Last-Modified`; a non-2xx, a timeout, a `200` with an `error` body, or a null aggregate over non-empty
rows ⇒ `state = "stale"`, features kept) · `chipText(lane, now)` (verbatim §2.6) · `strip(incidents,
areas, psps, redFlag, tx, bbox?, territory?)` (customers out = **sum of `/0` rows**) · `stressIndex(rows)` →
0–100 with its three inputs · `contain(subject, layers)` → groups of §2.6 with `inside` / `in part` and the
confidence tag · `pointState(incident)` · `parseSites(file)` (GeoJSON or CSV lat/lon; never uploaded) ·
`brief(state)` → `{ csv, sheet }` (§5.7). Containment runs in the browser on the outage polygons (`/1`,
`outSR=4326`) with a point-in-polygon and polygon-intersect test (no library needed beyond what the house
pattern vendors). Every network call goes through an injectable `net.fetch`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` top-first: `selected` · `flash` · `your-sites` (imported points / demo boundaries) ·
`incidents` (D1, `/0`) · `areas` (D2, `/1`) · `hospitals` (D11) · `wwtp` (D12) · `substations` (D8, when
extracted) · `transmission` (D6) · `water-systems` (D9, statewide, faint, off by default) · `hftd` (D5) ·
`red-flag` (D7) · `territories-iou` · `territories-pou` (D4). Genuine ESRI `drawingInfo` per
§2.3 (no `esriSMSPath`), and a `popupInfo` per layer whose title is the layer name and whose last line is
publisher + "as of" (live) or vintage (static). `baseMap`: `vt-gray-dark`. Every query asks
`outSR=4326` and `f=geojson`; heavy polygons ask `maxAllowableOffset` (§4). Paging by `resultOffset` in
OID order, the OID taken from each layer's metadata (§4 — never assumed). One retry on a network-level
failure. `map.on('error')` turns a tile, glyph or sprite failure into a self-clearing note, never
`console.error`. After a basemap swap, sources and layers are re-added **only when missing** (re-adding on
every `styledata` loops forever). The outage-area popup lists **Cause (as reported)** as well as the incident
popup (v1 parity, U.22). On ≤ 640 px the compact attribution has `maplibregl-compact-show` removed after
the map is made, so it starts collapsed (§2.1).

### 5.6 The rail, the lens, the sketch and the clock

- **Clock:** one `setTimeout` chain per cadence (5 min, 60 min), paused while the tab is hidden and run
  once on return; never overlapping fetches. A fetch that fails keeps `lastGood` and degrades the chip.
- **Rail:** computed on load and on each Red Flag refresh. Inputs per territory: Red Flag Warning / Fire
  Weather Watch areas intersecting the territory (in the browser, on D7's polygons), HFTD tier
  presence (server-side intersect count per tier, cached for the session — static), dependents from
  `zip-points.json` (build-time, dated; the layer was last edited 2025-09-11, so a runtime fetch adds
  nothing).
- **Lens:** recomputed on selection, on every outage refresh (the title says *"recomputed at 07:48"*),
  and on a sites import. Lists sorted by confidence then name.
- **Sketch:** the standard `draw` tool owns drawing. The package emits no sketch event, so the app reads
  the tool's own GeoJSON source (`smc-draw`) through MapLibre's public `getSource('smc-draw').serialize()`
  on `sourcedata`, takes the **last polygon**, and treats it as `sketchComplete` (§2.5 #5). Lines and
  points from the tool are ignored by the lens (*"draw an area to count what lies inside"*). Library gap
  (§7).

### 5.7 The export — "Draft partner brief"

- **CSV**: `# DRAFT — not a filing. Draft partner brief — not a customer notification, not a filing.`, then
  the not-of-record line, then the freshness table (`lane, as_of, fetched, cadence, state`), the method
  line (`# area containment, not connectivity`), then one row per lens item: `subject_kind, subject_id,
  subject_utility, subject_customers, subject_restore_estimate, item_class, item_id, item_name,
  relation (inside | in part), confidence, item_population_as_reported, item_source, item_vintage`.
  `item_class` uses IEC 61968-style class names for naming only (`ServiceLocation` for a partner site,
  `UsagePoint` is **not** used — no metering is implied), and the header comment says *"class names follow
  IEC 61968 CIM naming; no CIM model is implied"*. Rail postures follow as `posture, territory, index,
  suggested, confirmed_local, at`.
- **Print sheet** (the browser's print, no PDF library): title *"Draft partner brief — not a customer
  notification, not a filing"*, the map snapshot, the condition strip, the lens (all rows; *"N rows, P
  pages"* before printing), the freshness table, the method line, rail postures marked *local*, and the
  not-of-record line. **"DRAFT — not a filing"** as corner tag, diagonal and footer, `position:fixed`, so
  it repeats on every printed page.

### 5.8 Local state

Sites, postures and the brief's free-text note live in `localStorage` (try/catch; the app works without
it), labelled "local — not shared" wherever shown, and leave only through the draft. **No write-back is
documented**: nothing in this loop is a record worth writing to a shared service.

### 5.9 Run

`node app/build-static.mjs` (once) · `node app/server.mjs` → `http://localhost:8104/`. `node
app/test-netops.mjs` (live) · `node app/test-render.mjs` (offline) · `node app/server.mjs 8104 &` then
`CDP_PORT=8109 node app/drive.mjs 8104` (browser; one browser suite at a time in the sector).

## 6. Verify the app

**Offline suite (`test-render.mjs`).** Boots the shipped module against a DOM + MapLibre stub on the
`feed-snapshot/` files (the §4 responses saved by the live suite). It checks: the strip's customers-out =
sum of `/0` rows, never `/2`; the chip text for fresh, publisher-quiet (> 30 min) and stale (failed fetch,
`200` with `error`, null aggregate) states, with features kept; `200 {features:[]}` → *"no outages
reported as of …"*, not stale; the PSPS designed state for 58 "No" counties; the frozen Active layer never
in the layer list as current; the gated Current layer a cited absence; the grid-condition chip ⊘; the
substations chip in both forms (extracted / not); the stress index arithmetic and its label on every row;
containment on a fixture: point inside, polygon in part, a 1-customer area tagged *"small area"*, no
population total anywhere; an incident with no area → the point state, nothing counted inside; sites
import GeoJSON + CSV parsed in the browser and never sent (no `fetch` with a body); the forbidden words
(`without power|lost power|affected|loses power`) absent from every rendered string and export; the
not-of-record line in the DOM, the CSV and the print sheet; the watermark; OpenFreeMap absent from every
URL; no Overpass, EIA or geocoder URL at runtime.

**Live suite (`test-netops.mjs`).** For every bound layer: name, OID, wkid and count as in §4 (counts of
live lanes are checked for **shape**, not value); every bound field present; CORS for `Origin:
http://localhost:8104`; `Last-Modified` present and equal across `/0` and `/1` for one fetch; `/1` utility
values listed (fails loudly if a second utility appears, so a person re-reads the "PG&E only" copy); PSPS
Current still 499 and Active still the 2021-04-14 row (if either changes, the test fails so a person
re-reads the rule); the county status layer's 58 rows and its status values; the containment shape for
the demo sites (*"N of 37 … M … K"*) computed through the `net` seam; saves `feed-snapshot/`.

**Browser suite (`drive.mjs`, CDP 8109).** First paint: strip + feed bar + notice + map with legend
(publisher, vintage or "as of"). `runMapControlsConformance({ tools: { draw: true }, expect: { minLayers:
8, scale: false } })`. Nothing covers the cluster or its drawer (bounding boxes); the lens never covers
the credits. Rail and lens resize by drag and arrow keys. Esc order: popup → draw tool → drawer → lens →
selection → sites menu (→ the brief's confirm step). The open basemap gallery is screenshotted
(`shots/basemap-gallery.png`) and shows Follow the theme · Recommended (with `osm`, `usgs-imagery`,
`usgs-topo` and the pair) · More basemaps. Light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, and the authored basemap wins on
mount. **Last-good:** block the Cal OES host mid-session (CDP `Network.setBlockedURLs`), advance the clock
→ features remain, the chip reads *"stale since …"*; unblock → fresh. **Sketch:** draw a polygon with the
tool → the lens titles it *"your sketch — not a reported area"*. Contrast re-measured ≥ 4.5:1 in both
modes. No request to OpenFreeMap, Overpass, EIA, CAISO or a geocoder in the network log. Phone width
390 px without horizontal scroll. **Screenshots looked at.**

**Demo path (in the browser, screenshots looked at).** (1) Open → statewide, dark; the strip and every
feed chip show *as of · fetched · cadence*; PSPS shows its designed state; grid condition ⊘. (2) Demo sites
loaded → the lens line has the shape **"N of 37 of your systems lie (in part) inside a reported outage area
as of <time> · M of them inside an area with no published restoration estimate · K incidents from other
utilities have no area to be inside"**, and N, M, K equal what the live suite computed from the same fetch.
If N = 0 at demo time, the line says so and the demo selects an area that holds a public water system
(the statewide count W), or an SCE/SDG&E incident to show the point-only state. (3) Select an area with a
site inside → the lens lists it with the area's own customers and estimate → **Draft partner brief** →
CSV + print sheet to `shots/demo-3-brief.pdf`; check the watermark, the freshness table, the method line
and the not-of-record line.

**Counts (U.22, 2026-10-28 13:09–13:17).** Live **412/0** (3 skips: two count probes landed on a publisher
edit at 09:56:10Z, and the snapshot was not re-saved) · offline **912/0** · browser **252/0** incl.
conformance 23/0 = **1,576**. The live count moves with the feed (U.20: 418/0 with 2 skips), because some
checks run per row.

**Sector checks.** SR-1 chip text equals the `Last-Modified` of the response (`drive.mjs` reads the
response header through CDP and compares). SR-2 forced failure as above. SR-3 empty states as above. SR-4
line on first paint and in both exports. SR-5 export title and watermark. SR-6 no computed tier field
(grep `tier\s*=` in the domain finds only the published value read), the heuristic label on the rail.
SR-7 forbidden-word grep and no population total. Every capped list says `+N more`.

### 6.1 Handback — U.22 (final, 2026-10-28)

> **1,576 assertions green** (412 live + 912 offline + 252 browser, of which map-controls conformance
> 23/0), verified 2026-10-28 13:09–13:17. `check-drift` **OK** (`@strata/map-controls` 1.0.4, 40 files).
> Runs at `node app/server.mjs` → `http://localhost:8104/`; browser suite `CDP_PORT=8109 node app/drive.mjs
> 8104`. Archive: `archive/v1-website/` (U.17: 174 files / 10,322,557 B, sizes matched; `ARCHIVE.md`);
> `VERSIONS.md` marks v2 current.

**Gate walk (`app-design.md` §7 + `building-apps.md` §7).**
- **Purpose on the first screen.** The strip reads *"3,249 customers out (47 incidents) · 27 outage areas —
  PG&E only · No active PSPS · No Red Flag"*. On a phone it becomes the three-number band above the map.
- **Silhouette.** `operating-picture` as `ALLOCATION.md`: strip over a full-bleed map, the rail left, the
  lens docked bottom-left, the feed bar at the foot. It differs at a glance from New #1 (`time-player`) and
  New #2 (`insets-grid`).
- **Connections.** All 12 + setUrlParam fire and are logged (`S.wires`). The signature loop works end to
  end: rail or area → zoom/flash → lens → brief.
- **Data.** Every layer and field is from §4, and the live suite re-reads them.
- **Phone.** 390 px with no horizontal scroll, the Rail · Lens tabs, and the attribution collapsed.
- **Resizing.** Rail 280–440 and lens 320–520 by drag, arrows and Home/End. The drawer is the package's.
- **Map controls.** The standard cluster with draw only. The gallery ticks `vt-gray-dark`, the basemap in
  force (`basemap-gallery.png`).
- **Legend.** The vendored control's filter, shift-isolate and Esc, covered by conformance. Every entry
  names its publisher and vintage or as-of.
- **Release.** A second click on a rail row releases it (browser B8).
- **Theme and contrast.** One amber accent, dark by deliberate default, red and amber as semantic states.
  Contrast measured from tokens: worst 7.33:1 dark, 5.79:1 light.
- **Keyless, read-only.** Nothing blocks first paint on a tile. There are no write paths; postures, sites
  and the note stay local.
- **Signature visible on open.** The app opens statewide, dark, with the strip (looked at).
- **Nothing synthesized.** Four cited absences sit in the feed bar (PSPS Current 499, PSPS Active 2021,
  NDFD null, grid condition). Every capped list says *+N more*. No population total.

**No line failed.**

**Old vs new (U.21, `shots/old-v1-*` + `old-vs-new.json`).** Every §1.6 "kept" item is asserted in Chrome.
The eight v1 items not carried into v2 each have their reason in §1.6. v1 made 30–38 OpenFreeMap requests
and logged 2–3 console errors. v2 makes 0 of each.

**Screenshots looked at (U.22 run):** `phone.png` (attribution ⓘ collapsed, band, tabs) ·
`basemap-gallery.png` (Recommended with the pair + 3 extras, `vt-gray-dark` ticked) ·
`demo-3-brief-screen.png` (Bakersfield area 389423 · PG&E · 7 customers · est. 06:30 · *"cause (as
reported): PATROLLING"*, the site in both groups). U.21 looked at `demo-1-orient`, `demo-2-number`,
`demo-3-brief`, `rail-select`, `sketch`, `phone-feeds` and the old-v1 set. The demo shape at this run was
**3 of 37 · 0 · 21**, W 14.

**Honest limits.**
- Outage areas are PG&E-only. SCE, SDG&E and SMUD report points, which get the point-only state.
- The stress rail is a labelled heuristic (Red Flag × fire-threat × dependents), not a tier or a risk model.
- Substations come from an OpenStreetMap extract (mirror data 2026-07-15), not the utility's record.
- Dependents are emPOWER 2025-09-11 by ZIP point, not polygon intersection.
- Grid condition, wind and PSPS current areas are cited absences.
- Postures, sites and the note are local to one browser.
- The live count drifts with the feed (412 now, 418 at U.20).
- **Fixed in U.25 (U.24 findings):** outage area 389423-type overlaps are clickable (identify prefers the area over a site
  boundary); the `?area=` lens states "loading public water systems…" until the parallel statewide load lands; OutageType
  "Unplanned" is labelled and unknown values show as reported. Suites: live 415/0 (1 skip) · offline 954/0 · browser 264/0.

**Unverified.**
- The printed PDF on paper (`demo-3-brief.pdf` rendered by Chrome; looked at in U.21).
- A real file-picker import (the lane is driven programmatically).
- Contrast from pixels (tokens only).
- The basemap catalog was not re-probed by this sector (C-5).
- The `D` key's kind handle may break on a package update (§7).

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **The draw tool emits no sketch event.** `@strata/map-controls` `tools.draw` writes to its own GeoJSON
  source (`smc-draw`) and offers only a download; an app that must act on a finished sketch reads the
  source through MapLibre's public `serialize()` on `sourcedata` (§5.6). Library question: an
  `onSketchComplete(featureCollection)` option, which would also give the `sketchComplete` trigger an
  emitter.
- **The draw tool's kind has no public setter.** `controls.setMode("draw")` starts the tool on its last
  kind (Point by default). The `D` key sets `controls.tools.draw.kind = "polygon"` first, through a handle
  the package does not document. Library question: `setMode("draw", { kind: "polygon" })`.
- **New trap: outage-feed and boundary OIDs are re-issued** (T4). Never keep an OID across fetches.
- **New trap: a live-looking layer can carry no values** (T7): the NDFD wind layer is rewritten daily with
  every `Value` null. Probe the value statistics, not only the count and the edit date.
- **New trap: NWS CAP alerts carry no geometry** (T13); map a hazard from a copy that has polygons, with
  its own cache window.
- **Note: Overpass mirrors are intermittent** (T14): pre-extract once with date and licence; never query
  at runtime.
- **Note: `objectIdFieldName` is not a layer-JSON key** (the layer JSON says `objectIdField`; the query
  response says `objectIdFieldName`). A probe that reads the wrong key prints `null` and looks like a
  missing OID.

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| Cal OES Power Outages (View) /0 /1 /2 (D1, D2) | `.private/data_sources/data_sources_ca.md` — already recorded as the rows "Cal OES Statewide Power Outages — Incidents (/0)", "— Areas (/1)" and "Cal OES Power Outages by County (/2)"; § Cal OES Power Outages (View) — cadence settled, OIDs re-issued (15 min, 2026-10-28) |
| Cal OES PSPS county status (D3) · PSPS Active / Current (A1, A2) | `data_sources_ca.md` § PSPS (already recorded; re-probed here) |
| IOU / non-IOU territories (D4) · CPUC HFTD (D5) · CEC transmission (D6) · CEC substations (A3) | `data_sources_ca.md` (already recorded, re-probed here) |
| NWS Red Flag Warnings, CAL FIRE copy + NWS CAP alerts (D7) | `data_sources_ca.md` — already recorded: the `NWS_Red_Flag_Warning_CAL_FIRE_Public` service listing and the row "NWS CAP alerts — active, California (api.weather.gov)" (CAP carries no geometry — §4.5) |
| OpenStreetMap substations via Overpass (D8) | `data_sources_ca.md` § OpenStreetMap substations via Overpass (build-time extract) |
| SABL water systems (D9) · emPOWER by ZIP (D10) · HCAI facilities (D11) · critical WWTP (D12) | `data_sources_ca.md` (already recorded, re-probed here) |
| NDFD maximum wind (A4) · EIA-930 / CAISO / gridstatus (A5) | `data_sources_ca.md` § Gated and unusable feeds — PSPS areas, State substations, NDFD wind, grid condition |

Standards read (§1.2): CPUC D.21-06-034 Appendix A (PSPS partner portals, export API, critical-facility
lists) · CPUC PSPS reporting page (D.19-05-042 OP 1) · CPUC HFTD (D.17-12-024; GO 95/165/166) · IEC 61968
/ 61968-11 (titles and editions only).
