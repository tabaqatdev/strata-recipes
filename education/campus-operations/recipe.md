# Recipe — Campus / Estate Operations (Education)

> **State: 3c COMPLETE — 2026-11-17 (ED.22, 3c-4 finish).** Recipe §1 2026-11-17 (ED.17) · §2–§8 2026-11-17 (ED.18);
> build 3c-1 (map & data, ED.19) · 3c-2 (panels & live, ED.20) · 3c-3 (browser suite, ED.21) · **3c-4 (finish, ED.22)** all
> done 2026-11-17. **Final counts (after the last change):** offline `test-render.mjs` **682 passed, 0 failed** · live
> `test-rack.mjs` **104/104** (no drift) · browser `drive.mjs` **381 passed, 0 failed** (map-controls conformance **25/0**) ·
> `check-drift.mjs` **OK 1.0.4**. §3/§4 carry literal probe output (2026-11-17, Origin `http://localhost:8196`). This is
> **v2**, a rebuild: v1 (a single-file app on a community-college rulebook, 2026-07-30) is frozen in this
> folder's archive and is never read by a build. Market US-California · English only · read-only · house
> vanilla pattern · ports 8196–8198. **Self-contained:** builds with `strata/`, `recipes/`, `WebMaps/`,
> `.claude/` and `.private/data_sources/data_sources_*.md` only.

**Template:** `open-design` — **"standards-rack"**: a rail of rungs, one per published or adopted line,
each drawn identically (label · citation · value · bar · a fixed line marker · a signed distance), beside
one campus map, with a derivation card that prints the arithmetic with this campus's own numbers.

**Published brief** (category "Education"): "Buildings, assets, space and safety across an institutional
estate" — *buildings and space* = the rack against a named rulebook; *assets* = facility condition (FCI);
*safety* = the Clery geography buckets, suggested, never a determination.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For one campus estate: which buildings and room types sit over or under the lines the campus is
> measured against — capacity against load under a named rulebook (a public-peer benchmark, or the
> institution's own adopted targets), facility condition against its threshold, and the Clery geography
> buckets — with the arithmetic printed?**

Three things are kept apart on every screen:
1. **The rulebook in force** — named, with its version: the California community-college standard shown as
   a **public-peer benchmark, not binding on this campus**, or **the institution's own adopted targets**,
   loaded from a local file and labelled as theirs (never written by this app).
2. **The institution's own extract** — rooms, stations, scheduled hours, condition — loaded locally, its
   term and date on every figure. The demo extract is generated and stamped **SYNTHETIC-DEMO**.
3. **Public geometry** — the campus polygon (a public campus database) and building footprints (a public
   open map), with their vintages. Footprint area is never turned into assignable square feet.

The protagonist is the **rack**: the user picks a rung, the map repaints the buildings that move it, and
the derivation card prints the formula with this campus's numbers in it.

### 1.1 The decision it drives, and who makes it

- **Decision:** what goes into the capital plan and the deferred-maintenance ask, what the space committee
  reallocates at its annual review, and which properties go on the Clery geography list before the
  **October 1** Annual Security Report.
- **Who decides:** at a **private university**, the vice-president for operations and the **AVP Facilities**
  with the **space committee**. Their **user** is the space-planning analyst, who is asked "are we short of
  lecture space or just scheduling it badly — and show me the working". Second: a **private multi-campus
  K-12 group's** facilities director. Third, as before: a California community-college district (for them
  the benchmark *is* binding).
- **Partners, not buyers:** space-study consultancies and condition-benchmarking firms. They run the
  one-off study and own the condition data; this app is the standing view their numbers land in.
- **Cadence:** each term (a new schedule extract), each year (the space committee's review, the inventory
  survey, the October 1 Clery list), and ad hoc before a capital request.
- **Market:** US-California. Demo campus: a **private university campus in San Diego** (public campus database, layer 4, OBJECTID 113) — a real public campus polygon
  (193.527 acres, IPEDS 122436) and 126 real public building footprints; the interior is generated. The
  market is where the data is verifiable, not necessarily where the buyer is.
- **Not answered here:** where a new school should go (the siting sibling) and which districts gain or lose
  pupils (the enrolment sibling) — §1.1 below.

### 1.2 How the market does this today — benchmarks read 2026-11-17

21 pages were opened and read on 2026-11-17 (a sub-agent, WebFetch). I re-opened two myself and both
matched: the Title 5 §57028 page (repealed) and the community colleges' 2024 Space Utilization Report
(row values below). The claims are each publisher's own.

These pages refused and are not cited as read: a space-management vendor's own product page (404), a
private university's space-survey page (fetch error), a campus police Clery-map page (403), a
Clery-software page (404), a scheduling vendor's form page (404), a professional body's
condition-index page (404).

