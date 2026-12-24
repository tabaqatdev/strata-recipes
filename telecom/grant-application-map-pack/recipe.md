# Recipe — Grant Application Map Pack

> **§1 written 2026-10-29; §2–§8 written 2026-10-29.** Self-contained: builds with only `strata/`,
> `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md`. No old recipe exists
> for this app. **§1 correction (2026-10-29, §4.3):** the earlier "47 of the 81" counted the *whole* West
> Marin award polygon, which reaches outside the drawn box; inside the box it is **26**, plus **20** inside
> a 2016 award — the new number below is the corrected one.

## 1. Study

### Purpose

*"Is the project area we have drawn fundable on the programme's own map vintage — how many eligible and
priority-eligible locations, how many already inside money committed elsewhere — and what maps and tables
must the application attach?"*

**The decision it drives:** *file this area, trim it, or move it, before the window closes.* It is taken by
the person who signs a small or mid-sized provider's grant application — the general manager of a rural
ISP, the funding lead of a co-operative or tribal broadband arm, or the consultant who prepares the
application for them — usually with no GIS staff, in the weeks before the deadline. The California
Advanced Services Fund (CASF) Broadband Infrastructure Grant Account's 2026 window closes on
**2 November 2026** (the CPUC moved it from 1 October on 21 September 2026 so applicants could review "the
new eligibility data" and account for BEAD — CPUC CASF page, read 2026-10-29).

**One programme at a time:** CASF Infrastructure first, because its required contents were read in full
(below). Other programmes (FFA, BEAD subgrant maps, USDA ReConnect) are named and not claimed until their
rules are read. **The app never shows adoption, take-rate or subscriber figures** in any form.

### The buyer's question, in the programme's words

The applicant must provide "the address, latitude and longitude, and Location ID for each eligible and
priority eligible location included in the project area", the location of key network equipment, and "a
shapefile or kmz/kml file showing the specific geographic boundary of the proposed project that includes
all project locations" — and "must use the California Interactive Broadband Map to verify project and
location eligibility" (CASF FAQ Q14). "Please only use the California Interactive Broadband Map" — not
other CPUC programmes' maps (Q21). Applications from earlier rounds are not carried over; "your submission
must include the most recent eligibility data" (Q10). "Incomplete applications may run the risk of not
being evaluated" (Q8). So the buyer's real question is: *on the current vintage, which locations does my
drawn area hold, which of them can this programme still fund, and is every attachment that depends on the
map in the shape the CPUC asks for?*

### The standard read — CASF Infrastructure Account rules

Read 2026-10-29: **D.22-11-023 Attachment 1, "Broadband Infrastructure Grant Account — Program
Requirements, Guidelines and Application Materials"** (November 2022, 67 pp.), the **CASF Application
FAQ** (the edition posted on the programme page is the 2025-cycle one — its Q1 still says 31 October 2025
and Q12 cites Res. T-17884 for FY 2025-26; the 2026 date comes from the CPUC's 21 September 2026 letter)
and the **Item 4a project-locations template** (22 columns, read at TC.03). What binds the design:

| Rule (where) | What it says | What the app does |
|---|---|---|
| Eligibility (FAQ Q20; Guidelines "unserved") | Eligible = served below 25/3 Mbps; priority eligible = below 10/1 (red on the CPUC map; 10/1–25/3 orange) | Shows the CPUC's own class per location (`Eligible` / `Priority Eligible`), never re-derived from speeds |
| Eligibility source (FAQ Q25) | The eligibility layer integrates FCC BDC with CPUC subscriber data; "verification is performed at the census block level" | Says so on the vintage line; block classes appear only as context, never summed with locations |
| **Item 4 — Project Location Data** (Guidelines §8.4; FAQ Q14; Item 4a template) | Every serviceable location (CSV / KML / shapefile) with address and lat/long; key network equipment locations; the project boundary (shapefile or KML) containing all locations. Template columns `CASF_ID, DBA_Name, FRN, Location_ID, Provider_ID, StrctrType, Address, Unit, City, State, Zip5, Zip4, Latitude, Longitude, BlockCode, TechCode, DownSpeed, UpSpeed, DeployDate, NoConnects, ResConnects, TotConnects` | **Drafts** the location table (CASF_ID, Address, Latitude, Longitude, eligibility from the CPUC's public list; the applicant's columns left blank) and the **boundary KML**. `Location_ID` stays **empty** — it comes only from the applicant's own CostQuest Fabric licence (FAQ Q23–24: free for Tier D/E). Equipment locations are the applicant's record — an empty slot |
| **Item 5 — Median Income** (§8.5) | Median household income for **each Census Block Group intersecting the project area**, 12-digit 2020 CBG codes | **Drafts** the CBG table from the CPUC's published income layer (ACS 2018–2022 5-year, 2020 block groups), with its vintage |
| **Item 6 — Project Eligibility** (§8.6) | The applicant verifies on the California Broadband Map and **attests** that the area is eligible; may add speed tests as evidence | Lists the locations to verify and says the attestation is the applicant's, on the CPUC's map — the app attests nothing |
| **§5.3 Previous CASF Areas** | Where a CASF grant was already awarded, new CASF funding in the same area is available "only after three years from the start of broadband service of the first CASF-funded project" | Counts locations **inside an approved CASF footprint** and flags them as possibly barred; says the start-of-service date is **not published** on the award layer (only the approval date), so the bar is for the applicant to confirm |
| **Item 14 — Funding Sources** (§8.14) | An applicant combining CASF with another grant must explain the need "not met by existing federal or state funding commitments" | Locations inside **FFA, RDOF or other committed footprints** are counted separately and listed as *to explain under Item 14* — **not** as ineligible. The CPUC's "Potential BEAD Location" flag (Terrestrial / Satellite) is counted in the publisher's words: "may receive BEAD funding" |
| File naming (FAQ Q9) | `<Item Number>_<Name of Item>_<Service Provider Name>_<Project Name>`, leading zero for 01–09 | Export filenames follow it, with a `DRAFT` prefix |
| One application per project (FAQ Q7) | Multiple projects ⇒ separate applications | One project area per draft pack |

Items 1–3 and 7–20 (summary, description, CEQA, budget, financials, performance, pricing, etc.) are the
applicant's narrative and records — listed in the tray as **out of scope**, never drafted.

### Benchmarks read (2026-10-29) — what each does, and what none does

- **The CPUC's California Interactive Broadband Map and its data page** — the map of record the
  programme requires. The data page publishes the EOY 2024 public GIS set, the eligible locations with
  CASF_ID (updated 24 Aug 2026), the 2025 proposed project areas, served-status shapefiles, census and
  tribal boundaries, and the location templates; the map "can be used to identify eligible CASF project
  areas". Nothing on the page describes drawing an area, counting its locations or exporting an Item 4
  table — the applicant downloads statewide files and does that in their own GIS.
- **A state BEAD application portal** (Minnesota's BEAD application user guide, read in full for its
  location section) — applicants select locations by uploading a one-column list of Fabric IDs or clicking
  preloaded unserved/underserved points; "the system will summarize the count and designations of
  locations they have selected", and the selection exports to CSV/XLSX. This is the closest shape — but it
  is the *programme's own* portal, for one state's BEAD round, keyed on licensed Fabric IDs, and it does
  not check prior awards.
- **Grant-management platforms for broadband offices** (the "Ready" suite — application portal, challenge
  coordinator, address database; a fibre-mapping vendor's "Broadband Intelligence Platform", described as
  "purpose-built for State Broadband Offices", with "a portal for creating funding areas") — built for the
  **administrator**, not the applicant.
- **The Fabric vendor's products** (location data, address-to-Location-ID matching, "coverage,
  competition, and federal funding intelligence", a grant compliance and reporting system "built for
  States and ISPs" covering award to closeout) — the licensed location universe and post-award
  compliance; no pre-application map pack for a state programme.
- **Esri** — no product page for applicant grant maps was found; state offices publish their BEAD
  locations as ArcGIS services. The buyer may own ArcGIS; the app sits beside it.
- **Grant consultancies** — sell the work as a service, scoped per engagement; their deliverable is the
  thing this app drafts.

**What none of them does:** take **one drawn project area** to the **CASF programme's own attachments**
(Item 4 table + boundary, Item 5 income table) on the **programme's current vintage**, with the **§5.3
previous-area check and the Item 14 overlap list** done in the same step — as a **draft the applicant files
themselves**.

### The new number — the demo's "aha"

Drawn over West Marin, the count that matters is not "how many eligible locations" (the CPUC map shows
dots) but **how many of them sit inside an award already made**. Probed live 2026-10-29 07:18–07:23 UTC
against the CPUC server's EOY 2024 republication, and reproduced point by point from the CPUC's public
CSV (§4.3):

- a West Marin box holds **81** CASF-eligible locations, **73** of them priority eligible;
- **26** of the 81 (**23** priority) lie inside the **West Marin CASF award approved 16 July 2026
  (Res. T-17929)**, and **20** (all priority) inside the **Nicasio award approved 14 July 2016
  (Res. T-17523)** — none in both: **46 inside a CASF award** (§5.3 flag);
- no FFA award and no RDOF area touches the box; **41** of the 81 carry the CPUC's "Potential BEAD
  Location — Satellite" flag, **16** of them among the clear ones (Item 14 list);
- so **35 locations** (30 priority) are clear of every committed footprint — **19** of them with no BEAD
  flag either.

That figure — *"46 of your 81 are inside awards already made, 26 of them in July; §5.3 may bar them"* —
is what sinks or saves the application, and no benchmark above prints it.

### Honest scope

- **The location universe is the CPUC's CASF eligible-location list** (CASF_ID, EOY 2024, 214,121
  locations: 185,180 priority eligible · 28,941 eligible), **not the BSL Fabric** — the Fabric is licensed;
  every count says "CASF eligible locations, EOY 2024". The service publishes no geometry for these points,
  so the count comes from a spatial query and the points draw from the CPUC's public CSV (whose latitude
  and longitude columns are swapped — a §4 trap).
- **It shows the CPUC server's republication, not the California Interactive Broadband Map** — and the
  programme accepts only the latter (Q21). The app says so under the title and in every export: *verify
  every location on the California Interactive Broadband Map before you attest (Item 6).*
- **"Fundable" is never claimed.** The tray says *clear of committed footprints*; eligibility is the
  CPUC's, the attestation is the applicant's, the award is the Commission's.
- **The §5.3 bar is flagged, not ruled** — the award layer carries an approval date, not a start of
  service.
- **Not of record:** not a CASF / FFA / BEAD application or award, not an eligibility determination, not
  the California Interactive Broadband Map — on screen and in every export, each titled "Draft for CASF
  Application Item 4 / Item 5".
- **Write rule — answered.** Nothing in the loop needs a shared write: the drawn area, the tray, an
  optional loaded Fabric file stay in the browser, "local — not shared", and leave only as exported files
  the applicant submits through the CPUC's own secure FTP (FAQ Q6). Optional write-back of the area to the
  customer's own ArcGIS is documented in §5, never required.
- **Market:** US-California — the market is where the data is verifiable, not necessarily where the buyer
  is. **English only**: no second-language audience was found in the programme materials.
- **Not** a fibre design, routing, cost or RF tool; no take-rate, no adoption band, no subscriber count.

### Demo path (three moments, for §6)

1. **Orient** — the CPUC served-status classes, the CASF / FFA / RDOF award footprints and the political
   boundaries, each with publisher, kind and vintage; the "not of record" line and the CPUC-map rule visible
   on first paint.
2. **The aha** — sketch over West Marin with the map's draw tool → the tray fills: 81 eligible · 73 priority
   · 46 inside CASF awards (26 July 2026 + 20 from 2016; §5.3 flag) · FFA 0 · RDOF 0 · BEAD flag 16 of
   the clear · 35 clear of committed footprints, each with unit and vintage.
