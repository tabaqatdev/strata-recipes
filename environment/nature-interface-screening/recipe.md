# Recipe — Nature Interface Screening (Environment)

> **State: RECIPE COMPLETE (2026-11-15, parts EV.11 §1 + EV.12 §2–§8).** Buildable. Self-contained: it reads
> only `strata/`, `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md`.
> `Template: triage-console` (read-only "screening matrix"). Port **8151**. No old recipe exists, so there is
> no archive. **§1.8 records what the recipe-time probe changed in §1's figures** (read it before §1.3's table).

## 1. Study

### 1.0 The question in one line

*For every site and supplier location we load: which of TNFD's five sensitive-location criteria does it
meet — in, near (n km straight-line), not in the mapped layers, or not assessed — on which layer at which
vintage, so that we know which locations go forward to LEAP Evaluate?*

- **Decision it drives:** the **carry-to-Evaluate list** — per location, *carry* or *not now*, with the
  criteria that justify it. Made by the **TNFD / nature lead** (Director of Sustainability, Head of Nature, or a
  water-stewardship lead) at a California food, consumer-goods or retail company that already uses free
  screening filters or buys per-run proximity reports. The Chief Sustainability Officer signs the TNFD report;
  a board nature working group asks for the shortlist. **Second user:** a bank's environmental & social risk
  analyst screening client locations the same way (the bank is a user here, never the persona of the
  category's reporting app).
- **Unit:** the **location × criterion cell** (one row per location, one column per criterion, four states).
  Never a disclosure figure.
- **Template:** `triage-console`, read-only "screening matrix" — map upper-left, per-criterion evidence detail
  right, the big table below (location · type · five criterion cells · meets *k* · carry tick), a ≥ *k* quick
  filter. The carry tick is local state, never a shared write.

### 1.1 Sibling collisions (standalone prose)

The category's **reporting app** walks a sustainability statement one disclosure figure at a time: a slide per
datapoint with a caption card, a four-state breakdown counted over the portfolio, the evidence chip, a
re-perform list and a per-figure decision (use as-is · with limitation · not reportable). Its
biodiversity slide lists the sites and the named sensitive areas they touch, and its water slide counts sites
in high-stress basins — each as **one aggregate with its site list**. This app has **none of those devices**:
no slide, no caption card, no datapoint id, no clause figure, no use / limitation decision, no portfolio
aggregate printed as "the" number. It owns what the reporting app is forbidden: **the table of locations
against all five criteria, the "meets at least *k*" filter and the carry-to-Evaluate tick.** Both apps may
share the same four-state classifier and the same local layer-pack pattern — a shared domain method, not a
shared screen.

The category's **farmland app** owns the class-to-class transition matrix, the comparability ribbon and the
county or subbasin ledger. This app's table is locations against criteria, never class against class; it
computes no acreage change. Where the "rapid decline" criterion needs a change between two land-cover years,
it reads one named comparable pair at the location only, prints the pair, and never draws a matrix or a
ribbon.

Elsewhere, a **real-estate land-bank app** owns sketching an acquisition footprint and a clearability state;
this app screens an operating portfolio or supply base loaded as a list, with no sketch, no parcel and no
development constraint. An **energy corridor app** owns centerline bands and hosting capacity, and an
**industry network app** owns open/close node scenarios, insets and service bands; this app's suppliers are
screened for nature only, never for coverage or disruption. A **mining compliance app** owns a statutory rule
cascade; here the TNFD criteria are parallel columns, not a cascade.

### 1.2 What the standard actually asks — TNFD LEAP Locate, read

Read on 2026-11-15 from TNFD, *Guidance on the identification and assessment of nature-related issues: the
LEAP approach*, **Version 1.1, October 2023** (the full PDF; tnfd.global's HTML pages were blocked). Page
numbers are the PDF's.

| Item | What it literally says | What it means for this app |
|---|---|---|
| **Definition** (p.57) | Sensitive locations are *"Areas important for biodiversity, including species; and/or Areas of high ecosystem integrity; and/or Areas of rapid decline in ecosystem integrity; and/or Areas of high physical water risks; and/or Areas of importance for ecosystem service provision, including benefits to Indigenous Peoples, Local Communities and stakeholders."* | The five columns, in this order and with these names |
| **Threshold** (p.57) | *"Only one criterion needs to be met to constitute a sensitive location."* | **A location meeting ≥ 1 criterion is a TNFD sensitive location.** The ≥ *k* filter is the customer's own prioritisation inside that set — never TNFD's definition (finding 2) |
| **Datasets** (Table 4, pp.58–60) | *"These are only example datasets… The list provided is not exhaustive."* Biodiversity: WDPA/OECMs, KBAs, IUCN Red List, STAR; critical habitat, HCV/HCS "would meet some of the criteria… not mapped globally" (fn 28). Integrity: Red List of Ecosystems, EII, EAI, EHI, ErII, BII, "at a landscape scale… such as an ecoregion". Ecosystem services: ICCAs, LANDex, LandMark, ENCORE, InVEST, TESSA, Critical Natural Asset layers. Water: *"limited water availability, flooding and poor quality of water"*; Aqueduct, WWF Water Risk Filter | National/state registers are legitimate substitutes, named as such. Every California layer here is a **proxy for a named TNFD example**, and the detail panel says which one |
| **L1–L4** (pp.42–43) | L1 span of the business model and value chain · L2 dependency and impact screening · L3 interface with nature · **L4 interface with sensitive locations**: *"which of these are in ecologically sensitive locations? And which of our direct operations are in sensitive locations?"* L4 covers (i) direct operations anywhere and (ii) value-chain locations in moderate/high dependency and impact sectors (p.57) | The app is **L4**. L1–L2 are the customer's (which list they load); L3 is the map. A "type" column (own site · supplier) is required |
| **Output** (pp.41, 64) | *"A list and/or map of assessment locations"* including *"All sensitive locations… that meet the TNFD criteria"*; Locate "helps organisations filter and prioritise", producing *"a broader set of assessment locations to take into the Evaluate phase"*. Locations are to be reviewed again after Evaluate | Exactly the **Locate list** export and the carry tick |
| **Priority locations** (Fig. 20, p.61) | Sensitive locations **plus** material locations = "Priority locations for Strategy D disclosure" | Materiality comes from Evaluate/Assess — **this app never labels a location "priority"**; it labels it "sensitive (criteria met)" and "carried to Evaluate" |
| **Strategy D** (as reproduced p.154) | *"Disclose the locations of assets and/or activities in the organisation's direct operations and, where possible, upstream and downstream value chain(s) that meet the criteria for priority locations."* | Context only — the TNFD report is the record (SR-3) |
| **Rapid decline** (p.59) | *"areas with declining resilience of ecosystem service provision… potentially at risk of ecological tipping points. This could include areas that have declined to a low state of integrity."* No time window, no dedicated indicator; it shares the integrity datasets. **Fire is not mentioned** under this criterion | A fire perimeter is a disturbance, not a measured decline in integrity → finding 1 |
| **Area of influence** (Box 9, p.51) | Impacts *"can arise beyond the immediate site boundary"*; the area of influence *"may vary… and is often larger than the footprint of the site itself"* (points to IFC PS6). No fixed buffer | "Near *n* km" is the customer's choice, shown in every cell and export |
| **Data quality** (p.65) | Global datasets *"vary in quality, and some may be out of date or represent information at an inappropriate spatial scale"*; *"the models used, their limitations and the assumptions made… should be made transparent"*; no single global integrity reference — triangulate | SR-1 (vintage + method per cell) and SR-2 (checked / not checked) are TNFD's own transparency ask. TNFD has **no** sentence saying absence of data is not absence of sensitivity — that is our sector rule, stated as ours |

**Status (secondary sources, the TNFD news pages were blocked):** the ISSB announced it will build on TNFD's
work and TNFD finishes its technical work by Q3 2026 (Accounting Today, 2025-11-07, 733 adopters); the ISSB
published an exposure draft on 2026-10-22 for a non-mandatory practice statement drawing on TNFD, comments
to 2027-02-19 (Linklaters, 2026-10-23, "over 800" adopters). LEAP v1.1 remains the operative guidance for
Locate. **Other frameworks named, not led on:** SBTN Step 1 (context) · ESRS E4 (cross-reference only — the
figure belongs to the reporting app) · IUCN categories via PAD-US GAP status.

### 1.3 The stand-in supply base and the new number (the demo's aha)

**The stand-in (ruled R3, measured EV.04).** The EPA Greenhouse Gas Reporting Program, reporting year 2023,
lists **27 California facilities under NAICS 311 (food manufacturing)** inside the demo box (San Joaquin
Valley + Salinas Valley, approx. −122.0, 35.5 → −118.5, 38.0): tomato and fruit packers, dairies and cheese
plants, poultry, ingredients. They are labelled *"stand-in: public facilities play your supply base — load your
own list to replace it"*. Public record, real coordinates, filtered to California, labelled — never presented
as any named company's suppliers, and none of them is a target buyer. EPA FRS by NAICS (the original lead) is
intermittent, so GHGRP is the register (sector probe, EV.03/.04).

Two honest notes the screen must carry: (1) GHGRP lists only large emitters, so the stand-in is **large
processing plants (own-operation-type sites)**, not farms — the upstream farms that are a food company's
largest nature interface are exactly what the customer's own list adds; (2) the box catches 25 plants in San Joaquin
Valley counties (Merced, Fresno, Tulare, Kings, San Joaquin, Stanislaus), **one row with no county** (its name
says Turlock) and **one Santa Clara County plant** at the box edge — the only location meeting no criterion; EV.12 decides
whether the box or a county list frames the stand-in, and the count is re-measured there. No plant lies in
the Salinas Valley proper; the region label must not claim one.

**Measured 2026-11-12 (EV.04; same method as the reporting app).** Per location, per layer: `in` = the point
intersects; `near` = within 1,000 m straight-line; otherwise `not in`; a failed query = `not assessed`. A
criterion is `in` if any of its layers is `in`, else `near` if any is `near`.

| Criterion | Layers measured at EV.04 | in | near | not in | not assessed |
|---|---|---|---|---|---|
| 1 Biodiversity importance | PAD-US 4.1 fee GAP 1–2 · CPAD GAP 1–2 acres · CCED · USFWS critical habitat (final) · CDFW ACE biodiversity rank 5 | 3 | 5 | 19 | 0 |
| 2 Ecosystem integrity | CDFW ACE connectivity rank ≥ 4 · CEHC natural landscape blocks | 5 | 0 | 22 | 0 |
| 3 Rapid decline in integrity | CAL FIRE FRAP perimeters since 2016 (*proxy — see §1.6 finding 1*) | 0 | 0 | 27 | 0 |
| 4 Physical water risk | DWR critically overdrafted basins · WRI Aqueduct 4.0 baseline water stress ≥ High | 24 | 0 | 3 | 0 |
| 5 Ecosystem-service importance | none — no California-wide keyless layer (ruled `not assessed`, EV.04 gate) | 0 | 0 | 0 | **27** |

**Totals:** meets ≥ 1 criterion **26 of 27** · meets ≥ 2 **11 of 27** · meets ≥ 3 **0** · not-assessed cells
**27 of 135** (all criterion 5).

**The EV.04 gate ruled** the priority line at **≥ 2 criteria** (the demo story's "≥ 3" returns zero) and
criterion 5 **not assessed**, with the citation of the search that found no layer.

**The new number (the aha):** *"11 of 27 locations meet two or more of the sensitive-location criteria we
could assess — here they are, each cell with its layer and vintage — and every location carries
**two criteria we could not assess** (ecosystem services: no open California layer; rapid decline: no
comparable pair bound), named, so the ≥ 2 list is a floor, not a clearance."* (With the §1.6 finding-1
default, not-assessed cells become 54 of 135 and the ≥ 2 count is unchanged at 11, because criterion 3 was
`not in` for all 27.)

What the number teaches, and the demo must say it out loud: **criterion 4 is met almost everywhere in the
San Joaquin Valley (24 of 27)** — the valley floor is critically overdrafted groundwater under extremely high
baseline water stress. So the ≥ 2 list is in practice "water plus one nature criterion", and the
discriminating columns are biodiversity importance and integrity. That is a finding for the TNFD lead (water is
the region-wide interface; the site-specific question is the nature one), not a defect to hide.

Under TNFD's own threshold (one criterion is enough, §1.2) **26 of 27 are sensitive locations**; the ≥ 2 line is
the lead's prioritisation for Evaluate, and the screen labels it so. One benchmark scores all five criteria per
site (§1.4), but as modelled scores sent through an API, with no "not assessed" state. No reference product
gives this answer as one object the customer keeps: every cell in four states with its layer, vintage and
distance; the criteria that could **not** be assessed named per location; the ≥ *k* filter that says how many
unassessed cells it ignored; and a carry list exported as evidence — computed on the customer's own machine,
re-runnable, against public registers.

### 1.4 Reference solutions — read, not named (2026-11-15)

| Product (page read) | What it does (read) | What it does not do that this app does | Coexist |
|---|---|---|---|
| **IBAT Disclosure Preparation Report** (ibat-alliance.org/biodiversity-disclosure) | Maps to LEAP Locate + Strategy D; buffers by operation type (5 · 10 · 20 · 50 km, default 20); a site is sensitive if site + buffer overlaps a protected area or KBA or STAR exceeds global medians, then High/Med/Low. **States it "currently only assesses sensitive sites that are important for biodiversity"** — integrity, water and ecosystem services "must be considered separately". $1,000 (1 site) – $7,500 (≤ 1,000 sites) | One criterion of five, per run, list uploaded to the vendor | The model for honesty about scope. KBAs/WDPA/Red List are **the customer's own input**: an IBAT result can be loaded as the customer's criterion-1 evidence; never fetched (SR-5) |
| **IBAT Proximity / Multi-site** (ibat-alliance.org/services, /pricing) | Per-site overlap tables against PA, KBA, Red List; README of limitations; $750 / $5,000 PAYG, subscriptions $5k–$35k/yr | Biodiversity datasets only; a PDF/CSV per run | As above |
| **WWF Biodiversity + Water Risk Filters** (riskfilter.org; WWF RFS–TNFD technical guide, Jan 2024) | Free; 70 indicators; the guide maps 20 indicators to **all five** TNFD criteria; Assess needs location, sector and business importance per site, uploaded to an account | Indicator scores, not a four-state cell with layer vintage; the list leaves the perimeter; global resolution | A WWF score can sit beside the cell in the customer's narrative |
| **Munich Re Biodiversity & Nature Risk Edition** (munichre.services, latest item Dec 2025) | "Identify which of your sites are in 'ecologically sensitive locations' as defined by the TNFD"; **a score per criterion per site for all five**; integrity decline = average yearly BII decrease 2000–2020; API | The closest benchmark. Scores from a proprietary model via an API (sites sent out); no "not assessed" state; not re-performable against public registers | Coexist: a modelled global score vs. a re-performable public-register cell. Its BII-decline method is the reference for criterion 3 (finding 1) |
| **ENCORE** (encorenature.org) | "A key tool for TNFD's LEAP approach" — sector dependencies and impacts, depletion hotspots | Sector-level; it is L2 and Evaluate, not L4 | Upstream of this app (which sectors to load) |
| **GFW Pro** (WRI insight 2019; the app shell rendered empty) | Upload thousands of points/polygons; deforestation, fires, protected areas | Deforestation-centric, not the five criteria | Different question |
| **WRI Aqueduct** (wri.org/aqueduct) | Water Risk Atlas, CC BY 4.0 | Water only | **Bound** here as a criterion-4 layer |
| **LandGriffon** (landgriffon.com) | Agricultural supply-chain impact, data import, SBTN/TNFD alignment, open source | Modelled sourcing impact, no per-criterion cell | Different scope; this app models nothing |
| **NatureAlpha · NatureMetrics · S&P Nature & Biodiversity Risk** (vendor pages; S&P press 2023-05-10) | Vendor-held asset bases (8.5 M / 1.6 M assets) or site scores, heat maps, "TNFD-ready" | Scores on the vendor's asset base, not the customer's list kept local, no per-criterion four states described | Investor-side tools; different buyer |
| **Esri** (search snippets only; pages 403) | No packaged TNFD product found; a 2023 blog frames LEAP for ArcGIS | — | The incumbent estate; the Locate list's query URLs and the optional write-back work there |

**What the read shows:** one product (Munich Re) scores all five criteria per site; one (IBAT DPR) says plainly
what it does not check; **every one** needs the list uploaded or uses the vendor's own asset base. None gives a
**four-state cell with its layer, vintage and distance, the unassessed criteria named per location, computed
on the customer's machine and re-performable against public registers.** That combination is this app's
ground. Not opened: tnfd.global HTML, the TNFD Recommendations PDF (corrupt download), ifrs.org news (SSL),
GFW Pro app content, Esri / NatureServe pages (403), ISS ESG, Moody's, Iceberg Data Lab.

### 1.5 Honest scope (constraint 7 · SR-2 · SR-3 · SR-8)

- **Read-only.** The loaded list, the near distance, the filters and the carry ticks are local, labelled
  "local — not shared", and exported as the **Locate list** (location × criterion × state × layer × vintage ×
  licence × distance) as CSV + GeoJSON + a one-page PDF, titled "evidence for the TNFD report — Locate". The
  question needs no shared write. An optional write-back of the screened locations to the customer's **own**
  authenticated ArcGIS is documented in §5 and never required. **The write rule is answered.**
- **Not:** a TNFD disclosure of record, an IBAT report, an SBTN target validation, an ESRS figure, a species
  location service, a wetland jurisdictional determination, a land-use change ledger, an assessment of
  dependencies or impacts (that is LEAP Evaluate — this app stops at the carry list).
- **Absence is not clearance.** Four states only; "not assessed" is hatched and counted; each row lists the
  layers checked and not checked; KBAs, WDPA and IUCN Red List ranges are **the customer's own input**
  (IBAT-licensed), never fetched, so they are always on the "not checked" list for criterion 1. The words
  "clear", "no impact" and "no sensitive nature" never appear.
- **Sensitive species (SR-8).** CNDDB is public only at the 7.5-minute-quad generalisation; it is shown as
  context ("generalised by CDFW"), never counted as `in`, and never sharpened. The occurrence polygons are a
  subscription product → "not checked".
- **Distance, not catchment.** "Near" is straight-line *n* km (0.5 · 1 · 2), the customer's area-of-influence
  choice — not a hydrological or ecological catchment.
- **Licence (SR-5).** PAD-US public domain · CNDDB-by-quad, ACE significant habitats, critical habitat and
  Aqueduct CC BY 4.0 · ACE connectivity and CEHC carry CDFW use statements, no open licence · **CPAD / CCED:
  no licence published** (own terms) → never the sole source of a cell's `in` in a commercial demo unless the
  answer holds without it (the reporting app's rule, carried) · Annual NLCD via Esri's image service is under
  the service's terms (the USGS source is public domain) — §3 must name which one the app calls.
- **Market:** US-California (Central / San Joaquin Valley; the Salinas label is dropped unless EV.12's stand-in
  holds a Salinas site). TNFD is global; California is where the layers are verifiable. **English only** — a
  second-language audience is out of scope.

### 1.6 Findings that shape the design (for EV.12)

1. **Criterion 3 — fire perimeters are not "rapid decline".** TNFD describes rapid decline as declining
   integrity (shared integrity datasets; the closest benchmark uses yearly BII loss 2000–2020) and never names
   fire under it; California's valley and foothill systems are fire-adapted, so a perimeter is disturbance, not
   measured decline. **Default: criterion 3 renders `not assessed`** ("no comparable integrity pair bound"),
   with CAL FIRE perimeters shown as context only. **EV.12 probes one candidate:** Annual NLCD land-cover
   change (USGS, one product, annual 1985 → 2024/25 — a comparable pair by construction, SR-6) read **at the
   location only** — natural class → developed or cultivated between two named years inside the near distance
   — labelled *"proxy: land-cover loss, not integrity"*. It is bound only if a per-location read works keyless
   and the service terms (Esri image service vs. the USGS public-domain source) permit it; otherwise the
   default stands. Counts: ≥ 2 stays **11 of 27** either way (criterion 3 was `not in` for all 27);
   not-assessed cells go 27 → **54 of 135** under the default.
2. **The ≥ *k* filter is prioritisation, not the TNFD definition.** TNFD: one criterion makes a sensitive
   location (26 of 27 here). The table shows "sensitive (≥ 1)" as a fact column and "meets *k*" as the lead's
   filter (default *k* = 2, ruled), with the ignored not-assessed count beside it. The app never says
   "priority location" — that needs materiality from Evaluate (Fig. 20).
3. **Criterion 4 is region-wide in the valley (24 of 27)** and TNFD's water criterion also covers **flooding
   and water quality**, which neither bound layer measures. The criterion-4 cell lists flooding and quality as
   **not checked**; the demo states that water is the valley-wide interface and that biodiversity and integrity
   are the discriminating columns.
4. **Every layer is a named proxy.** TNFD's examples are global (WDPA, KBA, BII, EII, ENCORE); the California
   layers stand in for them. The detail panel names, per layer, the TNFD example it substitutes (PAD-US/CPAD
   for WDPA · critical habitat for IFC PS6 critical habitat · ACE rank 5 for biodiversity importance · ACE
   connectivity and CEHC landscape blocks for landscape-scale integrity · Aqueduct + DWR critically overdrafted
   basins for water availability).
5. **Criterion 5 stays `not assessed`** (EV.04 gate): TNFD's examples (ENCORE, InVEST, TESSA, Critical
   Natural Asset layers, ICCA/LandMark) have no keyless California-wide equivalent; CAL FIRE's forest
   ecosystem-services layer is forest-only and a grant-priority map, not an importance layer — shown as
   context at most.
6. **A "type" column (own site · supplier) is required** — L4 asks for direct operations anywhere and
   value-chain locations in moderate/high-dependency sectors. The stand-in rows are all "own-operation-type
   plant"; the customer's file supplies the type.
7. **The stand-in frame** (box vs. county list, Santa Clara edge row, null-county row, no Salinas site) is
   re-measured at EV.12; the region label follows the data.

### 1.7 Verdict

**The pick holds (KEEP, sharpened).** Nothing invalidates it; the closest benchmark scores all five criteria but
as an uploaded, modelled score, which leaves this app's four-state, local, re-performable ground intact. Three
things reshape the design for EV.12: criterion 3 defaults to `not assessed` (fire is not decline) unless an
Annual NLCD comparable pair binds; the ≥ *k* filter is labelled as the lead's prioritisation beside TNFD's
one-criterion definition; criterion 4 lists flooding and water quality as not checked. The write rule is
answered (no shared write).

### 1.8 Resolved at recipe time (2026-11-15, re-probed — §4)

The recipe probe ran 2026-11-15 10:47–10:51Z, **three days after** the 2026-11-12 measurement in §1.3. Every
layer answered with the same OID field, the same `lastEditDate` and the same bound-`where` count as on
2026-11-12 (§4.1). Four rulings follow from it; they **supersede §1.3's table and totals**.

1. **CCED leaves the classifier.** On 2026-11-12 criterion 1 counted conservation easements (CCED). Two
   locations were `near` on criterion 1 **only** through a CCED easement. CCED publishes no licence (own terms,
   like CPAD), and the licence rule says an own-terms layer may never be the only thing that puts a location in
   a cell. Most California easements are also working-land easements (GAP 3–4), not areas important for
   biodiversity. So CCED is shown as **context** (named in the detail panel, never counted), the same as in the
   category's reporting app. **CPAD stays** in criterion 1: every answer holds without it (§4.6).
2. **The stand-in is framed by county, not by a box.** The supply base is **every GHGRP reporting-year-2023
   facility under NAICS 311 whose point falls inside one of the eight San Joaquin Valley counties** (San
   Joaquin, Stanislaus, Merced, Madera, Fresno, Kings, Tulare, Kern), the county taken from the county polygon,
   not EPA's text field. Result: **30 locations**. Against the old box (27), the Santa Clara edge plant leaves,
   the row with no county (Turlock) is placed in Stanislaus by its polygon, and four plants join (three in Kern,
   one in Lodi, San Joaquin County). No plant lies in Madera County. The region label is **"San Joaquin
   Valley (8 counties)"**. "Salinas" is dropped (no plant there).
3. **Criterion 3 stays `not assessed`** (§1.6 finding 1, the default). The Annual NLCD candidate was probed
   (§4.8): Esri's land-cover image answers a per-point read without a key (`getSamples`), but (a) a per-point
   read sends the location to Esri, which the sites-stay-inside rule forbids for a loaded list, and a 30 m
   raster for the whole state cannot be packed locally within budget; (b) the service publishes no copyright
   or licence text, so its terms are Esri's, not the USGS source's; (c) USGS's own MRLC WMS serves only a
   1985–2023 **change-count** summary, not a named from→to pair; and (d) land-cover loss is not integrity
   decline. Criterion 3 renders `not assessed — no comparable integrity pair bound`. CAL FIRE perimeters since
   2016 are **context** (1 of 30 locations within 1 km).
4. **The headline, re-measured** (eight-county frame, near = 1 km, criteria 1, 2 and 4 assessed):

| Criterion | in | near (≤ 1 km) | not in the mapped layers | not assessed |
|---|---|---|---|---|
| 1 Biodiversity importance (PAD-US · CPAD · critical habitat · ACE rank 5) | 3 | 4 | 23 | 0 |
| 2 Ecosystem integrity (ACE connectivity ≥ 4 · CEHC landscape blocks) | 5 | 0 | 25 | 0 |
| 3 Rapid decline | 0 | 0 | 0 | **30** |
| 4 Physical water risk (critically overdrafted basins · Aqueduct ≥ High) | 28 | 0 | 2 | 0 |
| 5 Ecosystem-service importance | 0 | 0 | 0 | **30** |

**Meets ≥ 1: 30 of 30 · meets ≥ 2: 10 of 30 · meets ≥ 3: 0 · not-assessed cells 60 of 150.** At 0.5 km
≥ 2 is 8; at 2 km it is 14 (and ≥ 3 is 2). Without CPAD: identical.

**The aha, as the app says it:** *"10 of 30 locations meet two or more of the three criteria we could assess
— each cell with its layer, vintage and distance — and every location carries two criteria we could not
assess (rapid decline: no comparable pair bound; ecosystem services: no open California layer), so this list
is a floor, not a clearance."* Under TNFD's threshold (one criterion is enough) all 30 are sensitive
locations; criterion 4 is met by 28 of 30, so the ≥ 2 list is in practice "water plus one nature criterion".

---

## 2. UI design spec

`Template: triage-console`, read-only **"screening matrix"**. Family: **table-first**. The map sits in the
upper part (about 55 % of the height) with a detail panel on its right. The big table sits below. There is no
status queue and no record write. The cells are **computed, never edited**. The only mark a user makes, the
**carry to Evaluate** tick, is local and exported. Light theme by default: a working table read for long
stretches. The §6 screenshots check it against dark.

**The signature loop.** The table lists one row per location: **location · type · five criterion cells (four
states each) · meets *k* · carry ☐**. Quick filters (criterion ▾ · state ▾ · meets ≥ *k*) narrow the table and
the map together. Click a row and the map frames that location (`rowSelect` → `zoomTo` + `flash`). Click a
location on the map and its row is selected (`featureSelect` → row). Either way the **detail panel** shows,
criterion by criterion, each layer's answer: state, distance, area name, vintage, licence, the TNFD example it
stands in for, and the layers checked and not checked. Click a criterion's column header and the map shows
that criterion's layers. Tick **carry to Evaluate**, and the Locate-list count updates. **Export** writes the
Locate list.

**The three demo moments this must make possible.**
1. *Orient.* The app opens on the table and the map. The map shows the San Joaquin Valley's eight counties and
   30 stand-in locations, coloured by "meets *k*". The stand-in badge reads *"stand-in: public food-processing
   plants play your supply base — load your own sites or suppliers to replace it"*. The header reads *"30
   locations · 7 counties · EPA GHGRP reporting year 2023 (stand-in)"* (the frame is 8 counties; Madera holds no
   plant). The five column headers name TNFD's criteria.
2. *The aha.* The app opens at the wizard's default **meets ≥ 2** (§5.0), so the
   first table already shows 10 rows. The presenter switches meets *k* **off** → all 30 rows, then back to
   **≥ 2** → 10 rows; the aha is that click, 30 → 10. The filter line reads **"10 of 30
   locations meet ≥ 2 of the 3 criteria assessed · 60 cells not assessed (rapid decline 30 · ecosystem services
   30) — not counted, named"**. Beside it, a fact line: *"Sensitive under TNFD's definition (one criterion
   met): 30 of 30"*. A click on *Liberty Packing* opens the detail panel. Criterion 1 reads *in · ACE
   biodiversity rank 5, hex 30657, Great Valley (south) · ACE 3 (2024) · CDFW terms · stands in for: areas
   important for biodiversity (KBA/STAR not checked — paid register)*. Criterion 4 reads *in · San Joaquin
   Valley – Delta-Mendota (5-022.07), critically overdrafted · and Aqueduct Extremely High (> 80 %)*. Criterion 4
   also lists *flooding · water quality — not checked*.