| Kind of product | What the pages show (quoted) | Named rulebook + arithmetic? | Map? | Institution's own targets? |
|---|---|---|---|---|
| Indoor GIS (the incumbent on ArcGIS) | "Comprehensive indoor mapping software for space and building management" | no | yes, indoor | not stated |
| Campus IWMS / CAFM (four products) | "Accurately measure space and track utilization across your campus" · "Benchmark spaces" · "room use, real time occupancy and utilization in a single place" · space surveys "Interactive Floorplans" | no — "established standards", unnamed | floor plans | no |
| Scheduling and room-use analytics (three) | "Maximize space utilization with data-driven planning" · "clear, visual insight into how academic and event spaces are used" · "AI-driven algorithms, rules and preferences" | no | no | scheduling rules only |
| Occupancy sensors | "real-time occupancy data" | no | no | no |
| Campus wayfinding maps | "Connect maps, events, and spaces in one unified platform" | no | yes | no |
| Condition benchmarking | annual state-of-facilities report and peer database | no band on the page | no | no |
| The community colleges' inventory of record | "a database of over 90 million square feet of California Community College facilities"; a district explains its "capacity/load ratio … according to Title 5/Chancellors Office standards … measured separately for lecture, lab, office, library and AV/TV space" | **yes — Title 5 only, in tables** | building maps elsewhere | **no** — one rulebook, community colleges only |
| Space-study consultancy | "the proportion of hours a classroom is scheduled during the typical weekly scheduling window"; an "interactive space utilization dashboard" | ratio yes, target per engagement | heat maps | per study |
| A private university's space office (×2) | "Conducts an annual space utilization survey" · "Each room must be assigned a Room Type Code" (FICM-shaped) | no | floor plans | internal |
| The demo campus's own space study (2026) | four recommendations, the first two "Establish a Regular Space Data Review Process" and "Implement Formal Space Use Guidelines and Protocols"; the final report is "available for viewing by the [university] community" only | — | — | **asks for them** |
| Clery mapping (a records-system add-on; a university's public map) | "integration with Esri mapping makes it easy to automatically identify Clery locations" · "Green: On-Campus … Red: Public Property … Purple: Noncampus Property" | n/a | yes | n/a — no space, no condition |

**Finding.** Each product owns one column. None prints **capacity against load under a named rulebook,
with the arithmetic, on a map**; the only rulebook check (the community colleges' own system) is one
rulebook, in tables, for public colleges. **None switches between a public benchmark and the institution's
own targets.** None puts **space, condition and the Clery buckets on the same estate map** — Clery mapping
is a separate tool. The demo campus's own study asks for exactly the two things the rack does: a regular
data review, and formal guidelines — which is the "own targets" file.

### 1.3 The standards it answers — read 2026-11-17

- **5 CCR §57020 (current) — the only live section.** "The Board of Governors hereby adopts and
  incorporates by reference" its *Policy on Utilization and Space Standards*. **§§57021, 57022, 57027,
  57028, 57029, 57030, 57031 and 57032 are repealed:** "Repealer filed 10-1-2010 by Board of Governors of
  California Community Colleges with Secretary of State; operative 10-31-2010 … (Register 2010, No. 41)"
  (re-opened by me for §57028). §§57023–57025 carry the same 2010 repealer and §57026 was repealed in
  1974 (checked at Step 3b, §4.2). **The old section numbers now exist only as labels inside the
  policy.** The app cites "5 CCR §57020, incorporating the BOG Policy (2020 rev.) — table formerly
  §57028", never "§57028" as law. *(v1 cited the repealed sections as live — corrected here.)*
- **BOG Policy on Utilization and Space Standards, 2020 revision** (Chancellor's Office PDF):
  - classroom use "not less than 48 hours per 70-hour week for a campus of less than 140,000 weekly
    student contact hours … and not less than 53 hours" at or above it; occupancy "not less than 66
    percent"; "20 square feet per student station" → **63.1** (< 140,000 WSCH) or **57.2** ASF per 100 WSCH;
  - laboratory "not less than 27.5 hours" at "not less than 85 percent"; a 33-row table by TOP code (e.g.
    Biological Sciences 235 ASF per 100 WSCH, 55 per station);
  - office "175 assignable square feet for each full-time equivalent instructional staff member" (200 in a
    small district); library stack/staff/reader formulas, initial total 3,795 ASF; AV initial 3,500 ASF;
  - the formula `ASF/STN ÷ (Hrs/Wk × STN Occ) × 100 = ASF per 100 WSCH` with both worked examples;
  - "increases Office Room Type standards by 25 percent and increases Lecture Room Type standards by 33
    percent" — **the vintage moves the line**;
  - caveat: the PDF says the Board "will adopt" it in September 2020 and does not record the vote. The app
    labels it "BOG Policy, 2020 revision (as published by the Chancellor's Office)".
- **The 2024 Space Utilization Report** (re-opened by me): "compares it to the space standards articulated in
  Title 5, California Code of Regulations, section 57020. Percentages greater than 100 exceed the
  utilization standards"; based on "the 2022 space inventory as certified in the 2023-24 planning year".
  Classroom rows read: **West Hills College Coalinga 13 rooms · 572 stations · 6,435 WSCH · 11 · 31.45 %**
  (the lowest), **Folsom Lake College 27 · 1,483 · 98,729 · 67 · 191.54 %** (the highest), Feather River
  45.74 %, Cerro Coso 168.67 %; **systemwide classrooms 97.98 %, laboratories 86.89 %**. The arithmetic
  reproduces: % = WSCH per station **rounded to a whole number** ÷ 34.98 (53 × 0.66) for classrooms, ÷
  23.375 (27.5 × 0.85) for labs — 67 ÷ 34.98 = 191.54 %, though 98,729 ÷ 1,483 = 66.57 would give
  190.3 %. The report uses 34.98 even for colleges below 140,000 WSCH. *(The 45.74–168.67 % "range" in
  the old brief was two rows, not the range — corrected.)*
- **NCES FICM, 2006 edition** (NCES 2006-160; no newer edition named): room-use families 100 Classroom ·
  200 Laboratory · 300 Office · 400 Study · 500 Special Use · 600 General Use · 700 Support · 800 Health
  Care · 900 Residential · 000 Unclassified, plus non-assignable WWW/XXX/YYY/ZZZ. "Gross Area is the sum of
  all areas on all floors of a building included within the outside faces of its exterior walls"; net
  assignable area is "the sum of all areas on all floors of a building assigned to, or available for
  assignment to, an occupant or specific use". **A footprint is neither** — it is one floor's outline.
- **Clery — 34 CFR 668.46, 668.41(e), 668.1** (read on a mirror; the federal register host blocked):
  Clery geography = campus ("any building or property owned or controlled by an institution within the
  same reasonably contiguous geographic area"), noncampus, and "public property, including thoroughfares,
  streets, sidewalks, and parking facilities … within the campus, or immediately adjacent to and
  accessible from the campus"; statistics by "On campus", the on-campus student-housing subset, "noncampus"
  and "public property" — **four buckets**; "By October 1 of each year" the ASR is distributed; the rules
  bind any institution in a **Title IV** program, public or private nonprofit (34 CFR 600.4). **This is the
  rule that binds the private buyer.**
- **Facility Condition Index** — "FCI = Deferred Maintenance ($) divided by Current Replacement Value ($)"
  (a professional facilities journal, 2018). The bands good < 0.05 · fair 0.05–0.10 · poor > 0.10 come from
  a 1991 business-officers' publication, quoted second-hand — the app labels them "conventional bands
  (1991)", not a regulation.

### 1.4 Honest scope

- **Not of record.** "**Screening only — not a FUSION capacity/load or five-year-plan submission, not an
  IPEDS report, not a Clery Annual Security Report determination, not an accreditation finding.**" On
  screen and in every export.
- **Not binding on a private campus.** The Title 5 rulebook is a **public-peer benchmark** for a private
  institution and says so on the rail. The "own targets" rulebook is the institution's file, loaded
  locally, labelled "your adopted targets — loaded <date>"; the app never invents a target.
- **Footprint ≠ space.** The demo campus's 126 public footprints sum to **1,296,682 sq ft of outline**
  (OpenStreetMap, 2026-11-17); only **14** carry a storey count. No code path turns a footprint into gross
  or assignable square feet. Assignable area comes only from the institution's inventory, or the rung
  renders **grey — "no inventory loaded"** (v1's rule, kept).
- **Scheduled ≠ occupied.** Room-use rungs read **scheduled** hours from a term extract and say so. No
  live occupancy, no sensors.
- **Not a Clery determination.** The four buckets are **suggested** from the public campus polygon and
  building tags (e.g. 18 residential or apartment footprints inside the demo polygon → "on-campus student
  housing — suggested"); the Clery officer confirms every row locally. The public-property band is a
  **buffer**, and says so.
- **Read-only (the write rule).** Rulebook pick, targets file, interior extract and Clery confirmations are
  **local — not shared**. Exports: the **space-committee exhibit PDF**, a **rung/ledger CSV** and a **Clery
  property CSV** (bucket = suggested | confirmed locally). An optional write-back of building status to the
  institution's own ArcGIS is documented, never in the loop. **The pick survives the write rule.**
- **SR-3.** No student rows: the schedule extract carries section, room and hours only; instructor names
  are stripped at load.
- **Demo data.** Rooms, stations, schedules and condition are **SYNTHETIC-DEMO**, generated over the real
  footprint list, stamped on screen and in every export; real figures (polygon, footprints, the peer
  report) are never mixed into a synthetic figure.
- **No live feeds.** Annual registers and a build-time footprint extract; EM-1…3 are not adopted.
- **English only.** A second-language audience is an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Under the community-college benchmark, this campus's lecture space reads 198.6 % of the line — a
> surplus, on a line that assumes 48 scheduled hours a week where this campus schedules 28.7; under its
> own adopted targets it reads 101.9 %. Take Maher Hall off line and lecture capacity falls to 84.5 % of
> the targets (164.8 % of the benchmark) with load unchanged — the derivation card prints
> `ASF ÷ (ASF per 100 WSCH × WSCH ÷ 100)` with this campus's numbers (136,369 ÷ (63.13 × 108,774 ÷ 100)).
> And the peer view says where that sits: on the 2024 report's own arithmetic this campus's classrooms
> read 54.32 % — inside its 31.45 %–191.54 % range, below systemwide 97.98 %."**

The campus figures are **SYNTHETIC-DEMO** (seeded generator, seed 20261117, measured literally in §4.3);
the peer figures are real and dated. What only this app says: **the same square feet against two
named rulebooks side by side, the arithmetic printed, and the counterfactual "capacity removed, load
kept"** — no benchmark read does any of the three.

### 1.6 The rebuild — what v1 got right, what it got wrong, what changes

**Right (kept):** the question; the rack silhouette (one motif per line); the derivation card ("show your
work"); the six corrections v1's own build found — capacity removed / load kept, grey not zero on an
empty inventory, no ASF from a footprint, the term scopes the load, the property-book map hydrates when it
becomes visible, the campus fill reads when empty; the SYNTHETIC-DEMO stamp (banner, renamed export,
print rule); Clery buckets as *suggested*; the glossary of every abbreviation.

**Wrong (fixed):** cited **repealed** Title 5 sections as live law; the "45.74–168.67 %" range; an
OpenFreeMap default basemap and a CARTO pair (deny-listed / non-commercial); a Python server on a port
outside the sector's range; one 162 KB file with no browser suite or controls conformance; a public
community-college buyer with Title 5 as the **only** rulebook; Clery as the second page; a public demo
campus.

**Changes for the private buyer:** a **rulebook switch** (peer benchmark · your adopted targets); **FICM
room-use codes** as the classification (TOP codes only under the benchmark's lab table); **the Clery book
comes first**; the San Diego demo campus on public footprints; the house vanilla pattern with three suites, the
vendored standard map controls and a catalog basemap chosen by screenshot.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The category's siting app** owns *place outside a campus*: straight-line rings around candidate sites,
children against competing seats by school class, in inset cards. **No ring, no inset, no candidate site
and no population figure here.** This app never leaves one institution's estate.

**The category's enrolment app** owns *time*: a census-day bar stepping school years, district
enrolment beside a published county projection. **No time bar, no school-year playback, no district or
county layer here.** A term is a filter on the extract, not a timeline.

**A real-estate facilities app** (dropped on the ground that space, schedule and condition could not be
joined at a common grain) and **a weekly occupancy heat grid** are both out: **no week-by-hour grid, no
sensor occupancy**. The rack joins at the room-type grain only, against a named line.

**IWMS, scheduling and indoor-map products** keep the floor plans, work orders, bookings and inventory of
record. **No floor-plan editing, no booking, no work order, no unit/level model, no routing** — the app
reads their exports.

**A campus-safety or Clery records tool** keeps incidents. **No incident is shown or counted here**; the
Clery book is geography only, suggested, confirmed by the institution's officer.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it and no write is needed. The study **reshapes
five details** for Step 3b:
1. **cite §57020 only** — every rung's citation becomes "§57020 → BOG Policy 2020 (formerly §570NN)"; check
   §§57023–57026;
2. **the rulebook switch** — peer benchmark (with the 2024 peer report as a reference card: 31.45 %–191.54 %,
   systemwide 97.98 % / 86.89 %, its whole-number rounding stated) · your adopted targets (local file);
3. **FICM codes** on the inventory; the benchmark maps FICM 100/200/300/400/500 families to its room types;
4. **Clery book first**, buckets suggested from the polygon + footprint tags, a buffer for public property;
5. **the San Diego private campus (OBJECTID 113) as demo campus** — 126 footprints, 1,296,682 sq ft of outline, 14 with storeys; the interior
   SYNTHETIC-DEMO, seeded, measured literally in §4.

Confirmed at Step 3b: §§57023–57025 repealed 2010, §57026 repealed 1974 (§4.2); the demo is on the 48-hour
line (WSCH 120,334); FCI bands labelled "conventional bands (1991)"; the own-targets file shape and its
empty state (§2.3).

---

## 2. UI design spec

`Template: open-design` — **"standards-rack"**. Silhouette family: **rail + derivation console**. A rail of
rungs on the left, one campus map, a derivation card and a movers list under the map, and a ledger of
buildings and rooms below. **Dark by default** ("operations console"), because the space analyst lives in
it all term; every export and `@media print` renders **light**.

**The signature loop.**
1. **Pick the rulebook** at the top of the rail: *Peer benchmark — California Community Colleges* or *Your
   adopted targets* (a local file). Every rung, the map and the card recompute and re-cite.
2. **Pick a book** — **Clery** (first) · Space · Utilization · Condition — and **a rung** inside it.
3. The **map repaints** the buildings that move that rung; the **ledger narrows** to them; the **derivation
   card prints the formula with this campus's numbers** substituted, line by line.
4. **Click a mover** (list or map) → the map zooms to it and flashes it. **"Take off line"** on its card
   runs the counterfactual: **its capacity is removed, its load is kept**, and the rung moves, labelled
   *computed*.
5. **Clery book**: four buckets — on campus · on-campus student housing (subset) · noncampus · public
   property — each row *suggested*, with its basis; the Clery officer marks a row **confirmed locally**.
6. **Export ▾** → the space-committee exhibit (PDF), the rung/ledger CSV, the Clery property CSV.

**The three demo moments this must make possible** (measured in §4.3, all interior figures SYNTHETIC-DEMO):
1. *Orient* — `/?demo=1` opens on the **Clery book**: the San Diego private campus (CSCD layer 4 OBJECTID
   113, IPEDS 122436) — 193.527 acres, 126 public footprints, **126 on campus · 18 student housing
   suggested from tags (+1 from the inventory's FICM 900 rooms) · noncampus 0 · public-property band 50 ft
   ≈ 27.5 acres**, every row "suggested"; the SYNTHETIC-DEMO banner is up.
2. *The number* — Space book, Lecture rung. **Peer benchmark: 198.6 % of the line** (capacity 136,369 ASF ÷
   load 68,670 ASF at 63.1 ASF per 100 WSCH, the 48-hour line because the term's WSCH is 120,334 <
   140,000). Switch to **your adopted targets: 101.9 %** (123.1 ASF per 100 WSCH). Click **Maher Hall** →
   *Take off line* → **84.5 %** of the targets (164.8 % of the benchmark), load unchanged. The peer card
   says where the campus sits on the 2024 report's own arithmetic: classrooms **54.32 %** (19 WSCH per
   station ÷ 34.98), inside 31.45 %–191.54 %, below systemwide 97.98 %.
3. *The export* — "Space-committee exhibit — screening only — SYNTHETIC-DEMO", the rulebook and its
   version on every page, the derivation printed, the not-of-record line in every footer.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. Everything the user builds in it — a shortlist, an
> account list, a rulebook pick, an interior extract, notes — lives in the browser, is labelled "local — not
> shared", and leaves only as an export the customer's own system ingests. Customer rows are never sent to
> any third-party service: no geocoder, tile host or API receives them. Demo lists are real public records
> labelled "stand-in", or generated rows labelled "SYNTHETIC-DEMO" placed only on real public geometry. No
> child or student is ever shown: every count is an aggregate a publisher released, and a cell the publisher
> suppressed stays suppressed — never filled, never back-computed, never shown as zero. Every count names its
> school year and census day, every population figure its survey span or projection series, and a ratio of
> two vintages says so. A catchment is a method, named with its parameters, never a boundary. A trend this
> app computes is labelled as computed and never blended with a publisher's projection. Public, charter,
> private and early-learning schools are counted apart. Every truncation says "+N more", every distance is
> straight-line unless a routing engine is named. Every screen and export carries a "Screening only — not of
> record" line naming the instrument it is not. Every map carries the standard map controls — the fixed
> top-right cluster and the full keyless basemap gallery — untouched. California data, English only.

**Write rule.** No shared write path. The rulebook pick, the targets file, the interior extract, the
building crosswalk and the Clery confirmations are **local — not shared** (page + `localStorage`). They
leave only as the three exports. An optional write-back of buildings with rung status to the
**institution's own** authenticated ArcGIS is documented in §5.9 and never needed by the loop. No booking,
work order, room edit or Clery determination is ever written.

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **SR-1 term, assessment date, rulebook version, vintages** | Header line 2: *"Rulebook: <name, version> · extract FA2026 loaded <date> · FCA assessed 2026-06-30 · campus polygon CSCD 2025 (edited 2025-12-16) · footprints OpenStreetMap 2026-11-17 · Clery calendar year 2026"*. Every rung shows the term it reads; the FCI rung the assessment date; the peer card "2022 space inventory, 2024 report". A ratio across two vintages (this campus's FA2026 against the 2024 report) carries **"different years — not a like-for-like comparison"** | `term`, `fca_assessed`, `rulebook`, `rulebook_version`, `extract_loaded`, `polygon_vintage`, `footprint_osm_base` columns on every CSV row; the exhibit prints them in its header block |
| **SR-2 not of record** | Footer, always visible: *"Screening only — not a FUSION capacity/load or five-year-plan submission, not an IPEDS report, not a Clery Annual Security Report determination, not an accreditation finding."* | Exhibit footer on every page; CSV first line `# not_of_record: <sentence>` |
| **SR-3 no student shown** | No student rows exist in any input. The schedule extract carries section, room, term, weekly hours and an enrolled **count** only; any column whose header matches `name|instructor|faculty|student|email|id_number` is **stripped at load** and the user is told which (designed state, §2.7). No section-level table: the ledger is per room and per building | No section rows exported; room rows carry hours and WSCH only |
| **SR-4 the institution's rows stay inside** | Rooms, schedule, FCA, campus inputs, targets and crosswalk load from local files, parsed in the browser. **No runtime service read at all** (§3): no request can carry a row. Chip *"local — not shared"* on the rail header, the ledger and the Clery book | `extract` column = `local` / `SYNTHETIC-DEMO`; exports generated in the browser |
| **SR-5 a buffer is a method** | The public-property band is drawn **dashed**, labelled *"public property — a 50 ft buffer of the campus polygon, not a right-of-way analysis"*; its width is a control (0–500 ft, 10 ft steps); its acreage reads "≈ perimeter × width" | Clery CSV row `public property` carries `method = buffer`, `width_ft`, `basis` |
| **SR-6 computed ≠ published** | The rulebook's lines are *published* (the policy, the institution's adopted file); every capacity, load, ratio, distance and FCI is *computed by this app*; the counterfactual carries a plum **"computed — capacity removed, load kept"** chip and never replaces the base value (both shown) | `source_kind` (`published` / `computed`) and `scenario` (`base` / `<building> off line`) per row |
| **SR-7 classes counted apart** | n/a — one institution. Room-use families stay apart (lecture · lab · office · library · AV · research · other); research labs (FICM 250/255) have **no benchmark line** and are never pooled into the teaching-lab rung | `ficm_family` per ledger row |
| **SR-8 standards** | About names: 5 CCR §57020 and the BOG Policy on Utilization and Space Standards (2020 revision, as published), the CCC 2024 Space Utilization Report, NCES FICM 2006, the FCI definition and its conventional bands (1991), 34 CFR 668.46 / 668.41(e) / 668.1, IPEDS (UNITID as the join key; not a report), FUSION (as what it is **not**), ADA (not assessed here) | A "Standards named" block on the exhibit's last page |

**Banned words** (asserted absent from rendered text and the PDF text layer): *compliant*, *non-compliant*,
*violation*, *Clery determination* (except inside the not-of-record line), *certified*, *required by law*
(for any BOG figure on a private campus), *occupancy* for scheduled hours (the rung says "scheduled station
occupancy"), *recommended*, *optimal*.

**Sibling devices this design must not use (prose).**
- The category's **siting app** owns straight-line rings around candidate sites, inset maps and a site
  memo. Here: no ring, no inset, no candidate site, no population figure. The only buffer is the Clery
  public-property band, drawn as a band on the campus edge.
- The category's **enrolment app** owns a census-day time bar and district series. Here: no time bar, no
  playback; the term is a picker on the extract.
- A **real-estate facilities app** (dropped) and a **weekly occupancy heat grid** own week-by-hour grids and
  sensor occupancy. Here: neither; room use is scheduled hours from the term extract.
- **Indoor-map and IWMS products** own floor plans, levels, bookings and work orders. Here: none; the
  building is the finest geometry and the room is a ledger row.

### 2.1 The skeleton

**Desktop (≥ 1200 px).** Written out; the build follows it. **One map.** v1 carried a second map on its
property page; it is dropped — two maps doubled the standard controls, the second map's hidden canvas was
v1's worst bug (it painted empty until a resize), and the Clery book is one more reading of the same
estate, so it repaints the one map instead.

```
┌ HEADER ──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Campus / Estate Operations · campus [San Diego private campus ▾] · term [FA2026 ▾]                                │
│ [Load extract…] [Load targets…] [Export ▾] [About] [◐]                                                           │
│ Rulebook: Peer benchmark — BOG Policy 2020 (as published) · extract FA2026 loaded 2026-11-17 · FCA 2026-06-30 ·   │
│ CSCD 2025 · OSM 2026-11-17 · Clery calendar year 2026 · local — not shared                                       │
│ ▌SYNTHETIC-DEMO — generated rooms, schedule and condition on real public footprints; not this campus's data      │
├ RAIL (left, opens 400, 320–560, grip) ─────┬ MAP ─────────────────────────────────────────────── [cluster ▸] ───┤
│ RULEBOOK                                   │ campus polygon (CSCD 2025) · footprints (OSM) coloured by the rung: │
│ (•) Peer benchmark — California Community  │   Space: share of the rung's ASF held · Utilization: room use vs    │
│     Colleges: 5 CCR §57020 → BOG Policy    │   line · Condition: FCI band · Clery: suggested bucket             │
│     2020 (as published) — not binding on   │ footprint only (no rooms in the extract): outline, no fill          │
│     this campus                            │ Take-off-line building: dashed plum outline                          │
│ ( ) Your adopted targets — no file loaded  │ public-property band: dashed, "a buffer, not right-of-way"           │
│ [Clery] [Space] [Utilization] [Condition]  │                                             ┌ LEGEND ┐               │
│ ── Lecture capacity / load ─────────────── │                                             └────────┘               │
│ §57020 → BOG 2020 (formerly §57021/25/27/32)│ CSCD note: schools maintain a closed campus policy (bottom-left)    │
│ 198.6 %  ███████████████████▏│  +98.6 pts  │                                                    [scale, ft/mi]   │
│ ── Laboratory capacity / load ──────────── ├ DERIVATION CARD (resizable) ──────────┬ MOVERS ──────────────────────┤
│ 197.3 %  ███████████████████▏│  +97.3 pts  │ Lecture · peer benchmark · FA2026     │ lecture ASF held (computed)  │
│ ── Office · Library · AV ─────────────────  │ load = 63.13 × 108,774 ÷ 100 = 68,670 │ Maher Hall 23,216 [off line] │
│ PEER CARD 2024 report (2022 inventory):    │ cap  = Σ ASF FICM 110+115 = 136,369   │ Knauss … 22,772              │
│ 31.45 % … 97.98 % … 191.54 %  ◆ 54.32 %    │ 136,369 ÷ 68,670 = 198.6 %            │ … (+6 more)                  │
├────────────────────────────────────────────┴───────────────────────────────────────┴──────────────────────────────┤
│ LEDGER  buildings ▸ rooms · scoped to the rung · sortable · row = adopt / release · "+N more" past 200 rows        │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Screening only — not a FUSION capacity/load or five-year-plan submission, not an IPEDS report, …          │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Rungs drawn identically** — label · citation · value · bar · a fixed line marker · signed distance
  ("+98.6 pts" / "−15.5 pts" / "−0.015"). The marker sits at the same x for every ratio rung (100 %); for
  hours and occupancy rungs at the line's own value on a fixed 0–70 h / 0–100 % scale; for FCI on a fixed
  0–0.30 scale with the line at 0.10 (benchmark convention) or the adopted `fci.max`.
- **Rail** — a `panel` with a drag + arrow-key grip (opens 400 px, 320–560). The cluster is top-right, so
  the rail never covers it or its drawer. The rulebook switch is two radio rows, each with its full label.
- **Derivation card** — under the map's left part; resizable height (160–420 px); prints every line with
  this campus's numbers, the rulebook citation and the term. **Movers** — beside it, ≤ 10 rows without rank
  numerals, "+N more".
- **Ledger** — full width, collapsible (opens 220 px), rows per building, expandable to rooms.
- **Phone (≤ 640 px)** — header collapses to *rulebook ▾ · book ▾ · Export ▾*; the map 45 vh; rail becomes
  a bottom sheet (rungs as a vertical list); card and movers stack under the map; ledger last; footer
  stays; no sideways scroll at 390 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "id": "campus-operations",
  "title": "Campus / Estate Operations",
  "theme": { "$ref": "§2.4" },
  "pages": [{
    "id": "rack",
    "root": { "kind": "column", "mode": "fixed", "children": [
      { "kind": "widget", "id": "header", "widget": "app-header" },
      { "kind": "row", "mode": "fixed", "grow": 1, "children": [
        { "kind": "panel", "id": "rail", "width": 400, "minWidth": 320, "maxWidth": 560, "resizable": true,
          "children": [ { "kind": "widget", "id": "rack", "widget": "custom:standards-rack" } ] },
        { "kind": "column", "mode": "fixed", "grow": 1, "children": [
          { "kind": "widget", "id": "map", "widget": "map", "grow": 1,
            "props": { "config": "layers.mjs", "mapControls": { "$ref": "§2.5" } } },
          { "kind": "row", "mode": "fixed", "children": [
            { "kind": "widget", "id": "card", "widget": "custom:derivation-card" },
            { "kind": "widget", "id": "movers", "widget": "custom:movers" } ] } ] } ] },
      { "kind": "widget", "id": "ledger", "widget": "table" },
      { "kind": "widget", "id": "footer", "widget": "app-footer" } ] }
  }],
  "connections": [ { "$ref": "§2.6" } ]
}
```

`custom:standards-rack`, `custom:derivation-card` and `custom:movers` are app modules (§2.9). The
registry's `table` stands in for the ledger; `upload` for the file loads; `chart` has no reference line
(an open library gap), which is why the rungs are hand-drawn.

### 2.3 What is computed — the rack rules

**Rulebook A — Peer benchmark (California Community Colleges).** Label on the rail, verbatim: *"Peer
benchmark — California Community Colleges: 5 CCR §57020 incorporating the BOG Policy on Utilization and
Space Standards (2020 rev., as published) — not binding on this campus"*. **Only §57020 is live law** (§4.2):
§§57021–57025 and 57027–57032 were repealed (filed 10-1-2010, operative 10-31-2010, Register 2010 No. 41)
and §57026 was repealed in 1974. Every rung cites **"§57020 → BOG Policy 2020 (formerly §570NN)"**; the old
numbers are labels inside the policy, never law. Constants, as printed in the policy (§4.2):

| Line | Value | Policy label |
|---|---|---|
| Classroom room use | ≥ 48 h of the 70-hour week if campus WSCH < 140,000; ≥ 53 h at or above | formerly §57021 |
| Laboratory room use | ≥ 27.5 h of 70 | formerly §57022 |
| Classroom station occupancy | ≥ 66 % | formerly §57023 |
| Laboratory station occupancy | ≥ 85 % | formerly §57024 |
| Classroom ASF per station | 20 → **63.1** (< 140,000 WSCH) / **57.2** ASF per 100 WSCH | formerly §57025 |
| Lab ASF per 100 WSCH | the 33-row table by TOP code (0400 Biological Sciences 235 / 55 per station … "All other 900s (Engineering)" 321 / 75 … 4900 Interdisciplinary 257 / 60) | formerly §57028 |
| Office | 175 ASF per FTE instructional staff (200 in a small district) | formerly §57029 |
| Library | 3,795 ASF + 3.83 / 3.39 / 2.94 ASF per DGS (< 3,000 / 3,000–9,000 / > 9,000 DGE) | formerly §57030 |
| AV / programmed instruction | 3,500 ASF + 1.50 / 0.75 / 0.25 ASF per DGS | formerly §57030 |
| Formula | `ASF/STN ÷ (Hrs/Wk × STN Occ) × 100 = ASF per 100 WSCH` | formerly §57032 |
| FCI line | 0.10 — "conventional bands (1991)": good < 0.05 · fair 0.05–0.10 · poor > 0.10 | not in the policy |

- **The 48- vs 53-hour line** is chosen by the term's **total WSCH** (lecture + lab). Demo: **120,334 <
  140,000 → 48 h, 63.1 ASF per 100 WSCH**, printed on the card ("WSCH 120,334 < 140,000 → the 48-hour
  line").
- **Library / AV reading.** The policy gives a rate per DGS by DGE band without saying whether the rate
  applies to every DGS or only those inside the band. The app applies the **band's rate to all DGS** and the
  card prints that reading: `3,795 + 3.39 × 8,900 = 33,966`.
- **A lab section whose TOP code is not in the table** is excluded from the lab load and listed ("TOP code
  0950X not in the benchmark table — 1 section excluded"); only `09xx` codes not named in the table take the
  "All other 900s (Engineering)" row, because the table says so. No default code is invented.

**Rulebook B — Your adopted targets.** Loaded from a local file; the label reads *"Your adopted targets —
loaded <date> from <filename> — the institution's own, not written by this app"*. **The exact shape**
(`targets.csv`, UTF-8, header required; JSON `{ "key": value, … }` with an optional `_meta` object is
accepted too):

```
key,value,unit,adopted_by,adopted_on,note
lecture.asf_per_station,24,sq ft per station,Space Committee,2026-09-15,
lecture.hours_per_week,30,hours per week,Space Committee,2026-09-15,
lecture.station_occupancy,0.65,fraction,Space Committee,2026-09-15,
```

| Key | Unit (accepted range) | Sets |
|---|---|---|
| `lecture.asf_per_station` · `lecture.hours_per_week` · `lecture.station_occupancy` | sq ft (10–60) · h per week (1–70) · fraction 0–1 (a value > 1 and ≤ 100 is read as a percent and said so) | Lecture capacity/load (needs all three); classroom room use (hours); classroom station occupancy |
| `lab.asf_per_station` · `lab.hours_per_week` · `lab.station_occupancy` | as above | Lab capacity/load (needs all three, one rate for all labs — no TOP table); lab room use; lab station occupancy |
| `office.asf_per_fte` | sq ft per FTE instructional staff (50–400) | Office capacity/load (`asf_per_fte × FTE` from the campus file) |
| `library.asf` · `av.asf` | sq ft, an adopted total (> 0) | Library / AV capacity ÷ that total |
| `fci.max` | ratio 0–1 | FCI line |

- **A missing key → that rung reads "no target adopted"** in grey (never the benchmark's value, never 0).
- **A capacity/load rung with one or two of its three keys → "target incomplete — missing <key>"**, grey.
- **An unknown key, a unit outside its range or a non-number** → the row is rejected and listed under the
  rulebook switch ("2 rows not read: …"); the others stand.
- The **demo targets file** is `targets-SYNTHETIC-DEMO.csv` (§4.4), labelled SYNTHETIC-DEMO on the switch.

**Room-use classification — NCES FICM 2006.** The inventory's `ficm_code` (3 digits; 100 Classroom · 200
Laboratory · 300 Office · 400 Study · 500 Special Use · 600 General Use · 700 Support · 800 Health Care · 900
Residential · 000 Unclassified). Non-assignable **WWW / XXX / YYY / ZZZ** rows are not assignable area: they
are counted ("N non-assignable rows, excluded") and never summed into ASF. The benchmark's five space
categories map from FICM like this (stated on About and on each rung's card):

| Benchmark category (policy wording) | FICM codes counted | Not counted |
|---|---|---|
| Lecture — "Classroom and Seminars (Including Classroom Service)" | 110, 115 | — |
| Laboratory — "Teaching Laboratories (Including Teaching Laboratory Service)" | 210, 215, 220, 225 | 250, 255 research → "research lab — no benchmark line" (own ledger family) |
| Office — "academic offices, administrative and clerical office service rooms, and conference rooms" | 310, 315, 350, 355 | — |
| Library — "library functions" | 410, 420, 430, 440, 455 | — |
| AV — "audio-visual and programmed instruction" | 530, 535 | other 500s |
| — | 600–900, 000 | "other assignable — no rung" (shown as a total) |

TOP codes appear **only** on lab sections and only under the benchmark's lab table. Under the targets
rulebook, TOP codes are ignored.

**Capacity, load and the ratio.** Capacity = Σ `asf` of the category's rooms (from the inventory only —
**no code path reads footprint area**). WSCH = Σ `enrolled × weekly_hours` over the selected term's
sections in that category's rooms (rows with a non-number skipped and counted, never zero-filled).
Load = rate × WSCH ÷ 100 (lab: per TOP code under the benchmark). Ratio = capacity ÷ load; a load of 0 →
"no load in this term" (never ∞). Room use = Σ scheduled hours ÷ number of rooms with stations **including
rooms with no meetings**; station occupancy = WSCH ÷ Σ(stations × hours).

**The counterfactual.** "Take off line" removes a building's **capacity** (its rooms' ASF) and **keeps its
load** (its sections' WSCH stay in the campus total — losing a building does not lose the students). Both
values show: base and "<building> off line (computed)". Removing a building that holds no rooms of the rung
says so ("holds no lecture rooms — nothing moves").

**Condition.** Building FCI = `dm_usd ÷ crv_usd`; **campus FCI = ΣDM ÷ ΣCRV** (cost-weighted, never the mean
of building indices). Bands labelled "conventional bands (1991)". A building with no FCA row → "not
assessed" (grey), never 0.

**Clery book (34 CFR 668.46).** Four buckets, each row **suggested** with a basis, until the Clery officer
marks it **confirmed locally**:
- **On campus** — every footprint whose centre lies inside a CSCD `C_Type = 'MAIN CAMPUS'` polygon of the
  institution (demo **126**). Basis: "suggested from the public campus polygon".
- **On-campus student housing (subset)** — footprints tagged `building=residential` or
  `building=apartments` inside it (demo **18**), plus any building whose inventory carries FICM 900 rooms
  (demo **+1**, a building named "… Apartments" but tagged `education`). Basis: "suggested from footprint
  tags" / "suggested from the inventory's residential rooms".
- **Noncampus** — CSCD rows of the institution with `C_Type LIKE 'OFF-CAMPUS%'` (demo **0** — the
  institution has one CSCD row, §4.1). A noncampus property the polygon database does not know is added by
  the officer locally.
- **Public property** — a **buffer** of the campus polygon's outer rings, default **50 ft** (0–500 ft),
  drawn dashed; acreage ≈ outer perimeter × width (demo 23,989 ft × 50 ft ≈ **27.5 acres**).
- The Clery book never shows an incident or a statistic, and no row is ever called a determination.

**Peer card (published, dated).** From the CCC 2024 Space Utilization Report (2022 inventory): classroom
range **31.45 %** (West Hills College Coalinga: 13 rooms · 572 stations · 6,435 WSCH · 11 per station) –
**191.54 %** (Folsom Lake College: 27 · 1,483 · 98,729 · 67); **systemwide 97.98 %** classrooms, **86.89 %**
laboratories. Its arithmetic, stated on the card: % = **WSCH per station rounded to a whole number** ÷ 34.98
(53 × 0.66) for classrooms, ÷ 23.375 (27.5 × 0.85) for labs — 67 ÷ 34.98 = 191.54 %, though 98,729 ÷ 1,483 =
66.57; the report uses 34.98 even below 140,000 WSCH. The campus's own figure on that arithmetic is plotted
as a ◆ with "different years — not a like-for-like comparison" (demo classrooms **54.32 %**, labs
**55.61 %**). This is utilization, not capacity/load, and the card says so.

**Tolerance.** The offline suite holds §4.3 **exactly** on the demo extract; the live suite reports drift
in the bound public sources.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** An operations console: near-black slate, cool ink, a teal accent; a rung that meets its
line is blue, one short of it rust — **never red/green**, and every state carries its text ("meets the
line", "short of the line", "no inventory loaded"). Benchmark chips ochre, own targets violet, computed
plum. Tabular numerals. **Dark by default; light for print and exports**; the theme switch offers both.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#72c2dc", "secondary": "#a3aeb8", "success": "#8db8ee", "info": "#8db8ee",
              "warning": "#f0b860", "danger": "#f2a07a", "light": "#f5f6f4", "dark": "#0e1316" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured** 2026-11-17 (WCAG 2.x relative luminance; §4.6). Light: panel `#ffffff`, background
`#f5f6f4`. Dark: panel `#151b20`, background `#0e1316`.

| Token | Role | Light | on panel | on bg | Dark | on panel | on bg |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1a1e23` | 16.75 | 15.45 | `#e6ebef` | 14.46 | 15.57 |
| `--muted` | citations, vintages, local — not shared | `#56606b` | 6.40 | 5.90 | `#a3aeb8` | 7.69 | 8.28 |
| `--accent` | buttons, selected rung, book tabs | `#1f5f7a` | 7.06 | 6.51 | `#72c2dc` | 8.65 | 9.32 |
| `--meets` | rung at or past its line | `#1d4f91` | 8.14 | 7.51 | `#8db8ee` | 8.45 | 9.10 |
| `--short` | rung short of its line | `#9a3b12` | 6.98 | 6.44 | `#f2a07a` | 8.34 | 8.98 |
| `--nodata` | grey rung text (no inventory / no target) | `#5f6770` | 5.74 | 5.29 | `#9aa3ad` | 6.79 | 7.31 |
| `--bench` | peer benchmark chip | `#7a4a00` | 7.48 | 6.90 | `#f0b860` | 9.70 | 10.44 |
| `--own` | your adopted targets chip | `#6b3fa0` | 7.38 | 6.81 | `#c6a6f2` | 8.38 | 9.02 |
| `--computed` | counterfactual (computed) | `#8a2d55` | 8.12 | 7.49 | `#ef9ac0` | 8.31 | 8.95 |
| `--synthetic` | SYNTHETIC-DEMO chip | `#6a4e1f` | 7.71 | 7.12 | `#d8bf8a` | 9.71 | 10.45 |
| `--clery-on` | Clery on-campus label | `#0f6b5c` | 6.41 | 5.91 | `#7fd6c4` | 10.18 | 10.96 |
| `--clery-housing` | Clery housing label | `#5c5a12` | 7.18 | 6.62 | `#d9d27a` | 11.12 | 11.97 |
| `--clery-public` | Clery public-property label | `#8a3a3a` | 7.64 | 7.05 | `#f0a3a3` | 8.66 | 9.32 |
| footer | `--fg` on `--footer-bg` | `#1a1e23` on `#fff4dc` | 15.33 | | `#e6ebef` on `#2a2418` | 12.83 | |
| banner | SYNTHETIC-DEMO banner | `#4a3510` on `#fff1cc` | 10.35 | | `#f3dfb0` on `#3a2c10` | 10.33 | |

**Worst case 5.29:1** (light `--nodata` on the background); worst dark **6.79:1** (`--nodata` on the panel).
Every pair clears 4.5:1 in both modes. The build re-measures in the browser (each pair painted to a 1×1
canvas) and fails below 4.5:1. *As built (3c-4 final run):* tokens worst 5.29 light / 6.79 dark — exactly this table;
real painted text worst **5.67** light / **6.68** dark (`.r-cite` on the selected rung's tinted ground).

**Data colours** (fills at 90/255 alpha over the basemap unless said; text label in every legend row). *As built (3c-3,
confirmed 3c-4):*
- Space rung: buildings by share of the rung's ASF held — 5 classes, **filled at `SPACE_ALPHA` 190/255 in both modes** (the
  one choropleth the reader ranks; legend swatches use the same alpha): dark **`#2a4f66 · #3b7396 · #5d9cc4 · #93c6e3 ·
  #d2ebf7`** (each step ≥ 1.3:1 in luminance — offline check; the first draft `#1b3a52 … #a9d3e6` at 90/255 vanished on
  `vt-gray-dark`, §5.3 3c-3) / light `#d7e9f2 · #a9d3e6 · #69a9c9 · #3a7ea3 · #1d4f91`; "holds none" → outline only.
- Utilization rung: building room use meets the line `--meets` · short `--short`; "no rooms of this kind"
  → outline only.
- Condition: FCI good `#5f9fd1` · fair `#c9a14a` · poor `#c86a3c` (+ text); not assessed → hatched
  `#9aa0a6` at 60/255.
- Clery: on campus `--clery-on` fill 40/255; housing 2 px outline `--clery-housing`; public band dashed
  `--clery-public` 50 % alpha; unconfirmed rows hatched lightly; confirmed rows solid.
- Campus polygon 1.5 px `#a3aeb8` (dark) / `#56606b` (light); footprint-only outlines 0.6 px.
- Take off line: 3 px dashed `--computed`; flash: 4 px `--accent` pulse × 2.

### 2.5 Map controls — **mandatory** (one map)

```jsonc
"mapControls": {
  "title": "Campus / Estate Operations",
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**. Never edited |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The rail is left of the map, the card and movers below it; none covers the cluster or its drawer |
| Basemap catalog | The **full keyless catalog** via the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `usgs-imagery` — a campus is read on imagery (public domain, commercial-safe; its tiles stop at z16, so at campus zoom it over-scales — stated in the layer info); `osm` — already one of the universal Recommended 8, listed for intent and dropped there as a duplicate. Esri imagery stays in the gallery but is `non-commercial` |
| Theme pair | **`vt-gray` / `vt-gray-dark` — confirmed by screenshot (3c-3, re-looked at 3c-4)** against `osm` / `osm-dark` (`shots/v2-pair-compare-*.png`): OSM's own style draws every building, parks and POI icons and competes with the app's classes; on the gray pair only the app's classes carry colour. Mounted as Follow the theme (the authored `vt-gray-dark` is the dark member); the authored basemap wins on mount; an explicit pick (e.g. `osm`) outranks the theme and survives a theme change (asserted) |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6). v1's `ofm-*` ids are not carried |
| Tools | **None.** No search (a typed address would go to a geocoder; the campus is picked from its list). No measure (the public-property band has its own width control and reads its acreage; nothing else is a distance question). No draw (no area is drawn — the polygon is CSCD's). No locate. No print (the exhibit is the print product) |
| Scale bar | **On, imperial** (`{ units: "imperial" }`) — the public-property band is set in feet and read against the scale; buildings are read at campus scale |
| Interaction mode | `identify` only; a building click selects it |
| Drawer | Resizable (260–520 px), arrow-key operable. **As built (3c-4): the drawer and the Export ▾ menu are one at a time** — both live top-right and the menu dropped over the drawer's top; opening the menu calls `controls.closeAll()`, and a drawer opening (button, L / B key, `openDrawer`) closes the menu (a `MutationObserver` on the drawer's `hidden` — the package has no drawer callback) |
| Esc | `if (controls.escape()) return;` first (popup → drawer), then: close the Export menu → close About → close "+N more" → clear "take off line" → clear the selected building → clear the selected rung. Esc never clears a loaded file or a Clery confirmation. (The drawer and the menu are never open together — 3c-4 — so the chain meets one or the other) |
| Layers | One `LayerDescriptor` per layer, top first: selected / off-line building (outline) · buildings (footprints, coloured by the rung) · public-property band (buffer) · campus land (CSCD, Clery bucket) · institution point (NCES EDGE) · California campuses (CSCD layers 4 + 5, context). Each has `about` (what · publisher · vintage · licence), `services`, legend HTML and `zoomTo()`. **Cited absences** (no toggle): floor plans and rooms ("the institution's inventory is a table here, not geometry"), Clery incidents ("not shown — the ASR is the institution's"), FUSION ("community colleges only, gated") |
| Licence notes | *"Campus polygons: California School Campus Database 2025 — schools maintain a closed campus policy; this map implies no permission to enter any campus."* **As built (3c-3): painted on the map itself** (`#map-note`, bottom-left above the imperial scale bar, at every zoom, legend open or closed) — a closable legend cannot carry a condition of use; the desktop legend keeps its own copy, the phone legend drops it (the note sits right under it). Attribution: "© OpenStreetMap contributors (ODbL)" for the footprints (legend + compact ⓘ attribution, collapsed at first paint) |
| Legend | **As built (3c-3/3c-4): opens expanded on desktop** (the classes are read at first paint; `right: 52px`, `bottom: 40px`, clear of the cluster, the ⓘ and the scale bar, no hidden scroll) **and collapsed on phone** (≤ 640 px; top-anchored when opened, fits without an inner scroll — asserted; a thin visible scrollbar if a smaller window ever needs it). Rows hide a class on the map; counts never change |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the exhibit embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "imperial" } } })` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 14)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `rulebook` (switch) | `filterChange` | `rack`, `map`, `card`, `ledger`, `movers` | recompute (app-local) | `{ rulebook: "bog2020" \| "targets" }` | Every rung re-cites and recomputes; grey rungs where no target is adopted | app-local |
| 2 | `rack` (book tab) | `viewChange` | `rack`, `map`, `legend` | show the book (app-local) | `{ book: "clery" \| "space" \| "utilization" \| "condition" }` | Rail shows the book's rungs; map repaints for the book | emitter pending (house build emits it) |
| 3 | `rack` (rung) | `categorySelect` | `map` | repaint (app-local) | `{ rung }` | Buildings coloured by that rung | app-local |
| 4 | `rack` (rung) | `categorySelect` | `ledger` | `filter` | `{ where: "family = <rung family>" }` | Ledger narrows to the rung's buildings and rooms | dispatcher ships |
| 5 | `rack` (rung) | `categorySelect` | `card`, `movers` | `showStatistics` | `{ rung }` | Card prints the arithmetic; movers list the rung's buildings | dispatcher ships (house: app-local) |
| 6 | `map` (building) | `featureSelect` | `card`, popup | show building + `popupInfo` | name, OSM way id, rooms by FICM family, ASF, FCI, Clery bucket | Popup and a building card with "Take off line" | identify → popup |
| 7 | `movers` / `ledger` (row) | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "buildings" }` | Map flies to and flashes the building; click again releases | dispatcher ships |
| 8 | `card` ("Take off line") | `buttonClick` | `rack`, `card`, `map` | counterfactual (app-local) | `{ building, mode: "capacity-removed-load-kept" }` | Rung shows base and computed values; dashed plum outline | emitter pending (house build) |
| 9 | `legend` (class) | `categorySelect` | `map` | `showHide` | that class | Class hidden on the map; **counts never change** ("hidden on map — still counted") | dispatcher ships |
| 10 | Clery bucket row | `categorySelect` | `map`, `ledger` | `filter` | `{ bucket }` | Only that bucket's buildings/band; ledger narrows | dispatcher ships |
| 11 | Clery row ("Confirm locally") | `buttonClick` | `rack` | confirm (app-local) | `{ propertyId, bucket }` | Row turns solid "confirmed locally — <date>"; stays local | emitter pending (house build) |
| 12 | `band` (width) · `term` (picker) | `filterChange` | `map`, `rack`, `card` | recompute (app-local) | `{ bandFt }` · `{ term }` | Band redraws and its acreage updates · load re-scoped to the term | app-local |
| 13 | `load` (extract / targets / crosswalk) | file chosen | `rack`, `map`, `ledger` | load (in-browser) | CSV/JSON shapes §2.3, §5.5 | Rungs fill; rejected rows and stripped columns listed | `upload` widget path |
| 14 | rulebook / book / rung / term / band / building / demo | change | — | `setUrlParam` | `{ keys: ["rulebook","book","rung","term","band","building","demo"] }` | Deep link round-trips; **no extract value, target or confirmation ever enters the URL** | dispatcher ships |

Export ▾ (`buttonClick` → `export`, app-local: no dispatcher) and the theme switch (built in) are not counted.

### 2.7 The designed states

| State | When | What renders |
|---|---|---|
| **No inventory loaded** | default without `?demo=1` | Space, Utilization and Condition rungs **grey — "no inventory loaded"**, never 0 %; Clery book works from public geometry; the card says "load an extract to compute" |
| **Empty category in a loaded inventory** | rooms loaded, none in a category (e.g. no AV rooms) | That rung reads **0 % — "no rooms of this kind in the inventory"** (a real finding), in `--short` |
| **No target adopted** | targets rulebook, key missing | Rung grey "no target adopted"; the benchmark's value is not substituted (demo: Library, AV) |
| **Target incomplete** | one or two of three keys | Grey "target incomplete — missing <key>" |
| **Targets rows not read** | unknown key / out of range | Listed under the switch; the others stand |
| **No load in this term** | WSCH 0 for the category | "no scheduled hours in <term>" — never ∞ |
| **Footprint only** | a building with no rooms in the extract | Outline only, "footprint only — no rooms in the extract"; its footprint area is never shown as space (demo: 88 of 126) |
| **Unmatched building ids** | extract rows whose building code is not in the crosswalk / footprint list | "N rows on M buildings not on the map — listed"; their ASF still counts in the campus rungs and is flagged "not mapped" |
| **TOP code not in the table** | benchmark lab rung | "1 section excluded — TOP 0950X not in the benchmark table" (demo) |
| **Columns stripped** | a schedule column like `instructor` / `student_name` | Toast + About line: "removed at load: instructor (names are not kept)" |
| **Not assessed** | building without an FCA row | Grey "not assessed", excluded from ΣDM / ΣCRV and counted |
| **Clery row unconfirmed** | default | Hatched, "suggested — <basis>"; the export says `suggested` |
| **Clery row confirmed locally** | officer confirms | Solid, "confirmed locally <date> — local — not shared" |
| **No public footprints** | a campus with no OSM building inside its polygon | "No public building footprints are published for this campus" — the Clery on-campus bucket counts the polygon only |
| **Data file missing** | a `data/` file 404s | That layer reads "data file missing — rebuild the extract"; the other layers stand |
| **SYNTHETIC-DEMO** | `?demo=1` | Undismissable banner; chip on the extract and targets labels; exports renamed `…_SYNTHETIC-DEMO_…`; `@media print` keeps the banner |
| **Offline** | always — no runtime service | Header chip "data extract built <date> from CSCD 2025, NCES EDGE 2025-26, OpenStreetMap <osm_base>" |

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Map + standard controls | yes | one map, §2.5; scale bar imperial |
| Rack (rungs) + derivation card | yes | app modules `standards-rack`, `derivation-card` |
| Legend filter | yes | show/hide only; counts unchanged |
| Popups (ESRI `popupInfo`) | yes | buildings, campus land, institution point |
| Table (ledger) | yes | buildings → rooms, adopt/release |
| Local file load | yes | extract, targets, crosswalk — in-browser |
| Export (PDF / CSV) | yes | exhibit, rung/ledger CSV, Clery property CSV |
| URL state | yes | rulebook, book, rung, term, band, building, demo |
| Runtime service reads | **no** | SR-4: the interior must never reach a host, so nothing at runtime talks to any service; public geometry is a build-time extract, checked by the live suite |
| Search / geocoder | **no** | SR-4; the campus is picked from its list |
| Measure / draw | **no** | the band has its own control; no drawn geometry |
| Floor plans / indoor levels / routing | **no** | IWMS and indoor products own them |
| Time bar / rings / insets | **no** | sibling devices (§2.0) |
| Live occupancy / sensors | **no** | scheduled hours only |
| Editing / write-back | **no** (optional, documented §5.9) | write rule |
| "Ask the map" AI | **no** | off in this release |
| **i18n / bilingual** | **deliberately not used** | **English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

| App module | Registry key (if promoted) | What it does | Emits / honours | Fallback if it cannot ship |
|---|---|---|---|---|
| `standards-rack` | `standards-rack` | rulebook switch, book tabs, identical rungs (label · citation · value · bar · line marker · signed distance), peer card | emits `filterChange`, `viewChange`, `categorySelect`; honours `filter` | a `table` of rungs (value, line, distance) with the same chips |
| `derivation-card` | `derivation-card` | prints the formula with this campus's numbers, base and counterfactual | emits `buttonClick`; honours `showStatistics` | a `text` widget with the same lines |
| `movers` | — | ≤ 10 buildings by the rung's quantity, no numerals, "+N more" | emits `rowSelect` | the ledger sorted by the quantity |
| `exhibit` | — | dependency-free PDF (text + one map JPEG) + two CSVs | — | CSVs only, labelled "PDF not available" |

## 3. Data sources

| # | Role | Authority · URL | Fields used | Vintage · cadence | Empty state | Trap |
|---|---|---|---|---|---|---|
| D1 | The demo campus polygon (build-time) | GreenInfo Network, California School Campus Database 2025 · `https://services1.arcgis.com/4ZKi1B1zTblbwgWB/arcgis/rest/services/California_School_Campus_Database_2025/FeatureServer/4` (`OBJECTID=113`, `outSR=4326`) | `OBJECTID` (OID, read), `NAME, IPEDSID, Category, C_Type, F_Type, Acres` + geometry | CSCD 2025, last edit 2025-12-16; annual | campus not found → "no CSCD polygon for this IPEDS id" | T3, T4, T5, T9 |
| D2 | California campuses — context + noncampus lookup (build-time, simplified) | CSCD 2025 · layer 4 (145) and layer 5 `…/FeatureServer/5` (266) | layer 4 as D1; layer 5 `OBJECTID, CC_ID, NAME, IPEDS_ID, OPE_ID, C_TYPE, CAMPUS_HOU, ACRES` | as D1 | — | T3, T9 |
| D3 | Institution point + IPEDS UNITID (build-time) | NCES EDGE · `https://nces.ed.gov/opengis/rest/services/Postsecondary_School_Locations/EDGE_GEOCODE_POSTSECONDARYSCH_2526/MapServer/0` (`UNITID='122436'`) | `OBJECTID` (from `returnIdsOnly`), `UNITID, NAME, STREET, CITY, LAT, LON, SCHOOLYEAR` | 2025-26; annual | no point → header shows the CSCD name only | T6 |
| D4 | Building footprints (build-time only, never runtime) | OpenStreetMap via Overpass · `https://overpass-api.de/api/interpreter` · `way["building"](<polygon bbox>); out tags geom;` · ODbL | way `id`, `tags.building`, `tags.name`, `tags["building:levels"]`, geometry | `osm_base` pinned in the extract (demo 2026-11-17T06:30:32Z); re-extract per term | no way inside → "No public building footprints are published for this campus" | T7, T8, T10, T11 |
| D5 | The benchmark rulebook (transcribed into `rulebook.mjs`) | California Community Colleges Chancellor's Office · BOG Policy on Utilization and Space Standards, 2020 revision · `https://www.cccco.edu/-/media/CCCCO-Website/docs/guidance-instruction/2020-Revision-BOG-Policy-on-Utilization-and-Space-Standards7710781.pdf` (301 → `/wp-content/uploads/2023/01/…`) | the constants and the 33-row lab table (§2.3, §4.2) | 2020 revision, as published (the PDF records no vote); live suite HEADs it | — | T1, T2 |
| D6 | The peer card (transcribed) | CCC Chancellor's Office · 2024 Space Utilization Report · `https://www.cccco.edu/-/media/CCCCO-Website/docs/report/2024-space-utilization-report-a11y.pdf` (301 → `/wp-content/uploads/2024/10/…`) | min, max, systemwide rows (§4.2) | Nov 2024, 2022 inventory | — | T12 |
| D7 | The institution's extract (local, never fetched) | the institution — rooms, schedule, FCA, campus inputs, building crosswalk, adopted targets | §2.3, §5.5 | the term and FCA date it carries | grey rungs, §2.7 | T10, T13 |

**Named, not bound.**
- **CSU Stanislaus `Buildings/0`** (`https://services6.arcgis.com/rX5atNlsxFq7LIpv/arcgis/rest/services/Buildings/FeatureServer/0`,
  72, CC BY 4.0, CORS `*`) — the one California campus publishing its own building service; a **public**
  campus, kept as fallback demo ground only. Its `Shape__Area` is in State Plane square feet (EPSG 2227) and
  is a footprint, not space.
- **Cal OES Universities and Colleges** (694 points) — a second registry with no IPEDS id; NCES EDGE (D3) is
  bound instead because it carries `UNITID`.
- **Clery statistics** — the federal campus-safety data tool has no API (session download); incidents are out
  of scope here, and the ASR is the institution's.
- **FUSION** — the community colleges' inventory of record; gated and community colleges only. Named as what
  the app is not.
- **Other open footprint sets** (commercial-licence building sets, machine-learned national sets) — not probed
  for this campus; named only.

## 4. Verify — commands and literal responses

Probed 2026-11-17 with `Origin: http://localhost:8196` and `User-Agent: strata-ed18-probe/1.0` (Node
`fetch`; `curl` for the PDFs and the regulation pages).

### 4.1 Every bound layer — count, OID, page size, CORS

```
cscd-4-university · HTTP 200 · 873 ms · ACAO * · "University_lands" · esriGeometryPolygon · sr 3857 · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 145 · ids 145 · lastEdit 2025-12-16T00:27:29.287Z · fields used present 7/7
cscd-5-ccc · HTTP 200 · 275 ms · ACAO * · "CA_Community_Colleges" · esriGeometryPolygon · sr 3857 · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 266 · ids 266 · lastEdit 2025-12-16T00:27:29.287Z · fields used present 7/7
nces-postsec-2526 · HTTP 200 · 899 ms · ACAO http://localhost:8196 · "EDGE_GEOCODE_POSTSECONDARYSCH_2526" · esriGeometryPoint · sr 4269 · maxRecordCount 2000 · objectIdField(layer) (none) · objectIdFieldName(ids) OBJECTID · count(STATE='CA') 695 · ids 695 · lastEdit null · fields used present 7/7
CSCD 4 OBJECTID=113 attributes: {"OBJECTID":113,"NAME":"University of San Diego","IPEDSID":122436,"Category":" ","C_Type":"MAIN CAMPUS","F_Type":"Private","Acres":193.527}
CSCD 4 IPEDSID=122436 ids: {"objectIdFieldName":"OBJECTID","objectIds":[113]}
CSCD 4 distinct C_Type: ["MAIN CAMPUS","OFF-CAMPUS PROPERTY","OFF-CAMPUS PROPERTY - HOUSING","OFF-CAMPUS PROPERTY - OPEN SPACE","OFF-CAMPUS PROPERTY OPEN SPACE"]
CSCD 4 F_Type='Private' count: 95
trap bad field: {"error":{"code":400,"message":"Cannot perform query. Invalid query parameters.","details":["'outFields' parameter is invalid"]}}
NCES UNITID=122436: [{"OBJECTID":460,"UNITID":"122436","NAME":"University of San Diego","STREET":"5998 Alcala Park","CITY":"San Diego","LAT":32.770816,"LON":-117.192073,"SCHOOLYEAR":"2025-2026"}]
CSCD 5 distinct C_TYPE: ["OFF-CAMPUS PROPERTY - OPEN SPACE","OFF-CAMPUS PROPERTY - STUDENT HOUSING","STUDENT CAMPUS","STUDENT CAMPUS, MAIN"]
```

The polygon (D1, `outSR=4326`, GeoJSON) and the footprints (D4), the same day:

```
GET …/FeatureServer/4/query?where=OBJECTID=113&outSR=4326&f=geojson   HTTP 200 · 110,545 B · Last-Modified Tue, 16 Dec 2025 00:27:29 GMT · x-esri-query-max-vertex-count: 2992
  MultiPolygon · parts 6 · rings 6 · bbox (s,w,n,e) 32.76649,-117.19834,32.77891,-117.17854
POST https://overpass-api.de/api/interpreter  [out:json][timeout:90];way["building"](32.76649,-117.19834,32.77891,-117.17854);out tags geom;
  Overpass HTTP 200 · ACAO * · 1,157,127 B
  osm_base 2026-11-17T06:30:32Z ways in bbox 1347 centre inside 126 named 34 levels 14 footprint sq ft 1296682
  building= {"education":23,"university":19,"industrial":3,"yes":61,"parking":1,"apartments":1,"residential":17,"tent":1}
```

The licence of D1/D2 (the CSCD 2025 User Manual; the ArcGIS item's `licenseInfo` is empty):

```
Uses: "CSCD is made available without charge for a wide range of uses, for example, use by government agencies …,
 use by private consultants in the development of plans and analyses, … This use includes the ability of agencies,
 organizations, individuals and businesses to distribute free of any charges copies of the data …"
Closed Campus Policy: "Any maps depicting CSCD at a county (or more detailed) level, must contain a note informing
 readers that schools maintain a closed campus policy. … CSCD in no way implies permission to enter any school campus."
```

### 4.2 The rulebook — the regulation, the policy, the peer report

**5 CCR §§57023–57026** (Cornell LII, `curl` with a browser UA, each HTTP 200; page title and history note):

```
57023 HTTP 200 29006B  "Cal. Code Regs. Tit. 5, § 57023 - Classroom Occupancy. [Repealed]"
  … 4. Repealer filed 10-1-2010 by Board of Governors of California Community Colleges with Secretary of State; operative 10-31-2010. … (Register 2010, No. 41)
57024 HTTP 200 29016B  "Cal. Code Regs. Tit. 5, § 57024 - Laboratory Occupancy. [Repealed]"
  … 4. Repealer filed 10-1-2010 by Board of Governors of California Community Colleges with Secretary of State; operative 10-31-2010. …
57025 HTTP 200 29086B  "Cal. Code Regs. Tit. 5, § 57025 - Classroom Space Per Station. [Repealed]"
  … 4. Repealer filed 10-1-2010 by Board of Governors of California Community Colleges with Secretary of State; operative 10-31-2010. … (Register 2010, No. 41)
57026 HTTP 200 28121B  "Cal. Code Regs. Tit. 5, § 57026 - Small College, Sliding Scale Allowance. [Repealed]"
  1. Repealer filed 6-26-74 as an emergency; effective upon filing (Register 74, No. 26). 2. Repealer filed 9-27-74 as an emergency; effective upon filing. Certificate of Compliance included (Register 74, No. 39).
```

With §§57021, 57022, 57027–57032 (read 2026-11-17, same repealer, Register 2010 No. 41), **§57020 is the
only live section**. §57026 went in **1974**, by a different filing.

**BOG Policy 2020** (D5): `HEAD` → `301` → `200 · Content-Length 84465 · Last-Modified Fri, 21 Aug 2026
22:06:40 GMT · ACAO *`; 5 pages, text extracted locally (pypdf):

```
"standards by 25 percent and increases Lecture Room Type standards by 33 percent."
"(a) The Board of Governors hereby adopts and incorporates by reference, into this provision of the …"
"The Board of Governors will adopt the following Policy on Utilization and Space Standards  at its …"
"campus of less than 140,000 weekly student contact hours per week, and not less than 53
 hours per 70-hour week for a campus with 140,000, or more, weekly student contact hours."
"Less than 140,000..………….…..….20….…………………  63.1"      "140,000 or more....…………….……20….………………....  57.2"
"Capacity of Future Laboratory and Service Areas.  (57028)"
"0400  Biological Sciences  235 55"      "All other 900s  (Engineering)  321 75"      "4900  Interdisciplinary  257 60"
"Less than 140,000  48 X .66 - 31.68"    "140,000 or more  53 X .66 - 34.98"
"conference rooms) shall be computed at 175 assignable square feet for each full-time equivalent"
"Total Space  =   Initial Increment   =  3,795 ASF"   (b) 3,000-9,000 DGE = +3.39 ASF per DGS
"Total Space  =   Initial Increment  =  3,500 ASF"    (b) 3,000-9,000 DGE = 0.75 ASF per DGS
lab table rows: 33 (32 TOP codes + "All other 900s (Engineering)")
```

**CCC 2024 Space Utilization Report** (D6): `HEAD` → `301` → `200 · Content-Length 3850079 ·
Last-Modified Fri, 21 Aug 2026 22:15:50 GMT · ACAO *`; 20 pages:

```
"The information in table 1 is based on the 2022 space inventory as certified in the 2023-24 planning year."
"compares it to the space standards articulated in Title 5, California Code of Regulations, section 57020.
 Percentages greater than 100 exceed the utilization standards included in Title 5, California Code of Regulations, section 57020."
Table 1 (classrooms): West Hills College Coalinga 13 572 6,435 11 31.45
                      Folsom Lake College 27 1,483 98,729 67 191.54
                      Feather River College 18 667 10,766 16 45.74 · Cerro Coso College 11 375 22,292 59 168.67
                      Systemwide Totals 8,643 338,837 11,123,429 33 97.98
Table 2 (labs):       Systemwide Totals 16,725 220,773 4,364,910 20 86.89
check: 67 / 34.98 = 191.54 % · 11 / 34.98 = 31.45 % · 98,729 / 1,483 = 66.57 (unrounded → 190.3 %)
```

### 4.3 The headline — the demo numbers (SYNTHETIC-DEMO interior, real geometry)

`tools/make-sample.mjs` (§5.3, seed 20261117) over the 126 footprints of §4.1, then the rack arithmetic
(`rack.mjs`, §5.6), run 2026-11-17. Literal:

```
term FA2026 · rooms 885 · sections 1565 · buildings with rooms 38 of 126 · FTEF 410 · DGE 8900
WSCH lecture 108,774 · lab 11,560 · total 120,334 -> < 140,000: 48-hour line, 63.1 ASF/100 WSCH
excluded lab sections (TOP not in the benchmark table): LAB-31844318-X-1 TOP 0950X
lecture  capacity 136,369 ASF · benchmark load 68,670 -> 198.6 % · targets load 133,876 -> 101.9 %
lab      capacity 53,163 ASF · benchmark load 26,952 -> 197.3 % · targets load 42,387 -> 125.4 %
office   capacity 81,094 ASF · benchmark load 71,750 -> 113.0 % · targets load 82,000 -> 98.9 %
library  capacity 40,200 ASF · benchmark load 33,966 -> 118.4 % · targets load - -> no target adopted
av       capacity 5,450 ASF · benchmark load 10,175 -> 53.6 % · targets load - -> no target adopted
other assignable (no rung) 116,126 ASF; of which research labs 250/255 14,535 ASF; residential 9xx 73,195 ASF
targets ASF/100 WSCH: lecture 123.1 · lab 366.7
classroom room use 28.7 h/wk over 114 rooms (line 48 / target 30) · station occupancy 64.6 % (line 66 / target 65) · stations 5773
lab room use 17.4 h/wk over 41 rooms (line 27.5 / target 20) · station occupancy 73.5 % (line 85 / target 75) · stations 912
peer-report arithmetic, classrooms: WSCH/station 18.84 -> rounded 19 / 34.98 = 54.32 % (2024 report range 31.45-191.54 %, systemwide 97.98 %)
peer-report arithmetic, labs: WSCH/station 12.72 -> rounded 13 / 23.375 = 55.61 % (systemwide 86.89 %)
lecture movers (capacity held): Maher Hall 23,216 · Knauss School of Business 22,772 · Mother Rosalee Hill Hall 15,746 · Learning Commons 14,236 · Warren Hall 12,883 (+6 more)
counterfactual "Maher Hall" off line (capacity removed, load kept): lecture benchmark 198.6 % -> 164.8 % · targets 101.9 % -> 84.5 % · lecture WSCH unchanged true
counterfactual "Knauss School of Business" off line (capacity removed, load kept): lecture benchmark 198.6 % -> 165.4 % · targets 101.9 % -> 84.9 % · lecture WSCH unchanged true
FCI campus sum DM 38,695,000 / sum CRV 456,578,000 = 0.085 (fair) · worst 1206012293 0.158 (poor) · good/fair/poor 10/17/11 of 38 assessed · over own target 0.07: 19
Clery suggested: on campus 126 footprints (centre inside the MAIN CAMPUS polygon) · student housing by tag (building=residential|apartments) 18 (University Terrace Apartments, San Buenaventura + 16 unnamed) · inventory FICM 9xx adds 1 (Manchester Village Apartments) · noncampus 0
polygon parts 6 · rings 6 · outer-ring perimeter 23,989 ft · public-property band at 50 ft ~ 27.5 acres (perimeter x width, approximation)
sha256(JSON(rooms)+JSON(schedule)+JSON(fca)), first 16 hex: 6d6e5801dd867672
```

**What this fixes for the build.**
- The demo campus is on the **48-hour line** (WSCH 120,334 < 140,000) → **63.1 ASF per 100 WSCH**.
- **Lecture: 198.6 % (benchmark) · 101.9 % (adopted targets) · Maher Hall off line → 164.8 % / 84.5 %.** The
  two rulebooks disagree by design: the community-college line assumes 48 scheduled hours a week; this
  campus schedules **28.7**, so the benchmark reads a large surplus while the institution's own (30 h,
  65 %, 24 ASF per station) reads the line almost exactly — and one building's loss puts it short.
- **Peer card ◆ 54.32 %** classrooms / **55.61 %** labs on the report's own arithmetic (different years).
- **FCI 0.085 campus (fair)**; worst building OSM way 1206012293 (an unnamed residential footprint) at
  **0.158 (poor)**; 19 of 38 assessed buildings over the adopted 0.07.
- **Clery: 126 · 18 (+1 from the inventory) · 0 · 50 ft ≈ 27.5 acres.** One building named "Apartments" is
  tagged `education` in OpenStreetMap: tags suggest 18, the inventory suggests one more — the officer
  decides (T11).
- **88 of 126 footprints carry no rooms** → "footprint only".
- These are **SYNTHETIC-DEMO** figures; the offline suite holds them exactly against the pinned extract
  (`osm_base 2026-11-17T06:30:32Z`) and the SHA above. A new OSM extract can change way ids (T10); the
  generator then fails loudly on a missing id rather than drift silently.

### 4.4 The demo targets file (SYNTHETIC-DEMO)

```
key,value,unit,adopted_by,adopted_on,note
lecture.asf_per_station,24,sq ft per station,SYNTHETIC-DEMO,2026-09-15,generated for the demo — not any institution's policy
lecture.hours_per_week,30,hours per week,SYNTHETIC-DEMO,2026-09-15,
lecture.station_occupancy,0.65,fraction,SYNTHETIC-DEMO,2026-09-15,
lab.asf_per_station,55,sq ft per station,SYNTHETIC-DEMO,2026-09-15,
lab.hours_per_week,20,hours per week,SYNTHETIC-DEMO,2026-09-15,
lab.station_occupancy,0.75,fraction,SYNTHETIC-DEMO,2026-09-15,
office.asf_per_fte,200,sq ft per FTE instructional staff,SYNTHETIC-DEMO,2026-09-15,
fci.max,0.07,ratio,SYNTHETIC-DEMO,2026-09-15,
```

Library and AV are deliberately absent, so the demo shows "no target adopted". The fixtures also carry
`targets-bad.csv` (an unknown key, a 140 % occupancy and a lecture set missing `hours_per_week`) for the
rejected-row and incomplete states.

### 4.5 SR-3 / SR-4 — what the extract may carry

```
rooms.csv     building_code, room, ficm_code, asf, stations[, floor]
schedule.csv  section, building_code, room, term, weekly_hours, enrolled[, top_code]
fca.csv       building_code, crv_usd, dm_usd, assessed
campus.csv    term, fte_instructional_staff, dge, small_district
crosswalk.csv building_code, osm_way_id
```

No column names a person. The suites load `schedule-with-names.csv` (a synthetic file with `instructor`
and `student_name` columns) and assert both are stripped before any module sees the rows, and that no
request leaves the page while any file loads.

### 4.6 Theme contrast (measured, §2.4)

```
worst 5.29 light --nodata bg | footer 15.33 12.83 | banner 10.35 10.33
min light 5.29 min dark 6.79
```

### 4.7 Traps (numbered; §5 and §6 refer to them)

- **T1 — the old section numbers are not law.** §§57021–57025 and 57027–57032 were repealed in 2010
  (Register 2010 No. 41); §57026 in 1974. Cite "§57020 → BOG Policy 2020 (formerly §570NN)". A rung citing a
  bare §57028 fails the offline suite.
- **T2 — the policy has a vintage and an unrecorded vote.** The 2020 revision raised lecture standards 33 %
  and office 25 %; the PDF says the Board "will adopt" it. Label "2020 revision (as published)"; never mix
  a pre-2020 ratio with a 2020 one.
- **T3 — `C_Type` has two spellings of open space** (`OFF-CAMPUS PROPERTY - OPEN SPACE` and
  `OFF-CAMPUS PROPERTY OPEN SPACE`, §4.1) and `Category` is a single space for private rows. Use `LIKE
  'OFF-CAMPUS%'` and trim; never `=`.
- **T4 — CSCD serves Web Mercator.** `sr 3857`; request `outSR=4326`. The polygon has 6 parts and 2,992
  vertices.
- **T5 — CSCD's closed-campus note is a licence term.** On every county-or-finer map showing CSCD (§2.5).
- **T6 — the NCES MapServer layer JSON has no `objectIdField`.** `returnIdsOnly` names `OBJECTID` (§4.1).
  Page on the returned name; never assume it.
- **T7 — Overpass is build-time only.** It answered in 31–40 s on this bbox and rate-limits; Node needs a
  `User-Agent` (406 without). Two attempts with a pause, then a plain failure. Never a runtime call.
- **T8 — a footprint is not space.** 126 footprints sum to 1,296,682 sq ft of outline; only 14 carry a storey
  count. FICM: gross area is "all floors … within the outside faces of its exterior walls"; assignable area is
  "assigned to, or available for assignment to, an occupant". No code path turns footprint area into GSF or
  ASF (an offline test greps for it).
- **T9 — an `{error}` body is not an empty layer.** A bad field returns `HTTP 200` with `{"error":{"code":400…}}`
  (§4.1). The reader throws "query failed"; it never returns zero rows.
- **T10 — OpenStreetMap way ids are not stable building ids.** A mapper who splits or redraws a building gives
  it a new id. The institution's inventory joins through a **local crosswalk** (`building_code → osm_way_id`)
  pinned to the extract's `osm_base`; unmatched codes are listed, never dropped (the demo's generator uses
  the way ids directly, by construction).
- **T11 — tags are not Clery categories.** 18 footprints are tagged residential/apartments, but one building
  named "Apartments" is tagged `education`. Both are suggestions; the officer confirms.
- **T12 — the peer report rounds before it divides** and uses 34.98 for every college (§4.2). Reproduce its
  rows with the rounding; label any campus figure on that arithmetic "different years".
- **T13 — the term scopes the load.** Pooling two terms double-counts contact hours (found by the previous build). Load
  reads the selected term only.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8196**
(browser suite CDP port **9196**). Spare ports 8197–8198; `server.mjs` refuses any port outside 8196–8198.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Campus | the San Diego private campus (CSCD layer 4 OBJECTID 113, IPEDS 122436) |
| Rulebook | Peer benchmark (BOG 2020, as published); targets: `targets-SYNTHETIC-DEMO.csv` with `?demo=1` |
| Book / rung on open | Clery book; then Space → Lecture for moment 2 |
| Term | FA2026 |
| Public-property band | 50 ft |
| Theme | dark; pair `vt-gray` / `vt-gray-dark`; print light |

### 5.1 Prerequisites and vendoring

- **Library.** `cd strata && pnpm install && pnpm -r build`, once before the wave. In a wave only check that
  `strata/packages/map-controls/dist/` exists.
- **Map controls.** `node packages/map-controls/scripts/vendor.mjs <path-to>/app`, then
  `check-drift.mjs <path-to>/app` → OK.
- **Pinned builds.** MapLibre GL JS **4.7.1** from a pinned CDN build. No chart library (rungs are SVG).
- **No PDF library.** The exhibit comes from a small dependency-free writer (text + one JPEG of the map).

### 5.2 Build-time extract (`tools/extract.mjs`, run once per term)

1. **Campus** — D1 `where=OBJECTID=113&outSR=4326&f=geojson` (OID read from `returnIdsOnly`, T6/T9) →
   `data/campus.geojson` with `NAME, IPEDSID, C_Type, F_Type, Acres`. Fail on an `{error}` body.
2. **California campuses** — D2 layers 4 and 5, `where=1=1`, `outSR=4326`, `maxAllowableOffset=0.0005`,
   paged on the OID → `data/campuses-ca.geojson` (411 features, `layer`, `name`, `ipeds`, `c_type`); the
   noncampus lookup reads it (T3).
3. **Institution point** — D3 `UNITID='122436'` → `data/institution.json` (`UNITID, NAME, STREET, CITY, LAT,
   LON, SCHOOLYEAR`).
4. **Footprints** — D4, the polygon's bbox, `out tags geom`, `User-Agent` set, two attempts (T7); keep ways
   whose vertex-mean centre lies inside the polygon (outer ring in, holes out) → `data/footprints.geojson`
   (126; properties `osm_way_id, building, name, levels` — **no area property is written**) + `osm_base`.
5. **Housing hint** — `building ∈ {residential, apartments}` → `clery_hint: "housing-tag"` on the feature.
6. Every file carries `generated`, `vintage`, `source_url`, `licence`; the extract **fails** on a missing
   field, an empty polygon or zero footprints (then writes the "no public footprints" marker instead).

### 5.3 The SYNTHETIC-DEMO interior (`tools/make-sample.mjs`)

A seeded, deterministic generator over the extract's footprint list. **It never reads footprint area**;
CRV comes from the generated assignable area (÷ 0.62 net-to-gross × a generated $/GSF). Every row carries
`provenance = SYNTHETIC-DEMO`. Roles are fixed by OSM way id (named academic buildings; housing by tag,
plus way 31800427). Written verbatim — the offline suite holds §4.3 against its output:

```js
// tools/make-sample.mjs — SYNTHETIC-DEMO interior over the real footprint list. Never reads footprint area.
import fs from 'node:fs';
const B = JSON.parse(fs.readFileSync(process.argv[2], 'utf8')); // [{id, b (building tag), name}] from data/footprints.geojson
const seed = 20261117; let s = seed >>> 0;
const rnd = () => { s |= 0; s = s + 0x6D2B79F5 | 0; let t = Math.imul(s ^ s >>> 15, 1 | s); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; };
const pick = a => a[Math.floor(rnd() * a.length)];
const uni = (a, b) => a + (b - a) * rnd();
const byId = new Map(B.map(b => [String(b.id), b]));
const P = 'SYNTHETIC-DEMO', TERM = 'FA2026';
const LECTURE = { '31804288': 10, '182129879': 14, '31840754': 12, '31840596': 16, '1202894488': 14, '31800789': 8, '31803684': 10, '179179307': 6, '31800888': 6, '1190258268': 8, '31844318': 8, '31841730': 0 };
const LABS = { '31844318': [['0400', 8], ['1900', 8]], '31841730': [['0901', 6], ['0700', 4]], '31800888': [['1200', 5]], '1206761340': [['1200', 3]], '31803684': [['0700', 3]], '31804288': [['1000', 2]], '1202894488': [['0500', 2]] };
const RESEARCH = { '31801147': 14, '31844318': 6 };
const OFFICE = { '260541744': 70, '31844740': 40, '157491900': 30, '31804288': 22, '182129879': 26, '31840754': 24, '31840596': 30, '1202894488': 28, '31800789': 16, '31803684': 14, '179179307': 8, '31800888': 14, '31844318': 18, '31841730': 14, '31801147': 12, '1206761340': 8, '1190258268': 10 };
const CONF = { '31803563': 10, '31844740': 6, '1202894488': 3 };
const HOUSING = B.filter(b => b.b === 'residential' || b.b === 'apartments').map(b => String(b.id)).sort((a, b) => Number(a) - Number(b)).concat(['31800427']);
const rooms = [], sched = [], fca = [];
let rn = 0;
const room = (bid, ficm, asf, stations) => { const r = { building_id: bid, room: String(100 + (++rn)), ficm_code: ficm, asf: Math.round(asf), stations, provenance: P }; rooms.push(r); return r; };
const meet = (r, hoursTotal, occLo, occHi, kind, top) => { let left = hoursTotal, k = 0; while (left > 0.01) { const h = Math.min(left, pick([1.5, 2.5, 3, 3.75])); left -= h; k++; sched.push({ section: `${kind}-${r.building_id}-${r.room}-${k}`, building_id: r.building_id, room: r.room, term: TERM, weekly_hours: +h.toFixed(2), enrolled: Math.max(4, Math.round(r.stations * uni(occLo, occHi))), top_code: top || '', provenance: P }); } };
for (const [bid, n] of Object.entries(LECTURE)) for (let i = 0; i < n; i++) { const st = pick([20, 24, 30, 35, 40, 45, 60, 80, 120]); const r = room(bid, '110', st * uni(21, 25), st); meet(r, uni(22, 36), 0.55, 0.75, 'LEC'); if (rnd() < 0.25) room(bid, '115', uni(80, 200), 0); }
room('31840596', '110', 30 * 22, 30); room('182129879', '110', 24 * 22, 24); // two classrooms with no meetings — room use counts them
for (const [bid, list] of Object.entries(LABS)) for (const [top, n] of list) for (let i = 0; i < n; i++) { const st = pick([16, 20, 24, 28]); const r = room(bid, '210', st * uni(48, 62), st); meet(r, uni(12, 24), 0.62, 0.85, 'LAB', top); if (rnd() < 0.4) room(bid, '215', uni(120, 300), 0); }
for (const [bid, n] of Object.entries(RESEARCH)) for (let i = 0; i < n; i++) room(bid, pick(['250', '250', '255']), uni(400, 1100), 0);
for (const [bid, n] of Object.entries(OFFICE)) for (let i = 0; i < n; i++) room(bid, rnd() < 0.85 ? '310' : '315', uni(110, 260), 0);
for (const [bid, n] of Object.entries(CONF)) for (let i = 0; i < n; i++) room(bid, '350', uni(250, 900), 0);
for (const a of [14000, 9000, 7500, 5200, 3100]) room('1190258268', pick(['410', '420', '430']), a, 0); room('1190258268', '455', 1400, 0);
for (const a of [2600, 1500, 900]) room('1190258268', '530', a, 0); room('1190258268', '535', 450, 0);
for (const bid of ['31844740', '157491900', '1576802850']) for (let i = 0; i < 6; i++) room(bid, pick(['610', '620', '630', '680']), uni(600, 2400), 0);
for (const bid of HOUSING) { const n = 4 + Math.floor(rnd() * 20); for (let i = 0; i < n; i++) room(bid, '910', uni(180, 420), 0); }
sched.push({ section: 'LAB-31844318-X-1', building_id: '31844318', room: rooms.find(r => r.building_id === '31844318' && r.ficm_code === '210').room, term: TERM, weekly_hours: 3, enrolled: 14, top_code: '0950X', provenance: P }); // TOP not in the table
const asfBy = {}; for (const r of rooms) asfBy[r.building_id] = (asfBy[r.building_id] || 0) + r.asf;
for (const [bid, a] of Object.entries(asfBy)) { const gsf = a / 0.62; const crv = Math.round(gsf * uni(520, 760) / 1000) * 1000; let fci = Math.min(0.45, Math.max(0.005, 0.07 + 0.045 * (rnd() + rnd() + rnd() - 1.5) * 2)); fca.push({ building_id: bid, crv_usd: crv, dm_usd: Math.round(crv * fci / 1000) * 1000, assessed: '2026-06-30', provenance: P }); }
const campus = { term: TERM, fte_instructional_staff: 410, dge: 8900, small_district: false, provenance: P };
// then: assert every role id is in byId (fail loudly — T10), write sample/*-SYNTHETIC-DEMO.csv and the crosswalk (identity)
```

Outputs `sample/rooms-SYNTHETIC-DEMO.csv`, `schedule-…`, `fca-…`, `campus-…`, `crosswalk-…` (building_code =
osm_way_id) and `targets-SYNTHETIC-DEMO.csv` (§4.4). The CSV `building_code` is the way id as a string.
**Note:** the role objects use integer-like string keys, so `Object.entries` walks them in ascending numeric
order — keep the code verbatim or the PRNG sequence (and §4.3) changes.

**Corrections from the build (3c-1, 2026-11-17).**
- **The lecture rate is the unrounded formula value, 63.13…, not the printed 63.1.** §4.3's `68,670` / `198.6 %` /
  `164.8 %` come from `20 ÷ (48 × 0.66) × 100 = 63.131…` (the generator prototype's arithmetic); `63.1 × 108,774 ÷ 100`
  is 68,636 → 198.7 %. The card prints `rate = 20 ÷ (48 × 0.66) × 100 = 63.13 ASF per 100 WSCH (printed in the policy as
  63.1)` and `load = 63.13 × 108,774 ÷ 100 = 68,670`. §2.1's sketch line and §6 demo moment 2 (`63.1 × 108,774 ÷ 100 =
  68,670`) should read `63.13 × …`.
- **The TOP-excluded lab section is excluded from lab WSCH under both rulebooks.** §4.3's targets lab load 42,387 /
  125.4 % uses lab WSCH 11,560, i.e. without `LAB-31844318-X-1` (42 WSCH); counting it under the targets rulebook ("TOP
  codes are ignored") gives 125.0 %. The build keeps one lab WSCH figure (11,560) for both rulebooks; §2.3's sentence
  "Under the targets rulebook, TOP codes are ignored" holds for the *rate* (one rate for all labs), not for which
  sections count.
- **Room use and the peer arithmetic do count that section** (it is scheduled in a lab room): lab room use 17.4 h and
  WSCH/station 12.72 include it, as §4.3 does.
- **`targets-bad.csv` needs a third bad row** for "3 rows listed": the build adds a non-number (`office.asf_per_fte,two
  hundred`) beside the unknown key and the 140 % occupancy; the missing `lecture.hours_per_week` is the incomplete state,
  not a rejected row.
- **`server.mjs` traversal:** `new URL()` already normalises `/../` and `/%2e%2e/` to the root, so such paths resolve
  *inside* the app (404), not 403; the suite asserts containment.
- The extract was run with `--from-file` on the saved Overpass answer (osm_base 2026-11-17T06:30:32Z, no Overpass
  call); CSCD layers 4/5 and NCES EDGE were read live (145 · 266 · OBJECTID 460) and matched §4.1.

**Corrections from the build (3c-2, ED.20, 2026-11-17).** Where the panels-and-live build had to differ from §2 / §5 / §6,
and why.
- **Two export columns added.** SR-1 requires `extract_loaded` on every CSV row but §5.8's rung/ledger list omits it — the
  CSV carries §5.8's 27 columns in order **plus `extract_loaded` after `extract`**. The Clery CSV carries §5.8's 11
  columns **plus `polygon_vintage, footprint_osm_base`** (the buckets are built from those two vintages; "a vintage on
  every figure"). §5.8 should list them.
- **Provenance is never mixed.** Rows carry `provenance`; a file whose rows are all SYNTHETIC-DEMO merges into a
  SYNTHETIC-DEMO extract **kind by kind** (so the fixtures in `test-fixtures/` reach their designed states inside
  `?demo=1`), while a local file over a SYNTHETIC-DEMO extract (or the reverse) **clears the other set first** and says
  so. The extract computes once **rooms + schedule + campus** are present ("extract incomplete — schedule.csv, campus.csv
  needed"); `fca` and `crosswalk` are optional (no FCA → Condition grey "no FCA loaded — not assessed"; no crosswalk →
  every building "not mapped", still counted). Files are recognised by **header**, not name.
- **SR-3, a bug found and fixed in the build:** the first cut kept the raw file text (with `instructor` /
  `student_name`) in memory for local saving. `readExtractFiles()` now keeps only the table **re-serialised after the
  strip**; both suites assert no name survives in rows, the kept copy, the bus or storage.
- **Local state.** `?demo=1` never reads **and never writes** `localStorage` (a demo session's confirmations live in the
  page only, said on screen). Without demo: rulebook, band, term, the *local* extract (stripped copy), the targets file,
  Clery confirmations and locally-added noncampus rows are kept under `campus-operations:v1`, labelled "local — not
  shared", with "Forget local data". Loading a targets file switches the rulebook to "Your adopted targets".
- **Clery "Confirm locally" lives on the card (whole bucket) and on each ledger row (one property)** — not as a button
  inside the rail's bucket row (a button cannot nest in the rung button). The rail row turns solid "confirmed locally
  <date> — local — not shared" when all its rows are confirmed, "N of M confirmed locally" when some are. A noncampus
  property the database does not know is added on the card (name only), confirmed locally, exported with `method =
  added locally`. Confirmations are keyed per **bucket × property**, so confirming housing leaves the same buildings'
  on-campus rows suggested.
- **Clery bucket filter (connection 10):** housing → only its 19 buildings drawn, band hidden; noncampus → no footprint
  drawn; public property → **only the band**; on campus / none → everything.
- **Movers for the other books** (§2.1 said only "≤ 10 buildings by the rung's quantity"): Utilization — buildings by
  their own room use / scheduled station occupancy, **lowest first**, each with its room count and line state;
  Condition — building FCI, **highest first**, "over the line" marked; Clery — the bucket's properties, named first.
  "+N more" is the movers' expansion (Esc step 3).
- **Ledger "row = adopt / release"** is read as connection 7: a row's name zooms to and flashes the building, a second
  click releases. Sort: the rung's quantity · name · rooms · FCI; 200-row cap with "+N more"; rooms expand per building
  (term-scoped hours and WSCH, non-assignable "not summed").
- **Esc step 6 "clear the selected rung"** leaves no rung selected (card: "Pick a rung"; Space map outline only; Clery
  unfiltered) — it never clears a file or a confirmation.
- **Connections are traced, not bussed.** The house build has no `ActionBus`; each handler calls `trace(n, …)` (ids
  and labels only, never a row value) into `state.bus`. `ui.mjs` holds the 14-row table; the offline suite asserts every
  handler and `trace(n` exists and drives 13 of 14 headless — **connection 6 (map click) needs `queryRenderedFeatures`
  and is left to the browser suite (3c-3).**
- **The exhibit is WinAnsi text:** "→" prints "->", "×" prints "x", "≈" "~" (T1's PDF regex is
  `§57020 -> BOG Policy 2020 (formerly §570NN`). CSV values carry 2 decimals (198.58), FCI 4.
- **The offline suite boots the shipped inline module headless** on a stub DOM (the two vendored imports swapped for a
  stub; nothing else) — not a browser; the map canvas, the JPEG snapshot, resize by pointer and the phone layout are
  3c-3's.
- **The live suite** asserts the contracts (200 + ACAO for `http://localhost:8196`, OID from `returnIdsOnly`, OBJECTID
  113 = IPEDS 122436 MAIN CAMPUS, T9 "query failed", both CCC PDFs 200 after the 301) and re-derives §4.2 / §4.3 from the
  shipped files; counts, sizes, dates are **reported** as drift (none on 2026-11-17). The 13 LII pages are assertions
  when reachable and reported when not.
- §6 demo moment 2's card line is corrected below to `63.13 × 108,774 ÷ 100 = 68,670` (the 3c-1 finding); §2.1's sketch
  line now reads `63.13 ×` too (fixed at ED.20 close).

**Corrections from the build (3c-3, ED.21, 2026-11-17).** Where the browser suite (`drive.mjs`) and the screenshots in
`app/shots/` made the build differ from §2 / §5 / §6, and why. Each fix has a browser assertion; the ones that can be held
without a browser are in the offline suite too (section 15, "3c-3").
- **Theme pair confirmed: `vt-gray` / `vt-gray-dark`** (§2.5 proposed it "to be confirmed by screenshot"). The same Space →
  Lecture view on `osm` / `osm-dark` (`shots/v2-pair-compare-light-osm.png`, `v2-pair-compare-dark-osm-dark.png`) draws every
  building itself, paints parks green and scatters POI icons — the app's footprint classes compete with the basemap's own.
  On the gray pair (`v2-dark-space-lecture-vt-gray-dark.png`, `v2-light-space-lecture-vt-gray.png`) only the app's classes carry
  colour. `osm` stays one gallery click away (an explicit pick survives a theme change — asserted).
- **The dark Space ramp is replaced, and the Space classes fill at 190/255.** §2.4's dark ramp `#1b3a52 · #24587a · #3a7ea3 ·
  #69a9c9 · #a9d3e6` at 90/255 all but vanished on `vt-gray-dark` (the two darkest classes were invisible, the rest one muddy
  blue). Now `#2a4f66 · #3b7396 · #5d9cc4 · #93c6e3 · #d2ebf7` (each step ≥ 1.3:1 in luminance — offline check) at
  `SPACE_ALPHA = 190/255` in both modes (the light ramp keeps §2.4's colours). Utilization, Condition and Clery keep 90/255 /
  40/255 as §2.4 says. The legend swatches use the same alpha.
- **The CSCD closed-campus note is painted on the map itself** (`#map-note`, bottom-left above the imperial scale bar), as §2.1's
  skeleton draws it — 3c-2 had it only in the legend, so closing the legend removed it. The legend keeps its own copy on
  desktop. **The legend opens expanded on desktop** (the classes are read at first paint) **and collapsed on phone** (≤ 640 px —
  open it would cover most of a 45 vh map); the phone legend is top-anchored, clear of the note and the
  scale bar, and drops its CSCD line because the note sits right under it.
- **Legend placement:** `right: 52px` (it overlapped the cluster column and clipped its own text against it), `bottom: 40px` (clear
  of the ⓘ attribution), `max-height: calc(100% − 50px)` (no hidden scroll at 1920 × 1080). **The ledger opens ~220 px** (body
  `max-height: 180px`) as §2.1 says — 3c-2's 320 px squeezed the map to its 360 px minimum.
- **The body grows with its content** (`min-height`, not `height`; `.work { flex: 1 1 0; min-height: 580px }`). At 1440 × 900 a
  fixed-height body let the card + movers (map ≥ 360 + card 220) spill over the ledger header (`shots/v2-laptop-1440.png`, before
  the fix); now the page scrolls and the footer stays sticky.
- **About opens on the left, over the rail** — never over the cluster or an open drawer (it covered both, top-right, in
  `v2-esc-setup.png`); the Export menu stacks above it. Esc order is unchanged.
- **Phone vintage chips are one horizontally scrolling line** (keyboard-focusable group). 3c-2's `max-height: 3.2em; overflow:
  hidden` clipped the whole SR-1 row to a sliver at 390 px.
- **Keyboard:** the controls' L / B / G / F shortcuts now reach `controls.handleKey` while a button has focus (e.g. the cluster's
  own legend button after a click); only grips and sliders keep their keys. 3c-2's guard swallowed them on any focused button.
- **Small text fixes seen in the screenshots:** a grey rung printed its words twice ("no inventory loaded / no inventory
  loaded") — the state line now adds only what the value does not say; the counterfactual reads "line at 100 % · base 101.9 %";
  a targets rung no longer names the adopted file twice (citation and version).
- **The glossary is back** (§1.6 lists it among what v1 got right; 3c-2 had not carried it): 21 abbreviations in About (ASF,
  WSCH, FICM, FCI, DM, CRV, FCA, FTEF, DGE, TOP, CSCD, IPEDS, UNITID, NCES, BOG, CCC, FUSION, OSM, ODbL, ASR, Clery), none citing
  a repealed §570NN as live law (v1's did).
- **First paint:** warm 2,654 ms on the final run (1,422 ms on the run before; < 3 s asserted), cold 5,856 ms (5,903) (printed, not asserted — a fresh profile fetches MapLibre from
  unpkg and the vector style and tiles cold).
- **Contrast in the browser** (§2.4 asks for it): token pairs from the computed CSS variables — worst light **5.29** (`--nodata` on
  `--bg`), worst dark **6.79** (`--nodata` on `--panel`), exactly §2.4's table; real painted text over its composited background
  (each colour painted to a 1×1 canvas) — worst light **5.67**, dark **6.68** (`.r-cite` on the selected rung's tinted ground).
- **Two states are reached through the DevTools Fetch domain**, not fixtures: "No public footprints" (footprints.geojson answered
  with an empty collection) and "Data file missing" (campuses-ca.geojson → 404). "No load in this term" uses a two-term schedule
  written by the suite (an SP2027 lecture section), "Not assessed" an FCA file without three buildings.
- **Not carried from v1, with reasons** (the full table is §6.2): the runtime campus picker over all CSCD campuses, the "Get
  footprints from OpenStreetMap" offer and every runtime ArcGIS read (SR-4: no runtime service read); the BOG 2010 rulebook
  (superseded); typed DGE / FTEF (they come from the campus file, with its provenance); the second map; the coordinate status bar;
  "Copy link" (the address bar holds the deep link at every change — connection 14).

**Corrections from the build (3c-4, ED.22, 2026-11-17).** The last browser pass's leftovers, each found by looking at
`app/shots/` and each with a browser assertion (offline too where it can be held — `test-render.mjs` section 15, "3c-4").
- **The card + movers strip opens to its content.** At 1920 × 1080 (demo moment 2,
  `shots/v2-demo-2d-maher-off-line-targets.png`) the derivation's last bullet ("Your adopted targets — … line adopted …") was
  cut mid-glyph by the ledger, and the movers' last row too. §2.1's **220 px is now the floor**: `fitUnder()` (called from
  every movers render and on resize) sets the strip to the taller of the card's and the movers' content, clamped to
  `CARD.open … CARD.max` (220–420). Once the reader drags or keys the grip, their height wins for the session. Past 420,
  or at a smaller reader-chosen height, the card scrolls inside itself with a thin visible scrollbar (asserted: at the
  160 px minimum the last bullet can be reached by scrolling). The work area's min-height follows the strip,
  `max(580px, calc(var(--map-h, 360px) + var(--under-h)))`, so a taller strip never spills over the ledger (it did at
  1440 × 900 on the first try — caught by D3). **At first paint and on a window resize the map gives the strip what it needs
  and is then held at that height** (`--map-h`; the fit runs in a microtask after the whole render pass, because the
  card is drawn before the ledger). While the reader works, a taller strip pushes the ledger down (a few px at most at
  1920 × 1080, moment 2) instead of shrinking the map, and the grips call `map.resize()`
  only when the map's box really changed. A first cut resized the map on every selection; the resize cleared the canvas,
  and D5/D6 then read 0 painted features for the selected outline and the flash in 3 of 5 runs. Moment 2 now opens the
  strip at ~286 px, first paint (Clery movers) at 280 px.
- D6's connection-7 check now polls `queryRenderedFeatures` inside the flash's ~1 s life (12 × 80 ms), not one read
  350 ms after the click. On a loaded machine the z18 frame carrying the flash can land after that single read.
- **The Export ▾ menu and the map drawer are one at a time** (§2.5 Drawer). They share the top-right corner; the menu
  dropped over the open drawer's top. Opening the menu calls `controls.closeAll()`. A drawer opening by any path (a
  cluster button, the L / B keys, `openDrawer`) closes the menu, through a `MutationObserver` on the drawer's `hidden`
  (`@strata/map-controls` 1.0.4 has no drawer callback — a library gap, §7). The Esc order is unchanged. D11's chain now
  starts popup → Export menu → About …, and a separate assertion proves Esc closes an open drawer before About.
- **Phone legend:** in the 3c-4 runs it fits without an inner scroll (`scrollHeight == clientHeight` = 253 px at 390 ×
  844, last line painted — now asserted). The legend, card and movers carry `scrollbar-width: thin` and
  `overscroll-behavior: contain`, so a smaller window scrolls them visibly, and on purpose.
- **Found by looking (item d):** the closed phone bottom sheet showed a cut strip of the rail's first line under its
  handle (`shots/v2-phone-390-legend.png`, 3c-3). Fixed with `.rail:not(.open) > :not(.sheet-toggle) { visibility: hidden }`
  (also keeps the closed content out of the tab order). Asserted closed and open. Headless Chrome also left
  `downloads.htm (n).crdownload` stubs in `shots/` (11 of them); `drive.mjs` now deletes `*.crdownload` at the end of a run.
- Looked at and left as designed: the desktop legend keeps its own copy of the CSCD note beside the map note (T5 —
  the legend is the readable copy, the map note the always-visible one). The rail's last rung under the light/dark Space
  view is cut by the rail's own scroll edge (a scrolling column, reached by scrolling). The Export menu, while open, lies
  over the legend's title row (a transient menu over a static panel, never over the cluster or a drawer).
- **First paint (3c-4):** final run warm **1,465 ms**, cold **4,962 ms**. Across the 3c-4 runs warm was 1,381–3,230 ms. The
  < 3 s assertion failed once, at 3,230 ms, on a run where only VersaTiles tile latency differed. Cold was 3,191–10,477 ms
  (printed, not asserted). **Final network log:** 1,532 requests (page + workers): localhost 788 · tiles.versatiles.org 551 ·
  tile.openstreetmap.org 57 · basemap.nationalmap.gov 21 · unpkg.com 46. Zero to OpenFreeMap, a geocoder, Overpass,
  ArcGIS / NCES or cccco.edu, and no POST. 0 failed loads, 0 forgiven, 1 designed 404. One intermediate run had 8 console
  errors that did not recur; that run was never counted as a pass.

**Corrections (ED.25, 2026-11-17) — names masked for the demo.** The demo campus is itself a sales target, so the user
ruled: keep the campus, mask its names in the screenshots and the live demo. `?mask=1` (with `?demo=1&mask=1`; off by
default, so every earlier assertion keeps its meaning) is a view flag beside §2.6 #14's seven URL keys (they are
unchanged; `mask=1` carries no row, target or confirmation). It is applied at ONE point, right after the data files load
and before anything derives a name (`ui.mjs` `maskNames`, pure): every named footprint becomes *Building NN* (named
footprints sorted by numeric `osm_way_id`, 01…34; the way that §4.3 calls Maher Hall, 31840596, is **Building 13**;
unnamed ones stay "unnamed — OSM way …"); the institution's `NAME` and the campus polygon's `NAME` (and its
`campuses-ca` row, OBJECTID 113 / IPEDS 122436) read *Private campus (demo)*; the institution's `STREET` reads *street
masked for the demo*; the basemap's text layers are hidden (the street names around the campus name it — re-applied on
every `styledata`, so a theme or basemap swap keeps them hidden; a raster basemap with baked-in labels, e.g. OpenStreetMap,
is not masked and is not on the demo path). A header chip says *names masked for the demo*; About says what is masked.
**The data files are unchanged**; OSM way ids, IPEDS 122436 and every number stay. Verified: offline +34 (mapping,
determinism, Building 13, renames, no real name in any element, map source, popup, layer row or the three exports, base
labels hidden, nothing changes without the flag); browser D17 +23 (moment 3 by the masked label, page text / attributes /
URL, Layers drawer, campus + institution + building popups by real clicks, basemap labels after a theme flip, the three
real downloads). The hand-off (`handoff/campus-operations/`) runs and is re-shot at `?demo=1&mask=1`.

### 5.4 Files

```
app/
  index.html          shell (header + banner, rail, map, card, movers, ledger, footer); one inline module → globalThis.__app
  styles.css          tokens (§2.4), skeleton (§2.1), print (light, banner kept), phone layout
  layers.mjs          LayerDescriptors (6 layers + 3 cited absences), MAP_CONTROLS_SPEC (§2.5), popupInfo, band geometry
  rack.mjs            pure: rulebooks, FICM map, capacity, WSCH, load, ratios, utilization, FCI, counterfactual, Clery buckets, peer card (§2.3); no DOM
  rulebook.mjs        the BOG 2020 constants + 33-row lab table (§4.2), each with its "formerly §570NN" label
  targets.mjs         the targets file parser (§2.3 shape, rejected rows, incomplete sets)
  extract.mjs         the institution's files: CSV parse, column strip (SR-3), header recognition, merge, crosswalk join, term scope
  ui.mjs              pure page logic: the 14 connections, Esc order, URL keys, local state, Clery list, ledger, movers (3c-2)
  exhibit.mjs · pdf.mjs   export: exhibit PDF + rung/ledger CSV + Clery CSV (§5.8)
  server.mjs          static server; port from argv/env, refuses a port outside 8196–8198
  test-rack.mjs       live suite · test-render.mjs offline suite · drive.mjs browser suite (CDP 9196)
  tools/extract.mjs · tools/make-sample.mjs · tools/read.mjs (the live suite's ArcGIS reader; {error} → "query failed")
  map-controls/       vendored 1.0.4, never edited
  data/               campus.geojson · campuses-ca.geojson · institution.json · footprints.geojson
  sample/             rooms · schedule · fca · campus · crosswalk · targets — all *-SYNTHETIC-DEMO.csv
  test-fixtures/      targets-bad.csv · schedule-with-names.csv · rooms-unmatched.csv · rooms-no-av.csv
  shots/              screenshots + the demo PDF
  README.md           building-apps.md §5
```

### 5.5 Loading the institution's files (`extract.mjs`)

- Shapes as §4.5; header names matched case-insensitively; UTF-8 with or without BOM; CRLF or LF.
- **Strip** any column matching `/name|instructor|faculty|student|email|id_number/i` before parsing rows,
  and report it (SR-3).
- `ficm_code` must be 3 characters (`110`, `WWW` …); anything else → row rejected and listed.
- Join `building_code` → `osm_way_id` through the crosswalk (T10); unmatched rows still count in campus
  rungs, flagged "not mapped".
- The **term picker** lists the terms in `schedule.csv`; load uses the selected term only (T13).
- Nothing is sent anywhere; `?demo=1` loads `sample/` and **never reads `localStorage`**.

### 5.6 `rack.mjs` — the domain (pure, no DOM)

- `ficmFamily(code)` → `lecture | lab | research | office | library | av | other | nonassignable` (§2.3 table).
- `capacity(rooms, family, { drop })` → Σ ASF, the dropped building's rooms removed.
- `wsch(schedule, rooms, family, term)` → `{ value, skipped }` — every section, the dropped building's included.
- `benchLoad(family, wschByTop, campus)` / `targetLoad(family, wsch, targets, campus)` → `{ value | null, reason }`.
- `ratio(cap, load)` → `{ pct | null, state: meets | short | nodata | no-target | incomplete, distance }`.
- `roomUse(rooms, schedule, family)` · `stationOcc(rooms, schedule, family)`.
- `campusFci(fca)` (ΣDM ÷ ΣCRV) · `fciBand(x)`.
- `cleryBuckets(campus, footprints, rooms, campusesCa, bandFt)` → four rows, each `{ count, basis, status: "suggested" }`.
- `peerCard(rooms, schedule)` → `{ classroomPct, labPct, rounded }` on the report's arithmetic (T12).
- `derivation(rung, rulebook, scenario)` → the printed lines.

There is **no function that takes a footprint geometry or area and returns square feet**, and no function
returns a Clery determination. Every return value carries `sourceKind` and the term or vintage.

### 5.7 `layers.mjs`, the rail, the card, the ledger

- **Layers** (top first) as §2.5. The **public-property band** is the campus polygon's outer rings drawn as a
  dashed line whose **width and offset are metres converted to pixels by zoom** (`line-width` and
  `line-offset` as `["interpolate", ["exponential", 2], ["zoom"], 10, w10, 22, w22]` with
  `w = feet × 0.3048 ÷ (156543.03 × cos(lat) ÷ 2^z)`; offset = w ÷ 2 to the ring's outside, by its winding).
  Its acreage is the card's "≈ perimeter × width".
- **Popups** as ESRI `popupInfo`: building — name (or "unnamed"), OSM way id, building tag, rooms by FICM
  family with ASF, FCI and band, Clery bucket + basis; campus land — name, IPEDS id, C_Type, acres, CSCD
  note; institution — UNITID, address, school year.
- **Rail** — the rulebook switch, book tabs (Clery first), rungs per §2.1, the peer card under Space.
- **Card** — the rung's lines (base, then the counterfactual if any), the citation, the term.
- **Ledger** — buildings (name · way id · ASF by family · rooms · room use · FCI · Clery bucket), expandable to
  rooms; capped at 200 rows with "+N more".

### 5.8 The exports

- **Exhibit PDF** "Space-committee exhibit — screening only" (+ "— SYNTHETIC-DEMO" when it is): page 1 — map
  snapshot, the rulebook and version, the rack as a table (rung · citation · value · line · distance ·
  state); page 2 — the selected rung's derivation (base and counterfactual), the movers; page 3 — the Clery
  property list (suggested / confirmed locally) and the peer card; last block — Sources and Standards named;
  footer on every page: the not-of-record sentence, rulebook, extract term and date.
- **Rung/ledger CSV** (UTF-8 with BOM, CRLF). First line `# not_of_record: <sentence>`. Columns: `row_kind`
  (`rung` · `building` · `room`)`, rung, rulebook, rulebook_version, citation, building_code, osm_way_id,
  building_name, ficm_family, asf, stations, weekly_hours, wsch, capacity, load, value, line, distance,
  state, source_kind, scenario, term, fca_assessed, extract` (`local` · `SYNTHETIC-DEMO`)`, polygon_vintage,
  footprint_osm_base, generated`.
- **Clery property CSV.** First line the same. Columns: `property_id` (OSM way id, CSCD OBJECTID or
  `band`)`, name, bucket` (`on campus` · `on-campus student housing` · `noncampus` · `public property`)`,
  basis` (`suggested from public polygon/footprint tags` · `suggested from inventory FICM 900 rooms` ·
  `confirmed locally`)`, confirmed_on, method` (`centre in polygon` · `tag` · `buffer`)`, width_ft, acres,
  clery_calendar_year, extract, generated`.
- Filenames `campus-exhibit_<SYNTHETIC-DEMO_>?<yyyy-mm-dd>.pdf`, `campus-rack_…csv`, `campus-clery_…csv`.

### 5.9 Local state and the optional write-back

The rulebook pick, the targets file, the extract, the crosswalk, the band width and the Clery
confirmations live in the page and `localStorage` (every read and write in try/catch; the app renders
without it), labelled **"local — not shared"**. The URL carries the keys of §2.6 #14 only. `?demo=1`
never reads stored state. **Optional write-back (documented, never in the loop):** a building layer with
`rung`, `value`, `state`, `term`, `rulebook` to the **institution's own** writable ArcGIS through
`@strata/auth-arcgis` (`assertEsriBackend`; short-lived, referer-bound token; no password stored or
printed). Without it, the CSV is the hand-off.

### 5.10 Run

1. `node tools/extract.mjs` — once per term (Overpass build-time only)
2. `node tools/make-sample.mjs data/footprints.geojson` — demo only
3. `node server.mjs 8196`
4. open `http://localhost:8196/?demo=1` — or `?demo=1&mask=1` for a sales demo: building, institution and campus names
   masked, basemap street labels hidden, data unchanged (ED.25, §5.3 "Corrections (ED.25)")

## 6. Verify the app

The three harnesses of `building-apps.md` §3 and the build gate of §7. Each check below is a named
assertion. **As built (3c-4, 2026-11-17, after the last change):** offline **682 / 0** · live **104 / 104** (no drift) ·
browser **381 passed, 0 failed** with conformance **25 / 0** · `check-drift.mjs` **OK 1.0.4**. Every check listed here is held by one of the
three suites; what each browser section holds is §6.1.

**Offline (`test-render.mjs`, deterministic, on the extract + `sample/`):** `node --check` on every module first.
- `rack.mjs` reproduces §4.3 **exactly**: WSCH 108,774 / 11,560 / 120,334 and the 48-hour line; the five
  space rungs under both rulebooks; room use and occupancy; peer ◆ 54.32 % / 55.61 %; Maher Hall and Knauss
  counterfactuals (WSCH unchanged); FCI 0.085, worst 0.158, 10/17/11, 19 over 0.07; Clery 126 · 18 · +1 · 0 ·
  27.5 acres; the SHA of the generated interior.
- The CCC 2024 rows reproduce with the rounding (31.45, 191.54, 45.74, 168.67) and fail without it (T12).
- **T1:** every benchmark rung's citation matches `/§57020 → BOG Policy 2020 \(formerly §570\d\d/`; no bare
  "§57028" in rendered text or exports.
- **T8:** no module exports a function that reads a footprint's geometry or area into ASF/GSF (introspection +
  grep of `rack.mjs`, `extract.mjs`, `make-sample.mjs` for area calls); `footprints.geojson` has no area property.
- **States:** no inventory → space rungs `nodata` (never 0); `rooms-no-av.csv` → AV 0 % "no rooms of this kind";
  targets missing library → "no target adopted"; `targets-bad.csv` → 3 rows listed, lecture "incomplete";
  `rooms-unmatched.csv` → listed, still counted; TOP 0950X excluded and listed.
- **SR-3:** `schedule-with-names.csv` → `instructor` and `student_name` stripped and reported.
- **SR-6:** every value carries `sourceKind`; the counterfactual never overwrites base.
- **Exports:** not-of-record sentence in both CSV first lines and every PDF page footer; columns exactly §5.8;
  `extract = SYNTHETIC-DEMO` and renamed files in demo; Clery CSV `basis` is never "determined".
- **Rendered text:** banned words absent; every rung shows its rulebook, version and term.
- **Map spec:** `check-drift.mjs` OK; no `openfreemap` string; every §3 OID read, never assumed.

**Live (`test-rack.mjs`, against the bound public sources):**
- D1–D3 answer 200 with ACAO for `http://localhost:8196`; counts (145 · 266 · CA 695), OIDs, `maxRecordCount`
  and last-edit dates match §4.1 (drift reported, not failed); OBJECTID 113 still `IPEDSID 122436`, `MAIN CAMPUS`.
- T9: the bad-field query returns an `error` object and the reader reports "query failed".
- D5/D6 `HEAD` 200 with the §4.2 sizes (a change → "policy or report changed — re-transcribe").
- §57020's LII page still current and §§57021–57032 still "[Repealed]" (a change → report).
- Overpass is **not** called by the live suite (rate limit); the footprint count is checked against the extract.

**Browser (`drive.mjs`, headless Chrome over CDP 9196) — general checks:**
- First paint from the extract within 3 s warm; cold printed.
- Map-controls conformance green: `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "imperial" } } })`.
- The rail, card and movers never cover the cluster or its open drawer; the scale bar and the CSCD note are
  not covered.
- Esc order: popup → drawer → Export menu → About → "+N more" → take-off-line → building → rung. *(As built: the drawer
  and the Export menu are one at a time — 3c-4 — so the chain meets one or the other; both orders are asserted.)*
- *(As built, 3c-4)* The card + movers strip opens to its content (220–420 px): the derivation's last bullet and the movers'
  last row are painted above the ledger at 1920 × 1080 and 1440 × 900; at the grip minimum the card scrolls inside itself.
- *(As built, 3c-4)* The Export menu and an open drawer never overlap (each closes the other, by click and by key).
- The rail, the drawer and the card resize by drag and arrow keys.
- Light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`; an explicit pick survives a theme change; print is light with
  the banner.
- Network log: no request to OpenFreeMap, a geocoder, Overpass, any ArcGIS service or cccco.edu at runtime.
- No sideways scroll at 390 px; contrast ≥ 4.5:1 re-measured in both modes.
- Every §2.7 state reachable; a data file blocked → "data file missing"; screenshots of the Clery book, the
  Lecture rung under both rulebooks, the counterfactual, Condition, the open basemap gallery (and
  `usgs-imagery`), light, phone — **looked at**.

**Sector checks:**
- **SR-2** footer on screen and every PDF page. **SR-1** header line 2 and every rung's term; peer ◆ says
  "different years".
- **SR-4** load every `sample/` and fixture file from disk → **0 requests** carry any row (every URL and body
  inspected); nothing from the files in the URL.
- **SR-3** stripped columns reported. **SR-5** the band is dashed and labelled a buffer. **SR-8** About lists the
  standards. CSCD closed-campus note visible at every zoom.

**Demo path (the three moments, in the browser):**
1. `/?demo=1` → Clery book: 126 · 18 (+1) · 0 · 50 ft ≈ 27.5 acres, all "suggested"; SYNTHETIC-DEMO banner —
   screenshot.
2. Space → Lecture: 198.6 % (peer benchmark), card prints `63.13 × 108,774 ÷ 100 = 68,670` and
   `136,369 ÷ 68,670 = 198.6 %`; switch to targets → 101.9 %; Maher Hall → Take off line → 84.5 % (164.8 %
   benchmark), base still shown; peer ◆ 54.32 % — screenshots.
3. Export ▾ → exhibit PDF + both CSVs with `SYNTHETIC-DEMO` in the names; the PDF text layer contains the
   title, the rulebook and version, the derivation lines and the not-of-record footer — saved to `shots/`.

### 6.1 Browser suite — what `drive.mjs` holds (3c-3, ED.21, 2026-11-17)

`CDP_PORT=9196 node drive.mjs 8196` (with `node server.mjs 8196`): **381 passed, 0 failed** at 3c-4 (371 / 0 at 3c-3) — including the map-controls
conformance (`runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "imperial" } } })`) **25 / 25** and
`checkDrift` OK. Sixteen numbered sections, each a real page in a fresh Chrome profile (1920 × 1080 unless said):

| § | What it proves (real clicks, keys, file inputs; read back from the painted page) |
|---|---|
| D1 | First paint warm 2,654 ms (< 3 s; 1,422 ms the run before) / cold 5,856 ms; Clery book first; **moment 1 on screen: 126 footprints · 18 (+1 from the inventory) · 0 · 50 ft ≈ 27.5 acres, all "suggested"**; SYNTHETIC-DEMO banner; eight SR-1 vintage chips; cluster zoom in · zoom out · home \| layers · basemap · legend · full screen, no tools; one imperial scale bar; legend with the CSCD note and ODbL; the CSCD map note; footer verbatim; `shots/v2-demo-1-orient-clery.png` |
| D2 | Conformance 25/25; gallery Follow the theme (on) · Recommended (with `usgs-imagery`, `osm` once, the vt-gray pair) · More basemaps = every catalog entry, no deny-listed card; an explicit `usgs-imagery` pick keeps every app layer; drift OK |
| D3 | Rail 400 px left of the map, card + movers under it (≥ 220 px, opened to their content — 3c-4), neither over the map, the cluster or the ledger; both drawers open inside the map and nothing is drawn over them; six layer rows top first; the same at 1440 × 900 |
| D4 | Rail grip 320–560, card grip 160–420, Layers and Basemap drawer grips 260–520 — pointer drag and Home / End / arrows, clamped, ARIA separators; sizes never stored |
| D5 | **Moment 2 on screen: Lecture 198.6 % → (targets) 101.9 % → Maher Hall by a real map click → Take off line → 84.5 % (base 101.9 % kept, plum "computed" chip) → (benchmark) 164.8 % (base 198.6 %)**; card prints `load = 63.13 × 108,774 ÷ 100 = 68,670` and `136,369 ÷ 68,670 = 198.6 %`; peer ◆ 54.32 % / 55.61 % "different years"; Library / AV "no target adopted", the benchmark never substituted; **3c-4:** the derivation's last bullet and the movers' last row painted above the ledger, and reachable by scrolling inside the card at the 160 px minimum |
| D6 | **All 14 connections fired by real input**, read from the trace: 1 radio · 2 tab · 3/4/5 rung · **6 a real click on Maher Hall's footprint → selected outline, building card, ESRI popup, `building=31840596` in the URL** · 7 movers row and ledger row → zoom + flash, second click releases · 8 take off line · 9 legend class hidden, counts unchanged · 10 housing bucket → 19 buildings, band hidden · 11 confirm all 19 locally · 12 band slider by arrow key (60 ft ≈ 33.x acres) and the term picker · 13 a targets file through the file input · 14 URL keys only; the trace holds no row value |
| D7 | Rulebook switch on Utilization (line 48 h → 30 h), Condition (0.10 → 0.07; 10 / 17 / 11 of 38, worst 0.158) and Space; `targets-bad.csv` → "target incomplete — missing lecture.hours_per_week" + "3 rows not read … the others stand" |
| D8 | No `?demo=1`: no inventory (grey, never 0 %); rooms only → "extract incomplete — schedule.csv, campus.csv needed"; the five local files → 198.6 %, "local — not shared", no banner; an unrecognised file and a 4-character FICM row listed; `schedule-with-names` → "removed at load: instructor, student_name"; **no name in the DOM, storage, kept tables, trace, URL or either CSV**; rooms-unmatched (3 rows on 2 buildings, still counted); rooms-no-av (AV 0 %, a real finding) |
| D9 | Clery "confirmed locally <date> — local — not shared" kept under `campus-operations:v1` (not in the URL), one row undone → "18 of 19", restored on reload, "Forget local data" clears it |
| D10 | **Moment 3:** three real downloads `campus-exhibit_SYNTHETIC-DEMO_<date>.pdf`, `campus-rack_…csv`, `campus-clery_…csv` saved to `shots/`; PDF (5 pages, map JPEG embedded): title "… — SYNTHETIC-DEMO", rulebook + version, not-of-record + rulebook + extract in every footer, the vintages, the derivation with the Maher Hall counterfactual, T1 citations (WinAnsi `->`), Standards named, no banned word; CSVs: BOM, CRLF, `# not_of_record`, columns exact, every row SYNTHETIC-DEMO with its vintages; Clery 146 rows |
| D11 | Legend show / hide (button and G); **3c-4: Export ▾ closes an open drawer, a drawer (cluster click, L key) closes the menu, the two boxes never overlap; Esc closes an open drawer before About**; **Esc order with real keys: popup → Export menu → About → "+N more" → take-off-line → building → rung**; further Esc never clears the extract, the targets or the 19 confirmations; About never covers the cluster, the drawer or the menu |
| D12 | Dark → light swaps `vt-gray-dark` → `vt-gray` and back; never written to storage or the URL; an explicit `osm` pick survives (its own `osm-dark`); token contrast 28 pairs and 100+ painted texts ≥ 4.5:1 in both modes (worst 5.29 / 6.79 tokens, 5.67 / 6.68 text); `@media print` light with the banner |
| D13 | Footprint only (88), not assessed (3 → "of 35 assessed"), no load in SP2027, TOP 0950X excluded, no public footprints, data file missing (the other layers stand, the Layers row says so) — each screenshotted |
| D14 | Phone 390 × 844: no sideways scroll; rulebook ▾ · book ▾ · Export ▾; map 45 vh; rail = bottom sheet opened by a real tap, tabs and rungs reachable; every header control and cluster button the top element; legend collapsed at first, opens inside the map clear of the note and scale, **fits without an inner scroll (3c-4)**; **the closed sheet paints only its handle (3c-4)**; ⓘ attribution clear of the scale bar and the note; footer under the sheet |
| D15 | `?demo=1`: zero Storage calls on the app's key through boot, a rulebook pick, a band change and a confirmation; storage blocked by the browser → boots, says "storage is unavailable — the page still works", a local extract still computes, no console error |
| D16 | SR-2 footer on screen; SR-1 every rung's version and term; SR-5 dashed band labelled a buffer; SR-8 the six Standards named in About; the glossary; no banned word in rendered text |
| D17 | **ED.25 `/?demo=1&mask=1`:** chip "names masked for the demo", mask=1 kept in the URL, every basemap text layer hidden (also after a theme flip); moment 3 by the masked label — movers "Building 13 23,216 ASF" (way 31840596) → take off line → 84.5 % / 164.8 %, card "Building 13 off line …"; no real footprint name, "University of San Diego" or "Alcala" in page text, attributes, title or URL, the Layers drawer ("Private campus (demo) · 193.527 acres"), the campus / institution / building popups (real clicks) or the three real downloads (PDF text, both CSVs) |
| final | **1,439 requests** across the run (page + workers): localhost 755 · tiles.versatiles.org 508 · unpkg.com 46 (MapLibre) · tile.openstreetmap.org 43 · basemap.nationalmap.gov 18 (the imagery pick). **0 Open-Free-Map · 0 geocoder · 0 Overpass · 0 ArcGIS / NCES · 0 cccco.edu / LII · 0 POST**; no request of the whole run carries a section id, a room row, a building name or a person name (SR-4); console clean (final run: 0 failed loads, 0 forgiven, 1 designed 404; the run before had 5 `ERR_HTTP2_PROTOCOL_ERROR` resets on versatiles tiles, each paired with MapLibre's "Failed to fetch" and forgiven) |

### 6.2 Old vs new (3c-3) — what v1 did, and what v2 does with it

v1 (`archive/v1-website/app/`, frozen, served read-only on 8199 and driven by `app/tools/compare-v1.mjs` at CDP 9199; its
Open-Free-Map style requests — 4 — were **blocked in the browser**, so its map shows the package's raster fallback). v1 first paint
2,622 ms, 55 requests, of which **8 runtime ArcGIS reads** (CSCD layers 4/5, a CSU Buildings FeatureServer). Its demo campus was
CSU Stanislaus (public), so no number is compared — only behaviour. Paired screenshots: `shots/v1-1-first-paint.png` ↔
`v2-demo-1-orient-clery.png` · `v1-2-rack-demo-loaded.png` / `v1-3-rack-rung-selected.png` ↔ `v2-demo-2a-lecture-benchmark.png` ·
`v1-5-property-book.png` ↔ `v2-clery-housing-filter.png` · `v1-6-standard-dialog.png` ↔ `v2-about-glossary.png` · `v1-7-light.png` ↔
`v2-light-space-lecture-vt-gray.png` · `v1-8-phone-390.png` ↔ `v2-phone-390.png`.

| # | v1 did | v2 | Where in v2 / why |
|---|---|---|---|
| 1 | The question: where the campus stands against every line, and which buildings move it | **kept** | §1.0; rail + map + movers |
| 2 | The rack: label · citation · value · signed distance per rung | **kept** | rail — now with a bar and a fixed line marker at the same x |
| 3 | Rungs grouped Space · Utilization · Condition | **kept** | book tabs, Clery first |
| 4 | Grey "no data" rungs, never 0 | **kept** | "no inventory loaded" (and the other grey states, §2.7) |
| 5 | "Show your work" — the formula with this campus's numbers | **kept** | derivation card, base and counterfactual |
| 6 | Load demo inventory · Load CSV… | **kept** | `?demo=1` · Load extract… · Load targets… |
| 7 | SYNTHETIC banner on the demo | **kept** | undismissable banner, chips, `SYNTHETIC-DEMO` in export names and rows, kept in print |
| 8 | Property record on click | **kept** | ESRI popup + building card (connection 6) |
| 9 | Property schedule (ASR geography appendix) + CSV | **kept** | Clery ledger + Clery property CSV (method, width, acres, vintages) |
| 10 | Confirm per property | **kept** | "confirm locally" per row and per bucket, local — not shared |
| 11 | Map legend | **kept** | per-book legend; a class hides on click, counts never change |
| 12 | Standard map controls, imperial scale | **kept** | one cluster (conformance 25/25), imperial scale bar |
| 13 | "Basemap could not be reached" note | **kept** | the controls' own basemap fallback note |
| 14 | Dark default with a theme switch | **kept** | dark default, light for print; the basemap pair follows |
| 15 | KPI tiles Capacity · Load · To the line | changed | the same numbers are the card's `cap` / `load` / ratio lines and the rung's distance — the tiles repeated them |
| 16 | Movers by ASF with inline bars | changed | ≤ 10 rows, "+N more", "take off line" per row; no bars (the rung draws the bar) |
| 17 | Room detail on a mover click | changed | building card + the ledger's room expansion |
| 18 | Room-level ledger (TOP, occupancy, FCI, Clery), sortable | changed | building ▸ room ledger scoped to the rung, 4 sorts, 200-row cap; TOP exclusions listed on the rail, occupancy is a rung |
| 19 | "Clear filters" | changed | Esc steps and a second click release — no button |
| 20 | Ledger CSV | changed | rung/ledger CSV: not-of-record first line, rulebook, vintages, `source_kind`, `scenario` |
| 21 | Term picker with "All terms" | changed | one term at a time — pooling terms double-counts the hours (T13) |
| 22 | Rulebook: BOG 2020 / BOG 2010 (superseded) | changed | Peer benchmark (BOG 2020 as published, not binding) / Your adopted targets; 2010 dropped — superseded, not comparable |
| 23 | Typed DGE / FTEF | changed | read from `campus.csv` with its provenance and term (SR-1), never typed |
| 24 | "§" dialog transcribing the policy table | changed | About "Standards named", each rung's citation and line, the card's derivation; v1's table labelled repealed §§ as live (T1) |
| 25 | "standards: BOG 2020 · as of" line | changed | eight SR-1 chips (rulebook, extract, FCA, CSCD, OSM, Clery year, local, offline extract) |
| 26 | 44 "i" hover tips | changed | one 21-term glossary in About (restored at 3c-3); hover-only tips are unreachable by touch and cited repealed sections |
| 27 | Two pages (rack / property book) | changed | one page; the Clery book first (§1.6) |
| 28 | Clery buckets in acres and % of acres, with "Unclassified" | changed | four 34 CFR 668.46 buckets, counts + basis, band in acres; "Unclassified" dropped — every footprint inside the polygon is an on-campus suggestion; campus acres on the campus layer row |
| 29 | Band width input + "Compute band" | changed | live slider 0–500 ft, dashed band, acreage updates (connection 12) |
| 30 | KPIs acres owned / confirmed % / public band | changed | rail rows: "N of M confirmed locally", band acres |
| 31 | Sites strip (main campus · off-campus · fit all) | changed | Home fits every part; off-campus land is the noncampus bucket (CSCD C_Type) |
| 32 | Status bar (lat/lng, zoom, WSCH, line) | changed | WSCH and the line printed at the top of the Space book; coordinates not shown — no question here is answered by one |
| 33 | Resizable rail · side · ledger | changed | rail, card and drawer resize by drag and keys; the ledger collapses instead |
| 34 | Footer attribution | changed | attribution control + legend ODbL line + the CSCD map note |
| 35 | "Exhibit" (browser print) | changed | Export ▾ exhibit PDF (map JPEG, footer on every page) + light print CSS with the banner |
| 36 | Phone: the controls stacked, the map off the first screen | changed | map 45 vh on the first screen, rail a bottom sheet, no sideways scroll |
| 37 | Campus picker over every CSCD campus (runtime query) | **dropped** | SR-4 — no runtime service read; the campus is fixed by the build-time extract |
| 38 | Second map on the property book | **dropped** | doubled the controls; its hidden canvas painted empty (§2.1) |
| 39 | "Get footprints from OpenStreetMap" (runtime Overpass) | **dropped** | build-time extract only (T7, SR-4) |
| 40 | "Copy link" button | **dropped** | the URL is rewritten at every change and round-trips (connection 14); the address bar is the link |
| 41 | Hover tooltip on the map | **dropped** | identify on click → popup; hover is unreachable on touch |
| 42 | Open-Free-Map basemap | **dropped** | deny-listed; `vt-gray` / `vt-gray-dark` by screenshot (§5.3, 3c-3) |
| 43 | Runtime CSCD + Buildings FeatureServer reads | **dropped** | SR-4 — public geometry is a build-time extract, checked by the live suite |
| 44 | i18n scaffold (English only) | **dropped** | English-only product decision (§2.8) |

**Kept 14 · changed 22 · dropped 8.** Nothing v1 did well is lost without a reason above; the one v1 strength 3c-2 had lost — the
glossary — is restored.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe):
- **T1:** California's community-college space standards live only in §57020; the old §§57021–57032 numbers
  are labels inside the BOG policy (and §57026 went in 1974).
- **T12:** the CCC Space Utilization Report rounds WSCH per station to a whole number and divides by 34.98
  for every college.
- **T10:** OpenStreetMap way ids are not stable building ids — join an inventory through a crosswalk pinned
  to `osm_base`.
- **T11:** building tags are not Clery categories (a building named "Apartments" tagged `education`).
- **T6** (second occurrence): an NCES EDGE MapServer layer JSON has no `objectIdField`; read it from
  `returnIdsOnly`.

**Traps found during the build (3c-1 … 3c-4)** — filed for `strata/docs/troubleshooting.md`
(§7 Rendering and the map · §8 Colour, theme and contrast · §9 Suites and verification):
- The lecture rate is the unrounded formula value (63.13…), not the policy's printed 63.1 (3c-1, §5.3) — recipe-local, kept here.
- SR-3: a first cut kept the raw file text (with name columns) for local saving; keep only the table re-serialised after the
  strip (3c-2, §5.3) — recipe-local.
- **A light-tuned sequential ramp vanishes on a dark gray basemap** (3c-3) — troubleshooting §8.
- **An app's "a button has focus" key guard swallows the map controls' shortcuts** (3c-3) — troubleshooting §9.
- **A fixed-height strip under the map cuts its last line at a larger viewport** (3c-3 at 1440, 3c-4 at 1920) — §layout.
- **A header dropdown and the map-controls drawer share the top-right corner** (3c-4; library gap: no drawer callback) — §layout.
- **A closed bottom sheet shows a sliver of its first line under the handle** (3c-4) — §layout.
- **Headless Chrome leaves `downloads.htm.crdownload` stubs in the download folder** (3c-4) — §browser.
- Second occurrences, noted there: the CSCD closed-campus note must be on the map, not only in a closable legend;
  `--hide-scrollbars` hides that a panel is scrolling.

**Library gaps (reported, not fixed):** `@strata/map-controls` has no drawer-open / drawer-change callback (the app watches
the drawer's `hidden` with a `MutationObserver`, 3c-4); a `standards-rack` / `derivation-card` widget pair (rungs with a fixed
line marker and printed arithmetic); `chart` has no reference line; the `button` → `buttonClick` and `views` →
`viewChange` emitters are pending in `<StrataApp>`; no widget draws a buffer band in feet without Turf.

## 8. Sources

**Data.** Every layer in §3 is in `.private/data_sources/data_sources_ca.md` after the sector merge:
- D1, D2: *Education & Campus — [EDU]* (CSCD 2025 entry, with the layer-4 note)
- D3: *Education & Campus — [EDU]* (NCES EDGE postsecondary 2025-26; the services root is in
  `data_sources_national.md`)
- D4: *Education & Campus — [EDU]* (OpenStreetMap buildings inside a campus polygon, via Overpass; the
  Overpass endpoint row already exists)
- D5, D6: *Recipe-verified external feeds — California-operated* (CCC Chancellor's Office documents)

| # | Authority |
|---|---|
| D1, D2 | GreenInfo Network — California School Campus Database 2025 (User Manual licence quoted §4.1) |
| D3 | U.S. Department of Education, NCES — EDGE postsecondary school locations 2025-26 |
| D4 | © OpenStreetMap contributors, ODbL — via the Overpass API |
| D5 | California Community Colleges Chancellor's Office — BOG Policy on Utilization and Space Standards, 2020 revision |
| D6 | California Community Colleges Chancellor's Office — 2024 Space Utilization Report (Nov 2024) |

**Standards and rules.**

| Instrument | Read on (2026-11-17) |
|---|---|
| 5 CCR §57020 (current); §§57021–57032 (repealed) | Cornell LII (§4.2) |
| BOG Policy on Utilization and Space Standards, 2020 revision | cccco.edu PDF (§4.2) |
| CCC 2024 Space Utilization Report | cccco.edu PDF (§4.2) |
| NCES FICM, 2006 edition (NCES 2006-160) | nces.ed.gov |
| 34 CFR 668.46, 668.41(e), 668.1 | Cornell LII (the federal register host refused this client) |
| FCI = deferred maintenance ÷ current replacement value; bands good < 0.05 · fair 0.05–0.10 · poor > 0.10 | a professional facilities journal (2018); bands from a 1991 business-officers' publication, quoted second-hand |
| IPEDS UNITID | NCES EDGE (as the join key only) |
| FUSION | foundationccc.org (as what the app is not) |

**Benchmarks.** The pages listed in §1.2, read 2026-11-17.