3. **The export** — "Draft for CASF Application Item 4" (location CSV in the template's columns,
   `Location_ID` empty with its reason, boundary KML) + "Draft for Item 5" (CBG income table) + a one-page
   map, all with the draft label and the not-of-record line.

### Leads for §2–§8 — how each closed (2026-10-29)

- **2025 Proposed Project Areas** — read (§4.6): 41 polygons, all with application date 31 Oct 2025;
  bound as the context layer *"proposed 2025 round — proposed, not awarded"*, never counted as committed.
- **Item 4a data dictionary** (revised 3 Sep 2025) and **Item 4b equipment template** — read (§4.7). The
  dictionary marks `Location_ID` **optional** and says to leave `CASF_ID` blank for locations not on the
  eligibility layer; §2.6 follows it.
- **Item 5 CBG intersect** — probed for the demo box (§4.4): 11 block groups, one with no published income.
- **Shapefile** — not written: KML satisfies the rule (FAQ Q14), and no keyless writer is vendored.
- The CPUC's Interactive Broadband Map FAQ — not read; nothing in §2 depends on it.

### 1.1 Sibling collisions

Inside this category, the **gap-and-take-rate app** works on blocks and households across a whole county,
before any project exists, and asks which population a build plan should target; its signature is a
cross-tab of availability against adoption whose cells adopt a population. That forbids this app any
adoption or take-rate figure, any cross-tab, and any county-wide market view: this app starts from one
drawn project area and ends in programme-shaped drafts. The **tower and wireless coverage app** works in
H3 cells and registered structures, setting several synced small maps side by side, one per kind of
claim; that forbids this app any multi-pane layout, any H3 grain and any other provider's RF context — a
fixed-wireless applicant's area is shown here only as the applicant's own boundary.

In other sectors, two apps share this app's select-and-export shape: an **emergency-management hazard
impact analyzer**, whose zone yields an inventory of what is inside it, and a **health shortage-area
explorer**, whose answer is a designation record. Neither tests an area against a funding programme's
rules or drafts that programme's attachments; this app's tray is a **programme-shaped draft** — CASF Items
4 and 5 — and its overlap figure is a rule-based count (§5.3, Item 14), not an inventory. A **utilities
wildfire app** and a **financial-inclusion coverage app** touch broadband or carriers only by name and
share no device.

**Verdict:** the pick holds — nothing invalidates it. Three design reshapes for §2: the tray says *clear of
committed footprints*, never "fundable"; overlap splits into a **§5.3 flag** (CASF awards) and an **Item 14
list** (FFA, RDOF, BEAD flag), never one "ineligible" count; and the pack gains a **Draft for Item 5**
(CBG median income), which the CPUC publishes keylessly.

## 2. UI design spec

`Template: select-export` — Select & Export (a map, a docked accumulating tray, and the document that
leaves). Family: **select / report**. **Light** by default — a funding desk the week before a deadline;
the artefact leaves as files that go into an application.

**The signature loop.** Sketch the project area with the map's own **Draw** tool (or import a KML /
GeoJSON) → the app asks the CPUC server how many CASF-eligible locations the area holds, by class and by
BEAD flag, and draws the same locations from the CPUC's public list → each location is tested, point by
point, against every committed footprint the area touches → the **tray** fills: eligible · priority ·
**inside a CASF award (§5.3 flag)** · **inside FFA / RDOF, BEAD-flagged (Item 14 list)** · **clear of
committed footprints**, each with its unit and vintage, then the area's county, districts, tribal lands
and block groups → the **required-items list** marks each CASF item *drafted*, *needs your data* or *out of
scope* → **"Draft for CASF Application Item 4"** exports the location table, the boundary KML, the Item 4b
equipment sheet, the Item 5 income table and a one-page map.

**The three demo moments this must make possible.** (1) *Orient* — the map opens on Marin's west shore
with the CPUC served-status classes, the CASF / FFA / RDOF footprints, the 2025 proposed areas and the
boundaries; every legend entry names its kind, publisher and vintage; the not-of-record line and *"verify
on the California Interactive Broadband Map"* are visible on first paint. (2) *The aha* — draw the West
Marin box → the tray reads **81 eligible · 73 priority · 46 inside CASF awards (26 in the 16 Jul 2026
award, 20 in the 2016 Nicasio award) · FFA 0 · RDOF 0 · 35 clear (30 priority), 16 of them BEAD-flagged**.
(3) *The export* — the Draft menu writes five files, each titled "DRAFT — Draft for CASF Application Item
N", the not-of-record line in each.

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

The general rules that hold with it: **never the system of record** — no shared write path; the drawn
area, equipment points, typed applicant name and an imported `CASF_ID → Location_ID` file live in the
browser, labelled "local — not shared", exportable only through the drafts. Optional write-back of the
project area goes only to the customer's own authenticated ArcGIS (§5.9) and the loop never needs it.
**Seeded state** meets four conditions — the "Start from an award" button copies a *published* CASF award
polygon as the starting area, filtered to that one record, labelled *"seeded from the CPUC approved-projects
layer — generated demo state, edit before you use it"*; no invented geometry; never mixed into a count
that is not about that polygon. **Vintage** on every figure; "no data here" is a designed state.
**Distance is never shown** (nothing here is a distance). **Never truncate silently** — any capped list
says `+N more`, and a count that reaches a server page limit says so. **Keyless only.** **English only**
(sweep row below).

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Name the claim** | Served status = *regulator classification (CPUC)*; CASF locations = *regulator eligibility list (CPUC)*; CASF / FFA / RDOF footprints = *award record (CPUC; RDOF = FCC auction result republished by the CPUC)*; 2025 proposed areas = *applicant proposal (published by the CPUC)*; BEAD flag = *programme flag (CPUC: "may receive BEAD funding")*; block-group income = *survey estimate (ACS 2018–2022, CPUC republication)*. Kinds are never added together | Legend subtitle and popup line per layer: *"regulator eligibility list · CPUC · EOY 2024"* | A `Sources` block: each layer's kind, publisher, vintage |
| **SR-2 Vintage + universe** | Tray figures count **CASF-eligible locations (EOY 2024)**; block classes are **2020 census blocks** and appear only as context, never summed with locations; block groups are **2020 CBGs**. Each figure: value · unit · vintage | Every tray row: *"81 locations · CASF eligibility EOY 2024"*; the block line says *"blocks, context — not locations"* | Same three fields per figure |
| **SR-3 Republication is said** | The programme accepts only the **California Interactive Broadband Map** (FAQ Q14, Q21). This app shows **the CPUC's ArcGIS republication (EOY 2024)** and the CPUC's eligible-locations CSV (27 Aug 2026); the FCC National Broadband Map is blocked to scripts (403) and not used; the Fabric is licensed | Sources line under the title: *"Shown from the CPUC's map server (EOY 2024) and eligible-locations list (27 Aug 2026). Verify every location on the California Interactive Broadband Map before you attest (Item 6)."* | The same sentence, first line after the title |
| **SR-4 Not of record** | *"Not a CASF, FFA or BEAD application or award, not an eligibility determination, not the California Interactive Broadband Map."* | Persistent notice bar under the header, never dismissible | First row of every CSV, `<description>` of the KML, footer of the PDF |
| **SR-5 Drafts in the programme's shape** | Export button **"Draft for CASF Application Item 4"**; files named by FAQ Q9 with a `DRAFT_` prefix; the Item 4a and 4b column headers exactly as the templates; Item 5 in the §8.5 shape | Draft menu lists the five files | `# DRAFT — not a filing` first line; PDF watermark |
| **SR-6 Thresholds as published** | Eligible (< 25/3) and priority eligible (< 10/1) come from the CPUC's own class (`CASF_ELIG`: **0 = Priority Eligible, 1 = Eligible**, per the layer's renderer) and the CSV's `Eligibility_Status`; block classes from `Status`. Never re-derived from speeds | Class legend: *"CPUC class — eligible < 25/3, priority < 10/1 (CASF FAQ Q20)"* | Same |
| **SR-7 Position, not service** | A location inside an award footprint is **"inside an approved CASF footprint"** — never "served", "funded" or "ineligible". The remainder is **"clear of committed footprints"** — never "fundable". No adoption, take-rate or subscriber figure anywhere | Exact wording in the tray | Same wording + the method line |

**Sibling devices this app must not carry.** The category's gap-and-take-rate app owns a cross-tab of
availability against adoption whose cells adopt a population across a county: no adoption band, no
take-rate, no cross-tab and no county-wide market view appears here — this app starts from one drawn area
and ends in programme drafts. The category's tower and wireless app owns several synced small maps, one per
kind of claim, on a hexagon grid with registered structures: this app has **one map**, no hexagons, no
structures and no other provider's coverage — a fixed-wireless applicant's area is just its boundary. In
other sectors, an emergency-management hazard impact analyzer also turns a drawn zone into a tray and an
export, and a health shortage-area explorer answers with a designation record; neither tests an area
against a funding programme's rules. This app's tray is a **programme-shaped draft** — CASF Items 4 and 5
— and its overlap figures are **rule-based counts** (§5.3, Item 14), not an inventory of what is inside.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header and notice bar across the top; the **tray docks left** (resizable
320–560 px, opens at 400) for the full height under the notice; the map fills the rest. The standard
cluster sits top-right inside the map; the Layers / Basemap drawer and the Draw / Search tool panels open
beside it, one at a time; the legend sits bottom-right. Nothing covers the cluster.

