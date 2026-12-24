# Recipe — Watershed & Water Resources Portal (Hydrology)

> **v2.** §1 and §1.1 rewritten 2026-11-17 (study); §2–§8 written 2026-11-17 from a live probe the same
> morning (§4) and replace the v1 recipe (2026-08-10), whose loops, traps and honest-limit text they reuse.
> Template: `open-design` ("basin-descent", kept). Ports 8176–8178. California data, English only, read-only.
> §1 is unchanged: every §1.5 figure was re-read in §4 and holds.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a project site in California: which watersheds (HUC8 → HUC10 → HUC12) and which Bulletin 118
> groundwater basin contain it, what does the State publish about that basin's groundwater management, and —
> for the claims on that water, the gages that measure it and the reaches assessed for its quality — how much
> of the record was actually measured, and what is simply not published?**

The answer is a **regional setting with its gaps named**, never a water budget. Every figure is a count from
a named register, at a named grain, with its vintage — and each of the three water books carries one of these
states as well as its count:

| State | What the register says | How it is worded |
|---|---|---|
| **Counted** | The register publishes features at this grain | "48 points of diversion inside the basin (State Water Board points-of-diversion layer, read 2026-11-17)" |
| **Not published** | The register exists but carries no value for this question | "Quantity of water claimed: **not published by the State** (0 of 48 carry a rate)" — never 0 AF |
| **Not measured** | No active flow gage in the watershed | "No active flow gage in this watershed — **not measured**", never "no flow" |
| **Not assessed** | No 303(d)/305(b) assessment on the reach | "Not assessed" — never "clean"; "Not Listed" is worded "assessed, not listed" |
| **Apportioned** | The register answers at a coarser grain and the app spreads it | Named in the grain notice; never mixed into a published count |

The app never computes a supply, a yield, a deficit or a stress score; it states what the record holds and
what it does not.

### 1.1 The decision it drives, and who makes it

- **Decision:** what a **Water Supply Assessment** (Water Code §10910, the "SB 610" assessment; and the SB 221
  verification for subdivisions) says in its regional-setting and groundwater sections — which basin, which
  priority, whether critically overdrafted, whether adjudicated, which plan governs, and what the published
  record does **not** support. Those sections decide how much the assessment can rest on the public record and
  how much needs the water system's own records, a hydrogeologist or new monitoring — scope and fee.
- **Who decides:** the **project manager or principal hydrogeologist at a water-resources consultancy**
  preparing the assessment for a city, county or water system; second, the **water-resources staff of the
  public water system** that must approve it (Water Code §10910(g): approved at a regular or special
  meeting, within 90 days), and the **developer or water-intensive operator** whose project triggers it. The
  user is the consultancy's analyst or GIS lead, asked on day one "what does the State's record say about
  this site's water — and what does it not say?" The agency planner (v1's user) is kept as a second user.
- **Cadence:** per project (an assessment has 90 days, extendable by 30), and per Urban Water Management Plan
  cycle (every five years); re-run when DWR reprioritises basins, the State Water Board issues a new
  Integrated Report cycle or a basin's probation status changes.
- **Market:** US-California. **The market is where the data is verifiable, not necessarily where the buyer
  is.** Every register here is a California or federal publication read keyless. Demo region: **the Cuyama
  Valley groundwater basin (B118 3-013)** — high priority, critically overdrafted, in a pending court
  adjudication — one basin, read live on 2026-11-17 (§1.5).

### 1.2 The standards it answers — read 2026-11-17