3. *The export.* The user ticks the 10 as *carry to Evaluate*. The footer count reads *"Carry to Evaluate: 10
   (local — not shared)"*. **Export ▾** writes the Locate list as CSV + GeoJSON + a one-page PDF titled
   *"Evidence for the TNFD report — Locate (stand-in supply base)"*.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's own
> system. Optional write-back goes only to the customer's own authenticated ArcGIS and is never required.
> **Seeded state**, if any, meets four conditions: seeded · derived from published public records, never
> invented geometry · filtered so it cannot attach to the wrong feature · labelled on screen ("stand-in: a
> public list plays yours"). It is never mixed into a measured figure. **Every figure is re-performable** —
> its layers and layer ids, vintage, method (intersect · straight-line buffer *n* km · from→to between two
> named vintages) and compute time, on screen and in every export; a runtime fetch shows its time of fetch,
> and a failed fetch keeps the last good copy and says so. **Absence is not clearance** — an answer is
> *in · near (n km, straight-line) · not in the mapped layers · not assessed*; "not in the mapped layers"
> lists the layers checked and the layers not checked; the words "clear", "no impact" and "no sensitive
> nature" never appear. **Licence per layer** — public domain, CC-BY, own terms or non-commercial, shown in
> the layer row; a non-commercial layer never feeds a headline figure; a paid register (IBAT, KBA, Red List
> ranges) is the customer's own input, never fetched. **Comparable vintages only** — a change across a
> methodology break is not offered, and the app says why. **Sensitive species stay generalised** — shown at
> the publisher's generalisation, never sharpened, no zoom-to-point on suppressed records. **The customer's
> file stays on this machine** — no row is sent to a geocoder, tile host or screening service. **Distance,
> not catchment** — "near" is straight-line unless a named hydrological unit is used. **No modelling, no EO
> pipeline, no emissions** — we serve and explain products others generate, and every derived layer names
> its producer. **Never truncate silently** ("+N more"; registers cap at 2,000 rows — page them). **Keyless
> only**: a gated feed is labelled, never substituted. **English only.** **Not a sustainability statement,
> not an assurance opinion, not a TNFD disclosure of record, not a GHG inventory, not a CEQA determination,
> not a wetland jurisdictional determination, not the FMMP or Williamson record, not an SBTN validation.**
> **Every map** carries the standard map controls (zoom in · zoom out · home | layers · basemap · legend ·
> full screen, top-right, never reordered or hidden), the full keyless basemap catalog through the gallery
> (Follow the theme · Recommended · More basemaps, ≤ 3 recommended extras — imagery from `usgs-imagery`,
> not the non-commercial Esri imagery), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint fills — chosen by screenshot), tools only where §2 argues for them,
> and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "evidence for
> <the document that is the record>".