```
┌ HEADER: Grant Application Map Pack · Programme [CASF Infrastructure ▾] · eligibility EOY 2024 · Applicant [____] Project [____] · [Draft for CASF Application Item 4 ▾] · ◐ ┐
├ NOTICE (persistent): Not a CASF, FFA or BEAD application or award, not an eligibility determination, not the California Interactive Broadband Map.        ┤
│ Shown from the CPUC's map server (EOY 2024) and eligible-locations list (27 Aug 2026). Verify every location on the California Interactive Broadband Map (Item 6). │
├────────────────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ TRAY (docked left, resizable)          │                                                                         ┌ map-controls cluster ───────┐ │
│ Project area · drawn · local — not     │                                                                         │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ ⌕ ✎ ⎙        │ │
│ shared · ~181 sq mi · [Start from an   │       MAP                                                               └─────────────────────────────┘ │
│ award ▾] [Import KML/GeoJSON] [Clear]  │       CPUC served-status blocks (context, faint)                                                       │
│ ── CASF-eligible locations, EOY 2024 ─ │       CASF approved footprints (purple outline) · FFA (teal) · RDOF (grey hatch)                       │
│ Eligible (all)               81 loc.   │       2025 proposed areas (dashed, "proposed, not awarded")                                            │
│   of which priority < 10/1   73 loc.   │       CASF-eligible locations (z ≥ 10): ● priority  ● eligible  ◌ BEAD-flag ring                       │
│ Inside a CASF award (§5.3)   46 loc. ▸ │       drawn project area (draw tool's own graphics)                                                    │
│   West Marin · T-17929 · 2026-07-16 26 │                                                                                                        │
│   Nicasio Broadband · T-17523 · 2016 20│                                                                                                        │
│ Inside FFA / RDOF (Item 14)   0 loc.   │                                                                                                        │
│ Clear of committed footprints 35 loc.  │                                                                                                        │
│   priority 30 · BEAD-flagged 16 ▸      │                                                              ┌ LEGEND ────────────────────────┐        │
│ server count 81 = list count 81 ✓      │                                                              │ kind · publisher · vintage     │        │
│ ── The area ───────────────────────── │                                                              └────────────────────────────────┘        │
│ Marin · AD 12 · SD 2 · CD 02 · no      │                                                                                                        │
│ tribal lands · 11 block groups (Item 5)│                                                                                                        │
│ blocks, context — not locations:       │                                                                                                        │
│ 159 served · 0 unserved · 33 priority  │                                                                                                        │
│ ── Required items (CASF) ───────────── │                                                                                                        │
│ 4  Locations table ........ drafted    │                                                                                                        │
│ 4  Project boundary (KML) . drafted    │                                                                                                        │
│ 4  Equipment (4b) ......... needs your data (draw points)                                                                                       │
│ 5  Median income .......... drafted    │                                                                                                        │
│ 6  Eligibility attestation  yours — on the CPUC map                                                                                             │
│ 14 Funding sources ........ list drafted (16)                                                                                                   │
│ 1–3, 7–13, 15–20 ........... out of scope ▸                                                                                                     │
│ ── locations (81 of 81) ────────────── │                                                                                                        │
│ 24478 · Priority · West Marin award…   │                                                                                                        │
│ …  +73 more ▾                          │                                                                                                        │
└────────────────────────────────────────┴───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (Programme and Draft stay); the notice wraps and is never
hidden; the map takes 55 vh; the tray becomes a bottom sheet with three tabs — **Figures · Items ·
Locations**; the cluster stays top-right inside the map; the Draw panel opens as the tool's own sheet.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "pack", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Grant Application Map Pack" } } },
      { "kind": "widget", "widget": { "id": "programme", "type": "filter", "props": { "label": "Programme", "options": ["CASF Infrastructure"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "menu", "props": { "items": [
          { "label": "Draft for CASF Application Item 4 — locations (CSV)" },
          { "label": "Draft for CASF Application Item 4 — project boundary (KML)" },
          { "label": "Draft for CASF Application Item 4 — equipment locations (CSV)" },
          { "label": "Draft for CASF Application Item 5 — median income (CSV)" },
          { "label": "Draft — one-page eligibility map (PDF)" } ] } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not a CASF, FFA or BEAD application or award, not an eligibility determination, not the California Interactive Broadband Map. Shown from the CPUC's map server (EOY 2024) and eligible-locations list (27 Aug 2026). Verify every location on the California Interactive Broadband Map before you attest (Item 6)." } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "panel", "dock": "left", "width": 400, "minWidth": 320, "maxWidth": 560, "title": "Project area", "children": [
        { "kind": "widget", "widget": { "id": "k-elig",  "type": "kpi", "props": { "label": "CASF-eligible locations", "unit": "locations · EOY 2024" } } },
        { "kind": "widget", "widget": { "id": "k-pri",   "type": "kpi", "props": { "label": "of which priority (< 10/1)", "unit": "locations · EOY 2024" } } },
        { "kind": "widget", "widget": { "id": "k-casf",  "type": "kpi", "props": { "label": "Inside a CASF award (§5.3 flag)", "unit": "locations" } } },
        { "kind": "widget", "widget": { "id": "k-i14",   "type": "kpi", "props": { "label": "Inside FFA / RDOF (Item 14)", "unit": "locations" } } },
        { "kind": "widget", "widget": { "id": "k-clear", "type": "kpi", "props": { "label": "Clear of committed footprints", "unit": "locations" } } },
        { "kind": "widget", "widget": { "id": "items",   "type": "text", "props": { "content": "required-items list (§2.6)" } } },
        { "kind": "widget", "widget": { "id": "tray",    "type": "table", "dataSource": { "sourceId": "tray-locations" },
            "props": { "columns": ["CASF_ID", "class", "footprint", "bead_flag", "address"], "oidField": "CASF_ID" } } },
        { "kind": "widget", "widget": { "id": "local-tag", "type": "text", "props": { "content": "local — not shared" } } } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "$ref": "§2.4" } } } },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Kind · publisher · vintage" } } } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A grant office: cool paper, navy ink, tabular numerals; the two CPUC class colours (red
priority, orange eligible — the colours the CPUC map uses, FAQ Q20) and the award purple are the only loud
things.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1f4e79", "secondary": "#4f5b66", "success": "#2b6a2b", "info": "#0b6e69",
              "warning": "#9a4d00", "danger": "#b42318", "light": "#f5f6f4", "dark": "#11161c" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Every state is **text plus colour** ("priority", "inside the West Marin award", "clear", "BEAD-flagged").
**Measured** 2026-10-29 (WCAG 2.x relative luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f5f6f4` | Dark | on panel `#1a2028` | on bg `#11161c` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#17202a` | 16.45 | 15.18 | `#e8edf2` | 13.91 | 15.43 |
| `--muted` | secondary, "local — not shared" | `#4f5b66` | 6.95 | 6.41 | `#a9b4bf` | 7.78 | 8.63 |
| `--accent` | primary, buttons, the area | `#1f4e79` | 8.66 | 7.99 | `#8cb8e8` | 7.91 | 8.77 |
| `--priority` | priority eligible | `#b42318` | 6.57 | 6.06 | `#ff8a7a` | 7.16 | 7.94 |
| `--eligible` | eligible | `#9a4d00` | 6.11 | 5.64 | `#f2b25c` | 8.82 | 9.78 |
| `--casf` | inside a CASF award | `#5f3dc4` | 7.12 | 6.56 | `#b8a4ff` | 7.64 | 8.48 |
| `--item14` | FFA / RDOF / BEAD flag | `#0b6e69` | 6.09 | 5.62 | `#5fd3c8` | 9.08 | 10.07 |
| `--clear` | clear of committed footprints | `#2b6a2b` | 6.56 | 6.05 | `#8fd18f` | 9.12 | 10.11 |
| `--draft` | Draft menu, watermark tag | `#8e2a6b` | 7.80 | 7.19 | `#f0a0d0` | 8.31 | 9.21 |
| `--local` | local-state tags | `#44607f` | 6.51 | 6.01 | `#9fb8d8` | 8.06 | 8.93 |
| notice | `--fg` on `--notice-bg` | `#17202a` on `#fff4d6` | 15.01 | | `#e8edf2` on `#2b2616` | 12.81 | |
| button | `#ffffff` on `--accent` / `#11161c` on dark accent | | 8.66 | | | 8.77 | |

**Worst case 5.62:1** (light `--item14` on the background); every pair clears 4.5:1 in both modes. The
build re-measures in the browser (each pair painted into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).** CASF locations (z ≥ 10 — below the 10.6 opening view, so the aha shows its dots; served blocks stay z ≥ 11): priority circle `#d7301f` r 4.5,
eligible `#f28c28` r 4.5, 1 px white (light) / `#11161c` (dark) stroke; BEAD-flagged ring 1.5 px `#0b6e69`
r 7. Served-status blocks (context): fill alpha 28/255 — Served `#74a57f`, Unserved `#f28c28`, Priority
Unserved `#d7301f`; no outline below z 12. CASF approved last-mile and hybrid footprints: fill `#5f3dc4`
alpha 40, outline 2 px; middle-mile: outline 1.5 px dashed `#5f3dc4`, no fill. FFA awarded: fill `#0b6e69`
alpha 40, outline 2 px. RDOF areas: outline 1 px `#6c757d`, fill `#6c757d` alpha 30. 2025 proposed areas:
outline 1.5 px dashed `#8e2a6b`, no fill. County / districts: outline `#868e96` 1 px, labels z ≥ 8; tribal
lands outline `#7a4a00` 1 px. Selected location: `flash` ring + 3 px `--accent`. The drawn area uses the
draw tool's own graphics.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery", "usgs-imagery-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": {
    "search": true,
    "draw":   { "filename": "DRAFT_project-area.geojson" },
    "print":  { "title": "DRAFT — eligibility map (not the California Interactive Broadband Map)", "filename": "DRAFT_eligibility-map.png" }
  },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app>`; `check-drift.mjs <app>` prints **OK**; never edited |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, then the tools — never reordered, hidden or removed. The tray docks **left of the map container**, so it can never cover the cluster or its drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). Never trimmed or replaced |
| `recommendedExtras` (3) | `usgs-imagery` and `usgs-imagery-topo` — to see the houses and roads a boundary must enclose (USGS, public domain); `osm` — street names, to check an address in the location table. All keyless |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — red / orange dots and purple footprints need a quiet ground; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **`draw`** — the signature: the project area is a polygon drawn with the map's own tool (no second drawing UI), and equipment locations for Item 4b are its points. **`search`** — the applicant finds "Point Reyes Station" by name (keyless Photon, credited in the panel). **`print`** — a PNG of the map as drawn, for the applicant's own Item 6 working file. `measure` and `locate`: off — no distance is read and the applicant is not on site |
| Scale bar | **On, imperial** — the applicant sizes a boundary against roads and parcels in miles |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: clear a legend filter → close the out-of-scope list → clear the selected tray row → close the Draft menu. **Esc never clears the drawn area** (only **Clear** does, with a confirm) |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · kind · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The CASF locations layer says *"drawn from the CPUC's eligible-locations list (27 Aug 2026); the map service withholds point geometry"*. `topLayers: ["flash", "selected"]` — the tool graphics stay above the data on their own |
| Clicks | The app's identify / select click handlers **return early when `controls.isBusy()`** (Draw owns map clicks) |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { search: true, draw: true, print: true }, expect: { minLayers: 10, scale: { units: "imperial" } } })` — `scale: true` means **metric** to the runner; this app's bar is imperial (corrected TC.09) |