The governing text is **California Water Code §10910** (Part 2.10, "Water Supply Planning to Support Existing
and Planned Future Uses"), read in full on the Legislature's site on 2026-11-17. Its groundwater paragraph is,
almost item for item, the app's basin book:

| §10910 says (quoted) | What the app shows | What the app does **not** do |
|---|---|---|
| (f)(2)(A) "A description of any groundwater basin or basins from which the proposed project will be supplied." | The B118 basin(s) containing or near the site, with the B118 version | Decide which basin *supplies* the project — the water system says that |
| (f)(2)(B) "For those basins for which a court or the board has adjudicated the rights to pump groundwater, a copy of the order or decree…" | DWR's published adjudicated-area layer: inside / not inside; **"none published here"** when the layer is empty — a pending court case is not an adjudicated area | Reproduce a decree or an allocation |
| (f)(2)(C) "For a basin… designated as high- or medium-priority pursuant to Section 10722.4… (i) Whether the department has identified the basin as being subject to critical conditions of overdraft pursuant to Section 12924. (ii) If a groundwater sustainability agency has adopted a groundwater sustainability plan…" | SGMA priority (with its prioritisation year), the critically-overdrafted flag, the GSA(s), probation lists of the State Water Board | Judge a plan adequate; the DWR determination is quoted as published |
| (f)(2)(D) low / very-low priority: "whether the department has identified the basin… as overdrafted… in the most current bulletin" | The same book, worded for a low-priority basin | — |
| (f)(3)–(5) amounts pumped, projected, sufficiency | **Nothing** — named as out of scope: the State publishes no pumping or diversion quantity the app can read | Estimate an amount |
| (e) "an identification of the other public water systems or water service contractholders that… have existing… water rights… to the same source" | The **count** of the State Water Board's points of diversion in the containing watersheds and the basin, active / inactive | Identify the rights holders, or their amounts |

Also read 2026-11-17: **§10722.4** (DWR categorises each basin high / medium / low / very low; reassessed when
B118 boundaries change), **§10735.2** (the State Water Board "may designate a high- or medium-priority basin as
a probationary basin"), **§12924** (DWR identifies basins "subject to critical conditions of overdraft"; reports
in years ending in five). The quality book answers **Clean Water Act §303(d)/§305(b)** through the State Water
Board's **2026 Integrated Report**; the measurement book answers **SB 19 (2019)**, the Stream Gaging
Prioritization Plan, through the Board's own per-HUC12 "need a gage" frame. Grain is the federal **Watershed
Boundary Dataset** (HUC8/10/12) and DWR's **Bulletin 118** basins — two partitions that do not nest.

### 1.3 How the market does this today — benchmarks read 2026-11-17

Pages read 2026-11-17 by a research pass; the two quotes marked † re-read by hand the same morning. A product
whose map is a JavaScript app was read from its public description only, and says so.

| # | Product (role) | What it actually shows, as read | Quote | Read |
|---|---|---|---|---|
| 1 | Federal ungaged-basin estimator (USGS StreamStats) | Delineate a basin at a point; basin characteristics and flow statistics — estimates, for sites with no gage | "get basin characteristics and estimates of flow statistics for the selected sites" | landing page; docs 404, about 403 |
| 2 | State groundwater regulator's prioritisation dashboard (DWR, SGMA) | Map of the 515 B118 basins with priority and its seven scoring components, spreadsheet download; no adjudication or critical-overdraft facts on the page | "This web map displays SGMA Basin Prioritization and data for California's 515 Groundwater Basins defined in Bulletin 118." | yes; DWR programme page 403 |
| 3 | State water-rights system (State Water Board, CalWATRS) | **eWRIMS is decommissioned**; its successor is a signed-in platform for right holders' records and annual reports — no public search of diversion quantities described | † "The previous platform, eWRIMS, has been decommissioned." | yes |
| 4 | State gage-gap plan (State Water Board, SB 19) | The 2022 prioritisation plan and a Gage Analysis Tool mapping priority watersheds and recommended new / upgraded / reactivated gages | "Almost three-quarters of California watersheds do not have a federally or state-operated streamflow gage." | yes |
| 5 | Federal water-quality viewer (EPA How's My Waterway) | Local watershed water quality, identified problems, monitoring | "Water quality in your local watershed." | description only (app shell) |
| 6 | Global water-risk atlas (WRI Aqueduct) | Modelled stress / drought / flood indicators, baseline and future; nothing measured per site | "Aqueduct's tools use open-source, peer reviewed data to map water risks such as floods, droughts and stress." | yes (atlas = shell) |
| 7 | State conditions viewer (DWR California Water Watch) | Current streamflow at gaged sites, well levels, reservoirs, snow — measured conditions, no rights, no quality assessment | "offers the most current local and statewide water conditions down to your region and even your neighborhood" | yes |
| 8 | GIS platform (Esri Arc Hydro / water resources) | A data model, toolset and workflows; a toolkit, not a per-watershed report | "Arc Hydro consists of a data model, toolset, and workflows." | yes |
| 9 | Hydrometric data management (KISTERS WISKI; Aquatic Informatics AQUARIUS) | Time-series stores for an agency's own gages; they manage gages that exist | "It brings together data from multiple sources into one reliable system." | yes (AQUARIUS page near-empty) |
| 10 | Corporate site water-risk SaaS (one vendor) | Site-level water-risk monitoring, "high-resolution" AI-backed data; no source or measured/modelled distinction named | "Measure and monitor site-level water risks with high-resolution data" | yes |
| 11 | Open-data hub (CNRA) and a non-profit water-data consortium | The consortium convenes data sharing; runs no analysis product | "independent, nonprofit organization that supports data-informed water management decisions" | consortium yes; CNRA portal **403** |
| 12 | **A real Water Supply Assessment** (an engineering consultancy for a city in the Antelope Valley, Aug 2025, a Draft EIR appendix) | The groundwater section is narrative plus tables copied from the supplier's 2020 UWMP; basin status from the adjudication judgment; SGMA status by the **old CASGEM ranking**; Bulletin 118 cited as the **2004** edition; figures are a regional map, vicinity map, site plan and service area. **No HUC, no stream gage, no point of diversion, no 303(d) reach appears in the body** | † "The AVGB is not on the list because it is an adjudicated basin (2020 UWMP)." | yes (PDF, text extracted) |

**What none of them does:** each source holds one book. The SGMA dashboard holds basin priority; the rights system holds claims behind a sign-in; the EPA viewer holds quality; the SB 19 tool and Water Watch hold gages — and only the SB 19 plan names a gap, for gages. Aqueduct and the corporate SaaS give modelled scores and never separate measured from estimated; StreamStats estimates flow where no gage is, without mapping where gages are missing. **No one counts diversions by quantity** — the State publishes none. And the WSA read shows the cost: a 2025 assessment citing a 2004 Bulletin 118 and a superseded priority ranking, with no watershed, gage, diversion or quality figure at all. The app's edge is the regional-setting chapter that WSA did not have: the four books at one grain, every vintage current, every gap named.

### 1.4 Honest scope

- **Not a Water Supply Assessment, not a water-rights determination, not a GSP or SGMA finding, not a CEQA
  finding.** On screen and in every export: "Screening only — not a Water Supply Assessment (SB 610/221), not
  a water-rights determination, not a GSP / SGMA finding, not a CEQA finding."
- **Counts, never volumes.** The State Water Board's points of diversion carry no usable quantity: statewide **144 of 67,673**
  carry a `diversion_rate` (0.2 %), and **0** in the demo basin. The app says "not published by the State",
  never "0 AF", and never reproduces an over-allocation ratio from the literature.
- **No model.** No unimpaired flow, no yield, no regression estimate; where one exists elsewhere (a USGS
  regression tool) the app says the watershed is ungaged and stops.
- **Measured is a definition.** "Active flow gage" (the register's `flow_status`), real-time, or any record
  ever — the app names which one a figure uses and never silently switches.
- **"Not Listed" is not clean**; "not assessed" is a state; an empty layer is "none published here".
- **Grain.** Watersheds and basins do not nest; the grain notice says which records answer at the grain in
  view and which are apportioned. Basin clipping is by the published polygon, simplified for transport, and
  says so.
- **Sector rules bound here:** SR-1 freshness (gage status from the register; any USGS latest-value call shows
  time of record and time of fetch — the NWIS instantaneous-values service retires in Q1 2027, so only the OGC
  API is bound); SR-2 the not-of-record line; SR-3 every register named; SR-4 absence is never safety; SR-6
  every vintage (B118 version, SGMA prioritisation year, 303(d) cycle, register read date); SR-7 a drawn or
  loaded project site stays in the browser and is never sent to a geocoder or API; SR-8 the standards above.
  SR-5 (datums) does not bite: the app shows no elevation.
- **Read-only, local state.** The adopted watershed and the project site live in the browser and the URL,
  labelled "local — not shared"; the regional-setting extract (CSV + PDF) is the only thing that leaves. No
  write-back: there is nothing worth writing to a customer's system.
- **English only.** A Spanish-speaking audience (v1 noted it for farm-labour communities) is an out-of-scope
  finding, not built.

### 1.5 The new number — the demo story's "aha"

Read live 2026-11-17 04:45–04:47 UTC against the published B118 polygon for **Cuyama Valley (3-013, 241,730
acres)** and the 33 HUC12 watersheds it touches:

| Book | Inside the basin polygon | In the 33 HUC12s the basin touches |
|---|---|---|
| **Claims** — State Water Board points of diversion | **48** (45 active · 3 inactive) | **215** keyed to those HUC12s |
| …carrying any quantity (`diversion_rate`) | **0 of 48** | **0 of 215** |
| **Measurement** — State Water Board stream-gage register | **3**, all **inactive** | **6** ever · **1 active** (Santa Barbara Canyon Creek near Ventucopa, USGS) · 5 inactive |
| The Board's own SB 19 frame, `huc12_prop_needgage` | — | **25 of 33** HUC12s score **1** (the whole watershed needs a gage); the other 8 score 0.68–0.99 |
| **Quality** — 2026 Integrated Report reaches | **3** assessed (1 listed · 2 assessed, not listed) | — |
| **Basin book** | SGMA priority **High** (2019 prioritisation) · **critically overdrafted** (1 of 21 statewide) · GSAs **1** · DWR adjudicated-area layer **none published** · probation lists **not listed** (the two probationary basins are Tulare Lake and Tule) | — |

> **"In the Cuyama Valley basin — high priority and critically overdrafted — 48 points of diversion sit
> inside the basin and 215 in the watersheds it touches; the State publishes a quantity for none of them. Of
> the six stream gages ever installed in those watersheds, one still measures flow, and none inside the basin
> does."**

That sentence — claims counted, quantity not published, measurement switched off, at the grain a WSA needs —
is the aha. No benchmark read (§1.3) puts the three books and the §10910(f) basin facts at one grain with the
gaps named. The court adjudication is real but **not in the State's adjudicated-area layer**; the app says
"none published here" and does not fill it.

Statewide context (same read): 4,469 HUC12s in the SB 19 frame; 2,597 gages in the register — **681 active**,
1,644 inactive, 272 blank or null status; 67,673 points of diversion (the HY.04 read was 67,669).

### 1.6 The rebuild — what v1 got right, what it got wrong, what changes

**Right (kept):** the question *"how much of the answer did anyone measure?"*; the basin-descent silhouette
(three nested bands of watershed blocks, fill by share measured, hatch where claims exist and measurement does
not); the pinned grain notice; counts never volumes; the definition of "measured" as a reader's choice with the
difference printed; "Not Listed" ≠ clean; the six-partitions-don't-nest caveat; the paging guard (v1 found
silent truncation at 1,000 of 1,619 reaches); stream length, not cumulative drainage area, as the ink;
opening one level below the root so the hatch is visible; the hatch drawn with `backgroundColor`, never the
`background` shorthand.

**Wrong (fixed in v2):** the user was an agency planner with no budget line → the WSA consultancy; there was no
way in from a **project site** (the descent started at a HUC8) → draw or load a site; no **basin book** (SGMA
priority, critically overdrafted, probation, adjudication, GSA) although §10910(f) asks for exactly that; no
export a consultant can put in a chapter (CSV + a board paragraph only) → the regional-setting extract; the
claims bind was the intermittent eWRIMS host (HTML challenge answering 200) — and eWRIMS itself is now
decommissioned (replaced by the signed-in CalWATRS, §1.3) → the State Water Board's published points-of-diversion
layer on ArcGIS Online (67,673) is bound, the old host is not; the basemap was `ofm-positron` (an
OpenFreeMap alias, deny-listed) → a keyless catalog pair chosen by screenshot; old ports 8010/8041 → 8176–8178;
the server and three suites lived only in the old project → rebuilt on the house pattern with the map-controls
conformance run; the demo was the Russian River → Cuyama; v1's statewide figures (2026-08-10) are re-read, not
carried.

**Changes for the private buyer:** (1) site entry opens the descent at the containing HUCs and the B118 basin;
(2) a fourth book — the basin — answering §10910(f)(2) item by item; (3) the regional-setting extract (CSV +
PDF: counts per book per grain, every source and vintage, the grain notice, the not-of-record line). No flood
layer, no stress score, no volumes, no site tray or per-site memo.

### 1.7 Salvage

The v1 domain logic (descent, apportionment, the paging guard) and its trap list are input to §2–§8, restated
there. v1's statewide headline (37.4 % of diversions in watersheds with no active flow gage, on 60,569 PODs)
rested on the old eWRIMS host and the HUC10 join; it is **re-computed at §4 on the Board's published layer**, not
quoted.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The flood-map sibling (Flood Hazard Map Portal)** answers *which published regulatory flood maps govern a
site today*, as a screening tray of sites in six named states that leaves as a per-site memo. So this app has
no flood layer, no site tray, no per-site memo and no state chips per site: one project site at a time opens a
descent, and the export is one regional-setting extract.

**The coastal sibling (Coastal Hazard & Inundation)** answers *in what order assets go under at the producer's
sea-level-rise steps*, as a ranked list. So this app has no rank numerals, no scenario stepper and no
countdown; nothing here is ordered by severity.

**Apps in other sectors.** A farm-lending land-use ledger reads a groundwater basin as context for a parcel's
cropping change; it owns the field-by-field change ledger, and this app shows no crop or land-use change. A
nature-interface screen for corporate sites owns the TNFD "Locate" step across sensitive areas; this app does
not score water stress or sensitivity. A utility's service-line or network app owns the operator's own assets;
the water system's records stay with it. A permit-activity map for city data owns development permits; this
app takes the project as given.

**What the template forbids here:** a site tray or memo per site, rank numerals, a time player, any flood
layer, a stress score or composite, a second map pane or swipe.

**Write rule.** Answered entirely with local state (the adopted watershed, a drawn or loaded site) and an
export; no shared write is needed. The pick survives.

**Verdict:** nothing invalidates the pick; the design **extends**. Consequences for §2: (1) the first screen
needs a site entry beside the descent; (2) the basin book is a fourth book with §10910(f)(2)'s items as its
rows, each with "none published here" as a designed state; (3) gage status is the register's, and any latest
value names its time of record and time of fetch; (4) the claims bind is the Board's published layer on ArcGIS
Online; the decommissioned eWRIMS host is not bound.

---

## 2. UI design spec

`Template: open-design` — "basin-descent" (kept from v1, extended). Family: **nested navigation** — three
stacked bands of watershed blocks across the top are the way in and the way around; the map, the four books
and the HUC table all follow the block the reader adopts. Light, document-like theme by default (the product
is a chapter of a Water Supply Assessment that leaves the app as a PDF); dark is offered and §6 screenshots
both. The design is composed from the registry under the open-design charter
(`recipes/COMPONENT-MANIFEST.md` §10); the three app-local widgets it needs are declared with their fallbacks
in §2.8.

**The signature loop.** A project site enters — drawn on the map (app-local **Draw site** mode) or loaded from
a local GeoJSON file — and stays in the browser (SR-7) → the app finds, **in the browser**, the HUC12, HUC10
and HUC8 that contain the site's point and the Bulletin 118 basin that contains it → the descent opens with
the HUC8 band showing every HUC8 the basin touches, the HUC10 band the children of the containing HUC8, the
HUC12 band the children of the containing HUC10, and the containing HUC12 **adopted** → the four books
recompute for three scopes at once (*adopted watershed* · *inside the basin* · *HUC12s the basin touches*) →
the grain notice under the descent says which records answer at this grain → click any block → the whole app
adopts that watershed (map flies and filters, books and table re-scope, URL updates) → **Export regional
setting** → CSV + PDF, each opening with the not-of-record line.

**The three demo moments this must make possible.**
1. *Orient* — **Load site** → `demo-site.geojson` (a 160-acre square at New Cuyama, labelled
   **SYNTHETIC-DEMO**: drawn for the demo on real public geometry, not a real project). The descent opens:
   HUC8 band *Middle Kern-Upper Tehachapi-Grapevine · Carrizo Plain · Estrella · Cuyama* (the four HUC8s the
   basin touches), HUC10 band the six HUC10s of *Cuyama 18060007*, HUC12 band the nine HUC12s of *Upper
   Cuyama River 1806000702*, with **Branch Canyon Wash 180600070207** adopted and the site marker on it; the
   basin chip reads **Cuyama Valley · B118 3-013 · 241,730 acres** *(Corrected HY.21: as built there is no separate
   basin chip — the books' "Groundwater basin" row, *Inside the basin* column, reads exactly that line, and the
   grain notice names "Cuyama Valley (3-013)")*; the map shows the basin outline, the
   HUC12s, the points of diversion, the gages (filled = active, hollow = inactive) and the 2026 Integrated
   Report reaches.
2. *The number only this app gives* — the books' **Inside the basin** and **HUC12s the basin touches**
   columns read: claims **48** (45 active · 3 inactive) and **215**; quantity carried **0 of 48** and **0 of
   215** — *"not published by the State"*; gages **3, all inactive** and **6 ever · 1 active** (Santa Barbara
   Canyon Creek near Ventucopa, USGS 11136600); SB 19 *needs a gage* **25 of 33** HUC12s at 1.0; quality **3
   assessed** (1 listed · 2 assessed, not listed) and **5,552 NHD reaches not assessed** intersecting the basin; the
   basin book: SGMA **High** (2019 prioritisation) · **critically overdrafted** · GSA **1** (Cuyama Basin GSA)
   · adjudicated area **none published here** · probation **not listed**. The sentence under the books is the
   §1.5 sentence, computed, not typed.
3. *The export* — **Export regional setting** → `regional-setting-<date>.csv` (first row the SR-2 line) and
   `regional-setting-<date>.pdf` (every page footer the SR-2 line; the books, the grain notice, every source
   with its vintage); both are read back by the browser suite.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. Everything the user builds in it — a site list, an
> asset list, a scenario pick, notes, a shortlist — lives in the browser, is labelled "local — not shared",
> and leaves only as an export the customer's own system ingests. Customer rows are never sent to any
> third-party service: no geocoder, tile host or API receives them, and screening runs in the browser
> against public layers. Demo portfolios are real public records labelled "stand-in", or generated rows
> labelled "SYNTHETIC-DEMO" placed only on real public geometry. We do not model hydrology or hydraulics:
> every hazard or water layer names its producer, study or scenario, datum and effective date, and the app
> never interpolates, blends or extrapolates. Outside a mapped hazard is never "safe"; "not mapped", "not
> studied", "not measured" and "outside the study domain" are named states. Every figure shows its vintage,
> every truncation says "+N more", every distance is straight-line unless a flow network is named. Every
> map carries the standard map controls — the fixed top-right cluster and the full keyless basemap gallery —
> untouched. California data, English only.

**General rules restated.** Never truncate silently — every service is paged by `resultOffset` against its own
`maxRecordCount` (1,000 for the gage register, the SB 19 frame and the critically-overdrafted list; 2,000 for
the rest) and the rows received are asserted equal to `returnCountOnly`; a descent band wider than the screen
scrolls and says *"+N more"*; group-by statistics are never trusted unpaged (T6). Every figure shows its
vintage (the strip, every book row, every export row). "No data here" is a designed state — five of them
(§2.6). There is no distance figure anywhere in the app. Keyless only: the State's signed-in water-rights
platform is named in About as what holds right holders' records, never called. The "Ask the map" AI layer is
off. **English only.**

**Write rule (this app).** The site (drawn or loaded), the adopted watershed and the *measured means* choice
are **local — not shared**: held in memory and in the URL (`?huc=&def=`; the site itself is never put in the
URL), labelled so on the site chip and in the strip. The only thing that leaves is the regional-setting
extract (CSV + PDF). **There is no write-back**, optional or otherwise: nothing here is worth writing to a
customer's system.

**Seeded state.** One seeded item only: the demo site, a 160-acre square at New Cuyama, **SYNTHETIC-DEMO**
on its chip, its map label and in both exports; it is placed on real public geometry (inside B118 3-013 and
HUC12 180600070207) and never counted into any book — the books count public registers only.

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Freshness (gages)** | A gage's status is the register's `flow_status` (*Active* · *Inactive* · *status not stated* for `' '` / null), read at load and dated. A **latest value** is fetched only from the USGS OGC API `latest-continuous` collection, only for a USGS gage the reader opens, and shows **time of record** (`time`), **time of fetch**, approval status and cadence *"on demand — not polled"*; a failed fetch keeps the last good value of the session with *"last good 05:02 — retrying"* *(Corrected HY.21: as
built the retry is real — reopening that gage fetches again, one call; before HY.21 the word "retrying" had no retry
behind it)*; an empty answer reads *"No current value published for this gage as of 05:02"*. An inactive gage is shown as inactive, never as zero flow, and gets no latest-value call. The NWIS instantaneous-values service (retiring Q1 2027) is not called | Gage popup; the strip's register chip *"gage register read 2026-11-17 04:55Z"* | `register_read_at` per row; the latest value, if the reader fetched one, with `time_of_record` and `time_of_fetch` |
| **SR-2 Not of record** | *"Screening only — not a Water Supply Assessment (SB 610/221), not a water-rights determination, not a GSP / SGMA finding, not a CEQA finding."* | Persistent footer, never dismissible; repeated at the head of the books | CSV first row; PDF every page footer and the title block |
| **SR-3 Every register named** | Each count names its register and producer — State Water Board points of diversion · State Water Board stream-gage register · State Water Board SB 19 frame and flowlines · State Water Board 2026 Integrated Report · USGS Watershed Boundary Dataset · DWR Bulletin 118 · DWR SGMA 2019 prioritisation · DWR critically-overdrafted list · DWR GSAs · DWR adjudicated areas · State Water Board probation lists · USGS OGC API. The app counts features; it never sums, scores or blends two registers into one figure | A source chip on every book row and every layer row; the grain notice | `source_name`, `source_url`, `source_vintage` on every row |
| **SR-4 Absence is not safety** | *Not measured* (no active flow gage under the chosen definition), *not assessed* (no Integrated Report assessment), *not published* (the register carries no value — quantity), *none published here* (an empty layer at this place — adjudication), *status not stated* (blank gage status). "Not Listed" reads *"assessed, not listed"*. No "clean", "safe", "adequate", "sufficient" or "no impact" string anywhere | Book cells, legend, popups, grain notice | The `state` column with the same words |
| **SR-6 Every vintage** | B118 *current layer* (the service publishes no data date — *"date not stated by the service; read 2026-11-17"*); SGMA **2019** prioritisation; critically overdrafted list (DWR, as published; read date); 2026 Integrated Report **final**; points of diversion layer **edited 2026-11-17**; WBD (USGS, layer read date); SB 19 frame and flowlines (State Water Board, read date); probation lists (State Water Board, read date) | The strip; every book row | `source_vintage` + `read_at` per row; a sources block in the PDF |
| **SR-7 The site stays inside** | The site file is parsed in the browser (`FileReader`); the drawn site lives in memory. **No request carries the site's geometry or coordinates**: every layer is fetched by the map view's extent **rounded outward to a 0.25° grid**, and the containing HUCs and basin are found by point-in-polygon in the browser. No geocoder is wired (search is off). Basin-scope queries send only the **published** B118 polygon | Site chip *"your site — local, not shared"* or *"SYNTHETIC-DEMO site"*; *"Your site stays on this machine"* in the strip | Header row *"site: your file (local)"* or *"site: SYNTHETIC-DEMO, New Cuyama"*; the site's own geometry is **not** written into the CSV (its containing codes are) |
| **SR-8 Standards spoken** | Water Code §10910 (the (f)(2)(A)–(D) items are the basin book's rows), §10722.4, §10735.2, §12924; SB 610 / SB 221 (as what the app is not); SGMA + DWR Bulletin 118; CWA §303(d)/§305(b) via the 2026 Integrated Report; SB 19 (2019) gaging plan; USGS WBD / HUC; OGC API (the USGS water-data API) | About panel, each with the date read | PDF "Standards" box |
| SR-5 Datums | Does not bite: the app shows no elevation and no water quantity (none is published) | — | — |

**Sibling devices this app must not carry.** The flood-map sibling screens a tray of sites against regulatory
flood maps and exports a memo per site: here there is **one site at a time**, no tray, no per-site memo, no
state chip per site and **no flood layer of any kind**. The coastal sibling orders assets by the sea-level step
that first floods them: here **nothing is ranked or numbered**, no block is ordered by severity (bands are in
code order), no scenario stepper exists. A farm-lending ledger owns crop and land-use change; a nature screen
owns water-stress scores; a utility's network app owns the operator's assets; a permit map owns development
permits — none of those appears here. **No time player, no stress score or composite, no second map pane or
swipe.**

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header; source strip; the **descent** (three bands, ~180 px) with the **grain
notice** pinned beneath it; then the body: the **books** panel docked left (opens 440 px; 360–620 px,
resizable) and the **map** filling the rest with the standard cluster top-right inside it; the **HUC table**
docked along the bottom (opens 26 vh; 16–60 vh, resizable by its top edge); the footer carries the SR-2 line.
The Layers / Basemap drawer opens beside the cluster, one at a time, never over the books.

```
┌ HEADER: Watershed & Water Resources Portal · Site: [✎ Draw site] [⤓ Load site…] ◆ SYNTHETIC-DEMO New Cuyama (local — not shared) ·
│         Measured means ▾ [active flow gage | real-time flow gage | any gage record] · [Export regional setting ▾] · ◐ · About   ┐
├ STRIP: WBD (USGS) · gage register (State Water Board) read 04:55Z · PODs (State Water Board) edited 2026-11-17 · IR 2026 final ·  ┤
│        B118 current (no data date) · SGMA 2019 · Your site stays on this machine                                            │
├ DESCENT ───────────────────────────────────────────────────────────────────────────────────────────────────────────────── ┤
│ HUC8  │ Middle Kern-Upper Tehachapi-Grapevine 6,764 km² ░░░░░░░░░░░░░░░░ │ Carrizo Pl. │ Estrella ░░░░ │ ▓Cuyama 2,962▓ 5.0 % │
│ HUC10 │ Headwaters Cuyama R. 0.0 % ╱╱╱ │ ▓Upper Cuyama R. 3.8 %▓ │ Middle 6.9 % │ Alamo 0.0 % │ Huasna 8.6 % │ Lower 16.3 % │
│ HUC12 │ Ballinger ╱ │ Santa Barbara Cyn 9.4 % ● │ Tennison ╱ │ The Wash ╱ │ Castro │ Salisbury ╱ │ ▓Branch Canyon Wash ◆▓ ╱╱ │ … +2 │
│        width = area (WBD km²) · fill = share of stream length measured (SB 19 flowlines) · ╱ hatch = claims, no active gage │
├ GRAIN NOTICE (pinned): At HUC12 180600070207 Branch Canyon Wash — claims (State Water Board, keyed by HUC12), gages (keyed by    ┤
│ HUC12) and the SB 19 frame answer AS PUBLISHED; 303(d) reaches are matched by intersection. Nothing is apportioned at this grain. │
│ The basin does not nest: Cuyama Valley (3-013) touches 33 HUC12s, 9 HUC10s and 4 HUC8s.                                     │
├ BOOKS (440 px) ═══╦═ MAP ─────────────────────────────────────────────────────────────── ┌ map-controls ─────┐ ┤
│ Screening only —  ║                                                                      │ + − ⌂ │ ☰ ▦ ◧ ⛶  │ │
│ not a WSA …       ║   B118 basin outline (navy, dashed) · HUC12 lines (grey)            └───────────────────┘ │
│        adopted · in basin · 33 HUC12s ║  adopted HUC: accent outline + fill by share measured                 │
│ CLAIMS            ║   PODs: violet dots (hollow = inactive)                                                   │
│  PODs  9 · 48 · 215                   ║   gages: teal filled = active · hollow = inactive · grey = not stated │
│  qty   not published (0 of 48 · 0/215)║   IR 2026 reaches: red = listed · steel = assessed, not listed       │
│ MEASUREMENT       ║   ◆ site (SYNTHETIC-DEMO)                                                                 │
│  gages 0 · 3 (all inactive) · 6 (1 active)                                                  ┌ LEGEND ───────┐  │
│  needs a gage 1.0 · — · 25 of 33      ║                                                     │ class · count │  │
│ QUALITY           ║                                                                         └───────────────┘  │
│  listed · assessed-not-listed · not assessed                                                                   │
│ BASIN — §10910(f)(2)                  ║ scale ▭ (bottom-left)                                                    │
│  (A) Cuyama Valley 3-013 · 241,730 ac ║                                                                          │
│  SGMA High (2019) · (C)(i) crit. overdrafted · (C)(ii) GSA 1 · (B) adjudicated: none published here · probation: not listed │
├────────────────────╩─────────────────────────────────────────────────────────────────────────────────────────┤
│ HUC TABLE ═══ (drag) ═══ HUC12s of Upper Cuyama River · 9 rows · scope ▾ [adopted HUC10 | basin's 33 HUC12s]        │
│ huc12 · name · km² · PODs · gages ever · active · needs a gage · measured share · listed · assessed-not-listed        │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Screening only — not a Water Supply Assessment (SB 610/221), not a water-rights determination, not a GSP /   │
│ SGMA finding, not a CEQA finding. · State Water Board · DWR · USGS · OpenStreetMap contributors                        │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (site buttons and Export on row 1); strip and footer wrap and
are never hidden; **the descent survives intact** — each band scrolls horizontally inside itself and is never
re-flowed into a list (a hierarchy turned into a list is no longer a hierarchy); the grain notice stays pinned
under it; the map takes 50 vh with the cluster top-right; the books become a bottom sheet with the three scope
columns stacked as three labelled groups; the HUC table follows. Touch targets ≥ 44 px. *(Corrected HY.21: as built
the phone CSS wraps the header's right-hand group (it pushed the page to 473 px), gives ◐, the HUC-table rows and
headers 44 px, scrolls the adopted block into its band's view, and raises the map-controls cluster buttons from the
package's 32 px to 44 px by an app-level override — order and members untouched; a library gap, §7.)*

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has no nested-band navigator, no grain-notice primitive and no book-with-states panel; the
vanilla build implements the three app-locally (§2.8).

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "setting", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Watershed & Water Resources Portal" } } },
      { "kind": "widget", "widget": { "id": "draw-site", "type": "button", "props": { "label": "✎ Draw site" } } },
      { "kind": "widget", "widget": { "id": "site", "type": "upload", "props": { "title": "Load site (GeoJSON — stays on this machine)" } } },
      { "kind": "widget", "widget": { "id": "measured-means", "type": "menu", "props": { "items": [
          { "label": "Active flow gage (register flow_status)" }, { "label": "Real-time flow gage (flow_realtime)" }, { "label": "Any gage record" } ] } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export regional setting ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "strip", "type": "text", "props": { "as": "p", "content": "computed — sources + vintages (§2.0 SR-6)" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "descent", "type": "placeholder", "props": { "label": "basin-descent (§2.8 — fallback: table grouped by level)", "minHeight": 180 } } },
      { "kind": "widget", "widget": { "id": "grain", "type": "text", "props": { "as": "p", "content": "computed — grain notice (§2.6)" } } },
      { "kind": "row", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "panel", "dock": "left", "width": 440, "minWidth": 360, "maxWidth": 620, "title": "The four books", "children": [
          { "kind": "widget", "widget": { "id": "books", "type": "placeholder", "props": { "label": "basin-book (§2.8 — fallback: table with a state column)" } } } ] },
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
              "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.4" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Class · count" } } } ] } ] },
      { "kind": "panel", "dock": "bottom", "height": "26vh", "minHeight": "16vh", "maxHeight": "60vh", "title": "HUC table", "children": [
        { "kind": "widget", "widget": { "id": "huc-table", "type": "table", "props": {
            "columns": ["huc", "name", "areasqkm", "pods", "gages_ever", "gages_active", "needgage", "measured_share", "ir_listed", "ir_not_listed"], "oidField": "huc" } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Screening only — not a Water Supply Assessment (SB 610/221), not a water-rights determination, not a GSP / SGMA finding, not a CEQA finding." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A regional-setting chapter: white paper, navy for selection, tabular numerals in the books and
the table. **Three hues carry the argument and never cross:** teal = **measured** (an active gage, a gaged
stream length), violet = **claims** (points of diversion — counted, never measured), amber = **absence** (not
measured, not assessed) — absence, not danger. Red is held for a **real regulatory finding** (a §303(d)
listing). Steel = assessed, not listed. Grey = not published / none published here. **No green anywhere**
(green reads "clean", which SR-4 forbids).

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0e7490", "secondary": "#6d28d9", "success": "#3f5f7a", "info": "#1f4e79",
              "warning": "#a14a06", "danger": "#b42318", "light": "#f5f6f7", "dark": "#0e1216" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone.
**Measured 2026-11-17** (WCAG 2.x relative luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f5f6f7` | Dark | on panel `#161b20` | on bg `#0e1216` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#15202b` | 16.49 | 15.24 | `#e6ebf0` | 14.45 | 15.68 |
| `--muted` | secondary text · vintages · 'local — not shared' | `#52606d` | 6.46 | 5.97 | `#a8b3be` | 8.13 | 8.83 |
| `--accent` | selection · adopted block outline · links | `#1f4e79` | 8.66 | 8.01 | `#8ec1f0` | 9.11 | 9.88 |
| `--measured` | MEASURED — active flow gage | `#0e7490` | 5.36 | 4.95 | `#5fd0e6` | 9.62 | 10.43 |
| `--claims` | CLAIMS — points of diversion counted | `#6d28d9` | 7.10 | 6.57 | `#c4a8ff` | 8.58 | 9.31 |
| `--unmeasured` | NOT MEASURED / NOT ASSESSED (text) | `#a14a06` | 6.00 | 5.55 | `#f0b25a` | 9.26 | 10.05 |
| `--listed` | LISTED — 303(d) finding | `#b42318` | 6.57 | 6.08 | `#ff8a7a` | 7.57 | 8.21 |
| `--assessed` | assessed, not listed | `#3f5f7a` | 6.71 | 6.20 | `#a8c4dc` | 9.57 | 10.38 |
| `--notpub` | not published · none published here | `#5b5b5b` | 6.79 | 6.28 | `#bdbdbd` | 9.22 | 10.01 |
| `--apportioned` | apportioned (italic) | `#7a4f01` | 7.13 | 6.59 | `#e8c27a` | 10.26 | 11.13 |
| `--local` | local state chip | `#2f5d8a` | 6.88 | 6.36 | `#8fb8e8` | 8.41 | 9.12 |
| notice | `--fg` on `--notice-bg` | `#15202b` on `#fff4e5` | 15.18 | | `#e6ebf0` on `#2a2116` | 13.19 | |

```
descent block label (fg) on block fill composited over panel, alpha 0.28 light / 0.40 dark:
  measured 100 %: light #bcd8e0 → 11.02 · dark #133f4d → 9.48
  measured 0 % (amber fill): light #fce4bb → 13.31 · dark #6f4f18 → 6.24
  mid 50 %: light #dbdecd → 12.05 · dark #404732 → 8.08
amber #f59e0b as TEXT on white: 2.15 (fill only, never text)
WORST light 4.95 (--measured) · dark 6.24 (block measured 0 % (amber fill))
```

*(Added HY.21 — re-measured in the page by drive.mjs: every visible app text node, its colour over the stack of
backgrounds under it (each ancestor's background, the descent block's ramp fill at `--block-alpha`, opacity folded in),
painted into a 1×1 canvas. Worst in light **5.97:1** (the withheld sentence, `--muted` on `--bg`); next 6.00 (a "not
measured" cell, `--unmeasured` on white). Worst in dark **6.24:1** (a descent label on the amber fill). The greyed
no-site blocks measure 6.46 / 8.13, and the cost line 6.46 / 8.13. `--measured` is never used as text on `--bg` in the
as-built page, so the 4.95 token pair below does not occur on screen. The hatch strokes over the block labels are not
in the measurement.)*

**Worst case: light 4.95:1 (`--measured` on the app background) · dark 6.24:1 (a descent label on the amber fill)** — every pair clears 4.5:1 in both modes. **Amber
needs two values** (a v1 finding that still holds): `#f59e0b` is right as a **fill** and is **2.15:1** as text
on white, so `--unmeasured-fill: #f59e0b` carries every map fill and descent fill, and `--unmeasured:
#a14a06` carries every text use. The block labels of the descent sit on fills composited at alpha 0.28 (light)
/ 0.40 (dark) over the panel and stay ≥ 6.24:1 (the table's last lines above). The build re-measures in the
browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** Descent and adopted-HUC fill: a two-stop ramp from
`#f59e0b` (0 % of stream length measured) to `#0e7490` (100 %), at alpha 0.28 / 0.40; **hatch** (45°, 1.5 px,
`#6d28d9`) where the HUC has ≥ 1 point of diversion and **no active flow gage** under the chosen definition —
drawn with `backgroundColor` + `backgroundImage`, never the `background` shorthand (a v1 trap: the shorthand
wipes the fill). B118 basin: no fill, 2 px dashed `#1f4e79`. HUC12 lines: 0.6 px `#7a8794`. Points of
diversion: `esriSMSCircle` r 3 px `#6d28d9`, inactive hollow (never `esriSMSPath`). Gages: `esriSMSCircle` r
5 px, active filled `#0e7490`, inactive hollow `#0e7490` 1.5 px, status not stated hollow `#5b5b5b`. 2026 IR
reaches: listed 2 px `#b42318`, assessed-not-listed 1.5 px `#3f5f7a`. Site: `esriSMSDiamond` 9 px `#1f4e79`
with white halo; a polygon site 2 px `#1f4e79` outline, no fill. Halos `#ffffff` light / `#0e1216` dark.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-hydro", "usgs-topo", "usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "both" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-17), **vendored** into `app/map-controls/` from `strata/` with `node packages/map-controls/scripts/vendor.mjs <app>`; `node packages/map-controls/scripts/check-drift.mjs <app>` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. **Home** fits the adopted watershed. The books dock left and the HUC table docks below; neither covers the cluster; the drawer opens beside the cluster (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged, 33 entries). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-hydro` — the stream network the gages sit on (public domain); `usgs-topo` — a watershed *is* a shape in the topography (public domain); `usgs-imagery-topo` — the irrigated valley floor where the claims are (public domain) |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the content is low-alpha watershed fills and small dots that a colourful street basemap drowns; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** v1 shipped `ofm-positron`, an OpenFreeMap alias; it is dropped. No request to an OpenFreeMap host may appear in the network log (§6) |
| Tools | **None.** **search — off**: a consultant would type the client's project address, and a geocoder must never receive it (SR-7). **draw — off**: the package's draw tool downloads a sketch but hands no geometry to the app, so it cannot become the site; the app-local **Draw site** mode does (a library gap, §7). **measure — off**: nothing in the question is a distance. **locate — off**: nobody is located. **print — off**: the regional-setting PDF is the print product |
| Scale bar | **On, both units** — the chapter cites square miles and acres while WBD publishes km²; the scale bar lands in the PDF's map snapshot |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → drawer), then the app's steps: leave **Draw site** mode (discarding an unfinished ring) → close the Export menu → close **About** → release a legend isolate → release the HUC-table row → step the descent **up one level** (HUC12 → HUC10 → HUC8). Esc never removes the site |
| Layers | One `LayerDescriptor` per layer, top first — `flash`, `site`, `gages`, `pods`, `ir-2026-reaches`, `adopted-huc`, `b118-basin`, `wbd-huc12`, `wbd-huc10`, `wbd-huc8`, `gsa` (off by default), `adjudicated` (off; empty here — its row says so) *(Corrected HY.21: the layer reads the view, and the Cuyama view
holds one adjudicated-area polygon away from the basin, so its row says "1 feature drawn"; "none published here" is
the basin book's word for the basin, asserted in drive.mjs B4/B13)* — each with `about` (what · producer · vintage · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "site"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 10, scale: { units: "both" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 16)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `draw-site` | `buttonClick` → map clicks → `sketchComplete` | `descent`, `books`, `map`, `grain` | locate site (app-local) | `{ inBrowser: true }` | Crosshair; clicks place a ring, double-click closes it; the descent opens at the containing HUCs and the basin chip fills | app-local (the package draw tool exposes no geometry) |
| 2 | `site` (upload) | `recordsChange` | `descent`, `books`, `map`, `grain` | locate site (app-local) | first feature; points or polygons | Same as 1; a file with no geometry reads *"0 features with geometry — nothing placed"* | `upload` publishes an output |
| 3 | `descent` | `categorySelect` | `map` | `filter` + `zoomTo` | `{ field: "huc", prefix: true }` | The map flies to the block and outlines it; other HUCs dim | `filter`, `zoomTo` dispatchers ship |
| 4 | `descent` | `categorySelect` | `books` | recompute (app-local) | `{ scope: "adopted" }` | The *adopted watershed* column recomputes; the two basin columns hold | app-local |
| 5 | `descent` | `categorySelect` | `grain` | `message` | `{ template: "grain" }` | The grain notice rewrites for the new level | `message` dispatcher ships |
| 6 | `descent` | `categorySelect` | `huc-table` | `filter` | `{ field: "huc", prefix: true }` | The table re-scopes to the adopted block's children and re-titles | `filter` dispatcher ships |
| 7 | `descent` | `categorySelect` | — | `setUrlParam` | `{ key: "huc" }` | `?huc=180600070207` — the link reopens the reading (without the site) *(Corrected HY.20: as built, the link reopens the descent with the HUC's HUC8 alone, the books' adopted column and the HUC table; the basin columns read "Basin columns need a site — a link carries only ?huc=&def=, never the site (SR-7)" — the basin is found from a site's point, and a HUC12 can touch several basins, so it is not derived from the HUC)* | `setUrlParam` ships |
| 8 | `huc-table` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "wbd-huc12", key: "huc" }` | The map frames and flashes the HUC; a second click releases | `AttributeTablePanel` emits `source:"table"` |
| 9 | `huc-table` | `rowSelect` (double) | `descent` | adopt (app-local) | `{ key: "huc" }` | Double-click descends into that HUC — the same as clicking its block | app-local |
| 10 | `map` | `featureSelect` on `wbd-huc12`/`10`/`8` | `descent` | adopt (app-local) | `{ key: "huc" }` | A click on a watershed on the map adopts it — the second way in | the map is a bus sink; app-local |
| 11 | `map` | `featureSelect` on `gages` | popup | latest value (app-local) | `{ api: "ogc-latest-continuous", only: "Active+USGS" }` | The popup shows status, operator, and for an active USGS gage the latest value with time of record and time of fetch (SR-1) | app-local |
| 12 | `measured-means` | `filterChange` | `descent`, `books`, `huc-table`, `grain` | recompute (app-local) | `{ def: "active" \| "realtime" \| "ever" }` | Hatches and counts move; a line prints the cost: *"statewide this moves PODs in unmeasured HUC10s from 39.4 % to 12.4 %"* | `filterChange` ships; recompute app-local |
| 13 | `books` | `rowSelect` | `map` | `flash` + `showHide` | `{ layerId: <the row's layer>, scope }` | Clicking *"3 gages inside the basin, all inactive"* flashes those three hollow dots | `flash`, `showHide` ship |
| 14 | `legend` | `categorySelect` | `map` | `showHide` (isolate) | `{ field: "class" }` | Isolating a class (e.g. *claims, no active gage*) hides the others; a hint says isolating **does not** change the reading | `legend` interactive ships |
| 15 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "regional-setting", formats: ["csv", "pdf"] }` | Two files download; the status line names them | `export` has no regional-setting dispatcher; app-local |
| 16 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (§6c) |

**Keyboard.** `←`/`→` move along a band · `↑`/`↓` move between bands · `Enter` adopts · `D` enters Draw site ·
`M` cycles *measured means* · `E` opens Export · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per
press (§2.4). **Deep link:** `?huc=&def=` round-trips; the site is never in the URL.

### 2.6 The descent, the books, the grain notice and the designed states

**The descent.** Three bands, each a row of blocks **in HUC-code order** (never by value):
- **HUC8 band** — every HUC8 the site's B118 basin touches (Cuyama Valley → 4); with no basin under the site,
  the containing HUC8 alone.
- **HUC10 band** — the children of the adopted (or containing) HUC8 (Cuyama 18060007 → 6).
- **HUC12 band** — the children of the adopted (or containing) HUC10 (Upper Cuyama River 1806000702 → 9).

Block **width ∝ WBD `areasqkm`** within its band (minimum 44 px; a band wider than the viewport scrolls and
says *"+N more"*). **Fill = share of stream length measured**: Σ `length_km` of SB 19 flowlines with
`gagegap_status` in (`well-gaged`, `almost well-gaged`) ÷ Σ `length_km` of all flowlines in the HUC,
**stream order 9 excluded** (Delta / estuarine channel, v1 trap — none in Cuyama). The ink is stream length,
not cumulative drainage area (v1's correction: drainage area double-counts every downstream reach). **Hatch**
where the HUC has ≥ 1 point of diversion and no gage meeting the chosen definition. Each block's label:
name, code, the share as a percent, the POD count. Cuyama values (§4.6): HUC8 18060007 **5.0 %**; HUC10s
0.0 · **3.8** · 6.9 · 0.0 · 8.6 · 16.3 %; HUC12s of Upper Cuyama River 0.0 · 9.4 · 0.9 · 0.0 · 0.0 · 0.0 ·
**0.0** (Branch Canyon Wash) · 3.8 · 13.0 %.

**Two definitions of "measured" are on screen and never merged.** The **ink** is the SB 19 flowline analysis
(State Water Board, a 2022 analysis of which reaches a gage measures). The **counts and the hatch** use the
gage register's `flow_status` (or `flow_realtime`, or any record) as the reader chooses. They disagree by
design — HUC10 *Lower Cuyama River* shows 16.3 % of stream length "well-gaged" in the SB 19 analysis while
the register keys three gages to it today, one active (11136800, Cuyama R below Buckhorn Cyn, in HUC12
180600070605 — not one of the basin's 33) and two inactive — and the legend says which is which (T12).
*(Corrected HY.19: §2.6 first said every register gage there was inactive; the register read 2026-11-17 says
otherwise.)*

**The books — four, each with three scope columns.** *Adopted watershed* (the adopted block) · *Inside the
basin* (point-in-polygon or intersection against the published B118 polygon) · *HUC12s the basin touches*
(the HUC12 codes that intersect the basin; counts keyed by the register's own HUC12 field). Every cell carries
its state (§1.0) and a source chip.

| Book | Row | Cell text (Cuyama, basin columns) | State words used |
|---|---|---|---|
| Claims | Points of diversion | **48** (45 active · 3 inactive) · **215** | Counted |
| Claims | Quantity of water claimed | **Not published by the State** (0 of 48 carry a rate) · (0 of 215) | Not published — never "0 AF" |
| Measurement | Stream gages | **3 — all inactive** · **6 ever · 1 active** | Counted · Not measured |
| Measurement | SB 19 *needs a gage* (`huc12_prop_needgage`) | — · **25 of 33 at 1.0**; the other 8 at 0.68–0.99 | Counted (the Board's own frame) |
| Measurement | Stream length measured (SB 19 flowlines) | — · per HUC12 in the table (a sum of published lengths at every level) | Counted |
| Quality | 2026 Integrated Report reaches | **3 assessed** — 1 listed (Cuyama River above Twitchell Reservoir) · 2 assessed, not listed | Counted · "assessed, not listed" |
| Quality | Reaches never assessed (NHD) | **5,552** intersecting the basin (count only) | Not assessed |
| Basin — (f)(2)(A) | Groundwater basin | **Cuyama Valley · 3-013 · 241,730 acres** (B118, current layer) | Counted |
| Basin — §10722.4 | SGMA priority | **High** (2019 prioritisation) | Counted |
| Basin — (f)(2)(B) | Adjudicated area | **None published here** — DWR's adjudicated-area layer has no polygon at this basin; a court case is not an adjudicated area until DWR publishes one | None published here |
| Basin — (f)(2)(C)(i) | Critically overdrafted (§12924) | **Yes** — on DWR's list of 21 | Counted |
| Basin — (f)(2)(C)(ii) | GSA / plan | **1 GSA** — Cuyama Basin GSA (plan id 32, posted 06/12/2017) | Counted |
| Basin — §10735.2 | Probation | **Not listed** — the State Water Board lists Tulare Lake (5-022.12) and Tule (5-022.13) as probationary and Pleasant Valley (5-022.10) as subject to probation | Counted |
| Basin — (f)(2)(D) | Overdraft, low / very-low basin | *Does not apply — the basin is High priority* | — |
| Basin — (f)(3)–(5) | Amounts pumped, projected, sufficiency | **Not published by the State — out of scope** | Not published |

Under the books, computed from the cells: *"In the Cuyama Valley basin — high priority and critically
overdrafted — 48 points of diversion sit inside the basin and 215 in the watersheds it touches; the State
publishes a quantity for none of them. Of the six stream gages ever installed in those watersheds, one still
measures flow, and none inside the basin does."* With no basin under the site the sentence reads *"This site
is outside every Bulletin 118 basin — no basin book."*

**The grain notice** (pinned; one sentence per level, computed):
- **HUC8 / HUC10 / HUC12** — *"At <level> <code> <name>: claims (keyed by the Board to HUC12/10/8), gages
  (keyed in the register) and the SB 19 frame answer as published; 303(d) reaches are matched by
  intersection."*
- **Above HUC12** it adds: *"The SB 19 'needs a gage' score is published per HUC12; at this level it is an
  area-weighted mean — apportioned, shown in italic, never a count."*
- **Always**: *"The basin does not nest: <basin> touches <n12> HUC12s, <n10> HUC10s and <n8> HUC8s — counts
  'in the HUC12s the basin touches' include ground outside the basin."* and *"Basin counts use the published
  B118 polygon simplified to 0.002° (≈ 200 m) for transport."*

v1 apportioned claim counts below HUC10 because its register was HUC10-only; the Board's layer keys every
point of diversion to a HUC12 (§4.3), so **nothing is apportioned** at any level except the SB 19 score — and
the notice says so instead of carrying a dead caveat.

**The HUC table.** One row per HUC in scope (*adopted's children* or *the basin's 33 HUC12s*): code, name,
km², PODs, gages ever, active, needs a gage, measured share, listed, assessed-not-listed. Sort by any column
the reader clicks; default **code order**. Rows with PODs and no active gage carry the amber left rule; italic
where the value is apportioned. Title always carries the total (*"33 rows"*); never capped.

**Designed states.**
- **No site yet** — the descent shows the four Cuyama HUC8s greyed with *"Draw a site or load one — or
  open the demo site (SYNTHETIC-DEMO)"*; books empty with the same line; no figure is shown without a scope.
  *(Corrected HY.20: as built it greys the HUC8s of the opening view — seven in the Cuyama grid, names and codes
  only. Which four the basin touches is known only once a site has found the basin.)*
- **Site outside California / outside every HUC in view** — *"No WBD watershed contains this point in the
  layers fetched — check the file's coordinates (EPSG:4326, lon/lat)."*
- **Site outside every B118 basin** — the basin book reads *"Outside every Bulletin 118 basin (DWR, current
  layer)"*; the basin columns are absent, not zero.
- **Not measured** — *"No active flow gage in this watershed — not measured"*, never "no flow".
- **Not published** — *"Quantity of water claimed: not published by the State (0 of N carry a rate)"*.
- **None published here** — adjudication (above); a GSA layer miss reads *"No GSA polygon published here"*.
- **Status not stated** — a gage whose `flow_status` is blank: *"status not stated in the register"*, counted
  separately, never as active or inactive.
- **Loading** — *"Reading 7 registers…"* with a determinate count; a book cell whose register is still
  loading shows *"pending"*, never 0. *(Corrected HY.20: the as-built counts are "Reading 9 registers for the view…
  k of 9" and "Reading registers for the basin… k of 19" — readBasin makes 19 register reads.)*
- **A register failed** — the cell reads *"<register> unavailable at 05:02 — not counted"* *(Corrected HY.21: as built
  "…unavailable at 05:02Z — not counted" — UTC, marked, like the strip; a read keyed to the basin's HUC12s names its
  register too, never its internal key — the browser suite found "pods12 unavailable")*; the sentence
  under the books is withheld (*"withheld — one register did not answer"*) rather than computed from a gap.
- **Latest value (SR-1)** — fetched / last good / empty as §2.0.
- **Phone** — as §2.1.

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Descent (app-local `basin-descent`) | **The signature** — navigation, ink, hatch |
| Grain notice (app-local `grain-notice`) | Pinned under the descent; rewritten on every adopt |
| Books (app-local `basin-book`) | The four books × three scopes, states and source chips |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive, with counts) | Classes with live counts; isolate does not change the reading |
| `upload` | Load site (GeoJSON) — browser only (SR-7) |
| `button` + `menu` | Draw site · Export ▾ · *measured means* |
| `table` | The HUC table |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Books (left, 360–620 px) · HUC table (bottom, 16–60 vh) |
| `text` | Strip, grain notice (fallback), footer, the computed sentence, About |
| `filter` · `zoomTo` · `flash` · `showHide` · `message` · `setUrlParam` | Connections 3–8, 13, 14 |
| Processing (point-in-polygon, intersection, roll-up) | In `basin.mjs`, in the browser — no server, no engine |
| Live value (USGS OGC API) | One call per opened active USGS gage — SR-1 |
| Export / report | Regional-setting CSV + PDF (§5.7) |
| `kpi` / `gauge` | Not used — a gauge implies a target; the books are labelled counts with states |
| `stacked-bar` / `chart` | Not used — the books' numbers are few and each carries a state a bar would hide |
| `carto` / `query` / `filter` builder / `date-filter` | Not used — a free-form builder lets a user author a "water available" definition the app cannot defend; the three named definitions are the whole choice set |
| `search` · `draw` (package) · `measure` · `locate` · `print` | Off (§2.4) |
| `timeslider` / time player | **Never** — a sibling-category device; the registers are dated, not a series |
| `swipe` / second map | **Never** — forbidden by the template |
| Rank numerals / severity sort / score / composite / `weighted-overlay` | **Never** — a stress score is the invented number this app refuses |
| `routing` / `near-me` / drive time | Not used — a watershed is fixed by topography |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used — no write-back (§2.0) |
| Arcade | Not used — every renderer reads a field the domain module computes |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`basin-descent`** — nested bands of blocks, width ∝ a magnitude, fill ∝ a ratio, hatch by a boolean, click
   to adopt and descend; emits `categorySelect` `{ field: "huc", value }`; honours `filter` (dims), `flash`.
   Props `{ levels: ["huc8","huc10","huc12"], rows, widthField, fillField, hatchField, adopted }`.
   `dataSource`: the domain's HUC rows. **Fallback:** `table` grouped by level whose `rowSelect` carries the
   identical payload — the signature loop survives unchanged (ship it on day one).
2. **`grain-notice`** — a bound sentence stating, for the current scope, which of N sources answer at this
   grain, which are matched by geometry and which are apportioned. Props `{ sources: [{ name, grain, method }],
   level }`; honours `message`. **Fallback:** `text` with the computed string.
3. **`basin-book`** — a key/value table whose every cell carries a state word and a source chip, three scope
   columns, a row click that emits `rowSelect` with the row's layer and scope. **Fallback:** `table` with a
   text `state` column (loses the chip colour, keeps the words).

## 3. Data sources

Sixteen bound layers and one on-demand API, all keyless. Every layer answered `Origin: http://localhost:8176`
with CORS on 2026-11-17 (§4) — the State Water Board portal server and DWR reflect the Origin, ArcGIS Online,
WBD and the USGS API answer `*` — so `server.mjs` proxies nothing. "OID" is what each service declares, read
from `returnIdsOnly`, never assumed. Every query asks `outSR=4326`; services are paged by `resultOffset`
against their own `maxRecordCount`.

| # | Role (layer id) | Authority | URL | Fields bound | OID | Vintage · cadence | Empty state | Traps |
|---|---|---|---|---|---|---|---|---|
| W8 | **HUC8** (`wbd-huc8`) | USGS Watershed Boundary Dataset | `https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer/4` | `huc8` `name` `areasqkm` | `objectid` (layer JSON: none) | WBD as served; read date | — (California is fully covered) | T5 T7 |
| W10 | **HUC10** (`wbd-huc10`) | as W8 | `…/wbd/MapServer/5` | `huc10` `name` `areasqkm` | `objectid` (layer JSON: none) | as W8 | — | T5 T7 |
| W12 | **HUC12** (`wbd-huc12`) | as W8 | `…/wbd/MapServer/6` | `huc12` `name` `areasqkm` | `objectid` (layer JSON: none) | as W8 | "No WBD watershed contains this point…" | T5 T7 T8 |
| C | **Claims — points of diversion** (`pods`) | State Water Board, published on ArcGIS Online | `https://services.arcgis.com/Wvy1i2QPQwOxNumH/arcgis/rest/services/point_of_diversion/FeatureServer/0` | `data_management_status` `huc8_id` `huc10_id` `huc12_id` `diversion_rate` `name` | `objectid` | edited 2026-11-17 (daily edits observed); read date | 0 → "No point of diversion published here" | T1 T2 T6 T7 |
| G | **Gage register** (`gages`) | State Water Board, California Stream Gages (SB 19) | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/California_Stream_Gages_(View1)/FeatureServer/0` | `siteid` `sitename` `operator` `flow_status` `flow_realtime` `huc8` `huc10` `huc12` | `objectid` | no edit date published; read date | 0 → "No gage in this watershed — not measured" | T3 T6 T7 T12 |
| F | **SB 19 frame per HUC12** (table rows) | State Water Board, Stream Gage Prioritization by HUC12 | `…/Hosted/Stream_Gage_Prioritization_Analysis_by_HUC12_Watershed_(View_2)/FeatureServer/0` | `huc12` `huc12_name` `huc10` `huc12_prop_needgage` `tier` | `objectid` | SB 19 analysis; read date | a HUC12 not in the frame → "not in the SB 19 frame" | T6 T7 |
| L | **SB 19 flowlines** (descent ink) | State Water Board, gage-gap flowlines | `…/Hosted/gagegap_flowlines_sb19_(View)/FeatureServer/0` | `gagegap_status` `length_km` `streamorder` `huc12` | `objectid` | SB 19 analysis; read date | no flowline in a HUC → share "not computed" | T6 T12 |
| Q | **2026 Integrated Report — rivers & streams** (`ir-2026-reaches`) | State Water Board, CWA §303(d)/§305(b), **final 2026** | `…/Hosted/Final_2026_Rivers_and_Streams/FeatureServer/0` | `wbname` `wbid` `listingstatus` `integrated_report_category` | `objectid` | 2026 cycle, final | 0 → "No assessed reach here — not assessed" | T9 |
| N | **NHD reaches not assessed** (count only) | State Water Board | `…/Hosted/NHD_Not_Assessed/FeatureServer/0` | count only (`returnCountOnly` with geometry) | `fid` | as Q | — | T9 |
| B1 | **B118 basins** (`b118-basin`) | DWR, Bulletin 118 (current layer) | `https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_B118_CA_GroundwaterBasins/FeatureServer/0` | `Basin_Subbasin_Number` `Basin_Subbasin_Name` `Area_Acres` `Date_Data_Applies_To` | `OBJECTID` | "date not stated by the service"; read date | "Outside every Bulletin 118 basin" | T8 T14 |
| B2 | **SGMA 2019 prioritisation** (basin book) | DWR | `https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_B118_SGMA_2019_Basin_Prioritization/MapServer/1` | `atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Basin_Subbasin_Number` · `…Priority` | `atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.OBJECTID` (layer JSON: none) | 2019 prioritisation | basin not in the table → "priority not published" | T4 |
| B3 | **Critically overdrafted** (basin book) | DWR (§12924) | `…/Geoscientific/i08_CriticallyOverdraftedBasins/FeatureServer/0` | `Basin_Subbasin_Number` `critical_flag` | `OBJECTID` | as published; read date | not on the list → "Not on DWR's critically-overdrafted list" | — |
| B4 | **GSAs** (`gsa`, basin book) | DWR, Sustainable Groundwater Management Office | `https://gis.water.ca.gov/arcgis/rest/services/Boundaries/i03_Groundwater_Sustainability_Agencies/FeatureServer/0` | `GSA_Name` `GSP_ID` `Posted_DT` `Basin_Subbasin_Number` (contact fields never requested) | `OBJECTID` | as published | "No GSA polygon published here" | — |
| B5 | **Adjudicated areas** (`adjudicated`, basin book) | DWR | `…/Boundaries/i03_Adjudicated_Areas/FeatureServer/0` | `NAME` `WATERMASTER` | `OBJECTID_1` | as published | **"None published here"** (Cuyama) | T10 |
| B6 | **Probationary basins** (basin book) | State Water Board (§10735.2) | `…/Hosted/Probationary_Basins/FeatureServer/0` | `basin_subb` `basin_su_1` `probation` `prob_date` | `objectid` | as published; read date | "Not listed" | T14 |
| B7 | **Basins subject to probation** (basin book) | State Water Board | `…/Hosted/Basins_Subject_to_Probation/FeatureServer/0` | as B6 | `objectid` | as B6 | "Not listed" | T14 |
| U | **USGS latest value** (gage popup) | USGS Water Data OGC API, `latest-continuous` | `https://api.waterdata.usgs.gov/ogcapi/v0/collections/latest-continuous/items?monitoring_location_id=USGS-<siteid>&f=json` | `monitoring_location_id` `parameter_code` `time` `value` `unit_of_measure` `approval_status` | — (feature ids) | live; on demand, not polled | "No current value published for this gage as of …" | T11 |

**Proprietary lane (the customer's own).** None required. The project site is drawn or loaded locally and
never leaves the browser (SR-7).

**Not bound, and why.** **eWRIMS** — decommissioned by the State Water Board; its successor is a signed-in
platform for right holders' records (named in About, never called). **The old `gispublic…/arcgis/…/Water_Rights/
Points_of_Diversion` layer** — still answers today, a frozen copy (63,990 features, 39 fields, no quantity, no
edit date) of the decommissioned system; binding it would cite a register its owner retired (T1). **The
Board's HUC10 `DensityOfDiversions` aggregate** (v1's fallback) — superseded by per-point HUC12 keys. **USGS
NWIS instantaneous values** — retiring Q1 2027; the OGC API replaces it. **Integrated Report lakes &
reservoirs** — not part of this release's quality book (a §7 lead). **Fully Appropriated Stream Systems and
Basin Plan beneficial uses** (v1 overlays) — dropped: neither answers a §10910(f) item, and the first has no
OID field. **State open-data portals** (`data.ca.gov`, `data.cnra.ca.gov`) — refused non-browser clients in
v1; nothing here needs them.

## 4. Verify — commands and literal responses

Probed **2026-11-17 04:54–05:02 UTC** by Python 3.12 `urllib` (`python -I`) with `Origin:
http://localhost:8176` and `User-Agent: strata-hy18-probe`. For each layer: `?f=json` (name, `objectIdField`,
the field typed `esriFieldTypeOID`, `maxRecordCount`, `editingInfo.lastEditDate`), an `OPTIONS` preflight,
`returnCountOnly`, `returnIdsOnly`; then group-by statistics, the Cuyama scope (the published B118 polygon,
`maxAllowableOffset=0.002`, posted as an `esriGeometryPolygon` with `inSR=4326`), the USGS API, and the
statewide headline paged in full. Queries are POSTed (form-encoded) so the 515-vertex basin polygon fits.

### 4.1 Identity, OID, count and CORS — every bound layer

```
### WBD HUC8 (layer 4)  2026-11-17T04:54:57Z
URL https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer/4
name '8-digit HU  (Subbasin)' · HTTP 200 · 0.9s · ACAO * · objectIdField None · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'U.S. Geological Survey'
preflight 200 *
where 1=1 → count 2456
returnIdsOnly objectIdFieldName objectid · ids 2456
### WBD HUC10 (layer 5)  2026-11-17T04:55:00Z
URL https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer/5
name '10-digit HU (Watershed)' · HTTP 200 · 0.6s · ACAO * · objectIdField None · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'U.S. Geological Survey'
preflight 200 *
where 1=1 → count 18911
returnIdsOnly objectIdFieldName objectid · ids 18911
### WBD HUC12 (layer 6)  2026-11-17T04:55:03Z
URL https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer/6
name '12-digit HU (Subwatershed)' · HTTP 200 · 0.5s · ACAO * · objectIdField None · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'U.S. Geological Survey'
preflight 200 *
where 1=1 → count 103068
returnIdsOnly objectIdFieldName objectid · ids 103068
### SWRCB stream gages  2026-11-17T04:55:05Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/California_Stream_Gages_(View1)/FeatureServer/0
name 'StreamGages_v3c' · HTTP 200 · 1.2s · ACAO http://localhost:8176 · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 1000 · geometryType esriGeometryPoint · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 2597
returnIdsOnly objectIdFieldName objectid · ids 2597
### SWRCB SB 19 frame per HUC12  2026-11-17T04:55:10Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Stream_Gage_Prioritization_Analysis_by_HUC12_Watershed_(View_2)/FeatureServer/0
name 'PUBLIC_HUC12_multibenefit' · HTTP 200 · 1.2s · ACAO http://localhost:8176 · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 1000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 4469
returnIdsOnly objectIdFieldName objectid · ids 4469
### SB 19 gage-gap flowlines 2026-11-17T05:00:04Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/gagegap_flowlines_sb19_(View)/FeatureServer/0
name 'gagegap_flowlines_sb19' · ACAO http://localhost:8176 · objectIdField objectid · maxRecordCount 1000
fields {'comid': 'String', 'gnis_name': 'String', 'gagegap_status': 'String', 'length_km': 'Double', 'drainage_area_sqkm': 'Double', 'streamorder': 'SmallInteger', 'huc12': 'String'}
count 139837
statewide by gagegap_status [('almost well-gaged', 1486, 2612), ('inactive gage', 5400, 8934), ('never gaged', 124928, 239521), ('well-gaged', 8023, 11192)]
HUC8 18060007 (Cuyama) by gagegap_status [('inactive gage', 47, 63.4), ('never gaged', 1463, 2833.7), ('well-gaged', 137, 152.1)]
### SWRCB points of diversion (AGOL)  2026-11-17T04:55:14Z
URL https://services.arcgis.com/Wvy1i2QPQwOxNumH/arcgis/rest/services/point_of_diversion/FeatureServer/0
name 'Point of Diversion' · HTTP 200 · 0.8s · ACAO * · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPoint · lastEditDate 2026-11-17 · copyright ''
preflight 200 *
where 1=1 → count 67673
returnIdsOnly objectIdFieldName objectid · ids 67673
### SWRCB 2026 IR rivers & streams  2026-11-17T04:55:18Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Final_2026_Rivers_and_Streams/FeatureServer/0
name 'GeoWQA_Rivers_an_SpatialJoin3' · HTTP 200 · 1.1s · ACAO http://localhost:8176 · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolyline · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 4170
returnIdsOnly objectIdFieldName objectid · ids 4170
### SWRCB NHD not assessed  2026-11-17T04:55:22Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/NHD_Not_Assessed/FeatureServer/0
name 'Not_Assessed_NHD' · HTTP 200 · 0.9s · ACAO http://localhost:8176 · objectIdField fid · OID-typed field ['fid'] · maxRecordCount 2000 · geometryType esriGeometryPolyline · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 1603153
returnIdsOnly objectIdFieldName fid · ids 1603153
### DWR B118 basins  2026-11-17T04:55:32Z
URL https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_B118_CA_GroundwaterBasins/FeatureServer/0
name 'i08_B118_CA_GroundwaterBasins' · HTTP 200 · 0.8s · ACAO http://localhost:8176 · objectIdField OBJECTID · OID-typed field ['OBJECTID'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 515
returnIdsOnly objectIdFieldName OBJECTID · ids 515
### DWR SGMA 2019 prioritisation  2026-11-17T04:56:01Z
URL https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_B118_SGMA_2019_Basin_Prioritization/MapServer/1
name 'i08_B118_SGMA_2019_Basin_Prioritization' · HTTP 200 · 0.9s · ACAO http://localhost:8176 · objectIdField None · OID-typed field ['atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.OBJECTID'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'California Department of Water Resources'
preflight 200 http://localhost:8176
where 1=1 → count 515
returnIdsOnly objectIdFieldName atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.OBJECTID · ids 515
### DWR critically overdrafted  2026-11-17T04:56:18Z
URL https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_CriticallyOverdraftedBasins/FeatureServer/0
name 'i08_CriticallyOverdraftedBasins' · HTTP 200 · 0.7s · ACAO http://localhost:8176 · objectIdField OBJECTID · OID-typed field ['OBJECTID'] · maxRecordCount 1000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'California Department of Water Resources'
preflight 200 http://localhost:8176
where 1=1 → count 21
returnIdsOnly objectIdFieldName OBJECTID · ids 21
### DWR GSAs  2026-11-17T04:56:21Z
URL https://gis.water.ca.gov/arcgis/rest/services/Boundaries/i03_Groundwater_Sustainability_Agencies/FeatureServer/0
name 'i03_Groundwater_Sustainability_Agencies' · HTTP 200 · 0.8s · ACAO http://localhost:8176 · objectIdField OBJECTID · OID-typed field ['OBJECTID'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'Department of Water Resources - Sustainable Groundwater Management Office'
preflight 200 http://localhost:8176
where 1=1 → count 354
returnIdsOnly objectIdFieldName OBJECTID · ids 354
### DWR adjudicated areas  2026-11-17T04:56:40Z
URL https://gis.water.ca.gov/arcgis/rest/services/Boundaries/i03_Adjudicated_Areas/FeatureServer/0
name 'i03_Adjudicated_Areas' · HTTP 200 · 1.7s · ACAO http://localhost:8176 · objectIdField OBJECTID_1 · OID-typed field ['OBJECTID_1'] · maxRecordCount 1000 · geometryType esriGeometryPolygon · lastEditDate None · copyright 'California Department of Water Resources, Watermasters of adjudicated areas in g'
preflight 200 http://localhost:8176
where 1=1 → count 47
returnIdsOnly objectIdFieldName OBJECTID_1 · ids 47
### SWRCB probationary basins  2026-11-17T04:57:09Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Probationary_Basins/FeatureServer/0
name 'FindExistingLocationsOutput' · HTTP 200 · 1.2s · ACAO http://localhost:8176 · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 2
returnIdsOnly objectIdFieldName objectid · ids 2
### SWRCB basins subject to probation  2026-11-17T04:57:14Z
URL https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Basins_Subject_to_Probation/FeatureServer/0
name 'FindExistingLocationsOutput' · HTTP 200 · 1.1s · ACAO http://localhost:8176 · objectIdField objectid · OID-typed field ['objectid'] · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
preflight 200 http://localhost:8176
where 1=1 → count 1
returnIdsOnly objectIdFieldName objectid · ids 1
```

**T4** The SGMA layer is a **join**: its layer JSON declares **no** `objectIdField`; the OID is the qualified
`atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.OBJECTID` (read from `returnIdsOnly`), and every field is
qualified — a `where Basin_Subbasin_Number='3-013'` fails; use
`atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Basin_Subbasin_Number`. **T5** The WBD MapServer layers
also declare `objectIdField` **null** (the OID-typed field is `objectid`), and HUC12 is **national — 103,068
rows**: never page it; query by the view's grid-rounded envelope. **T13** CORS differs by host — the State
Water Board portal server and DWR **reflect** the Origin, ArcGIS Online and WBD answer `*`; all pass a
preflight. **T14** Both probation layers are named `FindExistingLocationsOutput` — identify them by URL, never
by name; and the B118 layer publishes no data date (`Date_Data_Applies_To` null, no `editingInfo`) — print
*"date not stated by the service"* with the read date.

### 4.2 Field types and the statewide groupings

```
### field types 2026-11-17T04:57:18Z
gages {'siteid': 'String', 'sitename': 'String', 'operator': 'String', 'flow_status': 'String', 'flow_realtime': 'String', 'gage_status': 'String', 'huc8': 'String', 'huc10': 'String', 'huc12': 'String'}
POD {'data_management_status': 'String', 'huc8_id': 'String', 'huc10_id': 'String', 'huc12_id': 'String', 'diversion_rate': 'Double', 'name': 'String'}
SB19 {'huc12': 'String', 'huc12_name': 'String', 'huc10': 'String', 'huc12_prop_needgage': 'Double', 'tier': 'String'}
IR {'wbname': 'String', 'wbid': 'String', 'listingstatus': 'String', 'integrated_report_category': 'String'}
COD {'Basin_Subbasin_Number': 'String', 'Basin_Subbasin_Name': 'String', 'critical_flag': 'String'}
SGMA fields containing Priority/Subbasin_Number: ['atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.Basin_Subbasin_Number', 'atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Basin_Subbasin_Number', 'atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Priority']
POD all fields: ['objectid', 'esri_oid', 'data_management_status', 'name', 'description', 'active_date', 'inactive_date', 'latitude', 'longitude', 'north_coord', 'east_coord', 'county_id', 'wb_region_id', 'water_district_id', 'parcel_id', 'sp_zone_id', 'fips_code', 'huc4_id', 'huc6_id', 'huc8_id', 'huc10_id', 'huc12_id', 'huc8_name', 'huc10_name', 'huc12_name', 'meridian', 'township_direction', 'township_number', 'range_direction', 'range_number', 'section_classifier', 'section_number', 'quad_map_name', 'quad_map_number', 'quarter', 'quarter_quarter', 'plss_id', 'sabl_id', 'swra_id', 'v_in_fass', 'v_cawsr', 'v_fwsr', 'v_in_north_coast_instream', 'v_stacked', 'fass_yn', 'nhd_tributary', 'water_course_name', 'wq_facility', 'validation_flag', 'legacy_yn', 'legacy_pod_id', 'epsg_code', 'projected', 'error_table_flag', 'created_date', 'last_edited_date', 'revoke_request', 'source_object_id', 'source_global_id', 'feature_approval_license', 'wr_id', 'diversion_type', 'diversion_subtype', 'diversion_screen', 'diversion_rate', 'diversion_year', 'diversion_status', 'dam_present_in_diversion', 'moveable_yn', 'groundwater_type', 'source', 'app_type', 'subtype', 'primary_owner', 'globalid']
Probation fields: ['objectid', 'basin_numb', 'basin_subb', 'basin_name', 'basin_su_1', 'priority', 'dwr_determ', 'det_date', 'status', 'statuscode', 'probation', 'prob_date', 'intrm_plan', 'intrm_date']
### statewide groupings 2026-11-17T04:57:18Z
gages flow_status [('Inactive', 1644), ('Active', 681), (' ', 263), (None, 9)]
gages flow_realtime [('N', 1862), ('Y', 724), (None, 9), (' ', 2)]
POD data_management_status [('Active', 53033), ('Inactive', 14640)]
POD diversion_rate IS NOT NULL 144
IR listingstatus [('Listed', 2235), ('Not Listed', 1935)]
COD critical_flag [('Y', 21)]
probationary [{'basin_numb': '5-022', 'basin_subb': '5-022.12', 'basin_name': 'SAN JOAQUIN VALLEY', 'basin_su_1': 'SAN JOAQUIN VALLEY - TULARE LAKE'}, {'basin_numb': '5-022', 'basin_subb': '5-022.13', 'basin_name': 'SAN JOAQUIN VALLEY', 'basin_su_1': 'SAN JOAQUIN VALLEY - TULE'}]
subject to probation [{'basin_numb': '5-022', 'basin_subb': '5-022.10', 'basin_name': 'SAN JOAQUIN VALLEY', 'basin_su_1': 'SAN JOAQUIN VALLEY - PLEASANT VALLEY'}]
```

**T2** Quantity is **not published**: `diversion_rate` is non-null on **144 of 67,673** points of diversion
(0.2 %) and the layer has no face-value or acre-foot field. A count is never a volume; a missing rate is
*"not published by the State"*, never 0 AF. **T3** The register's `flow_status` has **263 blank (`' '`) and 9
null** values — *status not stated*, counted on their own, never folded into Active or Inactive. `flow_yn`
means *capable of* (v1: 89.5 % carry it) and is never bound. **T9** `listingstatus = 'Not Listed'` (1,935)
means **assessed, not listed** — against 1,603,153 NHD reaches never assessed. Never paint it green; never
page `NHD_Not_Assessed` (OID `fid`) — use it as a count with a geometry.

### 4.3 The old water-rights host — answering, frozen, not bound

```
### old eWRIMS host (not bound)  2026-11-17T04:57:27Z
try 1: HTTP 200 · 1.2s · content-type application/json; charset=UTF-8 · first bytes b'{"currentVersion":11.5,"cimVersion":"3.5.0","id":0,"name":"P'
try 2: HTTP 200 · 1.2s · content-type application/json; charset=UTF-8 · first bytes b'{"currentVersion":11.5,"cimVersion":"3.5.0","id":0,"name":"P'
try 3: HTTP 200 · 1.2s · content-type application/json; charset=UTF-8 · first bytes b'{"currentVersion":11.5,"cimVersion":"3.5.0","id":0,"name":"P'
### old host identity 2026-11-17T05:09:36Z
name Points of Diversion · objectIdField OBJECTID · ACAO http://localhost:8176 · lastEditDate None · fields 39
quantity-like fields []
count {'count': 63990}
```

**T1** v1 met this host as an HTML challenge page under HTTP 200, intermittently; today it answers clean JSON.
**Neither makes it bindable:** the system behind it is decommissioned, the layer is a frozen copy (63,990 vs
the Board's live 67,673, no edit date) and it carries no quantity either. A host that answers is not a
register that is maintained — check the owner's statement, not the status code or the body alone.

### 4.4 Cuyama Valley — the demo scope (the §1.5 numbers)

```
### Cuyama Valley (B118 3-013)  2026-11-17T04:57:31Z
basin {'OBJECTID': 12, 'Basin_Subbasin_Number': '3-013', 'Basin_Subbasin_Name': 'CUYAMA VALLEY', 'Area_Acres': 241730, 'Date_Data_Applies_To': None} · rings 4 · vertices 515 (maxAllowableOffset 0.002°)
PODs inside basin polygon 48
  by status [('Active', 45), ('Inactive', 3)]
  diversion_rate not null 0
gages inside basin polygon 3 [('11136480', 'REYES C NR VENTUCOPA CA', 'Inactive', 'USGS'), ('11136500', 'CUYAMA R NR VENTUCOPA CA', 'Inactive', 'USGS'), ('11136650', 'ALISO CYN C NR NEW CUYAMA CA', 'Inactive', 'USGS')]
IR 2026 reaches intersecting basin 3 [('Reyes Creek', 'Not Listed', '1'), ('Salisbury Creek', 'Not Listed', '2'), ('Cuyama River (above Twitchell Reservoir)', 'Listed', '5')]
NHD not-assessed reaches intersecting basin (count only) 5552
HUC12 intersecting basin 33
HUC10 intersecting basin 9 [('1803000313', 'San Emigdio Creek-Frontal Buena Vista Lake Bed', 446.23), ('1803000314', 'Sandy Creek-Frontal Buena Vista Lake Bed', 660.12), ('1806000301', 'Black Sulphur Spring-Carrizo Plain', 579.35), ('1806000401', 'Upper San Juan Creek', 664.49), ('1806000701', 'Headwaters Cuyama River', 769.5), ('1806000702', 'Upper Cuyama River', 763.77), ('1806000703', 'Middle Cuyama River', 447.37), ('1806000704', 'Alamo Creek', 228.34), ('1806000706', 'Lower Cuyama River', 447.92)]
HUC8 intersecting basin 4 [('18030003', 'Middle Kern-Upper Tehachapi-Grapevine', 6764.37), ('18060003', 'Carrizo Plain', 1153.51), ('18060004', 'Estrella', 2459.99), ('18060007', 'Cuyama', 2962.02)]
gages keyed to those HUC12s 6
   11136400 WAGON RD C NR STAUFFER CA USGS 'Inactive' 180600070101
   11136480 REYES C NR VENTUCOPA CA USGS 'Inactive' 180600070105
   11136500 CUYAMA R NR VENTUCOPA CA USGS 'Inactive' 180600070105
   11136600 SANTA BARBARA CYN C NR VENTUCOPA CA USGS 'Active' 180600070202
   11136650 ALISO CYN C NR NEW CUYAMA CA USGS 'Inactive' 180600070301
   11195500 SAN EMIGDIO C A SAN EMIGDIO RANCHHOUSE CA USGS 'Inactive' 180300031301
PODs keyed huc12_id to those HUC12s 215 · rate not null 0
SB19 rows for those HUC12s 33 · prop_needgage == 1: 25 · others [0.68, 0.85, 0.87, 0.88, 0.91, 0.95, 0.96, 0.99]
per-HUC12 (huc12 · name · km2 · PODs · gages ever · active · prop_needgage)
   180300031301 San Emigdio Creek 125.91 38 1 0 1
   180300031401 Santiago Creek 90.05 8 0 0 1
   180300031402 Bitter Creek 46.38 0 0 0 1
   180600030101 Padrones Spring-Carrizo Plain 159.75 1 0 0 1
   180600040102 Barrett Creek-San Juan Creek 97.44 30 0 0 1
   180600070101 Wagon Road Canyon 60.65 4 1 0 1
   180600070102 Dry Canyon 56.11 3 0 0 1
   180600070103 Alamo Creek 58.88 4 0 0 1
   180600070104 Rancho Nuevo Creek 101.44 1 0 0 1
   180600070105 Reyes Creek-Cuyama River 86.54 11 2 0 1
   180600070106 Apache Canyon 102.1 5 0 0 1
   180600070107 Oak Creek-Cuyama River 50.06 2 0 0 1
   180600070108 Quatal Canyon 109.16 6 0 0 1
   180600070109 Burges Canyon-Cuyama River 67.99 2 0 0 1
   180600070110 Deer Park Canyon-Cuyama River 76.55 0 0 0 1
   180600070201 Ballinger Canyon Wash 46.22 2 0 0 1
   180600070202 Santa Barbara Canyon 134.49 4 1 1 0.90766071
   180600070203 Tennison Canyon-Cuyama River  74.03 1 0 0 0.9908976
   180600070204 The Wash 131.09 1 0 0 1
   180600070205 Castro Canyon 42.49 0 0 0 1
   180600070206 Salisbury Canyon Wash 62.01 6 0 0 1
   180600070207 Branch Canyon Wash 75.12 9 0 0 1
   180600070208 New River-Cuyama River 110.94 5 0 0 0.96229238
   180600070209 Bitter Creek-Cuyama River 87.39 4 0 0 0.86988376
   180600070301 Wells Creek 41.73 4 1 0 1
   180600070302 Schoolhouse Canyon-Cuyama River 149.04 10 0 0 0.94517897
   180600070303 Red Rock Canyon 40.91 0 0 0 1
   180600070304 Powell Canyon 52.86 4 0 0 1
   180600070305 Cottonwood Canyon-Cuyama River 111.73 15 0 0 0.85458933
   180600070306 Mustang Canyon-Cuyama River 51.09 4 0 0 0.87813063
   180600070401 Upper Alamo Creek 131.35 18 0 0 1
   180600070601 Carrizo Canyon 51.43 2 0 0 1
   180600070602 Sycamore Creek-Cuyama River 89.02 11 0 0 0.6754765
HUC12s with PODs and no active flow gage: 28
SGMA rows 1 {'atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.Basin_Subbasin_Number': '3-013', 'atlas_wmas.SDE.i08_B118_CA_GroundwaterBasins.Basin_Subbasin_Name': 'CUYAMA VALLEY', 'atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Basin_Subbasin_Number': '3-013', 'atlas_wmas.SDE.i08_SGMA_2019_Basin_Prioritization.Priority': 'High'}
COD 3-013 [{'Basin_Subbasin_Number': '3-013', 'Basin_Subbasin_Name': 'CUYAMA VALLEY', 'critical_flag': 'Y', 'Area_Acres': 241730}]
GSA 3-013 [('Cuyama Basin GSA', 32, '06/12/2017')]
adjudicated areas intersecting basin 0
probationary intersecting basin 0 · subject-to-probation intersecting 0
```

**T8** The two partitions do not nest: one basin touches **33 HUC12s, 9 HUC10s and 4 HUC8s**; the *HUC12s the
basin touches* column includes ground outside the basin and says so. **T10** DWR's adjudicated-area layer
(47 areas statewide) has **no polygon** at Cuyama although a court adjudication is pending — the cell reads
*"none published here"*, never "not adjudicated". Basin counts use the polygon simplified at 0.002° (4 rings,
515 vertices); a point within ~200 m of the boundary can flip — the grain notice says so.

### 4.5 USGS latest value (SR-1) — and the demo site point

```
### USGS OGC API latest-continuous (Cuyama box -119.95,34.8,-119.35,35.05)  2026-11-17T04:58:33Z
HTTP 200 · 1.5s · ACAO * · features 19 · numberMatched None
   USGS-11136600 00060 2026-11-17T03:50:00+00:00 0.63 ft^3/s Provisional
   USGS-11136600 00065 2026-11-17T03:50:00+00:00 3.92 ft Provisional
   USGS-11136600 63160 2026-11-17T03:50:00+00:00 2941.91 ft Provisional
  keys ['approval_status', 'last_modified', 'method_category', 'monitoring_location_id', 'parameter_code', 'qualifier', 'statistic_id', 'time', 'time_series_id', 'unit_of_measure', 'value']
preflight 200 *
### USGS OGC API latest-continuous, all features in the Cuyama box  2026-11-17T05:09:59Z
ACAO * · features 19
time of record by year [('2012', 12), ('2013', 4), ('2026', 3)]
parameter codes [('00060', 1), ('00065', 1), ('63160', 1), ('72019', 16)]
### demo site point (-119.69, 34.95) near New Cuyama 2026-11-17T05:00:08Z
huc8 [{'huc8': '18060007', 'name': 'Cuyama', 'areasqkm': 2962.02}]
huc10 [{'huc10': '1806000702', 'name': 'Upper Cuyama River', 'areasqkm': 763.77}]
huc12 [{'huc12': '180600070207', 'name': 'Branch Canyon Wash', 'areasqkm': 75.12}]
B118 [{'Basin_Subbasin_Number': '3-013', 'Basin_Subbasin_Name': 'CUYAMA VALLEY'}]
children of 18060007
   [('1806000701', 'Headwaters Cuyama River', 769.5), ('1806000702', 'Upper Cuyama River', 763.77), ('1806000703', 'Middle Cuyama River', 447.37), ('1806000704', 'Alamo Creek', 228.34), ('1806000705', 'Huasna River', 305.12), ('1806000706', 'Lower Cuyama River', 447.92)]
children of 1806000702
   [('180600070201', 'Ballinger Canyon Wash', 46.22), ('180600070202', 'Santa Barbara Canyon', 134.49), ('180600070203', 'Tennison Canyon-Cuyama River ', 74.03), ('180600070204', 'The Wash', 131.09), ('180600070205', 'Castro Canyon', 42.49), ('180600070206', 'Salisbury Canyon Wash', 62.01), ('180600070207', 'Branch Canyon Wash', 75.12), ('180600070208', 'New River-Cuyama River', 110.94), ('180600070209', 'Bitter Creek-Cuyama River', 87.39)]
```

**T11** `latest-continuous` returns the **latest value of every series ever run** — in the Cuyama box, 19
features, **16 of them groundwater-level series (`72019`) whose "latest" value is from 2012 or 2013**; only the
three series of gage 11136600 are from 2026. "Latest" is not "current": the popup prints the time of record beside every value
and the approval status (*Provisional* / *Approved*). Only a gage the register calls **Active** gets the call.

### 4.6 The descent ink — stream length measured (SB 19 flowlines)

```
### stream-length share measured (SB 19 flowlines; well-gaged + almost well-gaged over all; order 9 excluded) 2026-11-17T05:00:46Z
HUC8 18060007: measured km 152.1 of 3049.2 = 5.0 %
  HUC10 1806000701 0.0 / 922.0 km = 0.0 %
  HUC10 1806000702 28.7 / 745.6 km = 3.8 %
  HUC10 1806000703 35.9 / 517.0 km = 6.9 %
  HUC10 1806000704 0.0 / 210.0 km = 0.0 %
  HUC10 1806000705 21.2 / 247.0 km = 8.6 %
  HUC10 1806000706 66.3 / 407.7 km = 16.3 %
  HUC12 180600070201 0.0 / 65.6 km = 0.0 %
  HUC12 180600070202 15.9 / 169.4 km = 9.4 %
  HUC12 180600070203 0.6 / 60.8 km = 0.9 %
  HUC12 180600070204 0.0 / 74.5 km = 0.0 %
  HUC12 180600070205 0.0 / 46.6 km = 0.0 %
  HUC12 180600070206 0.0 / 77.0 km = 0.0 %
  HUC12 180600070207 0.0 / 78.8 km = 0.0 %
  HUC12 180600070208 4.2 / 111.0 km = 3.8 %
  HUC12 180600070209 8.1 / 62.0 km = 13.0 %
```

**T12** Two definitions of *measured* disagree, and both are published by the same Board: the 2022 SB 19
flowline analysis calls 152.1 km of Cuyama HUC8 stream "well-gaged" (including 66.3 km in Lower Cuyama River),
while the register's `flow_status` today has **one** active flow gage in the basin's 33 HUC12s. The app shows
the first as the ink and the second as the counts, names each, and never merges them.

### 4.7 The statewide headline — re-computed on the Board's published layer

**Method.** Page the whole gage register (2,597 rows, 3 pages of 1,000) and the whole points-of-diversion
layer (67,673 rows, 34 pages of 2,000) with `orderByFields=objectid`; assert each total equals
`returnCountOnly`. A watershed (HUC12 or HUC10) is **measured** when at least one register gage keyed to it
(`huc12` / `huc10`) meets the definition — `flow_status = 'Active'` (default), `flow_realtime = 'Y'`, or any
record at all. Each point of diversion is counted in the watershed the Board keyed it to (`huc12_id` /
`huc10_id`); keys are compared as trimmed strings; a POD with no key is reported, not placed.

```
### statewide headline — paged  2026-11-17T04:59:20Z
gages paged: 2597 rows in 3 pages of 1000 · returnCountOnly 2597 · OK
PODs paged: 67673 rows in 34 pages of 2000 · returnCountOnly 67673 · OK
key lengths gages huc12 {12: 2597} huc10 {10: 2597}
key lengths POD huc12_id {12: 67672, None: 1} huc10_id {10: 67669, None: 4}
POD huc12_id python types {'str': 67672, 'NoneType': 1}
HUC12: gage-keyed units with an Active flow gage 485 · with any gage ever 1318
HUC12: PODs with a huc12_id 67672 of 67673 (no key 1) · units with ≥1 POD 3221
HUC12: PODs in units with NO Active flow gage 46875 (69.3 %) in 2763 units
HUC12: PODs in units with NO gage record ever 29293 (43.3 %) in 1998 units · difference 26.0 points
HUC12: Active PODs only — 53032: no Active flow gage 37078 (69.9 %) · no gage ever 23099 (43.6 %)
HUC10: gage-keyed units with an Active flow gage 330 · with any gage ever 650
HUC10: PODs with a huc10_id 67669 of 67673 (no key 4) · units with ≥1 POD 911
HUC10: PODs in units with NO Active flow gage 26685 (39.4 %) in 588 units
HUC10: PODs in units with NO gage record ever 8407 (12.4 %) in 282 units · difference 27.0 points
HUC10: Active PODs only — 53029: no Active flow gage 21216 (40.0 %) · no gage ever 6502 (12.3 %)
SB19 frame HUC12s 4469 (count 4469) · with an Active flow gage 485 (10.9 %) · Active-gage HUC12s outside frame 0
rate non-null statewide (paged) 144
HY.18 probe end 2026-11-17T05:00:28Z
### real-time variant 2026-11-17T05:02:06Z
gages 2597 PODs 67673
HUC12: units with a real-time flow gage 512 · PODs in units with none 46386 of 67672 (68.5 %)
HUC10: units with a real-time flow gage 339 · PODs in units with none 25916 of 67669 (38.3 %)
### POD huc12_id keys against the SB 19 HUC12 frame 2026-11-17T05:00:48Z
POD distinct huc12_id (group-by) 2000 exceededTransferLimit True
keys not in the SB 19 frame: 1 carrying PODs 3 · sample [('160502010505', 3)]
### POD huc12_id keys against the SB 19 frame, paged in full 2026-11-17T05:01:07Z
SB19 frame 4469 · distinct POD huc12_id 3222 · not in frame 2 carrying 4 PODs · top [('160502010505', 3), (None, 1)]
```

*(Corrected HY.20: the 3,222 distinct values include the one null key — 3,221 twelve-digit keys + null; the live suite
asserts it that way.)*

**Reading.** At **HUC10** (v1's grain): **26,685 of 67,669 points of diversion (39.4 %)** sit in watersheds with
**no active flow gage**; **8,407 (12.4 %)** in watersheds with **no gage record ever** — *measured is a
definition*, and the choice moves the headline by **27.0 points** (v1, 2026-08-10, on the HUC10 aggregate:
37.4 % vs 12.6 %, 24.8 points). With *real-time flow gage* the share is 38.3 %. At **HUC12**: **46,875 of
67,672 (69.3 %)** without an active flow gage; **29,293 (43.3 %)** without any gage record; real-time 68.5 %.
Of the 4,469 HUC12s in the SB 19 frame, **485 (10.9 %)** carry an active flow gage (v1 read 559 under its
gage-status-plus-`flow_yn` definition). Active PODs only: 40.0 % (HUC10) and 69.9 % (HUC12) — the same story.

**T6** Two different caps: `maxRecordCount` is **1,000** on the gage register, the SB 19 frame and flowlines,
the critically-overdrafted list and the adjudicated areas, **2,000** elsewhere — and **group-by statistics
truncate at the cap too**: grouping the PODs by `huc12_id` returned 2,000 groups with
`exceededTransferLimit: true`, while the paged read finds **3,222** distinct keys. Page, then count; never trust
an unpaged group-by. **T7** HUC keys are **strings**, full width on every gage row (12 / 10) and every keyed
POD; **1** POD has no `huc12_id` and **4** no `huc10_id`; one key (`160502010505`, 3 PODs) lies outside the
California SB 19 frame (a Great Basin code). Every scope is a prefix match (`huc12 LIKE '18060007%'`), so a
client that casts a HUC to a number breaks scoping without a visibly wrong value.

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from a
CDN, the map controls vendored. Port **8176** (the app's server); a busy port steps to 8177, then 8178; nothing
else listens. The `<StrataApp>` path (§2.2) is authored for the record and not shipped; the README says which
one shipped.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Site | none until drawn or loaded; **Open demo site** loads `data/demo-site.geojson` (SYNTHETIC-DEMO, New Cuyama) |
| Measured means | active flow gage (register `flow_status`) |
| Descent levels | HUC8 → HUC10 → HUC12 |
| Quality cycle | 2026 Integrated Report, final |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |
| Tools | none; scale bar on (both units) |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20.20 runs every suite; `drive.mjs` then needs `node --experimental-websocket`). From `strata/`:
`node packages/map-controls/scripts/vendor.mjs <app>` (1.0.4) then `node packages/map-controls/scripts/check-drift.mjs
<app>` → **OK**. Chrome or Edge for the browser suite.

### 5.2 Files

```
app/
  index.html            shell, the inline module, the descent / books / grain-notice / table DOM
  styles.css            theme tokens (§2.3, light + dark), descent bands, hatch via backgroundColor + backgroundImage
  basin.mjs             the domain — DOM-free, every network call through an injectable net.fetch
  layers.mjs            the map spec as genuine ESRI Web Map JSON, LayerDescriptors with producer / vintage / status
  server.mjs            zero-dependency static server on :8176 (8177, 8178 if busy)
  pdf.mjs               dependency-free PDF writer (text, tables, one embedded JPEG map snapshot)
  capture-fixtures.mjs  captures the live answers of §4 into fixtures/ for the offline suite (dated manifest)
  data/demo-site.geojson    the SYNTHETIC-DEMO site (properties.label = "SYNTHETIC-DEMO site — New Cuyama, not a real project")
  fixtures/             captured JSON + manifest.json (generated, never hand-edited)
  map-controls/         VENDORED @strata/map-controls 1.0.4
  test-basin.mjs        LIVE suite
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.3 `basin.mjs` — the domain

- `gridEnvelope(viewBounds, step = 0.25)` — rounds the view outward to the grid; the **only** geometry any
  request carries apart from the published B118 polygon (SR-7). *(Corrected HY.20: also `gridCells` /
  `missingRuns` / `mergeView`. On every `moveend` the page reads only the 0.25° cells it has never read, as aligned
  rectangles. A fresh view is one envelope and a pan adds one strip; no cell is sent twice. A cell counts as read
  only when all nine view registers answered. A view wider than 36 cells reads nothing and asks the reader to zoom
  in. A published WBD polygon (adopted HUC, IR intersection) and a WBD code (`where huc8='…'`, a `?huc=` link)
  are the other request scopes.)*
- `pageAll(url, params, { maxRecordCount })` — pages by `resultOffset` with `orderByFields=<OID>`, asserts the
  rows equal `returnCountOnly`, throws *"truncated: N of M"* otherwise; `readOid(layerJson, idsAnswer)` returns
  the OID from `returnIdsOnly` (T4, T5).
- `pointInPolygon(pt, rings)` (even-odd, boundary inclusive) · `sitePoint(geometry)` (a point is itself; a
  polygon → its centroid if inside, else the midpoint of the longest horizontal chord at the centroid's
  latitude) · `locate(site, { huc8, huc10, huc12, b118 })` → `{ huc8, huc10, huc12, basin }`.
- `descent({ basin, located, wbd })` → the three bands (§2.6) with `width`, `share`, `hatch`, `pods`.
- `measuredShare(flowlines, hucPrefix)` — stream-length share, order 9 excluded.
- `isMeasured(gages, huc, def)` for `def` in `active` · `realtime` · `ever`; `gageState(row)` →
  `active` · `inactive` · `not_stated`.
- `books(scope, registers)` → the rows of §2.6, each `{ book, item, scope, value, state, source, vintage }`;
  `sentence(books)` → the §1.5 sentence or its withheld / no-basin variants.
- `grainNotice(level, scope)` → the §2.6 sentences.
- `headline(gages, pods, level, def)` → `{ keyed, unkeyed, inUnmeasured, share, units }` (§4.7).
- `toCsv(extract)`, `pdfModel(extract)`.
No function sums two registers into one figure, scores, ranks or interpolates; no string contains "clean",
"safe", "adequate", "sufficient" or "no impact" — the offline suite greps the module and the rendered DOM.

### 5.4 `layers.mjs` — the map spec

`operationalLayers` per §2.4 (top first), each a feature layer fetched by the grid envelope and paged, rendered
with genuine ESRI `drawingInfo` (`uniqueValue` on the computed `gage_state` for gages, on
`data_management_status` for PODs, on `listingstatus` for reaches; `simple` for the basin, HUC lines and site)
and `popupInfo` (gage: site id, name, operator, status, *"latest value: open to fetch"*; POD: name, status,
HUC12, *"quantity: not published by the State"*; reach: name, listing status, IR category, fact-sheet link).
Each `LayerDescriptor.about` carries `producer`, `register`, `vintage`, `status` (`register` · `analysis` ·
`live`), `licence` and `oid`. `baseMap` = `vt-gray`; `initialState.viewpoint` = the Cuyama box
`-119.95,34.8,-119.35,35.05`.

### 5.5 `server.mjs`

Static files from the app folder only; `..`, encoded traversal (`%2e%2e`, `%2f`) and absolute paths answer
**404**; correct MIME types for `.mjs`, `.css`, `.geojson`, `.json`, `.png`; binds 127.0.0.1 on 8176, stepping to
8177 then 8178 if busy, and prints the port it took. It opens no outbound sockets.

### 5.6 The descent, the books, the table

The descent renders from `descent()`; adopting a block calls `books()` for the adopted scope (the two basin
columns are computed once per site); the grain notice and the URL follow. The site chip, the strip and the
books' title carry *"local — not shared"*. The site is held in memory only (gone on reload); `?huc=&def=` is in
the URL; nothing is written to storage except the books panel width (`sessionStorage`, try/catch).

### 5.7 The export — the regional-setting extract

**CSV** (UTF-8 with BOM, long format so it drops into a chapter table). Row 1: *"Screening only — not a Water
Supply Assessment (SB 610/221), not a water-rights determination, not a GSP / SGMA finding, not a CEQA
finding."* Row 2: *"local — not shared · site: SYNTHETIC-DEMO, New Cuyama"* (or *"site: your file (local)"*) ·
generated `<UTC time>`. Then the header
`book,item,scope,scope_code,scope_name,value,state,source_name,source_url,source_vintage,read_at,note` and one
row per book cell (three scopes), then one row per grain-notice sentence (`book = grain`), then one row per
source (`book = source`, with OID and `maxRecordCount`). The site's own coordinates are **not** written; its
containing codes are. *(Corrected HY.20: as built, rows end CRLF and rows 1 and 2 are each one quoted CSV cell. A
book row's Water Code reference goes in `note`. One `book = latest` row is written per series the reader fetched
from the USGS API, with `time_of_record` and `time_of_fetch` in `note` (SR-1). The source rows are 17: 16 registers
plus the USGS API.)*

**PDF** (A4 / Letter portrait). Page 1: title *"Regional setting — <site label>"*; containing HUC8 / HUC10 /
HUC12 (code + name) and the B118 basin; the map snapshot (scale bar, attribution); the four books × three
scopes with state words; the computed sentence. Page 2: the basin's HUC12 table (33 rows for Cuyama); the
grain notice; the sources box (register · producer · URL · vintage · read time); the standards box (SR-8).
**Every page footer**: the SR-2 line + *"local — not shared"* + page *n of N*. *(Corrected HY.21: "page 1" and "page 2"
are authored pages, not sheets — with the map snapshot the authored page 1 flows over three sheets and page 2 starts on
a fresh sheet; the demo PDF read back by drive.mjs is 5 sheets, every footer the SR-2 line and "page n of 5".)*

### 5.8 Local state and write-back

The site, the adopted watershed and the *measured means* choice are **local — not shared**. There is **no
write-back** path — read-only by ruling; the app imports no auth package.

### 5.9 Run

`node server.mjs` → `http://localhost:8176/`. Suites: `node test-basin.mjs` (live) · `node capture-fixtures.mjs
&& node test-render.mjs` (offline; fixtures may be re-captured at any time and the manifest dates them) · with
the server up, `CDP_PORT=9176 node drive.mjs 8176` (browser; app port + 1000). Screenshots with CDP
`Page.captureScreenshot` after the map's `idle` — Chrome's `--screenshot` flag paints before the map loads.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-basin.mjs` | Every §4 contract re-probed: identity, OID from `returnIdsOnly` (`objectid` ×10 incl. the three WBD layers whose layer JSON declares none, `fid`, `OBJECTID` ×3, `OBJECTID_1`, the qualified SGMA OID), counts (WBD 2,456 · 18,911 · 103,068 · gages 2,597 · frame 4,469 · flowlines 139,837 · PODs 67,673 · IR 4,170 · NHD 1,603,153 · B118 515 · SGMA 515 · COD 21 · GSA 354 · adjudicated 47 · probation 2 + 1 — a moved count is printed old → new, a 0 fails), CORS for `Origin: http://localhost:8176` on every host; `diversion_rate` non-null still 144 (T2); `flow_status` groups incl. blank and null (T3); **§4.4 recomputed in JS** — 48 / 45 / 3 / 0 · 3 inactive · 3 reaches (1 / 2) · 5,552 · 33 / 9 / 4 · 6 gages, 1 active (11136600) · 215 / 0 · 25 of 33 · High · Y · 1 GSA · 0 adjudicated · 0 / 0 probation; **§4.6** shares (5.0 %, the six HUC10s, the nine HUC12s); **§4.7** headline paged in full with the page sums asserted (39.4 / 12.4 / 38.3 % at HUC10; 69.3 / 43.3 / 68.5 % at HUC12; 485 of 4,469); the group-by truncation still reproduces (T6); every `LayerDescriptor` has `producer` / `register` / `vintage` / `status` (SR-3, SR-6); the OGC API answers for 11136600 with `time` and `approval_status` (SR-1). *(Corrected HY.20: the NHD (1.6 M) and WBD HUC12 (103 k) id lists are read on the Cuyama grid envelope and compared to that envelope's count, which is the same OID contract at a polite size. The suite also re-reads the `?huc=` link path and a view-grid run live, and asserts no request to `waterservices.usgs.gov` or the deny-listed basemap host.)* |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and the captured fixtures, plus synthetic fixtures for each designed state (no site · site outside California · outside every basin · gage status not stated · register failed · OGC empty / failed / last good · adjudicated empty); `pageAll` throws on a short page; `readOid` on a null `objectIdField` (T4, T5); HUC keys stay strings and prefix scoping holds (T7); width ∝ area and hatch rule; order-9 exclusion; the three definitions move the hatch; the grain notice per level; the books' state words; the §1.5 sentence and its withheld / no-basin variants; no "clean / safe / adequate / sufficient / no impact" in module or DOM (SR-4); SR-2 in footer, CSV row 1, every PDF page; CSV columns exactly §5.7 and no site coordinates in it (SR-7); no `background:` shorthand in the hatch CSS |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: {}, expect: { minLayers: 10, scale: { units: "both" } } })` (its counts join the suite total); Esc order popup → drawer → Draw site → Export menu → About → legend isolate → table row → descent up one level (site kept); books and table resize by drag and by arrow keys within their bounds; drawer resizable; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`; contrast re-measured in the page (≥ 4.5:1 both modes); a site **drawn** and a site **loaded** → the request log shows **0 requests** whose URL or body contains any of the site's coordinates to 4 decimals, and every geometry envelope sent is 0.25°-aligned or the published B118 polygon (SR-7); no request to any OpenFreeMap host; no request to `waterservices.usgs.gov` (SR-1); console clean; phone viewport 390 × 844 — no horizontal page scroll, bands scroll inside themselves, targets ≥ 44 px |

**General checks.** Never truncated (every band and table titled with its total; `pageAll` asserted) · vintage on
every book row and export row · "no data here" states rendered (§2.6) · no distance figure anywhere · keyless
(no key, token or signed-in host in the network log) · English only · local state labelled *"local — not
shared"* and exportable · the demo site labelled SYNTHETIC-DEMO on chip, map and both exports, and counted in
no book.

**Sector checks (per rule bound).**
- **SR-1** — an active USGS gage popup shows value, unit, time of record, time of fetch, approval status and
  *"on demand — not polled"*; with the API stubbed to fail, the last good value + *"last good … — retrying"*;
  stubbed empty → the empty sentence; an inactive gage makes no API call and never reads 0.
- **SR-2** — the line on every screen state (no site, site, each level), never dismissible; CSV row 1; every PDF
  page footer.
- **SR-3** — a register chip on every book row, layer row and legend entry; no code path adds two registers.
- **SR-4** — the five absence states render with their words (fixtures); "Not Listed" never appears bare; no
  forbidden word in DOM or exports.
- **SR-6** — the strip and every export row carry the vintage; B118 reads *"date not stated by the service"*;
  SGMA reads *2019*; the IR reads *2026 final*.
- **SR-7** — the request-log check above; the site never in the URL; *"Your site stays on this machine"* visible.
- **SR-8** — About lists §10910 (f)(2)(A)–(D), §10722.4, §10735.2, §12924, SB 610 / SB 221, SGMA + B118, CWA
  §303(d)/§305(b), SB 19, WBD, the OGC API, each with the date read.

**Demo path (browser, scripted, real clicks).**
1. **Orient** — open the app → the no-site state; click **Load site…** and choose `data/demo-site.geojson` →
   the site chip reads *"SYNTHETIC-DEMO site — New Cuyama · local — not shared"*; the descent shows **4** HUC8
   blocks (Middle Kern-Upper Tehachapi-Grapevine · Carrizo Plain · Estrella · Cuyama), **6** HUC10 blocks of
   18060007, **9** HUC12 blocks of 1806000702 with **Branch Canyon Wash 180600070207** adopted; the basin chip
   reads **Cuyama Valley · 3-013 · 241,730 acres** *(Corrected HY.21: the books' Groundwater basin cell, "Cuyama Valley ·
   B118 3-013 · 241,730 acres" — no separate chip)*; the URL carries `?huc=180600070207`; the grain notice names
   HUC12 and *"touches 33 HUC12s, 9 HUC10s and 4 HUC8s"*. Repeat with **Draw site** (four clicks + double-click
   near New Cuyama) → the same adoption.
2. **The aha** — the books' basin columns read exactly **48 (45 · 3) · 215 · 0 of 48 · 0 of 215 · 3 all
   inactive · 6 ever / 1 active · 25 of 33 · 3 assessed (1 · 2) · 5,552 not assessed · High (2019) ·
   critically overdrafted · 1 GSA · adjudicated: none published here · probation: not listed**, and the
   sentence under them is the §1.5 sentence. Click **"6 ever · 1 active"** → the map flashes the six gages;
   open **11136600** → the latest value with time of record and time of fetch. Switch *measured means* to
   **any gage record** → the hatch leaves the HUC12s that ever had a gage and the cost line prints. *(Corrected HY.21,
   measured in the browser: with Branch Canyon Wash adopted, none of the nine HUC12 blocks moves — no HUC12 of Upper
   Cuyama River has PODs and only inactive gages. The hatch moves in the other bands: 12 hatched blocks under "active"
   become 8 under "any gage record"; it leaves Estrella 18060004 and the HUC10s 1806000701, 1806000703 and 1806000704.
   No block ever gains a hatch. The cost line reads "from 39.4 % to 12.4 %". drive.mjs B4 asserts the rule and prints
   the moved set.)*
3. **Export** — **Export regional setting ▾ → CSV + PDF** → both files exist; the CSV's first row is the SR-2
   line, it holds the books for all three scopes, the grain-notice rows and 17 source rows, and no site
   coordinate; the PDF has ≥ 2 pages, each footer carrying the SR-2 line, page 1 the books and the sentence.
   Both are read back by the suite. Screenshots of each moment, light and dark, are **looked at** before the
   gate.

**Not yet verified (honest limits, before the build).** This recipe is written before its build: the three
suites, the PDF writer and the screenshots do not exist yet, and every row above is a requirement, not a
result. The §4 numbers are one morning's live read (2026-11-17); the POD layer is edited daily, so the live
suite reports drift rather than failing on it. The demo site's square (160 acres at New Cuyama) is specified,
not yet drawn; its containing codes were read for the point `-119.69, 34.95` (§4.5). Whether the grid-envelope
fetch keeps WBD HUC12 responses small enough in the Cuyama box is unmeasured. *(HY.21: the browser suite now exists and ran live —
`CDP_PORT=9176 node drive.mjs 8176` → BROWSER 305 passed, 0 failed, incl. conformance 25/0; demo path 1–3 with real
clicks, both exports read back. Still not verified in a browser: print layout on paper, a real touch device (the
phone run is Chrome's 390 × 844 emulation), and the hatch strokes' contrast over block labels.)*

### As built, HY.22 (finished)

**Suites on the final code (2026-11-17):** live 725/0 (MOVED none · DRIFT none) · offline 868/0 · browser 308/0 incl.
map-controls conformance 25/0 · check-drift OK 1.0.4 = **1,901 assertions**. The app runs at `node server.mjs` →
`http://localhost:8176/`. Contrast in the page: worst 5.97:1 light, 6.24:1 dark. **Hatch stroke against its own
block, over the whole ramp: worst 3.54:1 light, 3.56:1 dark.** This closes the HY.21 "not measured" item above.

**Corrections found at the finish:**
- §2.6 "A register failed": the requirement held in the book cells but not beside them. With the POD register
  blocked, the HUC10/HUC12 blocks and the HUC table read **0 PODs**. As built, a failed or unread register is `null`
  through the descent and the table: blocks read "— PODs", table cells read "—", and nothing is hatched or flagged
  "unmeasured claims" while claims or gages are unknown. The book cell carries its state once, with no repeated word.
- §2.3: the hatch is a meaningful graphic (WCAG 1.4.11), so it gets its own token per mode. Light is `--hatch
  #4c1d95` / `--hatch-op .65`; dark is `#e9d5ff` / `.70`. Dark had inherited the light `#6d28d9` @ .55, which
  measured 1.00:1.
- The gate walk (app-design §7 + building-apps §7) holds on every line. Table-row release on a second click was in
  the code but untested; it is now asserted. The "layout validates" line is N/A because this is the house vanilla
  build (§5).

**Honest limits (final):** print on paper, a real touch device and label legibility over the hatch stripes are not
verified (the stripes were judged by eye in the shots). The SR-1 latest-value moment depends on the one active USGS
gage, 11136600. POD figures are one morning's read of a daily-edited layer. The cluster buttons reach 44 px on a
phone only through an app CSS override (library gap).

### 6.1 Old vs new (HY.21)

The archived v1 (`archive/v1-website/app/index.html`, read-only) was served unchanged on port 8179 by a scratch
static server outside the archive and opened in the same headless Chrome as v2, one after the other. Screenshots:
`app/shots/15-old-v1-splash.png`, `15-old-v1-light.png`, `15-old-v1-dark.png` beside `15-new-v2-light.png` (v2,
demo site loaded). **What v1 does, observed live 2026-11-17:** it opens on a splash ("California has 4,469
subwatersheds … 37.4 % of the state's 60,569 licensed diversions …") over the Russian River HUC8 (18010110). A
"Where" picker offers five HUC8s. "Measured means" has three options, and a "Quality cycle" picker has one option
(IR 2026 final). The descent has three bands (1 · 9 · 11 blocks), opens one level down (HUC10 1801011004) and has a
grain notice with PROMISED / MEASURED / ASSESSED chips. A right rail holds four toggle "books": Promised 1,066 ·
Measured 3 with a 9 % gauge · Assessed 188 of 218 · Nobody measured 585 (54.9 %). Under them sit statewide bars
(assessed vs never assessed) and four disclosures: *What this cannot show*, *Derivation*, *Groundwater — the
partition that does not nest*, and *Board paragraph* with a Copy button. The map draws HUC12 fill by measured share
with a hatch, gages, the SB 19 flowlines, and fully-appropriated-streams and IR-listed layers (both off). A
264-layer "California catalogue" browser sits in the Layers drawer. The bottom table has a name/HUC search, 11
rows and sort. A CSV export writes the children table with `#` comment lines. There is a theme switch and the
standard cluster with no tools. Splitters are kept in `localStorage`. The link is `?huc=&measured=`. The network
log showed **29 requests to the deny-listed OpenFreeMap host** (`ofm-positron`); the layers came from
`gispublic.waterboards.ca.gov`; the console was clean.

| v1 did | v2 | Why / where asserted |
|---|---|---|
| Three nested bands, fill = SB 19 share of stream length, hatch = claims with no measurement | **Kept** | §1.6 right; drive.mjs B3/B4 (band counts, adopted block, hatch rule under a definition switch) |
| Opens one level below the root, so the hatch is visible | **Kept**, as *adopt the containing HUC12* of a site | drive.mjs B3 |
| "Measured" as the reader's choice of three definitions, with the statewide cost printed (v1 as a toast) | **Kept**, the cost is a persistent line under the descent | drive.mjs B4 (`from 39.4 % to 12.4 %`), B15 (`def` in the link) |
| Grain notice | **Kept**, rewritten per level; nothing is apportioned except the SB 19 score | drive.mjs B3, B7 (HUC8 wording) |
| Counts, never volumes; quantity shown as not published | **Kept** | drive.mjs B4 (`0 of 48`, `0 of 215`) |
| "Not Listed" read as *assessed, not listed* | **Kept** | drive.mjs `noForbidden` on every state (bare "Not Listed" never appears) |
| Esc unwinds (splash → controls → book filter → up a level); arrows move along a band | **Kept and extended** (popup → drawer → Draw site → Export menu → About → legend isolate → table row → up one level; arrows move focus, Enter adopts) | drive.mjs B7 |
| Legend with class counts; isolating changes the map, not the reading | **Kept** | drive.mjs B13 |
| Table row click = pick (zoom + flash), double-click = descend (a v1 lesson) | **Kept** — the browser suite found the double-click broken in v2 and HY.21 fixed it | drive.mjs B13, test-render |
| Sortable table | **Kept** (default code order, `aria-sort`) | drive.mjs B13 |
| Resizable splitters | **Kept** — books 360–620 px and table 16–60 vh by drag and keys; books width in `sessionStorage` (session state), not `localStorage` | drive.mjs B8 |
| Theme switch; standard cluster, no tools | **Kept**; the basemap pair is now `vt-gray` / `vt-gray-dark` | drive.mjs B2 (conformance 25/0), B9 |
| Deep link `?huc=&measured=` | **Kept** as `?huc=&def=`, and it reopens the reading without a site | drive.mjs B15 |
| CSV export (children table, `#` comments) | **Changed** to the regional-setting extract — CSV (BOM, CRLF, SR-2 row 1, §5.7 header, 17 sources) + PDF | drive.mjs B5 |
| Four rail books (Promised · Measured · Assessed · Nobody measured), each a toggle filter | **Changed** to four books × three scopes with state words and source chips; the filter role went to book-row flash (connection 13) and legend isolate | §2.6; drive.mjs B4, B13 |
| "Where" picker of five HUC8s; Russian River demo | **Dropped** — v2 enters by a project site (draw / load) or a `?huc=` link; demo is Cuyama | §1.6 wrong (no way in from a site) |
| Splash with the statewide headline (37.4 % on 60,569 PODs, eWRIMS) | **Dropped** — the figure rested on the decommissioned host; the re-computed constants (39.4 / 12.4 %) are printed in the cost line | §1.7, §4.7 |
| "Quality cycle" picker (one option) | **Dropped** — a choice with one answer; the strip says "IR 2026 final" | SR-6 |
| Gauge (9 % of stream length) | **Dropped** — a gauge implies a target | §2.7 |
| Statewide bars (assessed vs never assessed) | **Dropped** from the screen; the basin's count of NHD reaches never assessed (5,552) is a book row | §2.6 |
| Disclosures: *What this cannot show* / *Derivation* / *Groundwater partition* | **Folded in** — the "Amounts pumped, projected, sufficiency — not published, out of scope" row, the grain notice ("the basin does not nest …"), the source chips and About | drive.mjs B4, B13 |
| *Board paragraph* + Copy | **Changed** to the computed §1.5 sentence under the books (withheld when a register fails) and the PDF; no clipboard button | drive.mjs B4, B12 |
| SB 19 flowlines drawn on the map | **Dropped as a map layer** — 139,837 lines statewide; v2 uses them only as the descent's ink (group-by statistics), and the map shows the 2026 IR reaches | §2.4 layer list |
| Fully appropriated streams layer (off) | **Dropped** — no name, season or date published (v1 trap W7); fails SR-6 | §3 |
| 264-layer California catalogue in the drawer | **Dropped** — unvetted layers with no producer/vintage contract would break SR-3/SR-6 and invite blending; v2 binds 16 registers, each with OID, count and vintage | §3, §2.7 |
| eWRIMS claims host | **Dropped** — decommissioned; v2 binds the Board's published POD layer | §1.6, §4.3 |
| `ofm-positron` basemap (29 OpenFreeMap requests observed) | **Dropped** — deny-listed; v2 makes 0 such requests across the whole run | drive.mjs B-final |
| `localStorage` splitters | **Changed** — the only storage write is the books width in `sessionStorage` | drive.mjs B8 |

Nothing v1 did is dropped without a reason above.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

**Traps (add to the catalogue).**
- **A decommissioned register's host still answers** — the old water-rights FeatureServer returns clean JSON
  (63,990 features, no edit date) years after its system was retired, and returned an HTML challenge under HTTP
  200 on other days. Check the owner's statement of record before binding, not the status or the body (T1).
- **A join layer with qualified field names and no `objectIdField`** — the SGMA 2019 MapServer (T4); WBD
  MapServer layers also declare none (T5). Read the OID from `returnIdsOnly`.
- **Group-by statistics truncate at `maxRecordCount`** with `exceededTransferLimit: true` — page, then count
  (T6).
- **"Latest" is not "current"** — the USGS OGC API `latest-continuous` returns the last value of series that
  stopped in 2012; print the time of record (T11).
- **Two published definitions of "measured" disagree** — SB 19 flowline status vs the register's
  `flow_status` (T12).
- **An empty adjudicated-area layer is not "not adjudicated"** (T10); **blank status is not a status** (T3);
  **identically named layers** (`FindExistingLocationsOutput` ×2) (T14).
- *(added HY.21, from the browser suite)* **A map built with `bounds` fires no `moveend`** — a "read on moveend" page
  that reads a fixed box at boot leaves the edges of a wider first view unread; **re-rendering a row on click swallows
  the double-click** (two clicks on two elements → no `dblclick`); **"retrying" with no retry behind it**; **a derived
  read's internal key leaking into a "not counted" cell**; **DWR's `gis.water.ca.gov` answering in 30–40 s during a
  slow spell** (three registers "unavailable" at first paint, then ~1 s minutes later). All in `../SHARED-HARVEST.md`.

**Library gaps — reported, not fixed (still open against `strata/packages/` on 2026-11-17).**
- **`basin-descent` as a core widget** — navigate a containment hierarchy, size ∝ magnitude, fill ∝ ratio; no
  match in `packages/*/src`. Hand-rolled again.
- **A `grain-notice` primitive** — a bound line stating which sources answer at the current grain; no match.
- **A per-widget "assumption" affordance** — a printed derivation + source attached to any figure; no match.
- **Split the `warning` token in `@strata/theme`** — a fill value and a contrast-safe text value
  (`#f59e0b` fails AA as text at 2.15:1); no `warning-fill` today.
- **A "body, not status code" probe in `/add-data`** — the T1 host has answered both HTML-under-200 and JSON;
  a lead, not checked in the skills.
- **A `maxRecordCount` row-count guard** — `core-map`'s ArcGIS source pages by `maxRecordCount` with no opt-in
  guard for a 1.6 M-row layer; and nothing warns about truncated group-by statistics (T6).
- **String-safe join keys and an outer join in `/analyze`** — HUC / FIPS / GEOID are identifier strings; an
  inner join of gages to watersheds deletes the unmeasured ones this app is about. Lead, not checked.
- **A `layer-state` health vocabulary for the layer panel** — the map-controls layer state is order / opacity /
  visible only; *no OID declared*, *frozen copy*, *empty here* have no rendering.
- **No geometry callback from the `draw` tool** — the package's draw tool downloads a sketch but gives a vanilla
  app no geometry, so the site needs an app-local Draw mode (§2.4).
- **Touch-size cluster buttons in `@strata/map-controls`** *(added HY.21)* — 1.0.4 draws the seven cluster buttons at
  32 × 32 px at every width and pointer type; at 390 px the app lifts them to 44 px with an app-level CSS override
  (`.smc .smc-ctl button`, under `max-width: 640px`). The package should own a coarse-pointer size.
- *(Moot here)* an `es` dictionary for `@strata/i18n` — the product is English-only.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- State Water Board stream-gage register, SB 19 HUC12 frame, SB 19 gage-gap flowlines, 2026 Integrated Report
  rivers & streams, NHD not assessed — `data_sources_ca.md`, section *Water & Watersheds — [WAT]*.
- State Water Board points of diversion on ArcGIS Online, and the probation lists (`Probationary_Basins`,
  `Basins_Subject_to_Probation`) — `data_sources_ca.md`, section *Water & Watersheds — [WAT]*, after the merge.
- DWR Bulletin 118 basins, SGMA 2019 prioritisation, critically overdrafted basins, GSAs, adjudicated areas —
  `data_sources_ca.md`, section *California Dept. of Water Resources (DWR)* (FeatureServers and MapServers).
- USGS Watershed Boundary Dataset (`hydro.nationalmap.gov … wbd/MapServer` 4/5/6) and the USGS Water Data OGC
  API `latest-continuous` — `data_sources_national.md`, after the merge (hydrology / USGS).
- Not bound: the old water-rights host (frozen copy of a decommissioned system) — `strata/docs/troubleshooting.md`
  after the merge, "A decommissioned register's host still answers".
- Standards read 2026-11-17: as listed in §1.2 (Water Code §10910, §10722.4, §10735.2, §12924; CWA
  §303(d)/§305(b) through the 2026 Integrated Report; SB 19).
- Benchmarks read 2026-11-17: as listed in §1.3.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3b, §6c, §10 ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/packages/map-controls/README.md` · `strata/docs/troubleshooting.md`.