**The sector rules, as this app binds them (SR-1…SR-8).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Re-performable evidence** | Every cell object carries `layers` (service URL + layer id + `where`), `vintage` per layer (§3), `method` (point intersect · straight-line distance *n* m, ArcGIS `distance` + `units=esriSRUnit_Meter` semantics), `computedAt` and `source` (`local layer pack`, with its build time). The detail panel shows **the public query a reviewer can run** for that location × layer (copy · open). For the stand-in, **Re-run now** re-queries the public services and compares cell by cell. A failed live fetch keeps the pack answer and says *"live re-run failed at 14:02 — showing the layer pack built 2026-…"* | Each detail line: *"in · ACE rank 5 hex 30657 · intersect · ACE 3 (2024-07-30) · CDFW terms · computed 10:52 from the layer pack built …"*; the evidence chip under the table: layers · vintages · method · computed | One row per location × criterion × layer: state, distance, area name, layer URL + `where`, vintage, licence, method, near distance, source, compute time, query URL |
| **SR-2 Absence is not clearance** | **Every cell is one of the four states.** A criterion's state is the strongest of its layers (`in` > `near` > `not assessed` > `not in`), so a missing layer never makes a cell look cleaner. Criteria 3 and 5 are `not assessed` for every location, with the reason. Every cell lists the layers **checked** and **not checked** (criterion 1 always lists KBAs, STAR and IUCN Red List ranges, which are paid registers; criterion 4 always lists flooding and water quality). The ≥ *k* filter counts only `in` and `near` and **says how many not-assessed cells it ignored**. A location outside California, or in a layer that did not load, is `not assessed`, never `not in` | Four-state glyphs **● in · ◐ near 0.8 km · ○ not in the mapped layers · ▨ not assessed** (hatched); the filter line; the checked / not-checked list in the detail | `state` column with exactly the four values; `layers_checked` and `layers_not_checked` per row; the filter line in the PDF |
| **SR-3 Not of record** | *"Screening evidence for LEAP Locate — your TNFD report is the record."* Not a TNFD disclosure, not an IBAT report, not an SBTN validation, not an ESRS figure, not a species location service, not a wetland determination, not a land-use change ledger, not LEAP Evaluate. The app never says **"priority location"** (that needs materiality from Evaluate); it says *"sensitive (criteria met)"* and *"carried to Evaluate"* | Persistent footer, never dismissible | Title *"Evidence for the TNFD report — Locate"*; the first CSV row; the PDF footer |
| **SR-4 Sites stay inside** | The customer's list (CSV `location_id,name,lat,lon[,type][,county]`, or GeoJSON points) is parsed in the browser and classified **against the local layer pack** that `server.mjs` serves from its own disk. **No request carrying a row, or a coordinate derived from one, leaves for a third party.** Re-run now is disabled for a loaded list (*"would send your coordinates to public services — the query URLs are listed for you to run"*). The stand-in's coordinates are EPA's public ones, so its live re-run is allowed | *"Your list stays on this machine — nothing you load is sent anywhere"*; the stand-in badge on the header, the location layer, the legend and the filter line | Filename `…-stand-in-…` while the stand-in is loaded; header line *"computed with your list (local)"* once a file is loaded |
| **SR-5 Licence per layer** | A licence tag on every layer (§3). WDPA is **not used** (non-commercial). KBAs, STAR and IUCN Red List ranges are the customer's own input, named as not checked, never fetched; an IBAT result the customer already holds is out of scope for this release (no import). **CPAD** is "own terms — no licence published": it is counted, and the filter line states the ≥ *k* figure **without it** (identical on the stand-in). If the two ever differ, the headline uses the figure without CPAD and shows the CPAD-inclusive one second. **CCED** is context only | Licence tag in each detail line and in the Layers drawer; *"holds without CPAD"* on the filter line | `licence` column per row; the without-CPAD figure in the PDF |
| **SR-6 Comparable vintages** | Criterion 3 (rapid decline) needs a **named comparable pair**. None is bound (§1.8), so it renders `not assessed — no comparable integrity pair bound`. CAL FIRE perimeters are drawn as context and never counted. A loaded previous Locate list (the app's own JSON) is compared **only** when every layer id and vintage matches; otherwise *"not comparable — layer version changed: <layer> <old> → <new>"* | The criterion-3 header tooltip and every criterion-3 cell; the comparison line | `comparable` + `comparability_note` columns when a previous list is loaded |
| **SR-7 Standards spoken** | TNFD LEAP v1.1 Locate (L4; the five criteria by TNFD's names; *"only one criterion needs to be met"*) · SBTN Step 1 (context) · ESRS E4 (cross-reference only) · IUCN categories via PAD-US GAP status | Column headers carry TNFD's criterion names; the About quotes the definition and the date read | PDF cover: TNFD LEAP v1.1, criterion definitions, the ≥ *k* line labelled *"the lead's prioritisation, not TNFD's definition"* |
| **SR-8 Sensitive species generalised** | CNDDB appears only at CDFW's 7.5-minute-quad generalisation, as the quad name and its element count in the detail panel. Never counted, never a point, never zoomed to | *"generalised by CDFW to the 7.5-minute quad"* | Quad code and name only; no coordinates on any species row |

**Sibling devices this app must not carry.** The category's reporting app walks a sustainability statement
one disclosure figure at a time: a slide per datapoint, a caption card, a per-figure decision (use as-is ·
with limitation · not reportable). **None of these appears here.** There are no slides, no caption card, no
datapoint id, no disclosure figure printed as "the" number, and no use or limitation decision. The category's
farmland app owns the class-to-class transition matrix, the comparability ribbon and the county ledger. This
table is **locations against criteria, never class against class**, and the app computes no acreage change. A
real-estate land-bank app owns sketching an acquisition footprint and a clearability state: there is no
sketch, no parcel and no constraint here. An industry network app owns open/close node scenarios, insets and
service bands: the suppliers here are screened for nature only. A mining compliance app owns a statutory rule
cascade: the TNFD criteria here are parallel columns, not a cascade. No status queue: the carry tick is a local
mark, never a workflow state written anywhere.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** A one-row header. Below it, the **map** (left, about 55 % of the height) and the
**detail panel** (right of the map; opens at 420 px, 340–640 px, resizable). The standard cluster sits
top-right **inside the map**, left of the detail panel, so the panel never covers it. The Layers / Basemap
drawer opens over the map on the cluster's side (the right edge, as the package places it),
one at a time. Below both, the **table** fills the width (a
horizontal grip between map and table sets the split: the table opens at 45 % of the height, 30–70 %, drag
or arrow keys). The footer and the Locate-list count sit under the table.

```
┌ HEADER: Nature Interface Screening · list ▾ (stand-in: 30 locations · load sites/suppliers) · near [0.5][1][2] km ·
│         compare ▸ · [Export ▾] · ◐ · About                                                                              ┐
│ "local — not shared" · "Your list stays on this machine — nothing you load is sent anywhere" · [stand-in] · TNFD LEAP — Locate │
├ MAP (~55 %) ─────────────────────────────────────────────── ┌ map-controls ──┐ ┬ DETAIL (420 px, resizable) ──────────────┤
│                                                              │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │ Liberty Packing · Merced · own-op. plant │
│  locations by meets k: ◆3+ ◆2 ◇1 ◇0, ▨ any not assessed      └────────────────┘ │ meets 2 of 3 assessed · 2 not assessed   │
│  the selected criterion's layers on (faint fills)                               │ ─ 1 Biodiversity importance ── ● in      │
│  counties outline (8)                                                           │   ACE rank 5 · hex 30657 · Great Valley… │
│                                                              scale ▭            │   checked: PAD-US · CPAD · crit. hab · ACE│
│                                                                                 │   not checked: KBA · STAR · Red List      │
│                                                                                 │ ─ 2 Integrity ──────────── ○ not in      │
│                                                                                 │ ─ 3 Rapid decline ──────── ▨ not assessed│
│                                                                                 │ ─ 4 Water risk ──────────── ● in         │
│                                                                                 │ ─ 5 Ecosystem services ─── ▨ not assessed│
│                                                                                 │ context: CNDDB quad (generalised) · CCED │
│                                                                                 │ [query URLs ▸] · [Re-run now]             │
├══════════════════════════════════════════ grip ═════════════════════════════════┴───────────────────────────────────────────┤
│ FILTERS: criterion ▾ · state ▾ · meets ≥ [1][2][3] · "10 of 30 meet ≥ 2 of 3 assessed · 60 cells not assessed — named"   │
│          Sensitive under TNFD (one criterion met): 30 of 30 · holds without CPAD                                            │
│ TABLE: location            type       1 Biodiv.   2 Integrity  3 Decline  4 Water   5 Eco-serv.  meets k   carry ☐         │
│        Liberty Packing     own-op.    ● in        ○            ▨          ● in      ▨            2 (+2 n/a) ☑              │
│        Ingomar Packing     own-op.    ◐ 0.6 km    ○            ▨          ● in      ▨            2 (+2 n/a) ☑              │
│        …                                                                                       +N more (never silent)     │
├────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Carry to Evaluate: 10 (local — not shared) · FOOTER: Screening evidence for LEAP Locate — your TNFD report is the record.  │
└ STATUS (transient: "re-run 240 of 240 — identical" · "live re-run failed — showing the layer pack") ────────────────────────┘
```

**Phone (≤ 640 px).** The header wraps to two rows (list ▾ and near stay on row 1). The local and list lines
and the footer wrap and are never hidden. The map takes 45 vh with the cluster top-right. The table becomes a
**card list** (one card per location: name, type, five glyph cells in a row with their criterion numbers,
meets *k*, carry toggle ≥ 44 px). The detail panel opens as a full-screen sheet with a back button. Filters
collapse into a "Filters (2)" button.

**Columns (fixed order — TNFD's).** `location` · `type` (own site · supplier · own-operation plant (stand-in))
· `1 Biodiversity importance` · `2 Ecosystem integrity` · `3 Rapid decline in integrity` · `4 Physical water
risk` · `5 Ecosystem-service importance` · `meets k` (count of `in`/`near` among the assessed criteria, with
"(+n n/a)") · `carry to Evaluate` ☐. Sort by any column; the default sort is meets *k* descending, then name.
The user cannot add, remove or reorder criterion columns.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "screening", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Nature Interface Screening" } } },
      { "kind": "widget", "widget": { "id": "list", "type": "upload", "props": { "title": "Your sites / suppliers (replaces the stand-in)", "mapping": { "id": "location_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "near", "type": "filter", "props": { "label": "Near (straight-line)", "options": ["0.5 km", "1 km", "2 km"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "previous", "type": "upload", "props": { "title": "Compare with a previous Locate list (JSON)" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "55" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray", "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
                             "scale": { "units": "metric" } } } } },
        { "kind": "panel", "dock": "right", "width": 420, "minWidth": 340, "maxWidth": 640, "title": "Evidence by criterion", "children": [
          { "kind": "widget", "widget": { "id": "detail", "type": "feature-info", "props": { "title": "Evidence by criterion", "emptyText": "Select a location in the table or on the map" } } } ] } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "45" }, "children": [
        { "kind": "widget", "widget": { "id": "quick", "type": "filter", "props": { "label": "Criterion · state · meets ≥ k", "multiple": true } } },
        { "kind": "widget", "widget": { "id": "matrix", "type": "table", "props": { "oidField": "location_id", "columns": "§2.1 fixed order", "virtualize": true } } } ] },
      { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "State · layer · vintage" } } } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Screening evidence for LEAP Locate — your TNFD report is the record." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

The registry `table` renders plain values; the four-state glyph cells and the carry column are a new-widget
block with a fallback (§2.8). `feature-info` tracks `rowSelect` / `featureSelect`, but the per-criterion
evidence layout is app-local (§2.8).

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A field notebook kept in a working table: off-white paper, a deep green accent, tabular
numerals in the counts. The four states are the only saturated marks, and every state is **glyph + text +
colour**, never colour alone (● in · ◐ near *n* km · ○ not in the mapped layers · ▨ not assessed, hatched).
The state colours match the category's other screening palette so a reader moving between the apps reads the
same state the same way; the accent differs (green here, navy in the reporting app).

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1d5c4a", "secondary": "#555b57", "success": "#3e5568", "info": "#1d5c4a",
              "warning": "#8a4f00", "danger": "#9a2d12", "light": "#f5f6f3", "dark": "#111412" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-15T10:51:55Z (WCAG 2.x relative luminance;
Node script; text on the panel, the app background, the zebra row and the selected row — literal output):