### 2.5 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `map` (draw tool) | `sketchComplete` | `tray` | `selectByGeometry` | `{ layerId: "casf-locations" }` — the last finished polygon | The tray recomputes for the new area (§2.6) | the draw tool has **no change callback** (§7) — app-local: `sourcedata` on `smc-draw` + `controls.tools.toGeoJSON()` |
| 2 | `import` | `sketchComplete` | `tray` | `selectByGeometry` | as 1 — the imported polygon replaces the drawn one | as 1; the area line says *"imported — local — not shared"* | app-local |
| 3 | `start-from-award` | `buttonClick` | `tray` | `selectByGeometry` | the chosen award polygon (seeded state, labelled) | as 1; the seeded label shows | `buttonClick` is a trigger; app-local |
| 4 | `tray` | `recordsChange` | `k-*` | recompute (app-local) | — | The five figures and the items list update together | `OutputRegistry` publish emits `recordsChange` |
| 5 | `tray` | `rowSelect` | `map` | `flash` | `{ layerId: "casf-locations" }` | The location flashes | dispatcher ships |
| 6 | `tray` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "casf-locations", maxZoom: 16 }` | The map frames it | `AttributeTablePanel` emits `source:"table"` |
| 7 | `tray` (a footprint row, e.g. "West Marin · T-17929") | `categorySelect` | `tray`, `map` | `filter` | `{ footprint: <award key> }` | The location list narrows to that award; its footprint outlines thicken | one `filter` per emitter |
| 8 | `map` | `featureSelect` (a footprint) | `tray` | `filter` | as 7 | Clicking an award footprint does the same as 7 | the map is a bus sink; app-local |
| 9 | `programme` | `filterChange` | `tray`, `items` | `filter` | `{ programme: "casf-infra" }` — the only enabled value | The items list is the CASF list; FFA, BEAD and ReConnect show *"rules not read — not drafted"* | as 7 |
| 10 | `tray` | `recordsChange` | — | `setUrlParam` | `{ key: "area" }` — the polygon as an encoded polyline | `?area=…` round-trips the drawn area (nothing else is in the URL) | dispatcher ships |
| 11 | `draft` | `buttonClick` | — | `export` (app-local) | `{ item: "4a" \| "4-boundary" \| "4b" \| "5" \| "map" }` | The chosen draft downloads (§5.7) | `export` has no dispatcher; app-local |
| 12 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in |

**Keyboard.** `D` opens Draw (the map-controls tool), `Enter` finishes a polygon, `Delete` removes the
selected shape (the tool's own) · `L` `B` `G` `F` the map keys · `↑` / `↓` move the tray selection ·
`Esc` unwinds one step per press (§2.4). **Deep link:** `?area=` only.

### 2.6 The tray rules, the items list and the designed states

**The area.** One project area per draft (FAQ Q7): the **last finished polygon** (drawn, imported or
seeded). Other polygons stay on the map and the tray says *"N other polygons are not used — one project
per application (FAQ Q7)"*. Points drawn with the tool are **equipment locations** for Item 4b (they live in the draw tool for the session only — the tool has no add-feature API, so they are not restored from `sessionStorage`; §5.8). Lines are
ignored with a note. Area in square miles (planar on EPSG:4326 via the processing package's area
function), labelled *"approximate"*.

**A footprint layer that fails is not an answer (TC.25).** If any award-footprint query (CASF last-mile,
CASF hybrid, FFA, RDOF) fails, the three point-by-point figures — inside an approved CASF footprint, inside
FFA / RDOF, clear of committed footprints — read **"—"**, flagged *withheld*, with a warning naming the failed
layers (*"Award footprints could not be loaded — inside-CASF, Item 14 and clear figures withheld; draw the
area again to retry (rdof)"*). Item 14 reads "footprints unavailable — not drafted", every row reads
"footprints not loaded — not checked", and the CSV and print notes say "withheld". One failed layer is enough:
"clear" depends on all four. The eligible and priority figures (server count) are unaffected.

**Counting — two sources, one answer.** For the area polygon:
1. **Server count** — `returnCountOnly` on the CASF eligibility layer with the polygon (POST,
   `esriGeometryPolygon`, `inSR 4326`), for `1=1`, `CASF_ELIG=0`, `CASF_ELIG=1`, `BEAD='SAT'`,
   `BEAD='TER'`. These are the headline figures.
2. **List count** — the CPUC's public list (pre-extracted, §5.2) tested point-in-polygon in the browser.
   It gives each location's coordinates and address. **If the two totals differ, both are shown**:
   *"server 81 · list 80 — the list (27 Aug 2026) and the server disagree; the server is the count"*. A
   location the server holds but the list does not is listed as *"on the server, not in the list —
   no address"*.

**Committed footprints — counted per location, never by subtraction.** Fetch every footprint that
intersects the area (CASF last-mile and hybrid; FFA awarded; RDOF areas; outSR 4326), then test each listed
location against each footprint. A footprint's own total (the server count for the whole footprint) is
**never** used: an award can reach outside the area — the West Marin award holds 47 locations in all, 26
inside the demo box (§4.3, T6).
- **Inside a CASF award (§5.3 flag)** — inside any CASF last-mile or hybrid footprint. Per award: name ·
  resolution · approval date · count. Copy: *"§5.3: new CASF funding here is available only three years
  after the first CASF project's start of service. The award layer publishes the approval date, not the
  start of service — confirm with the CPUC."* Middle-mile footprints are context only (no location count).
- **Inside FFA / RDOF (Item 14)** — inside an FFA awarded footprint or an RDOF area, and not in a CASF
  award. Copy: *"Not ineligible — explain under Item 14 why this need is not met by existing funding."*
- **BEAD-flagged** — the CPUC's flag, counted **among all** and **among the clear**, in the publisher's
  words *"Potential BEAD Location — Satellite / Terrestrial: may receive BEAD funding"*. Never subtracted.
- **Clear of committed footprints** — eligible, in no CASF, FFA or RDOF footprint. Never "fundable".
- **Inside a 2025 proposed area** — context only (*"proposed 2025 round — proposed, not awarded"*), with
  the project name; never subtracted.

**The area line.** County, Assembly, Senate and Congressional districts and tribal lands that intersect the
area (by name); the **block groups** for Item 5; and the **block classes as context** (*"blocks, context —
not locations: 159 served · 0 unserved · 33 priority unserved (2020 blocks, CPUC EOY 2024)"*).

**Required items (CASF Infrastructure, D.22-11-023 Attachment 1 §8).**

| Item | Status shown | Why |
|---|---|---|
| 4 — Locations table (4a) | **drafted** | `CASF_ID`, `Address`, `City`, `State`, `Zip5`, `Latitude`, `Longitude`, `BlockCode` filled (§5.7); applicant columns blank. `BlockCode` is blank for a location in no served-status block (demo: CASF_ID 185471 ⇒ 80 of 81 filled) |
| 4 — Project boundary | **drafted** | KML of the area (FAQ Q14 allows KML/KMZ or shapefile) |
| 4 — Equipment locations (4b) | **needs your data** until points are drawn, then **drafted (N points)** | Lat/long from the drawn points; `Net_Equipmt` and the rest are the applicant's |
| 5 — Median income | **drafted** | One row per intersecting 2020 block group |
| 6 — Eligibility | **yours** | *"Verify on the California Interactive Broadband Map and attest — the app attests nothing"* |
| 14 — Funding sources | **list drafted (N)** | N = the Item 14 figure **plus the BEAD-flagged among the clear** (demo 0 + 16 = 16) — the two lists the applicant explains; never the BEAD count among all |
| 1–3, 7–13, 15–20 | **out of scope** (collapsed, `+15 more`) | The applicant's narrative and records |

**Designed states.**

| State | Copy |
|---|---|
| No area yet (first paint) | *"Draw your project area with ✎ Draw (top right), import a KML or GeoJSON, or start from a published award."* |
| Area holds no eligible location | *"No CASF-eligible location in this area on the EOY 2024 list. Blocks here, context: N served · N unserved · N priority."* |
| More than 200 listed locations | Counts still from the server; the location list shows the first 200 with *"+N more — all N are in the CSV draft"*; the CSV is never truncated. A server page limit (2,000) is never hit by a count query; the list comes from the tiles, not paged queries |
| CPUC server unreachable (connect timeout — T12) | *"The CPUC map server did not answer (tried twice). Counts below are from the list only (27 Aug 2026) — not the server."* The list count is labelled as such; nothing is invented |
| Income not published for a block group | Row kept, value *"not published (CPUC layer null)"* |
| Address without separators | `City` blank; the tray says *"City not split in N of M addresses — the CPUC's address text has no separator; fill from your records"* |
| `Location_ID` | Column empty: *"Optional (Item 4a dictionary, rev. 3 Sep 2025). From your own Fabric licence (FAQ Q23–24) — load a CASF_ID → Location_ID file to fill it (local — not shared)."* |
| No equipment points | Item 4b *"needs your data — drop points with ✎ Draw → Point"* |
| FFA / BEAD / ReConnect in the programme menu | Disabled, *"rules not read — not drafted"* |
| Seeded area | *"Seeded from the CPUC approved-projects layer (West Marin, T-17929) — generated demo state; edit before you use it."* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `draw` (map-controls tool) | **The signature** — the project area and the equipment points |
| `map` + `mapControls` | One map; §2.4 |
| `kpi` | The five tray figures |
| `table` | The tray's location list (sortable by class, footprint, CASF_ID) |
| `legend` | Kind · publisher · vintage per entry. **Filters, never fades** (app-design §7, added TC.10): on a multi-class layer (locations by class, BEAD ring by flag, served blocks by `Status`) a class click hides it on the map, shift-click shows only it, Esc shows all. The map only — the tray's figures, units and denominators never change, and the legend says so |
| `filter` | Programme selector (one enabled value) and the footprint filter |
| `menu` / `button` | Draft ▾ (five files); Start from an award ▾ |
| `upload` (local import) | KML / GeoJSON area; a `CASF_ID → Location_ID` file — browser only |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | The tray (320–560 px) |
| `text` | Notice, sources line, designed states, §5.3 / Item 14 copy |
| Processing (point-in-polygon, area) | The per-location footprint test and the area figure |
| `search` · `print` · scale bar | On (§2.4) |
| Export / report | CSV ×3 + KML + PDF (§5.7) |
| `setUrlParam` / deep link | `?area=` |
| `measure` · `locate` | Off (§2.4) |
| `chart` / `gauge` / `sparkline` / `stacked-bar` | Not used — five counts read better as numbers; a gauge implies a target |
| `carto` / `query` / `date-filter` | Not used — the drawn area is the only query |
| `data-actions` | Not used — the tray row's two actions (flash, zoom) are the connections |
| `views` / `bookmarks` / `share` | Not used — `?area=` is the share |
| `splash` | Not used — the notice bar carries the caveat |
| `swipe` / `compare` / insets | **Never** — several synced maps are a sibling's device |
| Cross-tab / adoption / take-rate | **Never** — a sibling's device and SR-7 |
| Hexbin / H3 / structures | **Never** — a sibling's device |
| Buffer / routing / isochrones | Not used — the area is drawn, not derived; no distance |
| Live polling / `StreamDataSource` | **Never** — no live feed (every lane is a dated vintage) |
| `edit` · `@strata/auth-arcgis` | Not in the loop; documented as optional write-back of the area (§5.9) |
| Arcade | Not used — renderers are field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`select-tray`** — the docked tray: area line, five figures with unit and vintage, per-award rows,
   the items list, the location list with `+N more`, the local tag. Props `{ area, figures, footprints,
   items, rows }`. Emits `rowSelect`, `categorySelect`, `recordsChange`. **Fallback:** five `kpi` + a
   `text` + a `table` in a `panel` (loses the per-award rows' click-to-filter).
2. **Draw-tool change event** — not a widget: the vendored tool has no `onChange`. **Fallback (used):**
   listen to `sourcedata` for `smc-draw` and read `controls.tools.toGeoJSON()`; reported as a library gap
   (§7).

## 3. Data sources

Twelve bound layers, two pre-extracted files and three documents, all keyless. Every ArcGIS layer is on
the CPUC's ArcGIS Server (an Azure VM) and answered with `Access-Control-Allow-Origin` echoing
`http://localhost:8120` on 2026-10-29 (§4), so `server.mjs` opens no sockets; the two files are
pre-extracted at build time (no CORS on the CPUC website). **No layer declares `objectIdField`** — every one
has an OID-typed `OBJECTID` field, which the app reads from `fields` and never assumes (T1). Every query
asks `outSR=4326`.

| # | Role (layer id) | Authority · kind | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **CASF eligibility — the count** (`casf-count`, no geometry) | CPUC · regulator eligibility list | `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC/CPUC_EOY_2024_CASF_Infrastructure_Eligibility_v2/MapServer/0` | published `OBJECTID` `CASF_ID`; **hidden, filterable** `CASF_ELIG` (0 = Priority Eligible, 1 = Eligible) and `BEAD` (`SAT` \| `TER` \| null) · point · sr 3857 · `maxRecordCount 2000` | EOY 2024 (as of 2024-12-31); BEAD flag "as of 2026" | count 0 ⇒ designed state | T1 T2 T3 T12 |
| D2 | **CASF eligible locations — the list** (`casf-locations`, drawn z ≥ 11) | CPUC · regulator eligibility list | `https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/communications-division/documents/broadband-mapping/project-development-resources---data-and-maps/casf_eligible_locations_public_08272026.csv` → pre-extracted to `app/data/casf/<tile>.json` (§5.2) | `CASF_ID` `LATITUDE` `LONGITUDE` (**swapped**) `ADDRESS` `Eligibility_Status` `BEAD` | file 27 Aug 2026; EOY 2024 | tile absent ⇒ no listed location there | T4 T5 T7 T8 |
| D3 | **CASF approved last-mile footprints** (`casf-lastmile`) | CPUC · award record | `…/CPUC/CPUC_EOY_2024_Broadband_Grants/MapServer/1` | `PROJNAME` `PROJTYPE` `TECHNOLOGY` `HOUSEHOLDS` `APPRDATE` `GRANTAMT` `RESOLUTION` (provider names are shown in popups as published) · polygon · 90 | newest approval 2026-08-13 | none in area ⇒ "no CASF award touches this area" | T1 T9 |
| D4 | **CASF approved hybrid footprints** (`casf-hybrid`) | CPUC · award record | `…/Broadband_Grants/MapServer/2` | as D3 · 25 | as D3 | as D3 | T1 T9 |
| D5 | **CASF approved middle-mile** (`casf-middlemile`, context) | CPUC · award record | `…/Broadband_Grants/MapServer/3` | as D3 · 8 | as D3 | — | T1 |
| D6 | **FFA awarded projects** (`ffa`) | CPUC · award record | `…/Broadband_Grants/MapServer/5` | `Awardee_Name` `Name` `Award_Status` · 122 | "as of April 14, 2026" | none in area ⇒ "no FFA award touches this area" | T1 |
| D7 | **RDOF Phase I areas** (`rdof`) | FCC auction result, republished by the CPUC · award record | `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC/CPUC_RDOF_Phase_I_Winners/MapServer/0` | `bidder` `county` `census_id` `locations` `my_assigned_status` · 264 · `maxRecordCount 10000` | "as of February 2023" | as D6 | T1 |
| D8 | **2025 proposed project areas** (`proposed-2025`, context) | CPUC (applicants' proposals) · applicant proposal | `https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/communications-division/documents/broadband-mapping/broadband_data_collection_2025/casf-proposed-project2025_updatedhh.zip` → `app/data/casf-proposed-2025.geojson` (§5.2) | `Proposed_2025_ID` `DBA_Name` `Project_Name` `Project_Type` `Technology_of_Transmission` `Households` `Application_Date` | file 8 Dec 2025; all applied 31 Oct 2025 | — | T10 T11 |
| D9 | **Served status** (`served`, context) | CPUC · regulator classification | `…/CPUC/CPUC_EOY_2024_Fixed_Consumer_Served_Status/MapServer/0` | published `GEOID20`; hidden filterable `Status` (`Served` · `Unserved` · `Priority Unserved < 10 Mbps Down / 1 Mbps Up`) · 390,743 | EOY 2024 | — | T1 T13 |
| D10 | **Median household income** (`income`, Item 5) | ACS 2018–2022 5-year, CPUC republication · survey estimate | `…/CPUC/CPUC_EOY_2024_Median_HH_Income/MapServer/0` | `GEOID20` (12-digit CBG) `NAMELSAD20` `HH_2020` `MHI_Int` · 25,586 | ACS 2018–2022 | `MHI_Int` null ⇒ "not published" | T1 T14 |
| D11 | **Political boundaries** (`counties` `assembly` `senate` `congress` `tribal`) | Census 2020 / BIA, CPUC republication | `…/CPUC/CPUC_EOY_2024_Political_Boundaries/MapServer/0` · `/7` · `/8` · `/9` · `/6` | counties `NAME20` `GEOID20` · districts `NAME` · tribal `NAME` `Type` · 58 · 80 · 40 · 52 · 117 | Census 2020 (Congressional: AB 604 lines) | none ⇒ "no tribal lands in this area" | T1 |
| D12 | **Community anchor institutions** (`cai`, context, off) | CPUC · registry | `…/CPUC/CPUC_EOY_2024_Community_Anchor_Institutions/MapServer/0` | `ANCHORNAME` `CITY` `CAICAT` · 100,374 | "as of November 2024" | — | T1 |
| R1 | **CASF Item 4a template + data dictionary** (document) | CPUC | `…/casf-infrastructure-and-market-analysis/broadband-infrastructure-grant-account---landing-page/item-04a---project-locations-template---applicant-name---project-name.xlsx` · `…/item-04a---project-locations-data-dictionary---applicant-name---project-name.pdf` | the 22 column headers; field rules | template 9 Sep 2026; dictionary rev. 3 Sep 2025 | — | T15 |
| R2 | **CASF Item 4b equipment template** (document) | CPUC | `…/item-04b---project-equipment-locations-template---applicant-name---project-name.xlsx` | 12 column headers | 16 Sep 2026 | — | — |
| R3 | **CASF rules** (documents) | CPUC | D.22-11-023 Attachment 1; the CASF Application FAQ; the CASF programme page | §5.3, §8.4–8.6, §8.14; FAQ Q7–Q25 | 2022; FAQ 2025-cycle edition; 2026 deadline 2 Nov 2026 | — | T16 |

`…` = `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services` for D3–D6, D9–D12 and
`https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/communications-division/documents` for R1–R2.

**Proprietary lanes (the customer's own).** The **Fabric Location ID** (CostQuest licence) — the `Location_ID`
column stays empty with its citation until the applicant loads a `CASF_ID,Location_ID` file (local). The
**equipment list** and all applicant columns (`DBA_Name`, `FRN`, `Provider_ID`, `TechCode`, speeds, dates,
connection counts) — blank in the draft. **Seeded lane:** the "Start from an award" polygons (D3/D4 records),
labelled.

**Not bound, and why.** The FFA 2025 location file (Fabric `location_id`, no coordinates — not mappable
without a licence). The FFA Round 2 proposed areas (superseded for awards by D6). The CASF consortia layer
(regions, not footprints; its query rejects pagination). The FCC availability republication on H3, the
provider-identify layer and the FCC structure file (the tower app's lanes). Adoption layers (the gap app's
lane; SR-7). The CPUC public-feedback layer (residents' addresses — personal data). The FCC National
Broadband Map (403 to scripts).

## 4. Verify — commands and literal responses

Probed **2026-10-29 07:18–07:25 UTC** by Node 20 scripts (built-in `fetch`) with
`Origin: http://localhost:8120` and a browser User-Agent; files with curl; the 2025 geodatabase with
DuckDB 1.5.3 spatial; the template sheets by reading the `.xlsx` shared strings. The same counts were
recorded on 2026-10-28 13:07 UTC and 2026-10-29 06:58 UTC (unchanged). Provider names in award rows are
left out of these pastes (shown in the app as published).

### 4.1 Every bound layer — metadata and count (T1)

```
probed 2026-10-29T07:24:59.491Z Origin http://localhost:8120
D1 casf            200 acao=http://localhost:8120 "CASF Infrastructure Account Eligibility" esriGeometryPoint objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=214121
D4 served          200 acao=http://localhost:8120 "Fixed Consumer Served Status" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=390743
D5 casf-lastmile   200 acao=http://localhost:8120 "CASF Approved Last-Mile Projects" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=90
D6 casf-hybrid     200 acao=http://localhost:8120 "CASF Approved Hybrid Projects" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=25
D7 casf-middlemile 200 acao=http://localhost:8120 "CASF Approved Middle-Mile Projects" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=8
D8 ffa             200 acao=http://localhost:8120 "Federal Funding Account Projects Awarded" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=122
D9 rdof            200 acao=http://localhost:8120 "RDOF Phase 1 Winners - by Bidding Entity" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=10000 count=264
D10 income         200 acao=http://localhost:8120 "Median Household Income - Census Data" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=25586
D11 counties       200 acao=http://localhost:8120 "Counties" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=58
D11 tribal         200 acao=http://localhost:8120 "Tribal Lands" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=117
D11 assembly       200 acao=http://localhost:8120 "Assembly Districts" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=80
D11 senate         200 acao=http://localhost:8120 "Senate Districts" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=40
D11 congress       200 acao=http://localhost:8120 "Congressional Districts" esriGeometryPolygon objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=52
D12 cai            200 acao=http://localhost:8120 "Community Anchor Institutions" esriGeometryPoint objectIdField=null oidByType=OBJECTID sr=3857 max=2000 count=100374
connect failures retried: 0
```

(The script's labels D4–D12 are its own run order; the §3 ids are: served = D9, casf-lastmile = D3, hybrid =
D4, middle-mile = D5, ffa = D6, rdof = D7, income = D10, boundaries = D11, cai = D12.) The first run of this
script, 20 s earlier, failed with `ConnectTimeoutError … cpuc2016.westus.cloudapp.azure.com:443, timeout:
10000ms` on its first request — **T12**.

Published `fields` of the bound layers (`?f=json`, 2026-10-28 13:08–13:12 UTC; names, types and aliases
as served — unchanged at the 2026-10-29 count above):

```
Grants/1, /2, /3  OBJECTID:OID, Shape:Geometry, PROVNAME:String(Provider Name), DBA:String(Doing Business As Name), FRN:String(FCC Registration Number),
                  PROJNAME:String(Project Name), PROJTYPE:String(Project Type), TECHNOLOGY:String(Technology of Transmission), DOWNSTREAM:Single(Downstream Speed (Mbps)),
                  UPSTREAM:Single(Upstream Speed (Mbps)), HOUSEHOLDS:Integer(Households), APP_DATE:Date(Application Date), APPTYPE:String(Application Type),
                  REQAMT:Single(Requested Amount), APPRSTAT:String(Approval Status), APPRDATE:Date(Approval Date), GRANTAMT:Single(Grant Amount),
                  FUNDLEVEL:Single(Funding Level), RESOLUTION:String(Resolution)
Grants/5          OBJECTID:OID, Shape:Geometry, Awardee_Name:String(Grantee Name), Name:String(Project Name), Award_Status:String(Approval Status), Shape_Length, Shape_Area
                  copyright "Federal Funding Account awarded projects as of April 14, 2026."
RDOF/0            OBJECTID:OID, Shape:Geometry, round:Integer, bidder:String(Winner Name), frn:String(FRN), tier, latency, … county:String(County),
                  census_id:String(Census Block Group Code), locations:Integer(Locations), my_assigned_status:Integer(Assigned Status), …
                  copyright "Rural Digital Opportunity Fund Phase 1 winners and Eligible Telecommunications Carriers as of February 2023."
Median_HH_Income  OBJECTID:OID, SHAPE:Geometry, GEOID20:String(Full Census Block Group Code), NAMELSAD20:String(Name), SQMI_GIS:Double, POP_2020:Double,
                  HH_2020:Double(Households 2020), HU_2020:Double, FedPovLvl:Double, MHI_Int:Double(Median Household Income), PCAP_INC:Double, …
Political/0       OBJECTID:OID, SHAPE:Geometry, GEOID20:String(County Code), NAME20:String(Name), … POP_2020, HH_2020, HU_2020, …
Political/6       OBJECTID:OID, Shape:Geometry, Shape_Length, Shape_Area, NAME:String, Type:String
Political/7, /8   OBJECTID:OID, Shape:Geometry, ID:Integer(State Assembly|Senate District Number), NAME:String(… District Name), POPULATION:Double, …
Political/9       OBJECTID:OID, Shape:Geometry, DISTRICT:String(Congressional District Number), NAME:String(Congressional District Name), POPULATION:Double, …
CAI/0             OBJECTID:OID, Shape:Geometry, ANCHORNAME:String(Anchor Institution Name), ADDRESS, CITY, STATE, ZIP, LATITUDE:Double, LONGITUDE:Double,
                  CAICAT:Integer(Community Anchor Institution Category)    copyright "… as of November 2024."
```

The class and flag fields are hidden (not in `fields`) but filterable, and their meaning comes from the
layer's renderer (recorded 2026-10-28):

```
D1 published fields: OBJECTID:OID(OBJECTID_1), CASF_ID:Integer(CASF ID)   (displayFieldName "bsl_flag")
renderer uniqueValue field1 CASF_ELIG field2 BEAD delimiter ",":
  "0,<Null>" Priority Eligible · "0,SAT" Priority Eligible - Potential BEAD Location, Satellite · "0,TER" …Terrestrial ·
  "1,<Null>" Eligible · "1,SAT" Eligible - Potential BEAD…, Satellite · "1,TER" …Terrestrial
where CASF_ELIG=0 185180 · CASF_ELIG=1 28941 · CASF_ELIG IS NULL 0 · nonexistent_field=1 → 400
page rows hasGeom [false,false,false]; returnGeometry=true outSR=4326 → attributes only; f=geojson → "geometry":null
export?bbox=…&f=image (two different extents) → 2234 B each, identical md5, blank white
D9 published fields OBJECTID, Shape, GEOID20 (Status hidden): Status='Served' 356697 · 'Unserved' 2019 · LIKE 'Priority%' 32027
```

### 4.2 The demo area — counts by class and flag (the headline)

Area = the envelope `-122.85,37.88,-122.65,38.12` (EPSG:4326), the West Marin box the demo draws as a
five-vertex polygon.

```
probed 2026-10-29T07:18:19.307Z Origin http://localhost:8120
box 1=1                                      81
box CASF_ELIG=0                              73
box CASF_ELIG=1                              8
box BEAD='SAT'                               41
box BEAD='TER'                               0
box BEAD IS NULL                             40
CASF_ID in box                               n=81 first 24429,24478,25732,25733,25734 last 200186,205391,205392
```

### 4.3 Committed footprints touching the area — and why a footprint total is not an area count (T6)

```
Grants/1 in box                              200 acao=http://localhost:8120 n=2
                                             {"PROJNAME":"Nicasio Broadband","APPR":"2016-07-14","RES":"T-17523","HH":216,"GRANT":1491078,"rings":1,"verts":251}
   CASF pts inside (1=1)                     20
   CASF pts inside (CASF_ELIG=0)             20
   CASF pts inside (BEAD IS NOT NULL)        18
                                             {"PROJNAME":"West Marin","APPR":"2026-07-16","RES":"T-17929","HH":154,"GRANT":8500000,"rings":3,"verts":26}
   CASF pts inside (1=1)                     47
   CASF pts inside (CASF_ELIG=0)             36
   CASF pts inside (BEAD IS NOT NULL)        11
Grants/2 in box                              200 acao=http://localhost:8120 n=0
Grants/3 in box                              200 acao=http://localhost:8120 n=0
Grants/5 in box                              200 acao=http://localhost:8120 n=0
RDOF in box                                  200 n=0
```

The "inside" counts above are for each **whole** award polygon. Intersected with the area:

```
probed 2026-10-29T07:22:43.099Z
West Marin extent -122.8903,37.9223,-122.6901,38.1301 | server ids inside award 47 | of them inside the box 26 | outside the box 21
Nicasio Broadband extent -122.7076,38.0234,-122.6173,38.0802 | server ids inside award 20 | of them inside the box 20 | outside the box 0
```

And from the list (D2), point by point, which is what the app does:

```
header CASF_ID,LATITUDE,LONGITUDE,ADDRESS,Eligibility_Status,BEAD
rows in box 81 priority 73 bead {"Potential BEAD Location - Satellite":41,"(blank)":40}
service ids == csv ids true
in WM award 26 pri 23 bead 7
in Nicasio(in box) 20 pri 20 both 0
in any CASF award 46 pri 43
clear of CASF awards 35 pri 30 bead-flag among clear 16 clear & no bead 19 pri 19
in 2025 proposed WEST MARIN 26 (prop HH 179 )
```

**Tray for the demo area:** 81 eligible · 73 priority · **46 inside a CASF award** (West Marin T-17929
2026-07-16: 26 · Nicasio Broadband T-17523 2016-07-14: 20) · **0 inside FFA / RDOF** · **35 clear of
committed footprints** (30 priority; 16 BEAD-flagged; 19 with no flag) · BEAD-flagged among all 41 · 26
inside the 2025 proposed "West Marin" area (context). Server 81 = list 81.

### 4.4 The area line — boundaries, blocks (context) and Item 5 block groups

```
Median_HH_Income CBGs ∩ box                  200 acao=http://localhost:8120 n=11
                                             {"GEOID20":"060411031002","NAMELSAD20":"Block Group 2","HH_2020":613,"MHI_Int":127847}
                                             {"GEOID20":"060411130001","NAMELSAD20":"Block Group 1","HH_2020":342,"MHI_Int":158906}
                                             {"GEOID20":"060411130003","NAMELSAD20":"Block Group 3","HH_2020":820,"MHI_Int":128656}
                                             {"GEOID20":"060411311001","NAMELSAD20":"Block Group 1","HH_2020":427,"MHI_Int":192917}
                                             {"GEOID20":"060411321001","NAMELSAD20":"Block Group 1","HH_2020":319,"MHI_Int":117188}
                                             {"GEOID20":"060411321002","NAMELSAD20":"Block Group 2","HH_2020":666,"MHI_Int":96442}
                                             {"GEOID20":"060411322002","NAMELSAD20":"Block Group 2","HH_2020":357,"MHI_Int":101696}
                                             {"GEOID20":"060411322003","NAMELSAD20":"Block Group 3","HH_2020":179,"MHI_Int":116786}
                                             {"GEOID20":"060411330001","NAMELSAD20":"Block Group 1","HH_2020":397,"MHI_Int":111827}
                                             {"GEOID20":"060411330002","NAMELSAD20":"Block Group 2","HH_2020":244,"MHI_Int":166563}
                                             {"GEOID20":"060411330004","NAMELSAD20":"Block Group 4","HH_2020":369,"MHI_Int":null}
Political/0 ∩ box                            ["Marin"]
Political/6 ∩ box                            []
Political/7 ∩ box                            ["Assembly District 12"]
Political/8 ∩ box                            ["Senate District 2"]
Political/9 ∩ box                            ["Congressional District 02"]
blocks ∩ box Status='Served'                 159
blocks ∩ box Status='Unserved'               0
blocks ∩ box Status LIKE 'Priority%'         33
CAI ∩ box                                    41
```

The income layer's `copyrightText`: *"Median household income is based on the U.S. Census American
Community Survey (ACS) 5-Year Estimates for 2018–2022, reported at the 2020 census block group level"*.

### 4.5 The list file (D2)

```
GET …/broadband-mapping/project-development-resources---data-and-maps/casf_eligible_locations_public_08272026.csv
HTTP/1.1 200 OK · Content-Length: 24197512 · Content-Type: text/csv · Last-Modified: Thu, 27 Aug 2026 22:30:39 GMT
(no Access-Control-Allow-Origin — pre-extract at build time)
header (UTF-8 BOM): CASF_ID,LATITUDE,LONGITUDE,ADDRESS,Eligibility_Status,BEAD
row 1: 1,-121.5906459,38.744677320000001,"9823 Rio Vista Drive, Sacramento, CA 95837",Priority Eligible,Potential BEAD Location - Terrestrial
rows 214121 · Eligibility_Status: Priority Eligible 185180 · Eligible 28941
BEAD: '' 134878 · Potential BEAD Location - Terrestrial 39787 · Potential BEAD Location - Satellite 39456
column ranges: "LATITUDE" -124.3702 … -114.1324 · "LONGITUDE" 32.5417 … 42.0079   ← the two columns are swapped
```

In the 81 demo rows (2026-10-29):

```
decimals lat / lon-string-length {"7/15":74,"6/15":6,"5/15":1}   ← "15" is the longitude's string length, not decimals
addr not "street, city, CA zip" 62 [
  '300 NiCAsio Valley Rd NiCAsio CA 94946',
  '10805 State Route 1 Point Reyes Station CA 94956',
  '9560 Sir Francis Drake Blvd Olema CA 94950'
]
comma rows e.g. '3600 Novato Boulevard, Novato, CA 94947' · '100 Lagunitas School Road, NiCAsio, CA 94946'
zip parse ok 81
```

### 4.6 The 2025 proposed project areas (D8)

```
GET …/broadband-mapping/broadband_data_collection_2025/casf-proposed-project2025_updatedhh.zip
HTTP/1.1 200 OK · Content-Length: 74237 · Last-Modified: Mon, 08 Dec 2025 18:38:08 GMT
zip → "Send to Chico_CASF Proposed Project2025_UpdatedHH/CASF_Proposed_Project_2025_UpdatedHH.gdb/…"
extractall on Windows → FileNotFoundError: [WinError 206] The filename or extension is too long
DuckDB ST_Read('/vsizip/<zip>/Send to Chico_…/CASF_Proposed_Project_2025_UpdatedHH.gdb'):
columns OBJECTID BIGINT, Proposed_2025_ID INTEGER, DBA_Name, Project_Name, Project_Type, Technology_of_Transmission,
  Proposed_Speed VARCHAR, Households INTEGER, Application_Date TIMESTAMP_MS, Requested_Amount DOUBLE, Shape_Length,
  Shape_Area DOUBLE, Shape GEOMETRY('EPSG:4326')   · geometry field type "3D Multi Polygon"
rows 41 · sum(Households) 22849 · Application_Date min = max = 2025-10-31
intersects the demo box: [('…', 'WEST MARIN', 179)]   (applicant name left out)
first vertex x -118.2986 y 34.7145   (lon, lat order — not swapped)
```

The server's own "CASF Proposed Projects" layer (`…/Broadband_Grants/MapServer/0`) returns `count: 0`.

### 4.7 The templates (R1, R2)

```
item-04a template .xlsx  HTTP 200 · 224839 B · Last-Modified Wed, 09 Sep 2026 21:51:15 GMT
  "Geographic Data Format for Project Serviceable Locations" · "(All fields are required unless otherwise stated)"
  columns: CASF_ID, DBA_Name, FRN, Location_ID, Provider_ID, StrctrType, Address, Unit, City, State, Zip5, Zip4,
           Latitude, Longitude, BlockCode, TechCode, DownSpeed, UpSpeed, DeployDate, NoConnects, ResConnects, TotConnects
item-04a data dictionary .pdf  HTTP 200 · 276163 B · Last-Modified Tue, 07 Oct 2025 23:04:15 GMT · "Revised 09/03/2025"
  CASF_ID  "CASF unique location identifier used on the California Interactive Broadband Map. Please leave cells blank
            for locations that are not on the CASF Infrastructure Account Eligibility layer."
  Location_ID "Unique identifier for locations on the FCC Broadband Serviceable Location Fabric. … (Optional)"
  StrctrType R Residential · M Multi-Unit · W Water-based · F Farmworker · P Public Housing · B Business ·
             anchor institutions S School · L Library · H Hospital/Clinic · I Higher Education · E Emergency/Public Safety ·
             O Public Housing Organization · C Community Support Organization
  Latitude  "must have at least 6 decimal places. Must be in the WGS84 … (value must be within 32 to 42)"
  Longitude "must have at least 6 decimal places … (value must be within -114 to 124)"
  BlockCode "15-digit US Census Block code. ALL California Census Block codes begin with "06"."
  TechCode 10 11 12 20 30 40 41 42 43 44 50 60 70 71 72 90 0
item-04b template .xlsx  HTTP 200 · 597676 B · Last-Modified Wed, 16 Sep 2026 18:34:40 GMT
  "Item 4: Geolocation of Project-Related Network Equipment"
  columns: DBA_Name, FRN, Provider ID, Net_Equipmt, Latitude, Longitude, Address, Unit, City, State, Zip5, Zip4
  Longitude rule in 4b: "(value must be within -114 to -124)"
```

> **Re-probed 2026-11-11 (TC.25), after the 2 Nov 2026 window closed:** both `.xlsx` templates now answer
> **302 → the CPUC 404 page** (3 probes, curl and the live suite); the data dictionary still answers 200 with the
> headers above. The app never links the templates — the 22 Item 4a columns above were recorded here and are
> built in. The live suite now records the 404 as observed; re-read the templates when the next window opens.

### 4.8 The traps, numbered

- **T1 — No layer declares its OID.** `objectIdField` is `null` on every CPUC layer; the OID-typed field is
  `OBJECTID` (alias `OBJECTID_1` on D1). Read it from `fields` by type; never assume.
- **T2 — The class field is hidden and its codes run backwards.** `CASF_ELIG` is not in `fields` but filters;
  **0 = Priority Eligible, 1 = Eligible** (renderer). A wrong field name returns 400, not 0.
- **T3 — D1 is countable by polygon but never drawable.** Rows carry no geometry, `f=geojson` gives
  `"geometry":null`, and the export image is blank. Count on the server; draw from D2.
- **T4 — D2's `LATITUDE` and `LONGITUDE` columns are swapped.** `LATITUDE` holds −124…−114. Swap on
  extract; the build fails if any latitude falls outside **32–42.01** — the surveyed CA–OR line runs just north
  of 42°, and 17 published locations sit at 42.0001–42.0079; they are kept and flagged in the Item 4a notes
  (the template's own rule says 32 to 42; corrected TC.07).
- **T5 — D2 has no CORS.** Pre-extract at build time; the browser never fetches the CPUC website.
- **T6 — A footprint's total is not an area count.** The West Marin award holds 47 eligible locations, but
  only 26 inside the demo box (21 lie outside it). Test each location in the area against each footprint;
  never subtract footprint totals. (An earlier pass of this recipe printed 47 — corrected here.)
- **T7 — 62 of the 81 demo addresses have no separators** (`"10805 State Route 1 Point Reyes Station CA
  94956"`). `State` and `Zip5` parse from the tail; `City` cannot be split reliably — leave it blank and
  say how many.
- **T8 — Published text is carried as published.** One place name appears as `NiCAsio` in the list; the
  draft keeps it (the applicant corrects their own copy). One demo longitude has 5 decimals — padded to
  6 for the template's format rule, flagged in the notes row as "padded, precision unchanged".
- **T9 — Award text fields end in `\r\n`** (`RESOLUTION`, `PROVNAME`). Trim before display and matching.
- **T10 — The 2025 proposed areas are a geodatabase whose inner path is too long to unzip on Windows.**
  Read it through GDAL's `/vsizip/`; it is 3D MultiPolygon — force 2D on extract.
- **T11 — The server's proposed-projects layer is empty** (`count: 0`); the 2025 round is only in D8's
  download.
- **T12 — The CPUC server can refuse a connection for several seconds** (`ConnectTimeoutError` at 10 s,
  then 200 twenty seconds later). One retry after 3 s; then the designed state; never a blank tray. The build's
  D2 download gets the same one retry (the CPUC website's CMS cut the 24 MB file mid-transfer once).
- **T13 — `Status` on D9 is hidden too** (filter-only), and blocks are a different universe from
  locations: never sum them.
- **T14 — `MHI_Int` can be null** (1 of the 11 demo block groups). Keep the row, say "not published".
- **T15 — The two templates disagree on the longitude rule's sign** ("−114 to 124" in 4a, "−114 to −124"
  in 4b). The draft writes negative longitudes and the build checks −124.5 … −114.
- **T16 — The FAQ posted is the 2025-cycle edition** (Q1 says 31 October 2025); the 2026 deadline (2 Nov
  2026) is from the CPUC's 21 Sep 2026 letter. The header shows the deadline with that source.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8120** (the sector's range is 8120–8129; the browser suite's CDP port is **8129**, shared by the sector's
apps, one browser suite at a time).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Programme | CASF Infrastructure (the only one whose rules were read) |
| Opening view | Marin west shore `[-122.76, 38.01]`, z 10.6 |
| Applicant / project name | blank ("Applicant", "Project" in file names until typed; local) |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then
`node strata/packages/map-controls/scripts/vendor.mjs <app>` and
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder).

### 5.2 Pre-extract the two files (build time)

- **`app/build-static.mjs`** (Node, no dependencies): downloads D2, strips the BOM, **swaps the two
  coordinate columns** (T4), and writes `app/data/casf/<tx>_<ty>.json` — 0.25° tiles keyed by
  `floor((lon+125)/0.25)` / `floor((lat-32)/0.25)`, each an array of
  `[CASF_ID, lon, lat, class (0 priority | 1 eligible), bead ("" | "S" | "T"), address]` — plus
  `app/data/casf/index.json` (tile → row count, file `Last-Modified`, fetched time). It **fails** unless the
  total is 214,121 (or the server's current `1=1` count, if the CSV was republished), the class counts equal
  the server's `CASF_ELIG` counts, every latitude is in 32–42.01 (T4) and every longitude in −124.5 … −114, and the
  §4.3 demo figures (81 · 73 · 26 · 20 · 35 · 16) are reproduced with the extracted footprints. The download
  gets one retry (T12).
- **`app/build-proposed.py`** (DuckDB spatial, run locally): reads D8 through `/vsizip/` (T10), forces 2D,
  writes `app/data/casf-proposed-2025.geojson` (41 features; the seven attributes of §3). Fails unless 41
  rows and one intersects the demo box.

### 5.3 Files

```
app/
  index.html          shell: header · notice · tray · map · legend; tokens §2.3
  grant-pack.mjs      domain, DOM-free: area from draw/import/seed, counts (server + list), footprint test,
                      tray model, items list, address split, the five drafts
  layers.mjs          ESRI Web Map JSON for D1–D12 (+ drawingInfo per §2.3), Esri → GeoJSON, LayerDescriptors
  server.mjs          static server, port 8120, opens no sockets
  build-static.mjs    §5.2 (D2)  ·  build-proposed.py  §5.2 (D8)
  data/               casf/<tile>.json + index.json · casf-proposed-2025.geojson · demo-area.geojson (the §4.2 box)
  map-controls/       vendored
  test-pack.mjs       LIVE suite
  test-render.mjs     OFFLINE suite
  drive.mjs           BROWSER suite (CDP_PORT 9120 by the runbook; 8129 also in range)
  README.md · shots/
```

### 5.4 `grant-pack.mjs` — the domain

`areaFrom(drawFC | importFC | seedFeature)` → `{ polygon, others, points, source: "drawn"|"imported"|"seeded" }`
· `serverCounts(polygon, net)` (five `returnCountOnly` POSTs, one retry — T12) · `listRows(polygon, tiles)`
(point-in-polygon on the tiles the polygon's bbox touches) · `footprints(polygon, net)` (D3, D4, D6, D7 with
`outSR=4326`, text fields trimmed — T9) · `classify(rows, footprints, proposed)` → per row `{ casfAward,
item14, bead, proposed }` · `tray(...)` → the five figures with unit + vintage, per-award rows, area line ·
`items(tray, points)` · `splitAddress(text)` → `{ Address, City, State, Zip5, split: bool }` (T7) ·
`blockCode(row, blocks)` (D9 polygons in the area, point-in-polygon, `GEOID20`) · the five draft writers
(§5.7). Every network call goes through an injectable `net.fetch`; every geometry test is the processing
package's point-in-polygon (or a vendored copy of the same ray-cast), never a server subtraction (T6).

### 5.5 `layers.mjs` — the map spec

`operationalLayers` top-first: `selected` · `flash` · `casf-locations` (GeoJSON from the tiles in view,
z ≥ 10 — the opening view is z 10.6; uniqueValue on class + a BEAD ring layer) · `proposed-2025` · `casf-lastmile` · `casf-hybrid` ·
`casf-middlemile` · `ffa` · `rdof` · `cai` (off) · `served` (`maxAllowableOffset` by zoom; uniqueValue on
`Status`, alpha 28) · `tribal` · `congress` (off) · `senate` (off) · `assembly` (off) · `counties`. Each with
genuine ESRI `drawingInfo` (`simple` / `uniqueValue`; no `esriSMSPath`; polygon fills ≤ 40/255) and a
`popupInfo` that names kind, publisher and vintage (awards: name, resolution, approval date as
`YYYY-MM-DD`, households, grant amount; the line *"inside an approved CASF footprint ≠ served"*). `baseMap`:
`vt-gray`. `initialState.viewpoint` per §5.0. `map.on('error')` turns a tile failure into a self-clearing
note, never `console.error`.

### 5.6 The tray

On `sketchComplete` (§2.5 rows 1–3): debounce 250 ms → `serverCounts` and `listRows` in parallel →
`footprints` → `classify` → render. A spinner says *"Asking the CPUC server…"*; the previous figures stay
greyed until the new ones arrive (never blank). The location list shows 200 rows with `+N more` (all in the
CSV). Clicking a per-award row filters the list (§2.5 row 7); a second click releases it.

### 5.7 The five drafts

File names follow FAQ Q9 with a prefix: `DRAFT_<NN>_<Item name>_<Applicant>_<Project>.<ext>`.

- **`DRAFT_04_Project Locations_….csv`** — line 1 `# DRAFT — not a filing. Draft for CASF Application Item 4.`;
  line 2 the not-of-record line; line 3 the sources line with vintages; then the **22 Item 4a headers in
  template order**, one row per listed location in the area: `CASF_ID` (from the list), `Address` / `City` /
  `State` / `Zip5` (T7 — `City` blank when not split), `Latitude` / `Longitude` (≥ 6 decimals, T8),
  `BlockCode` (15-digit `GEOID20` of the D9 block containing the point — *derived*, said in line 3; blank when the
  point lies in no D9 block — demo 80 of 81);
  `Location_ID` from the applicant's local file or empty; every other column empty. A final `# notes` block:
  counts, the §5.3 and Item 14 lists by `CASF_ID`, rows padded or not split.
- **`DRAFT_04_Project Boundary_….kml`** — one `Placemark` with the area polygon (EPSG:4326, lon,lat), name =
  project name, `<description>` = draft label + not-of-record line + vintage.
- **`DRAFT_04_Equipment Locations_….csv`** — the 12 Item 4b headers; one row per drawn point with `Latitude` /
  `Longitude` (6 decimals); the rest blank. Header-only, with the draft lines, if no point was drawn.
- **`DRAFT_05_Median Income_….csv`** — `GEOID20` (12-digit 2020 CBG), `NAMELSAD20`, `HH_2020`,
  `MHI_Int` (or `not published`), source line *"ACS 2018–2022 5-year, CPUC republication"*.
- **`DRAFT_04_Eligibility Map_….pdf`** — the browser's print sheet (no PDF library; the map-controls ⎙ print
  tool opens the browser's print dialog directly — it has no panel of its own): map snapshot, the five
  figures with units and vintage, the per-award rows with the §5.3 copy, the Item 14 list, the area line,
  the sources and not-of-record lines; *"DRAFT — not a filing"* as corner tag, diagonal and footer on
  every page: the diagonal is `position:fixed`; the corner tag, the draft + not-of-record footer and *page N of M*
  are CSS `@page` margin boxes (`@top-right`, `@bottom-left`, `@bottom-right`), written into `<style id="print-page">`
  at print time, without margin boxes the sheet still opens *"DRAFT — not a filing."* and ends on an in-flow footer (an in-flow
  corner tag printed twice in Chrome — dropped). **Not**
  `position:fixed` with negative offsets — that printed the footer over page 2's first line (PDF looked at, TC.10).

### 5.8 Local state

The drawn area lives in the draw tool and in `?area=`; applicant / project names, equipment points and an
imported `CASF_ID → Location_ID` file live in `sessionStorage` (try/catch; the app works without it) — **except equipment points**,
which the draw tool keeps for the session only (it has no add-feature API to restore them; SHARED-HARVEST),
labelled "local — not shared" wherever shown, and leave only through the drafts.

### 5.9 Optional write-back (documented, not built)

An applicant with their own ArcGIS may push the area polygon to a layer they own with
`@strata/auth-arcgis` (`assertEsriBackend`, a short-lived referer-bound token) and `@strata/feature-arcgis`
`applyEdits`. The loop never needs it; the app ships without it.

### 5.10 Run

`node app/server.mjs` → `http://localhost:8120/`. `node app/test-pack.mjs` (live) · `node
app/test-render.mjs` (offline) · `node app/server.mjs 8120 &` then `CDP_PORT=9120 node app/drive.mjs 8120`
(browser).

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — the shipped domain module against the extract and recorded
fixtures of the §4 responses: tray for the demo area exactly 81 · 73 · 46 (26 + 20) · 0 · 35 (30 priority,
16 BEAD-flagged, 19 without) · 41 BEAD among all · 26 inside the 2025 proposed area (context, not
subtracted); a footprint total (47) never appears as an area figure; server ≠ list renders both; class 0 =
priority; swapped columns handled (every extracted latitude in 32–42); `splitAddress` on the comma and the
no-comma forms (62 of 81 unsplit); `NiCAsio` kept; 5-decimal value padded and noted; Item 4a CSV headers
equal the template's 22 in order, Item 4b's 12; first CSV line `# DRAFT — not a filing`; the not-of-record
line in every draft and in the DOM; KML parses and its ring is closed; Item 5 has 11 rows with one "not
published"; FAQ Q9 file names; every tray figure renders a unit and a vintage; no string "fundable",
"served" (as a location state), "take rate", "adoption" or "subscribers" in the tray; OpenFreeMap absent
from every URL in the spec; T12 retry then designed state.

**Live suite (`test-pack.mjs`)** — for D1, D3–D7, D9–D12: name, OID-by-type, sr and counts as §4.1 (D3 may
grow; D1 change ⇒ fail loudly so the extract is rebuilt); every bound field present (hidden `CASF_ELIG`,
`BEAD`, `Status` tested by `where`); CORS for `Origin: http://localhost:8120`; the §4.2 demo counts
(81 · 73 · 8 · 41 SAT · 0 TER) and §4.3 (26 + 20 by point test, 47 / 20 whole-award); the CSV's
`Last-Modified` equal to the extract's (else "list republished — rebuild"); the server's proposed-projects
layer still empty (if it fills, a person re-reads T11).

**Browser suite (`drive.mjs`, CDP 9120, one at a time in the sector)** — first paint with the notice and
sources line visible, footprints and served classes drawn, the tray's "no area yet" state;
`runMapControlsConformance({ tools: { search: true, draw: true, print: true }, expect: { minLayers: 10,
scale: { units: "imperial" } } })`; nothing covers the cluster or its drawer or tool panel (bounding boxes); drawer and
tray resizable by drag and arrow keys; Esc order popup → tool → drawer → legend filter → out-of-scope list → tray
selection → Draft menu; the legend filters by real click, isolates by shift-click and clears on Esc (tray unchanged); and Esc never clears the area; the app's click handler is inert while Draw is
open; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` and the authored basemap wins on mount; contrast
re-measured ≥ 4.5:1 in both modes; no request to OpenFreeMap or to `www.cpuc.ca.gov` from the browser
(T5); phone width 390 px without horizontal scroll, tray as a three-tab sheet, header folded behind *Details ▾* (header + notice ≤ 35 % of 844 px).

**Demo path (in the browser, screenshots looked at).** (1) Open → Marin west shore with the CASF-eligible dots (z 10.6 ≥ 10), served classes one step in (z ≥ 11),
the two CASF footprints, the 2025 proposed outline, legend entries with kind · publisher · vintage, notice
+ sources line. (2) Open ✎ Draw → Polygon, click the four box corners, Enter (the tool closes the ring) → the tray reads **81 · 73 ·
46 (West Marin T-17929 26, Nicasio T-17523 20) · 0 · 35 (30 priority, 16 BEAD-flagged)**, *server 81 =
list 81*; click the West Marin row → 26 rows, footprint outline thickens; click it again → released.
(3) Draft ▾ → all five files; open each: draft line, not-of-record line, template headers, 81 location
rows, closed KML ring, 11 income rows; print sheet saved to `shots/demo-3-draft.pdf` with the watermark.

**Sector checks.** No polling timer (grep `setInterval`); no adoption / provider-identify / H3 / ASR URL
anywhere; every count says locations or blocks; nothing summed across the two; "fundable" appears nowhere;
every capped list says `+N more`.

### 6.1 Handback — stage 3c-4 (TC.10, 2026-10-29)

**Run.** `cd app` · `node test-pack.mjs` (live) · `node test-render.mjs` (offline) · `node server.mjs 8120` then
`CDP_PORT=9120 node drive.mjs 8120` (browser) · from `strata/`: `node packages/map-controls/scripts/check-drift.mjs
<path to this app's app/ folder>`.

**Counts (all re-run 2026-10-29).** live **789 / 0** · offline **787 / 0** · browser **257 / 0** (map-controls
conformance **25 / 0** included, `tools: search · draw · print`, `scale: { units: "imperial" }`) · check-drift **OK
1.0.4, 40 files**. Below the 300–580 bar? No — 1,833 assertions across the three.

**Demo path (shots/, looked at).** `demo-1-orient.png` — Marin west shore at z 10.6 **with the CASF-eligible dots**
(358 in view), both box awards, the 2025 proposed outline; `demo-2-the-number.png` — drawn by four real clicks +
Enter → **81 · 73 · 46 (West Marin T-17929 26 + Nicasio T-17523 20) · 0 · 35 (30 priority, 16 BEAD-flagged)**, server
81 = list 81; `demo-3-draft.pdf` — 2 pages, watermark + corner tag + footer on both, figures, §5.3 rows, Item 14
list, area line (180.9 sq mi), sources table. Also `basemap-gallery.png`, `legend-isolated.png`, `phone-figures.png`,
`phone-details-open.png`, `dark.png`.

**Gate walk (app-design §7, by hand per the C-4 ruling).** Purpose answered on the first screen ✓ · silhouette =
ALLOCATION `select-export` (tray left, one map, Draft ▾) ✓ · 12 connections fire, signature loop draw → tray →
drafts end to end ✓ · every layer id and field verified live (§4.1, live suite) ✓ · phone 390 px: no sideways
scroll, three-tab sheet ✓ · tray (320–560) and drawer (260–520) resize by drag and keys ✓ · standard cluster, one
drawer at a time, only search · draw · print + imperial scale; the gallery ticks `vt-gray` ✓ · **legend filters,
isolates on shift-click, clears on Esc — FAILED (the legend only listed classes); fixed in TC.10** ✓ · location row
adopts on click, releases on a second click; award row likewise ✓ · one accent, semantic class colours ✓ · keyless
basemap, first paint not blocked ✓ · no write path (write-back documented only, §5.9) ✓ · vanilla house pattern,
no registry widget needed ✓ · **opens on its signature — FAILED at TC.09 (no dots at z 10.6); fixed (locations
z ≥ 10), confirmed by screenshot** ✓ · contrast ≥ 4.5:1 measured both modes (worst 5.62) ✓ · nothing synthesized;
caps say `+N more` ✓.

**New #1 checks (runbook 3c).** The build read no private file but `data_sources_ca.md` (runtime grep clean:
no private paths, no OpenFreeMap, no `setInterval`) ✓ · silhouette matches `ALLOCATION.md` ✓ · first screen answers the
purpose sentence ✓. The 3b prompt needs no change for N2; the lessons go to N2 as patterns: confirm the opening
view by screenshot, legend filter from day one, fold the phone header, print chrome in `@page` margin boxes.

**Fixed in TC.10.** Locations drawn at z ≥ 10 (opening view had no dots) · no tile request before the list index
lands (empty ocean tiles 404'd) · legend filter / isolate / Esc · phone header folds behind *Details ▾* (was ~55 %
of the screen, now ~32 %) · phone attribution starts collapsed (it covered the scale bar) · print footer and
corner tag moved to `@page` margin boxes + *page N of M* (the fixed footer printed over page 2's first line) ·
recipe corrected (§2.1 area ~181 sq mi, §2.4/§6 imperial conformance, §2.6 BlockCode blank 80/81 and Item 14 N =
Item 14 + BEAD-among-clear, equipment points not session-kept, T4 32–42.01, T12 download retry, §4.5 "15" is a
string length, §5.7 print tool has no panel, Draw = four corners + Enter, CDP 9120).

**Honest limits.** Counts are the CPUC's EOY 2024 eligibility (list file 27 Aug 2026); the app attests nothing
(Item 6 is the applicant's). §5.3's three-year bar runs from start of service, which no layer publishes — flagged,
never ruled. FFA / BEAD / ReConnect rules not read — disabled. Equipment points live only in the draw tool for the
session. `Location_ID` only from the applicant's own Fabric file. Blocks are context (158 served at the drawn box's
edge vs 159 by the §4.2 box — a block straddling the edge), never summed with locations.

**Unverified.** The PDF was looked at as rendered by headless Chrome's `printToPDF`; another browser's print dialog
(Firefox has no margin boxes) falls back to the sheet's opening draft line and its in-flow footer, not run. One CPUC gateway answer without
CORS (Grants/5) was seen once in the browser and forgiven as a network blip on the data host only; the live suite
proves CORS on every successful response.

### 6.2 Close fixes (TC.25, 2026-11-11)

- The footprint-failure state above (§2.6) — before it, a failed footprint load read "no CASF award touches
  this area · 0 inside · 81 clear".
- The header `DEADLINE` reads "CASF Infrastructure 2026 window closed 2 Nov 2026 (CPUC letter, 21 Sep 2026) —
  check the CPUC for the next window".
- Re-run: offline **795 / 0** (+8: withheld state, one-layer failure, past-tense deadline) · live **785 / 0**
  (the two template HEAD checks became one "removed after the window closed" check each, §4.7) · browser
  **257 / 0** incl. conformance 25 / 0 · `check-drift` OK 1.0.4. Header looked at in `shots/dark.png`.
- Known limit, not fixed (ruling 2026-11-11): MapLibre GL 4.7.1 loads from `unpkg.com` — a CDN outage means
  no map. The withheld state is covered offline only; the browser suite does not force a footprint failure.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **New trap — a footprint's total is not an area count** (T6): counts for a polygon that reaches outside
  the drawn area overstate the overlap (47 vs 26 here). Test points in the area against each footprint.
- **New trap — published address strings may have no separators** (T7) — split only the tail you can
  prove; never guess the city.
- **New trap — two templates of one programme disagree on a value rule** (T15) — check both.
- **New trap — a geodatabase zip can fail to extract on Windows** (path > 260 chars) — read via `/vsizip/`
  (T10).
- **New trap — a self-hosted ArcGIS Server on a VM can refuse connections for seconds** (T12) — one retry,
  then a designed state.
- **Library gap — the map-controls Draw tool has no change callback.** An app must watch `sourcedata` on
  `smc-draw` and read `controls.tools.toGeoJSON()`; an `onDrawChange(featureCollection)` option (and a
  `sketchComplete` emit for the bus) would close it. Reported, not fixed here.
- Re-confirmed: hidden class fields (T2), withheld geometry (T3), swapped CSV columns (T4), trailing CR LF
  (T9).

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| CPUC CASF Infrastructure Eligibility v2 (D1) | `.private/data_sources/data_sources_ca.md` § [telecom] CPUC broadband server — CASF Infrastructure Eligibility v2 |
| CPUC CASF eligible locations CSV, 27 Aug 2026 (D2) | `data_sources_ca.md` § [telecom] CPUC broadband downloads — CASF eligible locations (CSV) |
| CPUC Broadband Grants — CASF last-mile, hybrid, middle-mile, FFA awarded (D3–D6) | `data_sources_ca.md` § [telecom] CPUC broadband server — Broadband Grants |
| CPUC RDOF Phase I winners (D7) | `data_sources_ca.md` § [telecom] CPUC broadband server — RDOF Phase I |
| CASF 2025 proposed project areas (D8) | `data_sources_ca.md` § [telecom] CPUC broadband downloads — CASF 2025 proposed project areas |
| CPUC Fixed Consumer Served Status (D9) | `data_sources_ca.md` § [telecom] CPUC broadband server — Served Status |
| CPUC Median Household Income (D10) · Political Boundaries (D11) · Community Anchor Institutions (D12) | `data_sources_ca.md` § [telecom] CPUC broadband server |
| CASF Item 4a template + data dictionary, Item 4b template (R1, R2) | `data_sources_ca.md` § [telecom] programme documents — CASF application templates |

Standards read (§1): D.22-11-023 Attachment 1 (CASF Broadband Infrastructure Grant Account — §5.3, §8.4,
§8.5, §8.6, §8.14) · the CASF Application FAQ (Q6–Q25) · the Item 4a data dictionary (rev. 3 Sep 2025) ·
the CPUC CASF programme page (2026 deadline 2 Nov 2026 — closed; the app header says so since TC.25).