```
light fg       #1b1e1c panel 16.81 · bg 15.50 · zebra 14.75 · selected 13.65
light muted    #555b57 panel 6.95 · bg 6.41 · zebra 6.10 · selected 5.64
light accent   #1d5c4a panel 7.83 · bg 7.22 · zebra 6.87 · selected 6.36
light in       #9a2d12 panel 7.61 · bg 7.02 · zebra 6.68 · selected 6.18
light near     #8a4f00 panel 6.56 · bg 6.05 · zebra 5.76 · selected 5.33
light notin    #3e5568 panel 7.77 · bg 7.16 · zebra 6.82 · selected 6.30
light na       #5c5c5c panel 6.69 · bg 6.16 · zebra 5.87 · selected 5.43
light standin  #6d3a8c panel 7.97 · bg 7.35 · zebra 7.00 · selected 6.47
light carry    #1d5c4a panel 7.83 · bg 7.22 · zebra 6.87 · selected 6.36
dark  fg       #e8ebe7 panel 14.02 · bg 15.42 · zebra 12.80 · selected 10.24
dark  muted    #a6ada8 panel 7.35 · bg 8.09 · zebra 6.71 · selected 5.37
dark  accent   #7fd1b2 panel 9.36 · bg 10.30 · zebra 8.55 · selected 6.84
dark  in       #ff9a7a panel 8.15 · bg 8.97 · zebra 7.44 · selected 5.95
dark  near     #f2b65e panel 9.33 · bg 10.27 · zebra 8.52 · selected 6.82
dark  notin    #a9bfd2 panel 8.88 · bg 9.77 · zebra 8.11 · selected 6.49
dark  na       #b4b4b4 panel 8.13 · bg 8.94 · zebra 7.42 · selected 5.94
dark  standin  #d2a8f0 panel 8.50 · bg 9.36 · zebra 7.77 · selected 6.21
dark  carry    #7fd1b2 panel 9.36 · bg 10.30 · zebra 8.55 · selected 6.84
worst 5.33 light near on selected
```

Backgrounds: light panel `#ffffff`, bg `#f5f6f3`, zebra `#eef1ec`, selected row `#dcebe4`; dark panel
`#1a1e1c`, bg `#111412`, zebra `#212622`, selected `#1f3a30`. **Worst case 5.33:1** (light `near` on the
selected row); every pair clears 4.5:1 in both modes. The build re-measures in the browser (paint each pair
into a 1×1 canvas; fail below 4.5:1).

**Data colours (identical in both themes; halos change).** Locations: `esriSMSDiamond` 9 px by **meets *k*
assessed** — 3+ filled `--in`, 2 filled `--near`, 1 hollow 2 px `--notin`, 0 hollow 2 px `--na`; a location
with any `not assessed` criterion (all of them today, criteria 3 and 5) keeps its colour and gets no extra
mark (the table carries the hatch — a map-wide hatch would say nothing). Halo 1.5 px white (light) /
`#111412` (dark). Never `esriSMSPath`. Criterion layers, alpha ≤ 50/255 (polygon-fill rule), shown only when
their criterion header is selected: PAD-US GAP 1–2 `#2e7d32` · CPAD GAP 1–2 outline-only 1 px `#558b2f` ·
critical habitat `#ad1457` + 1 px outline · ACE rank 5 hexes `#6a1b9a` · ACE connectivity ≥ 4 hexes `#00838f` ·
CEHC landscape blocks `#1b5e20` outline 1 px · critically overdrafted basins `#4e342e` outline 1.5 px ·
Aqueduct ≥ High `#e65100` · context CAL FIRE perimeters since 2016 `#bf360c` outline dashed · context CCED
outline dotted `#827717`. Counties 1 px `#868e96`. The selected location gets a `flash` ring and a 3 px
`--accent` halo.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**, and it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "metric" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-15), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The detail panel sits **beside** the map (it shrinks the map, never overlays it), so it cannot cover the cluster; asserted in §6. The table sits below the map |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-imagery`: to see what a plant and its surroundings actually are (orchards, wetland edges, river corridors); public domain, used instead of the non-commercial Esri imagery. `usgs-topo`: rivers, sloughs and refuges by name; public domain. `osm`: street detail to find a plant. The gallery's *Recommended* group also shows the package's own recommended entries, which include Esri (tagged `non-commercial`); the app adds only these three and changes nothing in the package |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: criterion layers are faint fills under small diamonds, which a colourful ground drowns. Checked against `osm` by screenshot in §6 (flip to `osm`/`osm-dark` only on that evidence, recorded there). The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** Search: the table is the finder (sort, filter, and typing a name in the table's filter box). Locate: nobody is located. **Measure: not used** — every `near` cell prints its computed straight-line distance; a hand measurement would be a second, unrecorded method, and the near distance is a header choice (0.5 · 1 · 2 km). Draw: sketching is a sibling's device. Print: the PDF export is the print product |
| Scale bar | **On, metric**: every `near` is a straight-line distance in km |
| Drawer | The controls' Layers/Basemap drawer: resizable (260–520 px), arrow-key operable. The app's own grips: detail panel 340–640 px, map/table split 30–70 % — all drag- and arrow-key operable, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: close the About → close the query-URL list → close the Export menu → close an open filter menu → collapse "+N more" → release the selected location (row + map + detail) → restore a hidden/isolated legend entry. ("+N more" lives inside the selected location's detail, so it must close before the location. The stand-in never shows "+N more"; the suite tests it with a one-row list.) Esc never clears the carry ticks, the filters' values, the near distance or the loaded list |
| Layers | One `LayerDescriptor` per layer, top first: `flash`, `selected`, `locations`, `critical-habitat`, `padus`, `cpad`, `ace5`, `ace-conn`, `cehc`, `cob`, `aqueduct`, `fire-ctx`, `cced-ctx`, `counties`. Each has `about` (what · publisher · vintage · licence · coverage · the TNFD example it stands in for), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]`. Criterion headers toggle visibility through the store, never by removing layers |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds one map snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 14, scale: { units: "metric" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `matrix` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "locations", key: "location_id" }` | The map frames the location and flashes it; a second click (empty `oids`) releases | `table` emits `rowSelect`; `zoomTo`/`flash` dispatchers ship |
| 2 | `map` | `featureSelect` | `matrix` | select row (app-local) | `{ layerId: "locations", key: "location_id" }` | The row is selected and scrolled into view; a hidden row (filtered out) shows *"filtered out — reset the filters to see its row"* | map is a bus sink; row adopt app-local |
| 3 | `matrix` / `map` | `rowSelect` / `featureSelect` | `detail` | show evidence (app-local) | — | The five criterion blocks with per-layer state, distance, area name, vintage, licence, TNFD proxy, checked / not checked, context, query URLs | `feature-info` tracks both; per-criterion layout app-local |
| 4 | `matrix` | column-header click (`categorySelect`) | `map`, `legend` | show criterion layers (app-local) | `{ criterion: 1…5 }` | That criterion's layers on, the others off; header marked; criteria 3 and 5 show context layers and the reason | app-local |
| 5 | `quick` | `filterChange` | `matrix`, `map` | `filter` | `{ criterion?, state?, minK: 1 \| 2 \| 3 }` | Table and map narrow together; the filter line reads *"10 of 30 meet ≥ 2 of 3 assessed · 60 cells not assessed — named"* | `filter` dispatcher ships; `definitionExpression` on `locations` |
| 6 | `near` | `filterChange` | every cell | reclassify (app-local) | `{ nearM: 500 \| 1000 \| 2000 }` | `near` cells, meets *k* and the filter line recompute; the chip says *"≤ 2 km straight-line — your area-of-influence choice"*; Aqueduct stays intersect-only | app-local |
| 7 | `matrix` | carry tick (`recordsChange`) | footer count, export model | update Locate list (app-local) | `{ location_id, carry }` | *"Carry to Evaluate: 10 (local — not shared)"* | `recordsChange` ships |
| 8 | `list` | `recordsChange` | `map`, `matrix`, every cell | replace stand-in + reclassify locally | rows with coordinates; others counted | Stand-in badge gone; *"your list (local) · 212 locations · 3 rows have no coordinates — not placed"*; Re-run now disabled | `upload` publishes an output |
| 9 | `detail` | Re-run now (app-local) | cells, status | live re-query + compare | stand-in only | *"re-run 240 of 240 — identical"* (30 locations × 8 counted layers at the current near distance), or the differing location × layer pairs listed | app-local |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "locate-list" }` | CSV + GeoJSON + PDF (+ JSON for #11) | `export` has no dispatcher; app-local |
| 11 | `previous` | `recordsChange` | filter line | comparability check (app-local) | previous Locate-list JSON | *"previous list: 9 of 30 carried — comparable"* or *"not comparable — layer version changed: CPAD June 2025 → June 2026"* | app-local |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (manifest §6c) |

**Keyboard.** `↑`/`↓` move the row cursor · `Enter` selects / releases · `Space` toggles carry on the row ·
`1`–`5` select a criterion header (its layers on the map) · `K` cycles meets ≥ 1 / 2 / 3 / off · `L` `B` `G`
`F` the map keys · `Esc` unwinds one step per press (§2.4). **Deep link:** `?k=&criterion=&near=&loc=`
round-trips. Carry ticks are **not** in the URL: they are local state, exported, never shared by link.

### 2.6 The classifier, the cells and the designed states

**Classifier (one function, `classify(location, layer, nearM)`).** `in` = the point intersects a feature of
the layer that passes its `where`. Otherwise `near` = the straight-line distance from the point to the nearest
such feature ≤ `nearM` (distance to the polygon edge, geodesic — the same semantics as the ArcGIS `distance` +
`units=esriSRUnit_Meter` query used for re-performance). Otherwise `not in`. `not assessed` = the layer did not
load, or the location is outside the layer's coverage (all bound layers cover California; a location outside
California is `not assessed` on every layer, never `not in`). **Aqueduct is intersect-only** (`in` · `not in` ·
`not assessed`): a basin's stress applies inside it. An Aqueduct basin labelled "No Data" or "Arid and Low
Water Use" → `not assessed` for that layer, with the label.

**Criterion state.** The strongest state among the criterion's layers, `in` > `near` > `not assessed` >
`not in`. **Criteria 3 and 5 are `not assessed` for every location** by construction (no bound layer), with
fixed reasons:
- 3 — *"not assessed — no comparable integrity pair bound (TNFD: declining integrity; fire perimeters are
  shown as context, not decline)"*.
- 5 — *"not assessed — no open California-wide ecosystem-service-importance layer (TNFD examples ENCORE,
  InVEST, TESSA, Critical Natural Assets: none keyless for California)"*.

**Meets *k*.** The number of criteria whose state is `in` or `near`. Printed as *"2 (+2 n/a)"*: the count,
then the number of `not assessed` criteria it could not count. **Sensitive (TNFD)** = meets ≥ 1, a fact
column in the PDF and the filter line. **The ≥ *k* filter** (default *k* = 2, the lead's prioritisation) is
labelled *"your prioritisation for Evaluate — TNFD's definition is one criterion"*.

**Detail lines (per criterion, per layer).** `glyph state · area name (type) · distance if near · vintage ·
licence · "stands in for: <TNFD example>"`. Area names: PAD-US `Unit_Nm` (`Des_Tp`, GAP `GAP_Sts`) · CPAD
`UNIT_NAME` (`AGNCY_NAME`) · critical habitat `comname` (`listing_status`, `pubdate`) · ACE rank 5 `Eco_Name`,
hex `Hex_ID` · ACE connectivity `Eco_Name`, hex `Hex_ID`, rank `Connectivity_rank` · CEHC block `Id`
(`AREA_acres` ac) · basin `Basin_Subbasin_Name` (`Basin_Subbasin_Number`) · Aqueduct `bws_label` (`pfaf_id`).
Duplicates collapse with a count; more than 3 names → "+N more" in the line, the full list on click.

**TNFD proxies (shown per layer).** PAD-US / CPAD GAP 1–2 → *protected areas (TNFD example: WDPA)* · critical
habitat → *critical habitat (IFC PS6, TNFD fn 28)* · ACE biodiversity rank 5 → *areas important for
biodiversity (KBA / STAR not checked)* · ACE connectivity ≥ 4 and CEHC landscape blocks → *landscape-scale
integrity (TNFD examples: EII, BII at ecoregion scale)* · critically overdrafted basins + Aqueduct ≥ High →
*limited water availability (TNFD examples: Aqueduct, WWF Water Risk Filter)*.

**Not checked (always listed).** Criterion 1: Key Biodiversity Areas, STAR, IUCN Red List ranges (paid
registers — your own input); CNDDB occurrence polygons (subscription). Criterion 2: Red List of Ecosystems,
BII / EII (global models, not bound). Criterion 4: **flooding · water quality**. Wetlands (NWI) are not
packable (38.6 M polygons) and a per-location query would send the location to USFWS: listed under criterion
2 as *"wetlands (NWI) — not checked"*.

**Designed states.**
- *Layer pack missing or stale.* *"Layer pack not found — cells cannot be computed. Run the pack build
  (README)."* Every cell `not assessed`, never `not in`, and the filter line says *"0 of 30 can be counted"*.
- *A layer failed to load.* Its lines read *"PAD-US did not load (HTTP 503 at 11:52)"*; the criterion state
  follows the strongest-state rule.
- *Loaded list, rows without coordinates.* Counted and listed (*"3 rows have no coordinates — not placed"*),
  never geocoded.
- *Loaded list, rows outside California.* `not assessed` on every layer: *"outside the layers' coverage
  (California)"*.
- *Loaded list, no type column.* Type reads *"not given"*; the PDF says so.
- *Filter returns none.* *"0 of 30 meet ≥ 3 of 3 assessed · 60 cells not assessed — named"*: a result like any
  other, never "no sensitive locations".
- *Live re-run failed / differs.* The status line says so; the pack answers stay (last-good); differing pairs
  are listed with both answers.
- *Previous list not comparable.* The SR-6 line, naming the layer and both versions.
- *More rows than fit.* The table virtualises; the count line always shows the total; nothing is cut.

**Forbidden strings** (asserted absent in the DOM and the exports): "clear", "no impact", "no sensitive
nature", "priority location", "compliant", "certified", "score".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `table` (the matrix) | **The signature**: one row per location, five four-state criterion cells, meets *k*, carry |
| `filter` | Quick filters (criterion · state · meets ≥ *k*) and the near distance |
| `feature-info` (detail) | Per-criterion evidence for the selected location |
| `map` + `mapControls` | One map; §2.4 |
| `legend` | State glyphs · layer · vintage; click hides a layer (struck through), shift-click isolates, Esc restores; cells never move |
| `upload` | The customer's sites / suppliers (browser-only) and a previous Locate list (JSON) |
| `button` + `menu` | Export ▾ (CSV · GeoJSON · PDF · JSON); query URLs ▸; Re-run now |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Detail panel (340–640 px); the map/table split (30–70 %) |
| `text` | Local / list lines, filter line, footer, designed states, About |
| Processing (point-in-polygon, point-to-polygon distance) | In the domain module, against the local layer pack; no engine, no third-party call |
| Export / report | CSV + GeoJSON + PDF + JSON (§5.7) |
| `setUrlParam` / deep link | `?k=&criterion=&near=&loc=` |
| `kpi` / `gauge` / stat strip | Not used: the filter line is a sentence with its denominator and its ignored cells |
| `chart` | Not used: a screening list is a table, not a distribution |
| `bookmarks` / `page-nav` / slides | **Not used: the reporting app's device** |
| `swipe` / `compare` / insets | Not used: one map |
| `views` / `autoPlay` / `splash` | Not used |
| `carto` / `query` / `date-filter` / time slider | Not used: no time dimension; criterion 3 has no bound pair |
| `data-actions` / `share` | Not used: Export is the action; the deep link carries no ticks |
| search · locate · measure · draw · print | Off (§2.4) |
| Routing / catchment / "upstream of" | **Not used**: straight-line distance only; no hydrological unit is claimed beyond the basins themselves |
| Buffer / hexbin / hotspot / weighted overlay / suitability / scoring | **Never**: meets *k* is a count of criteria met, not a score; no weights |
| Land-cover change / transition matrix | **Never**: the farmland app's device; criterion 3 stays `not assessed` |
| Emissions / water-volume calculation | **Never** (SR-3) |
| Live polling / `StreamDataSource` | Not used: vintaged registers, no live feed |
| `updateRecord` / status writes | **Never**: the carry tick is local |
| `edit` · `@strata/auth-arcgis` | **Optional write-back only** (§5.10): the screened locations to the customer's own authenticated ArcGIS; never required, off by default |
| Arcade | Not used: renderers are field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`state-matrix`** (the table's cell renderer): four-state glyph cells with text (`● in`, `◐ 0.8 km`, `○`,
   `▨`) and a hatched background for `not assessed`; a `meets k` cell with "(+n n/a)"; a carry checkbox column;
   column-header click emits `categorySelect`. **Fallback:** the registry `table` with text values
   (`in` · `near 0.8 km` · `not in` · `not assessed`) and a separate carry list; loses the hatch and the header
   click (criterion layers then toggle from the Layers drawer).
2. **`criterion-detail`**: five criterion blocks with per-layer lines, proxies, checked / not checked,
   context, query URLs and Re-run now. **Fallback:** `feature-info` with a flat attribute list per layer.
3. **`filter-line`**: the sentence with denominator, ignored not-assessed cells, the TNFD fact line and
   "holds without CPAD". **Fallback:** `text` updated by the filter handler.

---

## 3. Data sources

Nine bound layers, two context layers and the stand-in register, all keyless. Every ArcGIS layer answered
with CORS for `Origin: http://localhost:8151` on 2026-11-15 (§4). "OID" is what each service declares, never
assumed.

**How the app reads them — the local layer pack (SR-4).** A per-location query to a public service would
send a customer's supplier coordinates to a third party. So the screening layers are **extracted at build
time into a local layer pack** (`app/data/pack/`: one GeoJSON per layer cell, EPSG:4326,
`geometryPrecision=6`, split into 0.5° cells with an index, so the browser fetches only the cells its
locations fall in, from `server.mjs`, same origin). The browser classifies locally. **Budget: ≤ 450 MB on
disk** (estimate ≈ 340 MB: PAD-US GAP 1–2 ≈ 58, CPAD GAP 1–2 ≈ 114, critical habitat CA box ≈ 53, ACE rank 5
≈ 8, ACE connectivity ≥ 4 ≈ 14, CEHC ≈ 60 unsized, basins ≈ 3, Aqueduct CA box ≈ 17, counties ≈ 5, context
layers ≈ 10). If over, the build stops and prints the sizes. **Do not generalise geometry** (it moves the
in/near edge and breaks re-performance). `manifest.json` records per layer: URL, `where`, OID field, feature
count (must equal the live `returnCountOnly`, within the pack envelope where one is used), fetch time,
`lastEditDate`, vintage text, licence and the TNFD proxy line. A null geometry in a page is re-fetched once by
id; a second null is reported (never silently dropped).

| # | Role (layer id) | Authority | URL (layer) + `where` | Fields bound | OID (declared) | Vintage | Licence (SR-5) | Empty / failure state | Traps |
|---|---|---|---|---|---|---|---|---|---|
| D0 | **Stand-in supply base** (`locations`) | US EPA, GHGRP via Envirofacts | `https://data.epa.gov/efservice/PUB_DIM_FACILITY/STATE/CA/YEAR/2023/JSON`, filtered `naics_code` starting `311` → 39 statewide → point-in-county (D10) in the 8 San Joaquin Valley counties → **30** | `facility_id` (→ `location_id`) `facility_name` `latitude` `longitude` `county` (text, may be null) `naics_code` `parent_company`; type = "own-operation plant (stand-in)" | none (not ArcGIS); key `facility_id` | reporting year 2023 (`year > 2023` count 0) | public domain | fetch fails → keep the last snapshot, exit non-zero | T1 T2 T3 |
| D1 | **C1 · protected areas** (`padus`) | USGS GAP, PAD-US 4.1 (fee) | `https://services.arcgis.com/v01gqwM5QqNysAAi/arcgis/rest/services/Fee_Managers_PADUS/FeatureServer/0` · `State_Nm='CA' AND GAP_Sts IN ('1','2')` (2,062) | `Unit_Nm` `Des_Tp` `GAP_Sts` `Mang_Name` | `OBJECTID` | PAD-US 4.1 (USGS data release 2025, doi 10.5066/P96WBCHS); lastEdit 2026-04-22 | public domain | layer missing → `not assessed` | T4 T5 T6 |
| D2 | **C1 · protected areas, state** (`cpad`) | GreenInfo Network CPAD, CDFW-hosted copy | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/CPAD_Holdings_wm/FeatureServer/0` · `(GAP1_acres+GAP2_acres)>0` (79,145) | `UNIT_NAME` `AGNCY_NAME` `GAP1_acres` `GAP2_acres` | **`FID`** | "CPAD – www.calands.org, June 2026"; lastEdit 2026-08-07 | **own terms — no licence published**; figure shown without it | as D1 | T7 T8 |
| D3 | **C1 · critical habitat** (`critical-habitat`) | USFWS (ECOS), final designations | `https://services.arcgis.com/QVENGdaPbd4LUkLV/arcgis/rest/services/USFWS_Critical_Habitat/FeatureServer/0` · `status='Final'` (803 national; packed inside the CA envelope) | `comname` `sciname` `listing_status` `pubdate` | `OBJECTID` | per-designation `pubdate`; lastEdit 2026-10-21 | public domain (US federal) | as D1 | T9 |
| D4 | **C1 · biodiversity rank** (`ace5`) | CDFW ACE 3, Terrestrial Biodiversity Summary ds2739 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds2739_fpu/FeatureServer/0` · `BioRankEco=5` (12,765 of 63,890) | `Hex_ID` `BioRankEco` `Eco_Name` | `OBJECTID` | ACE 3; lastEdit 2024-07-30 | CDFW terms (use limitations stated, no licence named): cite ACE | as D1 | T10 |
| D5 | **C2 · connectivity** (`ace-conn`) | CDFW ACE 3, Terrestrial Connectivity ds2734 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds2734_fpu/FeatureServer/0` · `Connectivity_rank>=4` (21,354 of 63,890) | `Hex_ID` `Connectivity_rank` `Eco_Name` `Pct_Natural_Landscape_Block` | `OBJECTID` | ACE 3; lastEdit 2025-12-19 | CDFW terms: cite ACE | as D1 | T10 T11 |
| D6 | **C2 · natural landscape blocks** (`cehc`) | CDFW / Caltrans CEHC ds621 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds621_fpu/FeatureServer/0` · `1=1` (304) | `Id` `AREA_acres` | `OBJECTID` | CEHC (2010 study); lastEdit 2023-11-03 | CDFW terms: cite CEHC | as D1 | T12 |
| D7 | **C4 · critically overdrafted basins** (`cob`) | DWR, SGMA Bulletin 118 | `https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_CriticallyOverdraftedBasins/FeatureServer/0` · `1=1` (21) | `Basin_Subbasin_Number` `Basin_Subbasin_Name` | `OBJECTID` | DWR critically overdrafted designation; layer lastEdit null → fetch time printed | public (State of California, DWR) | as D1 | T13 |
| D8 | **C4 · water stress** (`aqueduct`) | WRI Aqueduct 4.0 Baseline Annual, Esri-hosted | `https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/aqueduct_water_risk/FeatureServer/1` · packed `gid_0='USA'` inside the CA envelope −124.5,32.5,−114,42.1 (356); `in` ⇔ `bws_cat >= 3` | `pfaf_id` `bws_cat` `bws_label` | `OBJECTID` | Aqueduct 4.0 (baseline); lastEdit 2026-03-04 | CC BY 4.0 (item `licenseInfo`) | "No Data" / "Arid and Low Water Use" → `not assessed` | T14 T15 |
| D9 | **Context · fire perimeters since 2016** (`fire-ctx`) | CAL FIRE FRAP | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0` · `YEAR_>=2016` (4,266) | `FIRE_NAME` `YEAR_` `GIS_ACRES` | `OBJECTID` | lastEdit 2026-07-28 | public (State of California) | context only — never a cell | T16 |
| D10 | **Frame · counties** (`counties`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` · `1=1` (58) | `County` `FIPS` | `OBJECTID` | static | public | — | T3 |
| C1 | **Context · CNDDB quad** (detail only) | CDFW CNDDB-tracked Elements by Quad ds2853 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds2853_fpu/FeatureServer/0` (quads) + `/1` (element table) | `QUADCODE` `QUADNAME`; table `QuadCode` `CommonName` `FedStatus` `CalStatus` | `OBJECTID` | lastEdit 2026-11-02 | CC BY 4.0 (cite BIOS) | — | T17 |
| C2 | **Context · conservation easements** (`cced-ctx`) | GreenInfo Network CCED, CDFW-hosted | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/CCED_wm/FeatureServer/0` · `1=1` (23,645) | `sitename` `esmthldr` | **`FID`** | "CCED – June 2026"; lastEdit 2026-08-07 | **own terms — no licence published** | context only — never a cell | T7 T18 |

**Proprietary lane (the customer's own).** The site / supplier list (CSV `location_id,name,lat,lon[,type]
[,county]`, or GeoJSON points with those properties) loads in the browser through `upload`, replaces D0 and is
classified against the local pack. It is never sent anywhere; no geocoder is injected.

**Not bound, and why.** WDPA (non-commercial terms). KBAs, STAR, IUCN Red List ranges (IBAT, paid): named as
not checked, the customer's own input. CNDDB occurrence polygons (CDFW subscription). The "Protection Status
by GAP Status Code" service (PAD-US **v3.0** under a "PAD-US" name; rejects `State_Nm`). NWI (not packable;
per-location query would disclose the location). Annual NLCD land cover / change (Esri image service: a
per-point read discloses the location, no licence text on the service; USGS MRLC WMS: change-count summary
only, not a named pair — §1.8). CAL FIRE *Reducing Wildfire Risks to Forest Ecosystem Services* (forest-only
grant-priority map, not an importance layer). Groundwater-dependent-ecosystem layers (ecosystems, not
service importance; regional extents). EPA FRS (intermittent spatial queries; GHGRP carries coordinates).

---

## 4. Verify — commands and literal responses

Probed **2026-11-15 10:47:45–10:51:19Z (12:47–12:51 local)** by Node 20 `fetch` with `Origin:
http://localhost:8151` and `User-Agent: strata-ev12-probe/1.0`, retry ×3 on transport errors: **1,278
requests, 0 retries**. The same layers were measured on 2026-11-12 (10:24, 10:45 and 11:44 local); the
comparison is in §4.6. Gap from the earlier measurement: **3 days**.

### 4.1 Layer metadata and bound counts — every bound layer

```
### run 2026-11-15T10:47:45.028Z (local Sun Nov 15 2026 12:47:45)
meta padus -> 200 ACAO=* name="PADUS4_1FeeManagers" oid=OBJECTID max=2000 lastEdit=2026-04-22T17:59:12.730Z | where State_Nm='CA' AND GAP_Sts IN ('1','2') count=2062
meta cpad  -> 200 ACAO=* name="CPAD_Holdings_wm" oid=FID max=2000 lastEdit=2026-08-07T04:08:36.758Z | where (GAP1_acres+GAP2_acres)>0 count=79145
meta ch    -> 200 ACAO=* name="Final Critical Habitat Features" oid=OBJECTID max=1000 lastEdit=2026-10-21T13:56:59.690Z | where status='Final' count=803
meta ace5  -> 200 ACAO=* name="Terrestrial Biodiversity Summary _ ACE _ ds2739" oid=OBJECTID max=2000 lastEdit=2024-07-30T17:38:33.292Z | where BioRankEco=5 count=12765
meta conn  -> 200 ACAO=* name="Terrestrial Connectivity _ ACE _ ds2734" oid=OBJECTID max=2000 lastEdit=2025-12-19T18:56:43.228Z | where Connectivity_rank>=4 count=21354
meta cehc  -> 200 ACAO=* name="Natural Landscape Blocks - California Essential Habitat Connectivity (CEHC) [ds621]" oid=OBJECTID max=2000 lastEdit=2023-11-03T20:47:04.489Z | where 1=1 count=304
meta cob   -> 200 ACAO=http://localhost:8151 name="i08_CriticallyOverdraftedBasins" oid=OBJECTID max=1000 lastEdit=null | where 1=1 count=21
meta aq    -> 200 ACAO=* name="Baseline Annual" oid=OBJECTID max=750 lastEdit=2026-03-04T02:08:14.185Z | where bws_cat>=3 count=9389
meta cced  -> 200 ACAO=* name="CCED_Release_wm" oid=FID max=2000 lastEdit=2026-08-07T03:19:20.260Z | where 1=1 count=23645
meta fire  -> 200 ACAO=* name="California Fire Perimeters (all)" oid=OBJECTID max=2000 lastEdit=2026-07-28T00:11:48.856Z | where YEAR_>=2016 count=4266
meta cnty  -> 200 ACAO=http://localhost:8151 oid=OBJECTID max=1000 count=58
meta cnq0  -> 200 ACAO=* oid=OBJECTID lastEdit=2026-11-02T21:30:30.975Z
```

(Aqueduct `bws_cat>=3` 9,389 is the whole layer; the pack keeps the US rows inside the CA envelope.)

### 4.2 Fields and layer facts (sector probe, 2026-11-12 10:24 local — unchanged on 2026-11-15)

```
PADUS4_1FeeManagers  copyright="U.S. Geological Survey (USGS) Gap Analysis Project (GAP), 2025, Protected Areas Database of the United States (PAD-US) 4.1: U.S. Geological Survey data release, https://doi.org/10.5066/P96WBCHS"
  fields: OBJECTID:OID, ... Mang_Name:String, ... Des_Tp:String, ... Unit_Nm:String, Loc_Nm:String, State_Nm:String, ... GAP_Sts:String, ... IUCN_Cat:String, ...
  count where=State_Nm='CA' -> 19257 · groupBy GAP_Sts -> 1:23 · 2:2039 · 3:355 · 4:16840
  groupBy IUCN_Cat -> Unassigned=16962 · V=1830 · Other Conservation Area=355 · IV=77 · III=18 · II=9 · VI=5 · Ib=1
CPAD_Holdings_wm  objectIdField=FID  copyright="California Protected Areas Database (CPAD - www.calands.org). June 2026."
  fields: FID:OID, ... UNIT_NAME:String, ... AGNCY_NAME:String, ... GAP1_acres:Double, GAP2_acres:Double, GAP3_acres:Double, GAP4_acres:Double, ...
Final Critical Habitat Features  objectIdField=OBJECTID maxRecordCount=1000
  fields: OBJECTID:OID, singlmulti, comname, sciname, spcode, vipcode, entity_id, unit, subunit, unitname, subunitname, status, leadoffice, ..., fedreg, pubdate, effectdate, vacatedate, accuracy, source_id, objectid_1, listing_status, ...
Terrestrial Biodiversity Summary _ ACE _ ds2739  fields: OBJECTID:OID, Hex_ID:Double, BioRankEco:Integer, ... Eco_Name:String, Jepson_Eco:String, County:String ...
CNDDB-tracked Elements by Quad _ ds2853 (/0)  fields: OBJECTID,QUADCODE,QUADNAME,Shape__Area,Shape__Length
  /1 row -> {"OBJECTID":1,"ElmType":"Animals - Birds","SciName":"Strix occidentalis occidentalis","CommonName":"California Spotted Owl","FedStatus":"Proposed Endangered; Proposed Threatened","CalStatus":"None","QuadCode":"3211665","QuadName":"MORENA RESERVOIR",...}
Terrestrial Connectivity _ ACE _ ds2734  fields: OBJECTID:OID, Hex_ID:Double, Connectivity_rank:SmallInteger, Sq_Miles:Double, Eco_Sect:String, Eco_Name:String, Jepson_Eco:String, County:String, Pct_channelized_Omniscape:String, Species_movement:String, Pct_Natural_Landscape_Block:Single, ...
  sample row: {"OBJECTID":1,"Hex_ID":49911,"Connectivity_rank":2,"Sq_Miles":2.5,"Eco_Name":"Mojave Desert","County":"SAN BERNARDINO","Pct_Natural_Landscape_Block":91.39454, ...}
Natural Landscape Blocks - CEHC [ds621]  fields: OBJECTID:OID, Id:Integer, AREA_acres:Double, Shape__Area:Double, Shape__Length:Double
  sample row: {"OBJECTID":1,"Id":1,"AREA_acres":10487.1523896, ...}
i08_CriticallyOverdraftedBasins  copyright="California Department of Water Resources"
  fields: OBJECTID:OID, Basin_Number:String, Basin_Subbasin_Number:String, Basin_Name:String, Basin_Subbasin_Name:String, ..., critical_flag:String, ...
California Fire Perimeters (all)  fields: OBJECTID:OID, YEAR_:SmallInteger, STATE:String, AGENCY:String, UNIT_ID:String, FIRE_NAME:String, ..., GIS_ACRES:Single, ...
CCED_Release_wm  objectIdField=FID  copyright="California Conservation Easement Database CCED - www.calands.org/CCED.  June 2026."
Baseline Annual (Aqueduct /1)  wkid=4326 maxRecordCount=750 fields (237) incl. pfaf_id:Integer, gid_0:String, name_1:String, bws_raw, bws_score, bws_cat:Double, bws_label:String
  item licenseInfo "Creative Commons by Attribution 4.0 International (CC BY 4.0)" · accessInformation "Aqueduct 4.0, World Resources Institute (WRI)"
  cv box groupBy bws_label -> Arid and Low Water Use 2 · Extremely High (>80%) 16 · High (40-80%) 9 · Low - Medium (10-20%) 5 · Low (<10%) 8 · Medium - High (20-40%) 8 · No Data 1
CA_Counties  objectIdField=OBJECTID · count 58 · fields include County:String, FIPS:String
CNDDB by quad: layers [(0,'CNDDB-tracked Elements by Quad _ ds2853')] tables [(1,'... Extended Table')] · /1 count 85445
  licenseInfo="License: This work is licensed under Creative Commons Attribution 4.0 International License ..."
ACE (ds2739) licenseInfo="The ACE data is subject to certain assumptions and limitations ..." (no licence named)
```

### 4.3 The stand-in supply base (D0) and its frame

```
GHGRP CA RY2023 -> 200 ACAO=http://localhost:8151 rows 638
RY>2023 count -> [{"TOTALQUERYRESULTS":0}]
NAICS 311* statewide 39
NAICS 311* by polygon county: {"Merced":6,"Fresno":5,"Colusa":2,"Tulare":4,"Kern":3,"Solano":1,"San Joaquin":3,"San Diego":1,"Kings":4,"Santa Clara":1,"Imperial":2,"Yolo":1,"Stanislaus":5,"Los Angeles":1}
rows with null county field: 1012990 "California Dairies, Inc. - Turlock North" -> polygon Stanislaus
frame box 27 · frame SJV 8 counties 30 · in box not SJV: 1005517 Santa Clara · SJV not in box: 1002394 Kern, 1003187 Kern, 1004579 San Joaquin, 1004956 Kern
```

The eight-county frame is the stand-in (§1.8): Merced 6 · Fresno 5 · Stanislaus 5 · Tulare 4 · Kings 4 ·
San Joaquin 3 · Kern 3 · Madera 0 = **30**.

### 4.4 Per location, per layer (count at 0 / 500 / 1,000 / 2,000 m; Aqueduct intersect only)

```
1000066 INGOMAR PACKING COMPANY, LLC   Merced       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/1/1/2 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1000891 Olam West Coast Inc            Fresno       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1000903 Liberty Packing                Merced       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:1/2/2/2 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1000907 THE MORNING STAR PACKING CO (L Merced       box=y sjv=y | padus:0/0/0/3 cpad:0/0/0/5 ch:0/0/0/0 ace5:0/0/0/0 conn:1/2/2/4 cehc:0/0/0/1 cob:1/1/1/1 aq:1 cced:0/0/0/1 fire:0/0/0/0 | aq="Extremely High (>80%)"
1001735 HILMAR CHEESE COMPANY          Merced       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:0/0/0/0 aq:1 cced:0/0/0/1 fire:0/0/0/0 | aq="High (40-80%)"
1002205 FOSTER FARMS LIVINGSTON COMPLE Merced       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/1/1 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:0 cced:0/0/0/0 fire:0/0/0/0 | aq="Medium - High (20-40%)"
1002230 SAPUTO CHEESE USA INC          Tulare       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1002394 Frito-Lay COGEN PLANT          Kern         box=n sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/1 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1002874 LAND O\LAKES INCORPORATED      Tulare       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1003187 WM BOLTHOUSE FARMS, INC.       Kern         box=n sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1004262 SENSIENT NATURAL INGREDIENTS L Merced       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:0 cced:0/1/1/1 fire:0/0/0/0 | aq="Medium - High (20-40%)"
1004579 GENERAL MILLS - LODI PLANT     San Joaquin  box=n sjv=y | padus:0/1/1/1 cpad:0/2/9/11 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:0 cced:0/0/0/0 fire:0/0/0/0 | aq="Low - Medium (10-20%)"
1004832 J.G. Boswell Tomato Company Ki Kings        box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1004956 J.G. Boswell Tomato Company Ke Kern         box=n sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/1/1 | aq="Extremely High (>80%)"
1005517 Olam West Coast Inc            Santa Clara  box=y sjv=n | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:0/0/0/0 aq:0 cced:0/0/0/0 fire:0/0/0/0 | aq="Low - Medium (10-20%)"
1005644 Mizkan America Inc             San Joaquin  box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:1/1/1/3 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="High (40-80%)"
1005657 CALIFORNIA DAIRIES INC TIPTON  Tulare       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/1 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1005658 CALIFORNIA DAIRIES INC FRESNO  Fresno       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/1 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1005659 CALIFORNIA DAIRIES INC VISALIA Tulare       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:1/2/2/3 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1006445 ConAgra Foods Inc.             Stanislaus   box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/1/1 conn:0/0/0/0 cehc:0/0/0/0 cob:0/0/0/0 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="High (40-80%)"
1006447 DEL MONTE FOODS PLANT NUMBER 2 Kings        box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/2 aq:1 cced:0/0/1/2 fire:0/0/0/0 | aq="Extremely High (>80%)"
1006594 Leprino Foods - Lemoore West   Kings        box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/1 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1006836 CALIFORNIA DAIRIES INC TURLOCK Stanislaus   box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:0/0/0/0 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="High (40-80%)"
1006937 ConAgra Foods Inc.             Fresno       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/1 conn:1/1/1/6 cehc:0/0/0/1 cob:1/1/1/1 aq:1 cced:0/0/0/1 fire:0/0/0/0 | aq="Extremely High (>80%)"
1007461 STANISLAUS FOOD PRODUCTS COMPA Stanislaus   box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:1/2/4/5 cehc:0/0/0/0 cob:0/0/0/0 aq:0 cced:0/0/0/0 fire:0/0/0/0 | aq="Medium - High (20-40%)"
1010003 Los Gatos Tomato Products      Fresno       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1010345 Olam West Coast Inc            Kings        box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1010590 Ingredion Incorporated         San Joaquin  box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="High (40-80%)"
1012094 TomaTek / Neil Jones Food Comp Fresno       box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:1/1/1/2 cehc:0/0/0/0 cob:1/1/1/1 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="Extremely High (>80%)"
1012990 California Dairies, Inc. - Tur Stanislaus   box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:0/0/0/0 cehc:0/0/0/0 cob:0/0/0/0 aq:1 cced:0/0/0/0 fire:0/0/0/0 | aq="High (40-80%)"
1013489 Frito Lay Modesto              Stanislaus   box=y sjv=y | padus:0/0/0/0 cpad:0/0/0/0 ch:0/0/0/0 ace5:0/0/0/0 conn:1/2/4/5 cehc:0/0/0/0 cob:0/0/0/0 aq:0 cced:0/0/0/0 fire:0/0/0/0 | aq="Medium - High (20-40%)"
```

Each count is `…/query?where=<bound where>&geometry=<lon>,<lat>&geometryType=esriGeometryPoint&inSR=4326&
spatialRel=esriSpatialRelIntersects[&distance=<m>&units=esriSRUnit_Meter]&returnCountOnly=true&f=json`.
CCED and fire are context (never counted). The Santa Clara row (1005517) is outside the stand-in frame.

### 4.5 The computed reading (the headline numbers)

Criteria: 1 = padus · cpad · ch · ace5; 2 = conn · cehc; 4 = cob · aq (intersect only); 3 and 5 `not assessed`.

```
-- BOX N=27 near=1000 m: >=1 26 · >=2 9 · >=3 0 · c1 {"near":3,"notin":21,"in":3} · c2 {"notin":22,"in":5} · c4 {"in":24,"notin":3} · c3 n/a 27 · c5 n/a 27 · n/a cells 54 of 135
-- SJV N=30 near=1000 m: >=1 30 · >=2 10 · >=3 0 · c1 {"near":4,"notin":23,"in":3} · c2 {"notin":25,"in":5} · c4 {"in":28,"notin":2} · c3 n/a 30 · c5 n/a 30 · n/a cells 60 of 150
-- BOX N=27 near=500 m: >=1 26 · >=2 7 · >=3 0 · c1 {"near":1,"notin":23,"in":3} · c2 {"notin":22,"in":5} · c4 {"in":24,"notin":3} · c3 n/a 27 · c5 n/a 27 · n/a cells 54 of 135
-- SJV N=30 near=500 m: >=1 30 · >=2 8 · >=3 0 · c1 {"near":2,"notin":25,"in":3} · c2 {"notin":25,"in":5} · c4 {"in":28,"notin":2} · c3 n/a 30 · c5 n/a 30 · n/a cells 60 of 150
-- BOX N=27 near=2000 m: >=1 26 · >=2 12 · >=3 2 · c1 {"near":7,"notin":17,"in":3} · c2 {"notin":21,"in":5,"near":1} · c4 {"in":24,"notin":3} · c3 n/a 27 · c5 n/a 27 · n/a cells 54 of 135
-- SJV N=30 near=2000 m: >=1 30 · >=2 14 · >=3 2 · c1 {"near":9,"notin":18,"in":3} · c2 {"notin":24,"in":5,"near":1} · c4 {"in":28,"notin":2} · c3 n/a 30 · c5 n/a 30 · n/a cells 60 of 150
-- SJV N=30 near=1000 m without cpad: >=1 30 · >=2 10 · >=3 0 · c1 {"near":4,"notin":23,"in":3} · c2 {"notin":25,"in":5} · c4 {"in":28,"notin":2} · c3 n/a 30 · c5 n/a 30 · n/a cells 60 of 150

SJV @1 km per site: c1 c2 c4 | k
  1000066 INGOMAR PACKING COMPANY, LLC       Merced      c1=near c2=notin c3=na c4=in c5=na | k=2
  1000891 Olam West Coast Inc                Fresno      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1000903 Liberty Packing                    Merced      c1=in c2=notin c3=na c4=in c5=na | k=2
  1000907 THE MORNING STAR PACKING CO (Los B Merced      c1=notin c2=in c3=na c4=in c5=na | k=2
  1001735 HILMAR CHEESE COMPANY              Merced      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1002205 FOSTER FARMS LIVINGSTON COMPLEX    Merced      c1=near c2=notin c3=na c4=in c5=na | k=2
  1002230 SAPUTO CHEESE USA INC              Tulare      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1002394 Frito-Lay COGEN PLANT              Kern        c1=notin c2=notin c3=na c4=in c5=na | k=1
  1002874 LAND O\LAKES INCORPORATED          Tulare      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1003187 WM BOLTHOUSE FARMS, INC.           Kern        c1=notin c2=notin c3=na c4=in c5=na | k=1
  1004262 SENSIENT NATURAL INGREDIENTS LLC   Merced      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1004579 GENERAL MILLS - LODI PLANT         San Joaquin c1=near c2=notin c3=na c4=in c5=na | k=2
  1004832 J.G. Boswell Tomato Company Kings  Kings       c1=notin c2=notin c3=na c4=in c5=na | k=1
  1004956 J.G. Boswell Tomato Company Kern L Kern        c1=notin c2=notin c3=na c4=in c5=na | k=1
  1005644 Mizkan America Inc                 San Joaquin c1=in c2=notin c3=na c4=in c5=na | k=2
  1005657 CALIFORNIA DAIRIES INC TIPTON      Tulare      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1005658 CALIFORNIA DAIRIES INC FRESNO      Fresno      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1005659 CALIFORNIA DAIRIES INC VISALIA     Tulare      c1=in c2=notin c3=na c4=in c5=na | k=2
  1006445 ConAgra Foods Inc.                 Stanislaus  c1=near c2=notin c3=na c4=in c5=na | k=2
  1006447 DEL MONTE FOODS PLANT NUMBER 24    Kings       c1=notin c2=notin c3=na c4=in c5=na | k=1
  1006594 Leprino Foods - Lemoore West       Kings       c1=notin c2=notin c3=na c4=in c5=na | k=1
  1006836 CALIFORNIA DAIRIES INC TURLOCK     Stanislaus  c1=notin c2=notin c3=na c4=in c5=na | k=1
  1006937 ConAgra Foods Inc.                 Fresno      c1=notin c2=in c3=na c4=in c5=na | k=2
  1007461 STANISLAUS FOOD PRODUCTS COMPANY   Stanislaus  c1=notin c2=in c3=na c4=notin c5=na | k=1
  1010003 Los Gatos Tomato Products          Fresno      c1=notin c2=notin c3=na c4=in c5=na | k=1
  1010345 Olam West Coast Inc                Kings       c1=notin c2=notin c3=na c4=in c5=na | k=1
  1010590 Ingredion Incorporated             San Joaquin c1=notin c2=notin c3=na c4=in c5=na | k=1
  1012094 TomaTek / Neil Jones Food Companie Fresno      c1=notin c2=in c3=na c4=in c5=na | k=2
  1012990 California Dairies, Inc. - Turlock Stanislaus  c1=notin c2=notin c3=na c4=in c5=na | k=1
  1013489 Frito Lay Modesto                  Stanislaus  c1=notin c2=in c3=na c4=notin c5=na | k=1
```

Named areas for the ten locations meeting ≥ 2 (same run; `in` names at 0 m, `near` names at 1,000 m; 5-record
sample, so "+N more" applies at build):

```
  1000066 INGOMAR PACKING COMPANY, LLC | ace5(near): 30657 / 5 / Great Valley (south) | cob(in): 5-022.07 / SAN JOAQUIN VALLEY - DELTA-MENDOTA | aq(in): 774427 / 4 / Extremely High (>80%)
  1000903 Liberty Packing | ace5(in): 30657 / 5 / Great Valley (south) | cob(in): 5-022.07 / SAN JOAQUIN VALLEY - DELTA-MENDOTA | aq(in): 774427 / 4 / Extremely High (>80%)
  1000907 THE MORNING STAR PACKING CO (Los Banos) | conn(in): 30467 / 4 / Great Valley (south) | cob(in): 5-022.07 / SAN JOAQUIN VALLEY - DELTA-MENDOTA | aq(in): 774427 / 4 / Extremely High (>80%)
  1002205 FOSTER FARMS LIVINGSTON COMPLEX | ace5(near): 28174 / 5 / Great Valley (north) | cob(in): 5-022.04 / SAN JOAQUIN VALLEY - MERCED
  1004579 GENERAL MILLS - LODI PLANT | padus(near): Lodi Lake Park and Nature Area / LCA / 2 | cpad(near): Lodi Lake Park and Nature Area / Lodi, City of; Lodi Lake Park and Nature Area / Lodi, City of; Lodi Lake Park and Nature Area / Lodi, City of; Lodi Lake Park and Nature Area / Lodi, City of; Lodi Lake Park and Nature Area / Lodi, City of | cob(in): 5-022.01 / SAN JOAQUIN VALLEY - EASTERN SAN JOAQUIN
  1005644 Mizkan America Inc | ace5(in): 24361 / 5 / Great Valley (north) | cob(in): 5-022.01 / SAN JOAQUIN VALLEY - EASTERN SAN JOAQUIN | aq(in): 774423 / 3 / High (40-80%)
  1005659 CALIFORNIA DAIRIES INC VISALIA | ace5(in): 36679 / 5 / Great Valley (south) | cob(in): 5-022.11 / SAN JOAQUIN VALLEY - KAWEAH | aq(in): 774401 / 4 / Extremely High (>80%)
  1006445 ConAgra Foods Inc. | ace5(near): 25634 / 5 / Great Valley (north) | aq(in): 774423 / 3 / High (40-80%)
  1006937 ConAgra Foods Inc. | conn(in): 34976 / 4 / Great Valley (south) | cob(in): 5-022.08 / SAN JOAQUIN VALLEY - KINGS | aq(in): 774429 / 4 / Extremely High (>80%)
  1012094 TomaTek / Neil Jones Food Companies | conn(in): 32522 / 4 / Great Valley (south) | cob(in): 5-022.07 / SAN JOAQUIN VALLEY - DELTA-MENDOTA | aq(in): 774427 / 4 / Extremely High (>80%)
```

**The headline figures (the demo, literal):**

| Line | Figure |
|---|---|
| Sensitive under TNFD (one criterion met) | **30 of 30** |
| Meets ≥ 2 of the 3 assessed (near 1 km) | **10 of 30** — @0.5 km 8 · @2 km 14 |
| Meets ≥ 3 | **0** at 1 km (2 at 2 km) |
| Not-assessed cells | **60 of 150** (rapid decline 30 · ecosystem services 30) |
| Criterion 4 | in 28 of 30 (the valley-wide interface) |
| Without CPAD | identical |

### 4.6 Comparison with 2026-11-12 (three days earlier)

Every layer answered with the same OID field, `lastEditDate` and bound count as on 2026-11-12 (PAD-US
2,062 · CPAD 79,145 · critical habitat 803 · ACE rank 5 12,765 · basins 21 · counties 58; CNDDB lastEdit
2026-11-02). For the 27 box locations measured on both days, every intersect answer and every
criterion state at 1 km is the same once CCED is set aside (criterion 2 in 5 · criterion 4 in 24 · criterion 1
in 3 both days). The box figure differs from §1.3 (≥ 2: 11 → 9) **only** because CCED left criterion 1: on 2026-11-12, 1004262
(Sensient) and 1006447 (Del Monte) were `near` on criterion 1 through CCED alone (`cced:0/1/1/1` and
`cced:0/0/1/2` above). With CCED removed and the frame moved to the eight counties, the headline is 10 of 30.

### 4.7 Licence checks (SR-5)

```
aqueduct_water_risk item licenseInfo "Creative Commons by Attribution 4.0 International (CC BY 4.0)"
biosds2853_fpu (CNDDB by quad) licenseInfo="License: This work is licensed under Creative Commons Attribution 4.0 International License ..."
biosds2739_fpu (ACE) licenseInfo="The ACE data is subject to certain assumptions and limitations ..." (no licence named)
CPAD_Holdings_wm item licenseInfo="Disclaimer: The State makes no claims, promises, or guarantees about the accuracy, completeness, reliability, or adequacy of these data ..."
calands.org (2026-11-12): home page, Get CPAD / CCED Data page and site map — no terms, licence or attribution statement; footer "© 2026 GreenInfo Network"; calands.org/data/ HTTP 404
PAD-US 4.1: USGS data release (public domain); USFWS critical habitat, EPA GHGRP: US federal (public domain)
```

### 4.8 Criterion 3 candidate — Annual NLCD (not bound)

```
nlcd USA_NLCD_Annual_LandCover_Change -> 200 ACAO=http://localhost:8151 type=esriImageServiceDataTypeThematic time=["1985-01-01","2025-01-01"] copyright="null" desc~licen: none
  rasterAttributeTable -> 200 rows=undefined sample=undefined
nlcd USA_NLCD_Annual_LandCover -> 200 ACAO=http://localhost:8151 type=esriImageServiceDataTypeThematic time=["1985-01-01","2025-01-01"] copyright="null" desc~licen: none
  rasterAttributeTable -> 200 rows=undefined sample=undefined
  getSamples LandCover 2001 at 1000066 -> 200 [{"value":"82","loc":0}]
  getSamples LandCover 2024 at 1000066 -> 200 [{"value":"82","loc":0}]
  MRLC WMS GetCapabilities -> 200 ACAO=* ct=text/xml annual layers: Annual_NLCD_LndCov_2024_CU_C1V1-wmstest, Annual_NLCD_Smy_LndCov_ChgCnt_1985_2023_CU_C1V0, mrlc_Annual_NLCD_Smy_LndCov_ChgCnt_1985_2023_CU_C1V0, Annual_NLCD_Smy_LndCov_ChgIdx_1985_2023_CU_C1V0, ExoticAnnualGrass_2025Apr12_PercentCover, ...
```

A per-point read works (class 82, cultivated crops, in both years at the first location), but it sends the
point to the service; the service states no copyright or licence; no raster attribute table answers; USGS's
own WMS offers a change **count** summary, not a named pair. → criterion 3 `not assessed` (§1.8).

### 4.9 Traps

- **T1** GHGRP Envirofacts transport can fail on a first fetch (seen 2026-11-12; clean on 2026-11-15): retry ×3, snapshot at build.
- **T2** GHGRP RY2024 is not loaded (`year > 2023` → 0). Print "reporting year 2023".
- **T3** EPA's `county` text can be null (1 of 39 NAICS 311 rows): assign the county by point-in-polygon against D10, never by the text.
- **T4** The "Protection Status by GAP Status Code" service is PAD-US **v3.0** and rejects `State_Nm`: bind the 4.1 fee layer.
- **T5** PAD-US `IUCN_Cat` is "Unassigned" for 88 % of California fee rows: filter on `GAP_Sts`, never IUCN.
- **T6** PAD-US GAP 4 is 87 % of California fee rows: a whole-layer presence test flags almost everything. Filter `GAP_Sts IN ('1','2')`.
- **T7** CPAD and CCED declare OID **`FID`**: asking `outFields=OBJECTID` fails.
- **T8** CPAD publishes no licence: count it, and show the figure without it.
- **T9** Critical habitat is national (803) with `maxRecordCount` 1,000: pack inside the CA envelope and page. `unit*` fields hold placeholder text: never print them.
- **T10** ACE hexes are 2.5 sq mi: "in" a rank-5 or connectivity hex is a hexagon-scale statement; the detail line says so.
- **T11** ACE connectivity ranks run 1–5; rank ≥ 4 is 21,354 of 63,890 hexes. Do not lower the threshold to "≥ 3" without saying so: most of the valley floor would turn `in`.
- **T12** CEHC landscape blocks date from the 2010 study (service edited 2023): print "CEHC 2010" as the vintage, not the edit date.
- **T13** The critically-overdrafted-basins layer has `lastEditDate` null: print the fetch time. 21 basins statewide, 15 touch the valley; this layer alone puts most of the valley floor `in`.
- **T14** Aqueduct: bind **layer 1** (Baseline Annual); the service root resolves to layer 0 (Future Annual).
- **T15** Aqueduct `maxRecordCount` 750 and 237 fields: request only the bound fields; "No Data" and "Arid and Low Water Use" are labels, not low stress → `not assessed`.
- **T16** Fire perimeters are not "rapid decline": shown as context, never counted (§1.6 finding 1).
- **T17** Public CNDDB is generalised to the 7.5-minute quad; occurrence polygons are a subscription product.
- **T18** CCED decides a criterion-1 cell alone for 2 of 26 box locations: counting it would put an unlicensed layer behind a headline. Context only.
- **T19** GHGRP's own `facility_name` for 1002874 is literally `LAND O\LAKES INCORPORATED` (a backslash where the apostrophe was; `PUB_DIM_FACILITY/FACILITY_ID/1002874/JSON` returns `"LAND O\\LAKES INCORPORATED"`). The app shows the source string **verbatim** — a "cleaned" name would no longer match the re-performance query (SR-1). Do not fix it in the stand-in.

---

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1: no bundler, no npm dependencies, MapLibre from
a CDN, the map controls vendored. Port **8151** (a busy port steps up to 8158; 8159 stays spare; nothing else
listens on 8151). Browser suite on CDP port **9151**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| List | the stand-in (D0, 30 locations) until a list is loaded |
| Near distance | 1 km (straight-line; the lead's area-of-influence choice) |
| Meets ≥ *k* | 2 (the lead's prioritisation; TNFD's definition is 1, shown as the fact line) |
| Opening criterion | none selected (all criterion layers off; locations by meets *k*) |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20 works for the live and offline suites; `drive.mjs` then needs `node
--experimental-websocket`). Vendor the controls: `node strata/packages/map-controls/scripts/vendor.mjs
<app>` (version 1.0.4), then `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both
scripts live in the package and take the app folder; there is no `check-drift.mjs` inside the vendored `map-controls/`).

### 5.2 Build the data (`build-pack.mjs`, `build-standin.mjs`)

1. **Pack** (`build-pack.mjs`): for D1–D10 and C2, read the layer JSON (OID field, `maxRecordCount`), then
   `returnCountOnly` with the bound `where` (and the CA envelope for D3, D8), then `returnIdsOnly`, and page by
   OID chunks of ≤ `maxRecordCount` with `outFields=<OID>,<bound fields>&outSR=4326&geometryPrecision=6&
   f=geojson`. Assert the page total equals the count. Re-fetch a null geometry by id once; a second null fails
   the build and names the id. Split each layer into 0.5° cells (a feature goes into every cell its bbox
   touches); large-polygon layers (CEHC blocks, fire perimeters) go into one shared file instead, because per-cell
   copies multiply their size, and the loader fetches each distinct path once. Write `data/pack/<layer>/<cell>.geojson`, `data/pack/index.json` and `data/pack/manifest.json`.
   Stop if the pack is over 450 MB and print the sizes. A failed layer keeps the previous files and exits
   non-zero; the index and manifest are still written for the layers that succeeded.
2. **Stand-in** (`build-standin.mjs`): fetch D0 (retry ×3, T1), keep `naics_code` starting `311`, assign the
   county by point-in-polygon against the packed counties (T3), keep the eight San Joaquin Valley counties →
   `data/standin.json` (expect **30**; a different number fails the build with the list of what moved). Then,
   for each location, run the live per-layer queries of §4.4 for D1–D8 at 0 · 500 · 1,000 · 2,000 m (D8 at 0
   only) and the names query for every `in`/`near`, and write `data/standin-live.json` (every URL, count,
   names, fetch time).
3. **Parity**: classify the 30 locations against the pack at 500 · 1,000 · 2,000 m and compare with
   `standin-live.json`. **Every location × layer × distance must match** (30 × 7 × 3 + 30 Aqueduct = 660
   states). If not, the build fails and names the pairs.

### 5.3 Files

```
app/
  index.html            shell, theme tokens, the inline module, header, map + detail row, grip, table, footer
  screening.mjs         the domain: classify, criterion states, meets k, filter line, proxies, not-checked lists,
                        carry list, comparability, re-perform URLs, exports — DOM-free, fetch injectable
  geo.mjs               point-in-polygon (holes, multipolygons), geodesic point-to-segment distance
  layers.mjs            the map spec as ESRI Web Map JSON (drawingInfo per §2.3), pack → GeoJSON, LayerDescriptors
  matrix.mjs            the state-matrix table (virtualised rows, glyph cells, header click, carry column, card list on phone)
  server.mjs            zero-dependency static server on :8151 (serves data/pack with Cache-Control)
  build-pack.mjs        §5.2 step 1
  build-standin.mjs     §5.2 steps 2–3
  pdf.mjs               dependency-free one-page PDF writer (+ continuation pages, never truncated)
  data/                 standin.json · standin-live.json · pack/ (generated, never hand-edited)
  map-controls/         VENDORED @strata/map-controls 1.0.4
  test-screening.mjs    LIVE suite
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `screening.mjs` — the domain

Exports `CRITERIA` (frozen: id 1–5, TNFD name, layer ids, proxy lines, not-checked lists, the fixed reasons
for 3 and 5); `classify(location, layerPack, nearM)` → `{ state, distanceM, hits:[{name,type,id}] }`;
`criterionState(location, criterion, packs, nearM)` → `{ state, layers:[…], notChecked:[…] }` (strongest-state
rule); `screen(locations, packs, nearM)` → rows of five cells + `meetsK` + `notAssessedCount`;
`filterLine(rows, {minK, withoutCpad})` → `{ text, n, m, ignoredNotAssessed, sensitiveTnfd, holdsWithoutCpad }`;
`reperformUrls(location, layer, nearM)`; `compare(previousList, current)` (SR-6); `toCsv`, `toGeoJSON`, `toJson`,
`pdfModel`. **Every cell object carries `layers`, `method`, `vintage`, `computedAt`, `source` and `standIn`**
(SR-1, SR-4). Forbidden strings are a frozen list checked by `findForbidden(text)`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` (top first) as §2.4, each a `FeatureCollection` layer filled from the pack cells in view
(criterion and context layers) or from the location list (`locations`), with genuine ESRI `drawingInfo`
(`esriSMSDiamond` by a `classBreaks` renderer on `meetsK`; `esriSFSSolid` fills at alpha ≤ 50; outline-only
`esriSFSNull` + `esriSLSDash` for context) and `popupInfo` (location name, type, county, meets *k*, the five
criterion states — the detail panel carries the evidence). `baseMap` = `vt-gray`; `initialState.viewpoint` =
the locations' extent padded (the eight counties for the stand-in).

### 5.6 The table, the detail and Re-perform

`matrix.mjs` renders the rows from `screen()`; sorting, filtering and selection are app-local and drive the
store (`definitionExpression` on `locations` for the filter; `rowSelect` → `zoomTo` + `flash`). The detail
panel renders `criterionState()` for the selected location. **Query URLs ▸** lists `reperformUrls()` for that
location. **Re-run now** (stand-in only) fetches every location × layer URL with `Promise.allSettled`, at most
6 at a time, and compares with the pack answers; a failure keeps the pack answers (last-good) and says so
(*"… · n failed (the pack answer is kept)"*).

### 5.7 The export (the Locate list)

**CSV** (UTF-8 with BOM). First row: *"Evidence for the TNFD report — Locate — your TNFD report is the
record"*, *local — not shared*. Second row: *stand-in: EPA GHGRP RY2023, NAICS 311 facilities in the 8 San
Joaquin Valley counties (30)* or *computed with your list (local)*. Third row: the filter line and *"meets ≥ k
is your prioritisation — TNFD's definition is one criterion"*. Columns: `location_id,location_name,type,county,
criterion,criterion_name,state,distance_m,layer_id,layer_name,area_names,tnfd_proxy,layers_checked,
layers_not_checked,where,vintage,licence,method,near_m,source,computed_at,query_url,meets_k,not_assessed_count,
sensitive_tnfd,carry_to_evaluate,comparable,comparability_note` — one row per location × criterion × layer (a
criterion with no bound layer has one row with state `not assessed` and its reason). **GeoJSON**: one point per
location with its five states, meets *k* and carry (coordinates are the customer's own or EPA's public ones;
no CNDDB row has coordinates, SR-8). **PDF**: page 1 = the cover (title, not-of-record line, stand-in line,
*"Your list stays on this machine"*, TNFD's definition quoted, the filter line, one map snapshot), then the
carried locations as a table with their five glyph cells, then every location (continuation pages; never
truncated), then the layer table (layer · vintage · licence · proxy · method). **JSON**: the full rows, for a
later comparison (#11). Filename `locate-list-<stand-in|list>-<yyyy-mm-dd>.<ext>`.

### 5.8 Local state

Near distance, filters, carry ticks, the loaded list and a previous list: **local — not shared**. Carry ticks
persist in `sessionStorage` under `ev-nis-carry` keyed by list fingerprint (try/catch; the app works
without it). The list and the previous list live in memory only and are gone on reload. The stand-in's parsed pack
stays in memory, so going back to the stand-in restores it and never reloads it.

### 5.9 Run

`node build-pack.mjs && node build-standin.mjs && node server.mjs` → `http://localhost:8151/`. Suites:
`node test-screening.mjs` (live) · `node test-render.mjs` (offline) · with the server up, `CDP_PORT=9151 node
drive.mjs 8151` (browser). Screenshots via CDP `Page.captureScreenshot`.

### 5.10 Optional write-back (documented, never required, off by default)

A deployer may write the screened locations (point + five states + meets *k* + carry + vintage) to **their
own** writable, authenticated ArcGIS feature layer via `@strata/auth-arcgis`: `assertEsriBackend` first (it
throws for a read-only backend), a short-lived, referer-bound token minted for the session, never a stored or
printed password. The button appears only when a target URL is configured in `README.md`'s deploy section; the
signature loop and every export work without it. The written rows carry the not-of-record line in a field.

---

## 6. Verify the app

| Suite | What it proves |
|---|---|
| **Live** `test-screening.mjs` | Every §4 contract re-probed: per layer, the OID field (`FID` for CPAD and CCED), `maxRecordCount`, the bound `where` count (2,062 · 79,145 · 803 → packed CA share · 12,765 · 21,354 · 304 · 21 · 356 packed · 4,266 · 58 · 23,645) equals the pack manifest, and `lastEditDate` unchanged since the pack (if moved: *"rebuild the pack"*); GHGRP RY2023 CA 638 · NAICS 311 39 · eight-county frame 30, RY2024 still 0; Aqueduct from layer 1; **§4.5 recomputed live** (≥ 1 30 · ≥ 2 10 · ≥ 3 0; c1 in 3 · near 4; c2 in 5; c4 in 28; @0.5 km 8 · @2 km 14; without CPAD identical); 660 location × layer × distance states = `standin-live.json`. **Run it on a different day from 2026-11-15** and record the gap |
| **Offline** `test-render.mjs` | The shipped modules against a DOM + MapLibre stub and a synthetic pack: point-in-polygon with holes and multipolygons; distance to a polygon edge to 1 m; `classify` returns only the four states; a location outside the coverage is `not assessed`, never `not in`; a missing layer makes a criterion `not assessed` rather than `not in`; strongest-state order; criteria 3 and 5 always `not assessed` with their reasons; Aqueduct intersect-only and its "No Data" label → `not assessed`; meets *k* counts only `in`/`near`; the filter line's ignored count; the without-CPAD figure; every cell carries `layers/method/vintage/computedAt/source/standIn`; CSV first three rows and columns; the forbidden strings are absent (incl. "priority location"); no CNDDB row has coordinates; CCED never changes a cell; the runtime never reads a `.private` path; the pack parity of §5.2 step 3 on the snapshot |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: {}, expect: { minLayers: 14, scale: { units: "metric" } } })`; the detail panel never overlaps the cluster's bounding box; Esc order popup → tool → drawer → About → query-URL list → Export menu → filter menu → "+N more" → selected location → legend restore (§2.4); three grips resize by drag and arrow keys (detail 340–640, map/table 30–70 %, the controls' drawer 260–520), each clamped with `aria-valuenow` following; `rowSelect` ⇄ `featureSelect` both ways; a criterion header switches its layers; legend click / shift-click / Esc; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` and an explicit pick outranks it; contrast pairs re-measured ≥ 4.5:1; **no request to OpenFreeMap**; **a loaded list produces zero requests to any host but the app's own origin and the basemap tile hosts, and no request URL or body contains any of its coordinates** (request log, SR-4); footer and export titles asserted; first paint recorded; phone 390 px card list |

**The blip rule for Re-run now.** A live pair that fails (timeout or HTTP error), keeps the pack answer and is
**shown** without differing is a network blip, capped at ≤ 2 % of the pairs — **≤ 4 of 240**. Any *differs*, a hidden
failure or a fifth failure fails the suite.

**Sector checks (SR-1…SR-8).** SR-1: every detail line carries vintage + licence + method; query URLs open;
Re-run now reports *"re-run 240 of 240 — identical"* (30 locations × 8 counted layers at 1 km). SR-2:
four-state glyphs; hatched `not assessed`; criteria 3 and 5 with their reasons; drive blocks the ACE rank-5
pack cells and asserts the six locations whose criterion 1 rested on ACE alone (Liberty, Mizkan, Visalia `in`;
Ingomar, Foster Farms, ConAgra (Stanislaus) `near`) turn criterion 1 `not assessed` — never `not in` — with *"ACE
rank 5 did not load"*, and that meets ≥ 2 falls from 10 to 4 with the ignored not-assessed count rising from 60
to **89** (§2.6's strongest-state rule `in > near > not assessed >
not in`: the 23 locations that were `not in` on every criterion-1 layer also become `not assessed` once ACE is
missing, so 29 flip — the 6 plus 23 — and only General Mills stays `near` on PAD-US/CPAD; criterion 1 across the
30 reads in 0 · near 1 · not in 0 · not assessed 29; the filter line reads *"4 of 30 meet ≥ 2 of 3 assessed · 89
cells not assessed — named"*). SR-3: footer never dismissible; export titles; "priority location" absent. SR-4: the
line visible; the request-log assertion; Re-run now disabled after a load. SR-5: licence tag on every detail
line and layer row; "holds without CPAD"; CCED context never in a cell. SR-6: criterion 3 reason; loading an
exported JSON with CPAD's vintage edited to "June 2025" yields *"not comparable — layer version changed: CPAD
June 2025 → June 2026"*. SR-7: TNFD names on the headers; the About quotes the definition. SR-8: the quad line
only, labelled "generalised by CDFW"; no species point layer.

**Demo path (browser, scripted, real clicks).** (1) Open → the header reads *"30 locations · 7 counties · EPA
GHGRP reporting year 2023 (stand-in)"*; the stand-in badge shows; five TNFD column headers; the table opens at
meets ≥ 2 (10 rows). (2) Set meets *k* **off** → 30 rows, then **meets ≥ 2** → 10 rows; the filter line reads *"10 of 30 meet ≥ 2 of 3 assessed · 60 cells not assessed"* and *"Sensitive
under TNFD (one criterion met): 30 of 30"*; click *Liberty Packing* → the map flashes it; the detail shows
criterion 1 *in · ACE rank 5 · hex 30657 · Great Valley (south)* and criterion 4 *in · San Joaquin Valley –
Delta-Mendota* + *Aqueduct Extremely High*, with *flooding · water quality — not checked*; click the map's
*Morning Star (Los Banos)* → its row is selected; near **2 km** → 14 rows. (3) Back to 1 km, tick the 10 →
*"Carry to Evaluate: 10 (local — not shared)"* → Export → four files exist, carry the title and the stand-in
line; the CSV has 10 locations with `carry_to_evaluate=yes`. Screenshots of each moment in light and dark are
**looked at** before the gate, plus `vt-gray` against `osm` with criterion 1 selected.

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A box frame drags in edge rows.** A rectangular demo box caught an out-of-region plant and missed four
  in-region ones; a county text field was null. Frame a stand-in by named polygons (point-in-polygon), never by
  an envelope or a text field.
- **An own-terms layer can quietly carry a headline.** CCED decided two cells alone. Measure every headline with
  and without each own-terms layer; demote a layer to context when the answer depends on it.
- **A per-point raster read is a disclosure.** `getSamples` on a public image service sends the location;
  for a customer list it is barred, and a statewide 30 m raster cannot be packed. Say `not assessed`.
- **A water layer can saturate a criterion.** Critically overdrafted basins + Aqueduct put 28 of 30 valley
  plants `in`; show it as the region-wide interface, not a discriminator.
- **Library gaps:** no four-state glyph-cell renderer or carry column for `table`; no per-criterion
  `feature-info` layout; the `table` header click is not an emitter (§2.8).

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D0 EPA GHGRP facilities (Envirofacts) — `data_sources_ca.md` § "EPA GHGRP facilities (Envirofacts)".
- D1 USGS PAD-US 4.1 fee — `data_sources_ca.md` § "USGS PAD-US 4.1 fee (PADUS4_1FeeManagers)".
- D2 CPAD Holdings — `data_sources_ca.md` § "CPAD Holdings (CDFW-hosted)".
- D3 USFWS Critical Habitat — `data_sources_ca.md` § "USFWS Critical Habitat (final / proposed)".
- D4 / D5 CDFW ACE ds2739 / ds2734 — `data_sources_ca.md` § "CDFW ACE — terrestrial biodiversity ds2739 /
  connectivity ds2734 / significant habitats ds2721".
- D6 CEHC Natural Landscape Blocks ds621 — `data_sources_ca.md` § "CDFW CEHC Natural Landscape Blocks ds621".
- D7 DWR critically overdrafted basins — `data_sources_ca.md` § "DWR critically overdrafted basins (i08)".
- D8 WRI Aqueduct 4.0 Baseline Annual — `data_sources_ca.md` § "WRI Aqueduct 4.0 — Baseline Annual (Esri-hosted)".
- D9 CAL FIRE FRAP fire perimeters — `data_sources_ca.md` § "CAL FIRE FRAP fire perimeters (all, hosted)".
- D10 CA Counties — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Catchment frame).
- C1 CNDDB-tracked Elements by Quad ds2853 — `data_sources_ca.md` § "CNDDB-tracked Elements by Quad ds2853".
- C2 CCED — `data_sources_ca.md` § "CCED (CDFW-hosted)".
- Not bound: WDPA, KBA, STAR, IUCN Red List (IBAT) — named only; PAD-US v3.0 GAP-status service; NWI; Annual
  NLCD (Esri image services, USGS MRLC WMS) — `data_sources_ca.md` § "USA Annual NLCD land cover / change
  (Esri-hosted)"; CAL FIRE forest ecosystem services; GDE layers; EPA FRS.
- Standard read 2026-11-15: TNFD, *Guidance on the identification and assessment of nature-related issues: the
  LEAP approach*, v1.1 (October 2023) — Locate, the five criteria, Table 4, Fig. 20, Box 9, p.65; ISSB
  exposure draft status (2026-10-22, secondary sources).
- Benchmarks read 2026-11-15: as listed in §1.4.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3, §3b, §4, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/docs/troubleshooting.md` · `strata/packages/map-controls/README.md`.
