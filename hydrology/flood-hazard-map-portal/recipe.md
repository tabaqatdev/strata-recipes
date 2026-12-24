# Recipe — Flood Hazard Map Portal (Hydrology)

> **State: RECIPE COMPLETE** (2026-11-16). §1 written 2026-11-16 (study); §2–§8 written 2026-11-16 (design, data, verify), every cited source
> re-probed the same morning. Template: `select-export` ("screening tray"). Ports 8170–8172. California
> data, English only, read-only.
>
> **Corrections to §1 made with §2–§8.** (a) The zone source: §1.4 names the Esri Living Atlas view as the
> mirror; the probe in §4.3–§4.4 shows that view carries **no unshaded-X and no Zone D polygons in
> California**, so it cannot tell "unshaded X" from "unmapped". The classifier therefore reads FEMA's zones
> from the **full NFHL copy** republished by a county GIS account (the same copy that supplies the FIRM panels
> and LOMRs, §3 D1–D3), and uses the Esri view only outside that copy's extent, labelled. (b) The sixth state:
> §1.0's "Outside every layer shown" is the FEMA state **Unshaded X**; the sentence "no mapped hazard in the
> layers shown — not a clearance" is printed only when the DWR and levee-zone lines are also empty (§2.6).
> (c) §1.5's N, M, K and J are now literal: **M 113 · N 44 · K 19 · J 23** (and 41 of 44 in a levee
> protection zone of either class) — §4.9.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a candidate site, or a book of sites: which published flood maps govern each site today — the FEMA
> effective zone and any Letter of Map Revision over it, the FIRM panel and its effective date, California
> DWR's 200-year and awareness floodplains, the levee flood protection zone — and in which of six named
> states does each site sit, as of which dates?**

The six states are the app's classifier, never a score:

| State | What the published map says | Why it is its own state |
|---|---|---|
| **Inside the SFHA** | FEMA Zone A / AE / AH / AO / V / VE — the 1 %-annual-chance floodplain | Federal mandatory-purchase line; the "Yes" on California's hazard-disclosure form |
| **Shaded X** | Between the 1 % and 0.2 % floodplains | Outside the SFHA, still a mapped flood hazard |
| **X behind a levee** | Zone X with the subtype "area with reduced flood risk due to levee" | Outside the SFHA *because* a levee is accredited — the residual-risk ground |
| **Zone D** | "Possible but undetermined flood hazards. No flood hazard analysis has been conducted" (FEMA) | Not studied — never "no hazard" |
| **Unmapped** | No FIRM polygon covers the site | No federal answer at all |
| **Outside every layer shown** | Unshaded X and no DWR / levee layer | "No mapped hazard in the layers shown — not a clearance" |

Every state carries the stack beside it (FEMA status chip — effective, preliminary or mirror with both
dates — FIRM panel and effective date, LOMR, DWR 200-year / awareness layer, levee protection zone and its
depth class), each with its producer's name and date. The published line — *"Published flood extents and
depths from the modeller, made usable"* — is answered literally: **the modellers' published maps,
stacked per site and dated**; a depth appears only where the producer published one (the levee protection
zone's own depth class), never derived.

### 1.1 The decision it drives, and who makes it

- **Decision:** before a deal closes or a policy binds — **order the instrument now** (a FEMA flood zone
  determination, an Elevation Certificate, a site-specific flood study, a ULOP check with the city), **re-price**,
  or **walk away**; and, on a book, *which* sites get the paid instrument first.
- **Who decides:** the **due-diligence lead** at an engineering, survey or Phase I firm who signs off the
  site-constraints section of a client report; the **underwriting lead** at a private-flood carrier or MGA
  who sets the referral rule for sites without an Elevation Certificate; the **land / acquisitions lead** at
  a developer who takes a go/no-go to the investment committee. The **user** is their analyst or GIS lead,
  who is asked "which map says so, and is that still the map?"
- **Cadence:** per deal and per renewal batch — the site changes, the method does not. A book of 20–200
  sites is the normal unit; one site is the degenerate case.
- **Market:** US-California. **The market is where the data is verifiable, not necessarily where the buyer
  is.** A national underwriter buys for a national book; the demo stays in one California region (Stockton,
  San Joaquin County — the densest levee-reduced-X ground the probe found).

### 1.2 How the market does this today — benchmarks read 2026-11-16

Each page was opened on the date above (a research pass, one page re-opened and matched by hand — the
flood-data vendor's field list). Claims are the vendor's own words. Two products that are also prospective
customers are described by role, not name.

| Product | What it does for flood site screening (as read) | Its source | LOMR · panel date · levee-X / Zone D | California layers | Unit · price |
|---|---|---|---|---|---|
| **FEMA Flood Map Service Center + NFHL** | NFHL "is made from effective flood maps and Letters of Map Change (LOMCs)"; MSC is "the simplest way to access flood hazard data" (FEMA training page; msc.fema.gov itself reset the connection on every attempt) | FEMA — authoritative | LOMCs folded into NFHL; panel dates on the panel; zone subtypes in the data, not explained on the page | none | one address at a time · free |
| **DWR Best Available Maps viewer** | "the 100-, 200-, and 500-year floodplains are displayed"; "The BAM are not regulatory maps"; it "does not replace existing FEMA regulatory floodplains" (gis.bam.water.ca.gov FAQ, undated) | FEMA DFIRM + DWR Flood Risk Notification + DWR risk mapping | n/a — awareness only | 200-year yes; levee protection zones in a separate viewer | view / print one area · free |
| **A property-data platform's FEMA NFHL API** | "flood zone designations, Special Flood Hazard Area information, and base flood elevations where available" (developer page, v1.5.0, © 2026) | FEMA NFHL ("effective flood hazard information") | not stated on the page | none stated | per parcel / address / geometry · price not published |
| **National Flood Data** | Determination "states if a property is within a Special Flood Hazard Area"; field list includes Panel Number, panel **Effective Date**, **Flood Zone Subtype**, LOMA case fields — **no LOMR field** (data-fields page, re-read by hand) | FEMA NFHL tables (`s_fld_haz_ar`, `s_firm_pan`) | panel date yes · subtype yes · LOMR no | none stated | API · $495 / $595 per month, $5 per determination |
| **Cotality (formerly CoreLogic) flood determinations** | "instant delivery of official Standard Flood Hazard Determination Forms"; "twice-monthly reporting of properties scheduled for a zone change" for "each loan in your portfolio" | FEMA | not stated | none stated | loan portfolio · price not published |
| **First Street (Risk Factor / API)** | Own flood model; its help centre calls the FEMA zone it lists "currently an estimated zone" (search snippet — the methodology and API pages sit behind a terms gate / 404) | own model | n/a | n/a | API for commercial buyers · price not published |
| **Fathom US Flood Map** | "Fathom's model has identified 41 million Americans exposed to 1-in-100 year flood" (vs FEMA's 13 M); return periods "1-in-5 to 1-in-1000 year"; "~10 meter resolution" | own model | n/a | none by name | API + GeoTIFF, portfolios · price not published |
| **Forerunner (floodplain management)** | Overlays "FEMA's National Flood Hazard Layer (NFHL) with local datasets"; keeps Letters of Map Change as records; "AI-powered validation reviews Elevation Certificates" | NFHL + the community's own data | LOMC records yes | customers listed include Stockton | sold to local government, not to site screeners · price not published |
| **SnapNHD (California NHD reports)** | Premium report covers "hazard disclosures, tax information, notices, and maps"; tenant flood report "Flood Disclosures", "Flood Map" | not stated | not stated | the statutory NHD items | one address / APN · $74.95–$114.95 |
| **A national civil-engineering firm's practice note (Oct 2025)** | Pull the map from the MSC by address, then check the FIS "Date Analyses Completed"; "the typical cycle for a flood map update takes anywhere between five to seven years" | FEMA MSC + FIS | manual | manual | one site at a time · consulting fees |

**Context the benchmarks sit in.** FEMA suspended LOMR-F / CLOMR-F processing in California counties from
1 Jul 2023 (33 counties, on top of six Southern California counties since Aug 2020), "at least until FEMA
formally consults" with NMFS and USFWS — FEMA release R9-NR-23-06, 24 May 2023, now archived. No 2026 notice
lifting it was found; its current status is **unconfirmed** and is stated that way wherever it is used.
Consequence: fill is not a dependable way off the map, so knowing *which* map governs a site matters more.

**What the benchmarks teach the design.**

1. **Nobody stacks the published maps per site.** FEMA's tools stop at the FEMA zone; DWR keeps its 200-year
   and levee layers in its own viewers and calls them "not regulatory"; the vendors resell the FEMA zone.
   None of the pages read shows FEMA zone + LOMR + panel date + DWR 200-year + levee zone together.
   **That stack is the gap.**
2. **The levee state is invisible in the paid products.** National Flood Data exposes the subtype field but
   none of the pages says it treats "X behind a levee" or Zone D as distinct — and the disclosure form is
   binary on Zone A/V. This app names both as states.
3. **LOMRs are the weak column everywhere.** The FEMA-data vendor lists LOMA cases but no LOMR; the others
   do not say. This app shows the LOMR where a keyless copy holds it and says "check FEMA MSC" where not.
4. **The model vendors replace the published map** (First Street's FEMA zone is "estimated"; Fathom counts
   41 M exposed vs FEMA's 13 M). This app never does: it publishes the regulators' maps and names a
   commercial model only as what the customer may bring.
5. **Portfolio work exists only on the lending side** (loan monitoring). Due-diligence and disclosure work
   is one address at a time. This app takes a **book of sites** in one pass, locally.

### 1.3 The standards it answers — read 2026-11-16

Each was opened and read on the date above; quotes are verbatim.

| Standard / instrument | What it says (as read) | What it means for this app |
|---|---|---|
| **44 CFR §59.1 (NFIP definitions)** | "Base flood means the flood having a one percent chance of being equalled or exceeded in any given year." "Area of special flood hazard is the land in the flood plain within a community subject to a 1 percent or greater chance of flooding in any given year." A FIRM is "an official map of a community, on which the Federal Insurance Administrator has delineated both the special hazard areas and the risk premium zones" (law.cornell.edu/cfr/text/44/59.1) | The SFHA state is FEMA's line, read from FEMA's own fields (`FLD_ZONE`, `SFHA_TF`); return periods are written as % AEP with the 1-in-N beside them (SR-5) |
| **44 CFR §65.10 (levee recognition)** | "FEMA will only recognize in its flood hazard and risk mapping effort those levee systems that meet, and continue to meet," minimum design, operation and maintenance standards (ecfr.gov, current) | "X behind a levee" is a status that depends on a levee *continuing* to meet a standard — so it is shown as a status with a date, never as "low risk" |
| **FEMA flood-zone definitions** | Shaded X / B: "the areas between the limits of the base flood and the 0.2-percent-annual-chance (or 500-year) flood"; unshaded X / C: "outside the SFHA and higher than the elevation of the 0.2-percent-annual-chance flood" (fema.gov glossary, updated 8 Jul 2020). Zone D: "Areas with possible but undetermined flood hazards. No flood hazard analysis has been conducted" (fema.gov glossary). Levees "can help reduce the risk of flooding … they do not eliminate the risk" (fema.gov Living with Levees, updated 13 May 2024) | The six states use FEMA's own words; Zone D is "not studied", never empty |
| **FEMA National Flood Hazard Layer** | "a geospatial database that contains current effective flood hazard data … New and revised data is being added continuously"; preliminary and pending data are separate and not yet effective; it "can also be used in place of the FIRM for NFIP purposes with appropriate care"; Letters of Map Change are one of its sources (fema.gov, updated 3 Apr 2025) | The status chip (effective / preliminary / mirror) and the LOMR column are the standard's own distinctions. FEMA's host refused this network in every probe (12/12), so the app reads a **mirror** and shows the mirror's extract date beside FEMA's (SR-6) |
| **FEMA Letters of Map Change** | LOMA: FEMA's letter that a structure or parcel "on naturally high ground and has not been elevated by fill" would not be inundated by the base flood; LOMR-F: the same for land "elevated by earthen fill"; a LOMA "officially removes a property and/or structure from the SFHA" (fema.gov, updated 9 May 2023). "Endangered Species Act compliance is required independently of FEMA's process" | A LOMR polygon over a site changes which map governs it; a LOMA is per-structure and not in the NFHL polygons — the app says "LOMAs are not mapped here — check FEMA MSC" rather than implying none exists |
| **Standard Flood Hazard Determination Form (FEMA 086-0-32)** and **Elevation Certificate (FEMA 086-0-33)** | The lender's determination and the surveyor's certificate — the instruments the user orders *after* this screen (FEMA form page moved; 404 on 2026-11-16 — named, not quoted) | What the app is **not** (SR-2): the line "Screening only — not a FEMA flood zone determination; order an SFHDF or Elevation Certificate" on every screen and export |
| **California SB 5 (2007) — urban level of flood protection** | Gov Code §65007(k): "the level of protection that is necessary to withstand flooding that has a 1-in-200 chance of occurring in any given year." Before approving a development agreement, discretionary permit or tentative map in a flood hazard zone, the city or county must find, "based on substantial evidence in the record," that existing facilities protect the property to that level, or conditions will, or adequate progress has been made (Gov Code §§65865.5, 65962, 66474.5; chaptered text, leginfo.ca.gov) | The DWR 200-year layer is the reason a California developer needs more than FEMA: a site can be **outside the SFHA and inside the 200-year floodplain** — and then a ULOP finding stands between it and an entitlement. The app shows the layer; it never makes the finding |
| **California Natural Hazard Disclosure (Civil Code §1103.2)** | Flood item: "A SPECIAL FLOOD HAZARD AREA (Any type Zone "A" or "V") designated by the Federal Emergency Management Agency"; also "AN AREA OF POTENTIAL FLOODING shown on a dam failure inundation map"; the maps "ARE NOT DEFINITIVE INDICATORS OF WHETHER OR NOT A PROPERTY WILL BE AFFECTED BY A NATURAL DISASTER" (california.public.law) | The statutory form is binary on Zone A/V — so a site **behind a levee answers "No"** on the disclosure. That is exactly the gap the six states exist to show. The app is not an NHD statement (SR-2) |
| **DWR Best Available Maps** | water.ca.gov refused this network (403, 2026-11-16) — the layer descriptions read from the service itself at the data probe are the source; "awareness — not regulatory" is carried as the status chip | DWR layers never change the FEMA state; they are a second column |

Not read here, named for §8: NFIP Risk Rating 2.0 (context only — the app never prices), 44 CFR Parts 65
and 70 (map revisions, LOMA procedure), DWR ULOP Criteria (2013).

### 1.4 Honest scope

- **Read-only, never the system of record.** The site book, the tray, notes and choices live in the browser,
  labelled "local — not shared", and leave only as exports (one-page screening memo PDF per site plus a
  summary page; CSV with the not-of-record line as its first row; GeoJSON with `metadata`). An optional
  write of the screened sites to the customer's **own** authenticated ArcGIS service may be documented in
  §5; the signature loop never needs it.
- **Not of record (SR-2):** not a FEMA flood zone determination (SFHDF), not a LOMA / LOMR or any Letter of
  Map Change, not an Elevation Certificate, not an NFIP rating, not a Natural Hazard Disclosure statement,
  not a ULOP finding or a CVFPB permit, not a hydraulic study. The on-screen line names the nearest
  instrument: "Screening only — not a FEMA flood zone determination; order an SFHDF or Elevation
  Certificate."
- **We compute no hazard (SR-3).** Every layer names producer, study, % AEP, datum and date. The app counts
  sites per state and per layer; it never blends FEMA with DWR, never infers a depth from a zone, never
  interpolates a 200-year line from 100- and 500-year ones.
- **Absence is not safety (SR-4).** "Outside every layer shown" is the weakest statement the app makes, and
  it says so in those words. No "safe", "clear" or "no risk" string anywhere.
- **Which map, as of when (SR-6).** FEMA's own NFHL host was refused on every probe; the app reads a mirror
  (Esri's Living Atlas view of NFHL, Esri MLA — ruled at the HY.04 gate) and shows FEMA's effective date
  *and* the mirror's extract date. LOMR and FIRM panel columns come from a county-published NFHL copy where
  one exists; where none exists the column reads "not available from a keyless source — check FEMA MSC",
  never blank.
- **The customer's sites stay inside (SR-7).** Screening is point/polygon-in-polygon in the browser; no
  geocoder, tile host or API receives a customer row. Search, if opted in at §2, is for the demo stand-in
  addresses only and §2 says so.
- **Live feeds: one, at the edge (SR-1 binds conditionally).** The core layers are vintaged registers, not
  live. If §2 keeps the NWS flood-warning context lane, it carries record time, fetch time, cadence, a
  last-good copy and an empty state; otherwise §2 states "no live feed".
- **Demo portfolio.** Real San Joaquin County Assessor parcels (county-published, keyless; licence not
  stated — ruled usable as stand-ins at the HY.04 gate), shown as APN + geometry only, labelled
  **stand-in**. Assessed values are never shown.
- **Not answered here:** future sea-level-rise scenarios (the coastal sibling); flood *depth* or loss
  (commercial models the customer may bring — named, never bound); dam-inundation maps (an NHD item, but
  not a FEMA/DWR floodplain — candidate for §2 as context only, with its own producer chip).
- **English only.** A second-language audience is out of scope by product decision.

### 1.5 The new number — the demo story's "aha"

> **"N of M sites in this book are outside the Special Flood Hazard Area — a 'No' on California's hazard
> disclosure — because they sit in Zone X behind a levee; K of those N are inside DWR's 200-year floodplain,
> where a city must make a ULOP finding before it approves a development agreement, and J sit in a levee
> flood protection zone DWR classes as deep (> 3 ft)."**

No benchmark read produces that sentence. The federal tools stop at the FEMA zone; the commercial scores
replace the published maps with their own model; the disclosure form is binary on Zone A/V. Only a stack of
the *published* maps, per site, with the levee state named, shows that "outside the SFHA" and "safe to
build without findings" are different answers.

The ground holds it — counts from the data probe, re-confirmed 0.9 h apart (Stockton box, San Joaquin
County, DFIRM 06077C): **27** levee-reduced-X polygons (869 statewide), **96** SFHA polygons, **26** levee
flood protection zones (**11** deep, **15** shallow), **580** DWR 200-year composite polygons, **98**
federal levee segments, **12** LOMRs and **12** FIRM panels. Pajaro (the 2023 breach) has **0**
levee-reduced-X and **0** LFPZ polygons, so it stays the opening anecdote, not the demo. **N, M, K and J are
computed at HY.06** on the stand-in parcel book against the live layers and pasted as literal output; §1
does not invent them.

### 1.6 Salvage

None. No earlier recipe or app exists for this pick (the old project's folder is empty; the website tile is
`Soon` and authority-voiced). The website line is kept as the published problem and reshaped to the private
buyer (§1.0).

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The coastal sibling (Coastal Hazard & Inundation)** answers *under which published sea-level-rise and
storm scenario each coastal asset first goes under*, and ranks the assets in that order. So this app binds
no sea-level-rise or CoSMoS layer, never orders sites, and shows a FEMA coastal zone only as a regulatory
state (Zone V / VE counts as "inside the SFHA") with no scenario attached. A coastal site appears in both
apps; the question differs.

**The watershed sibling (Watershed & Water Resources Portal)** answers *what water record exists for a
project's watershed or basin and how much of it was measured*, as a nested descent of watershed grains.
So this app never reports water supply, never shows nested watershed bands, and uses a watershed or gage
only as a locator if at all. It shares the vocabulary — producer named, measured vs modelled — not the
question.

**Apps in other sectors.** A one-address, four-peril property report for a lender owns the multi-peril
page; this app is flood-only, many maps per peril, many sites, and leaves as a memo that names the
instrument to order. A return-period ladder that scores an asset's hazard band owns scoring; this app has
no score, band or composite. A board-pack composer in the same screening-tray template owns
figures-versus-claims; this app's tray holds sites, and it never shows that counter. Site-selection and
land-screening apps own many constraints with flood as one; this app is the flood answer they would link
to. Public-sector hazard-mitigation atlases own county flood-zone counts under 44 CFR 201; this app is
private and per site.

**What the template forbids here:** ranked numerals or ordering by severity, any score or composite, nested
watershed bands, a sliding comparison divider.

**Write rule.** The question is answered entirely with local state and exports — no shared write is needed.
The pick survives.

**Verdict:** nothing invalidates the pick. Two design consequences for HY.06 — (1) the six-state counter is
the KPI and the levee-X state needs the NHD contrast on screen ("No on the disclosure form — reduced risk,
not no risk"); (2) the DWR 200-year column is the California differentiator and must carry the ULOP
sentence and "awareness / not a finding".

## 2. UI design spec

`Template: select-export` — Select & Export ("screening tray"). Family: **table-first dock** — the map fills
the upper body, the tray docks along the bottom and is the protagonist. Light, document-like theme by default
(the product is a memo that leaves the app); dark is offered and the screenshot in §6 confirms both.

**The signature loop.** Sites enter the tray — the stand-in book loads on first paint; the customer's own
file (CSV with `lat`/`lon`, or GeoJSON points or polygons) replaces it; a click on the map in **Add site**
mode adds one point; a click on a stand-in parcel adds that parcel → each site is screened **in the browser**,
point-in-polygon at its **site point** (§2.6), against every regulatory layer → it lands in the tray as a row
with its **state chip** (one of six, §2.6) and its **map stack** (FEMA zone + subtype · source status and
dates · FIRM panel + effective date · LOMR case + effective date · DWR 200-year · DWR awareness · levee flood
protection zone + depth class) → the **six-state counter** above the tray recomputes (`recordsChange`) → select
a row (`rowSelect`) → the map zooms to the site, flashes it and opens the **stack card** on the left → **Export**
the tray: one-page screening memo per site + a summary page (PDF), CSV, GeoJSON.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on Stockton (San Joaquin County, DFIRM 06077C): the **113** stand-in parcels
   (vacant land ≥ 5 acres, County Assessor records, labelled **stand-in**) are already in the tray; the map
   shows FEMA zones from the full NFHL copy, DWR's 200-year composite, the two levee flood protection zone
   classes and the levee centrelines, each layer row carrying a producer · study · date chip.
2. *The number only this app gives* — the counter reads **Inside the SFHA 30 · Shaded X 22 · X behind a levee
   44 · Zone D 0 · Unmapped 0 · Unshaded X 17**, and the line under it says: **"44 of 113 sites are outside the
   SFHA — a 'No' on the California hazard-disclosure form — because they sit in Zone X behind a levee. 19 of
   those 44 are inside DWR's 200-year floodplain, where SB 5 can require a city's finding before an
   entitlement; 23 sit in a levee flood protection zone DWR classes as deep (> 3 ft); 41 of the 44 sit in a
   levee flood protection zone of either class."** Click the **X behind a levee** chip → the tray narrows to the
   44; click the largest (APN 16817007, 50.02 ac) → the card shows FEMA X "reduced flood risk due to levee",
   FIRM panel 06077C0470F effective 2009-10-16, DWR 200-year **inside**, LFPZ **Deep** — and the line
   *"Reduced risk, not no risk: a levee reduces the 1 % flood, it does not remove it (FEMA)."*
3. *The export* — pin three rows (or keep the filter), **Export** → the memo PDF (one page per site + the
   summary with the six-state counts), CSV and GeoJSON, each headed *"Screening only — not a FEMA flood zone
   determination; order an SFHDF or Elevation Certificate."*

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

**General rules restated.** Never truncate silently (the tray and every list say "+N more"; every service is
paged by `resultOffset` and its `count` asserted — the full NFHL copy holds 23,015 polygons, the DWR 200-year
composite 32,756). Every figure shows its vintage. "No data here" is a designed state. Distance is
straight-line and says so (the measure tool only). Keyless only — a gated feed is labelled, never silently
substituted (FEMA's own NFHL host refused every probe; §3). The "Ask the map" AI layer is off. **English
only.**

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Freshness (one live lane)** | The only polled feed is **NWS flood watches and warnings** (context, never part of a state). It shows **time of record** (`issuance` of the newest product in view) and **time of fetch**, with its **cadence (polled every 5 min)**; a failed poll keeps the last good set and only the chip degrades (*"last good 10:05 — retrying"*); an empty result is a rendered state: *"No NWS flood watches or warnings in this view as of 10:05"*. Every other layer is a dated register, not live, and says so | Freshness chip on the NWS layer row and in the header strip | The memo's context box: NWS products in view at export time, with record and fetch time, or the empty sentence |
| **SR-2 Not of record** | *"Screening only — not a FEMA flood zone determination; order an SFHDF or Elevation Certificate. Not a Letter of Map Change, not an NFIP rating, not a Natural Hazard Disclosure statement, not a ULOP finding, not a hydraulic study."* | Persistent footer, never dismissible; the first sentence also heads the stack card | PDF title block and every page footer; CSV first row; GeoJSON `metadata.notOfRecord` |
| **SR-3 The modeller is named — we compute no hazard** | Every hazard layer carries **producer · study · % AEP (1-in-N) · vertical datum · date**. The app counts sites per state and per layer; it never blends two layers into one figure, never infers a depth from a zone, never interpolates a 200-year line, never scores | A chip on every layer row and in the legend; the stack card names the producer per line | Per row: `zone_source`, `zone_source_date`, `dwr200_source`, `lfpz_source` with dates |
| **SR-4 Absence is not safety** | **The classifier** (§2.6): six named states. A site in unshaded X with no DWR or levee-zone hit reads *"No mapped flood hazard in the layers shown — not a clearance"*. Zone D reads *"Not studied — possible but undetermined flood hazard (FEMA)"*; Unmapped reads *"No FIRM polygon covers this site — no federal answer"*. No "safe", "clear", "no risk" or "low risk" string anywhere | The state chip (text + colour) on every row, the counter, the legend | `state` column with the same six enumerations and the same caveat text |
| **SR-5 Datums, units, return periods** | A BFE is printed only where the FIRM publishes one (`STATIC_BFE` not −9999), as **ft + `V_DATUM`** (e.g. *"BFE 26 ft NAVD88"*); return periods as **"1 % annual chance (1-in-100)"**, **"0.5 % (1-in-200)"**, **"0.2 % (1-in-500)"**; an LFPZ depth is the producer's **class and range text** (*"Deep · 3' - 15'"*, verbatim as the service writes it), never a number we derived | Stack card, popups | `bfe_ft`, `bfe_datum`, `lfpz_depth_class`, `lfpz_depth_range` columns |
| **SR-6 Which map, as of when** | Every regulatory layer shows its **status**: the FEMA zone source chip reads *"NFHL copy — FEMA data, republished by a county GIS account; copy edited 2026-11-11"* (never "FEMA live"); the FIRM panel's **effective date** and any **LOMR** case and effective date at the site; DWR layers read *"awareness — not regulatory"*. Outside the full copy's extent the zone comes from the reduced statewide mirror and the chip says so, with its own date (2026-04-15) | Status chip per layer and per stack line | `zone_source`, `zone_source_date`, `firm_panel`, `firm_panel_eff`, `lomr_case`, `lomr_eff` |
| **SR-7 The customer's sites stay inside** | The customer's file is parsed in the browser (`FileReader`), never uploaded; screening runs in the browser against layer geometry already fetched for the view; **no geocoder** is wired (search is off); rows without coordinates are counted and not placed. The demo book is real public parcels labelled **stand-in**, shown as APN + use description + acres only — assessed values, owner and mailing fields are **never requested** from the service | *"Your file stays on this machine — nothing you load is sent anywhere"*; a **stand-in** chip on the book, the layer row and every stand-in row | Header line *"computed with your site file (local)"* or *"stand-in book: San Joaquin County Assessor parcels"* |
| **SR-8 Standards spoken** | NFHL / FIRM; 44 CFR 59.1 and 65.10; FEMA zone definitions (SFHA, shaded / unshaded X, levee-reduced X, D); LOMC (LOMA / LOMR / LOMR-F); FEMA 086-0-32 (SFHDF) and 086-0-33 (EC) *as what the app is not*; NFIP Risk Rating 2.0 (context, never priced); SB 5 — Gov Code §65007(k), §65865.5, §65962, §66474.5; DWR Best Available Maps; Civil Code §1103.2 | About panel, each with its source and the date read | PDF "Standards" box |

**Sibling devices this app must not carry.** The coastal sibling orders assets by the sea-level-rise step
that first floods them: nothing here is ranked or numbered, no scenario step exists, and no sea-level-rise or
CoSMoS layer is bound — a Zone V/VE site is simply "Inside the SFHA". The watershed sibling descends nested
watershed grains and counts water records: no watershed band, no grain notice, no gage or water-right count
appears here. A lender's four-peril property report owns the multi-peril page; this app is flood-only. A
return-period ladder that scores an asset's hazard band owns scoring; this app has no score, band or
composite. A board-pack composer in the same template owns figures-versus-claims; this tray holds sites, never
claims. Site-selection apps own weighted ranking of candidate sites; this app never says "best site". **No
ranked numerals, no ordering by severity (the tray sorts by APN or by user choice of column, never by
"worst"), no score, no nested bands, no sliding comparison divider.**

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header strip; the map fills the upper body with the standard cluster top-right
inside it; the stack card opens docked left over the map's left edge (opens at 360 px; 300–520 px,
resizable) only when a site is selected; the tray docks along the bottom (opens at 38 vh; 22–70 vh,
resizable by its top edge — the header, strip and the map's minimum height can cap the drag below that, so
70 vh is the CSS bound, not a height the drag must reach); the six-state counter sits on the tray's title bar. The Layers / Basemap drawer
opens beside the cluster, one at a time, never over the tray or the card.

```
┌ HEADER: Flood Hazard Map Portal · book ▾ [stand-in: Stockton vacant land ≥ 5 ac (113) | load your file…] ·
│         [+ Add site] · [Export ▾] · ◐ · About                                                                   ┐
├ STRIP: FEMA zones: NFHL copy (county GIS republication of FEMA data) · copy edited 2026-11-11 · DFIRM 06077C ·
│ DWR 200-yr composite · awareness, not regulatory · LFPZ DWR (2023 release) · NWS ⟳ 5 min · as of 10:05 ·
│ local — not shared · Your file stays on this machine                                                            ┤
├ STACK CARD (360 px, on select) ┬ MAP ─────────────────────────────────────────────── ┌ map-controls ────┐ ┤
│ APN 16817007 · 50.02 ac        │                                                      │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│ VAC INDUSTRIAL LAND … stand-in │  FEMA zones (low-alpha fills by state colour)        └──────────────────┘ │
│ ■ X behind a levee             │  DWR 200-yr composite (hatched outline)                                  │
│ "No on the NHD form —          │  LFPZ deep / shallow (dashed outlines)                                   │
│  reduced risk, not no risk"    │  levee centrelines (federal / non-federal)                               │
│ FEMA X · reduced risk due to   │  sites: parcel outline + site point, chip colour                         │
│  levee · panel 06077C0470F     │  selected: halo + flash                                                  │
│  eff. 2009-10-16 · LOMR none   │                                                                          │
│ DWR 200-yr: inside (awareness) │                                                    ┌ LEGEND ────────┐    │
│ DWR awareness: none here       │                                                    │ state · source │    │
│ LFPZ: Deep · Ponding Area Zone │                                                    └────────────────┘    │
│  · 3' - 15' · San Joaquin R.,  │ scale ▭ (bottom-left)                                                    │
│  French Camp Slough            │                                                                          │
├────────────────────────────────┴──────────────────────────────────────────────────────────────────────────┤
│ TRAY · local — not shared ═══ (drag) ═══  113 sites · [SFHA 30][Shaded X 22][X behind a levee 44][Zone D 0]   │
│ [Unmapped 0][Unshaded X 17]  44 of 113 outside the SFHA only because of a levee — 19 in DWR 200-yr · 23 deep │
│ ┌──────────┬────────┬───────────────────┬───────────────┬───────────┬──────────┬──────────┬─────────┬─────┐ │
│ │ APN      │ acres  │ state             │ FEMA zone     │ panel·eff │ LOMR     │ DWR 200  │ LFPZ    │ pin │ │
│ │ 16817007 │ 50.02  │ ■ X behind levee  │ X · levee     │ 0470F·2009│ —        │ inside   │ Deep    │ ☐   │ │
│ │ …                                                                           +88 more (scroll, never cut)│ │
│ └──────────────────────────────────────────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Screening only — not a FEMA flood zone determination; order an SFHDF or Elevation Certificate. …    │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (book ▾ and Export stay on row 1); the strip and footer wrap
and are never hidden; the map takes 50 vh with the cluster top-right; the tray becomes a bottom sheet whose
counter chips wrap to two rows (each ≥ 44 px tall); the stack card opens as a full-width sheet over the tray
with a Back button (Esc closes it).

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has no tray-with-state-chips or stack card; a vanilla build implements both app-locally (§2.8).

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "screen", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Flood Hazard Map Portal" } } },
      { "kind": "widget", "widget": { "id": "book", "type": "upload", "props": { "title": "Your sites (replaces the stand-in book)", "mapping": { "id": "site_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "add-site", "type": "button", "props": { "label": "+ Add site" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "strip", "type": "text", "props": { "as": "p", "content": "computed — §2.6 source strip" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "panel", "dock": "left", "width": 360, "minWidth": 300, "maxWidth": 520, "title": "Site stack", "children": [
          { "kind": "widget", "widget": { "id": "stack", "type": "placeholder", "props": { "label": "stack-card (§2.8 — fallback: feature popup with the same lines)" } } } ] },
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
              "config": { "$ref": "layers.json" },
              "mapControls": { "$ref": "§2.4" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "State · source · date" } } } ] } ] },
      { "kind": "panel", "dock": "bottom", "height": "38vh", "minHeight": "22vh", "maxHeight": "70vh", "title": "Tray · local — not shared", "children": [
        { "kind": "widget", "widget": { "id": "counter", "type": "placeholder", "props": { "label": "state-counter (§2.8 — fallback: six kpi tiles)" } } },
        { "kind": "widget", "widget": { "id": "tray", "type": "table", "dataSource": { "fromWidget": "book" },
            "props": { "columns": ["apn", "acres", "state", "fema_zone", "firm_panel", "firm_panel_eff", "lomr_case", "dwr200", "lfpz_class"], "oidField": "site_id" } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Screening only — not a FEMA flood zone determination; order an SFHDF or Elevation Certificate. Not a Letter of Map Change, not an NFIP rating, not a Natural Hazard Disclosure statement, not a ULOP finding, not a hydraulic study." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A due-diligence desk: white paper, a navy accent, tabular numerals in the tray. The six state
colours are the only saturated marks; **none is green** (green reads "safe", which SR-4 forbids — unshaded X
takes a teal that reads "information").

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1f4e79", "secondary": "#56606b", "success": "#0b5f73", "info": "#2f5d8a",
              "warning": "#8a4b00", "danger": "#b42318", "light": "#f5f6f7", "dark": "#0e1216" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone.
**Measured** 2026-11-16 (WCAG 2.x relative luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f5f6f7` | Dark | on panel `#161b20` | on bg `#0e1216` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1f23` | 16.58 | 15.32 | `#e6ebf0` | 14.45 | 15.68 |
| `--muted` | secondary · "local — not shared" | `#56606b` | 6.40 | 5.91 | `#a8b3be` | 8.13 | 8.83 |
| `--accent` | primary · selection · links | `#1f4e79` | 8.66 | 8.01 | `#8ec1f0` | 9.11 | 9.88 |
| `--st-sfha` | state: Inside the SFHA | `#b42318` | 6.57 | 6.08 | `#ff8a7a` | 7.57 | 8.21 |
| `--st-shaded` | state: Shaded X | `#8a4b00` | 6.80 | 6.29 | `#f0b25a` | 9.26 | 10.05 |
| `--st-levee` | state: X behind a levee | `#6a3d9a` | 7.64 | 7.07 | `#c9a8ff` | 8.69 | 9.43 |
| `--st-d` | state: Zone D — not studied | `#4a5866` | 7.29 | 6.74 | `#a8b8c8` | 8.55 | 9.27 |
| `--st-unmapped` | state: Unmapped | `#5b5b5b` | 6.79 | 6.28 | `#bdbdbd` | 9.22 | 10.01 |
| `--st-unshaded` | state: Unshaded X | `#0b5f73` | 7.24 | 6.70 | `#7fd0e0` | 9.90 | 10.75 |
| `--standin` | "stand-in" tag | `#9a3412` | 7.31 | 6.75 | `#fdba74` | 10.28 | 11.15 |
| `--local` | tray · local state | `#2f5d8a` | 6.88 | 6.36 | `#8fb8e8` | 8.41 | 9.12 |
| notice | `--fg` on `--notice-bg` | `#1b1f23` on `#fff4e5` | 15.25 | | `#e6ebf0` on `#2a2116` | 13.19 | |

State **chips** are filled: white text on the light fill (6.57–7.64) and `#0e1216` text on the dark fill
(8.21–10.75). **Worst case 5.91:1** (light `--muted` on the background); every pair clears 4.5:1 in both
modes. The build re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** FEMA zones filled by **state** at alpha 40/255 with
a 0.6 px outline in the state colour (SFHA `#b42318`, shaded X `#8a4b00`, levee X `#6a3d9a`, D `#4a5866`,
unshaded X — no fill, outline only `#0b5f73` at 0.4 px; OPEN WATER no fill). DWR 200-year composite: no fill,
1.2 px outline `#1f4e79` + a 45° hatch at alpha 30. LFPZ: deep — 1.5 px dashed `#6a3d9a`, shallow — 1 px
dotted `#6a3d9a`. Levee centrelines: federal 2 px `#3d3d3d`, non-federal 1.2 px `#7a7a7a`. NWS flood
products: 2 px `#b42318` outline, no fill. Sites: parcel outline 1.5 px in the state colour; site point
circle r 4 px, state-colour fill, white 1 px stroke (`esriSMSCircle` — never `esriSMSPath`). Selected: 3 px
halo + `flash` ring. Halos `#ffffff` light / `#0e1216` dark.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery-topo", "usgs-hydro", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": { "measure": { "units": "imperial" } },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The stack card docks left and the tray docks below the map; neither covers the cluster; the drawer opens beside the cluster (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-imagery-topo` — is the parcel bare ground, fill or rooftops (public domain); `usgs-hydro` — the sloughs and channels the levees face (public domain); `osm` — street detail when the client asks "where exactly" |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — flood zones are 40/255 fills that a colourful street basemap drowns; to be compared with `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **measure (imperial)** — on: the analyst reads "how far is the parcel edge from the SFHA line / the levee toe", a straight-line distance, labelled as such. **search — off**: a due-diligence user would type a client address, and a geocoder must never receive a customer row (SR-7). **draw — off**: the package's draw tool downloads a sketch but hands no geometry to the app, so it cannot feed the tray (library gap, §7); **Add site** (app-local) covers a point. **locate · print — off**: nobody is located; the memo PDF is the print product |
| Scale bar | **On, imperial** — parcels are read in feet and acres |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → measure tool → drawer), then the app's steps: leave **Add site** mode → close the Export menu → close **About** → close the stack card (release the row) → clear the state-chip filter → restore a legend filter. Esc never empties the tray. With map-controls 1.0.4, opening a drawer ends the measure tool and starting measure closes the drawer, so the two are never open together — the browser suite drives popup → measure and popup → drawer as separate chains |
| Layers | One `LayerDescriptor` per layer, top first — `flash`, `selected`, `sites` (points), `site-parcels`, `nws-flood`, `lfpz-deep`, `lfpz-shallow`, `levee-federal`, `levee-nonfederal`, `dwr-200`, `dwr-awareness`, `fema-zones`, `fema-zones-statewide` (reduced mirror, off by default, on outside the copy's extent), `firm-panels` (outline, z ≥ 12), `lomr` (outline) — each with `about` (what · producer · study · date · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the memo embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { measure: true }, expect: { minLayers: 12, scale: { units: "imperial" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `book` | `recordsChange` | `tray`, `map`, `counter` | screen + replace (app-local) | rows with coordinates or geometry; null-geometry rows counted | The stand-in book is replaced by *"your sites (local)"*; every row screened; the counter recomputes; *"3 rows have no coordinates — not placed"* | `upload` publishes an output |
| 2 | `add-site` | `buttonClick` → map click | `tray` | add one site (app-local) | `{ mode: "point" }` | Cursor becomes a crosshair; a click adds a point site; Esc leaves the mode | app-local |
| 3 | `map` | `featureSelect` on `site-parcels` (stand-in) | `tray` | select row | `{ key: "apn" }` | Clicking a stand-in parcel selects its row (the stand-in book is always complete in the tray, so no "add a parcel not yet in the tray" branch is needed: the parcel layer shows only the book) | the map is a bus sink; app-local |
| 4 | `tray` | `recordsChange` | `counter` | recompute counts | `{ key: "site_id" }` | Six chips recount; the aha line recomputes (`44 of 113 …`) | `recordsChange` ships |
| 5 | `counter` | `categorySelect` | `tray`, `map` | `filter` | `{ field: "state" }` | Tray and site layer narrow to one state; *"showing 44 of 113"*; a second click clears | `filter` dispatcher ships |
| 6 | `tray` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "sites", key: "site_id" }` | The map frames the parcel and flashes it | `AttributeTablePanel` emits `source:"table"` |
| 7 | `tray` | `rowSelect` | `stack` | open card (app-local) | `{ key: "site_id" }` | The stack card opens with every line and its producer chip | app-local |
| 8 | `map` | `featureSelect` on `sites` | `tray`, `stack` | select row + open card | `{ key: "site_id" }` | The row scrolls into view and highlights; the card opens | app-local |
| 9 | `map` | `extentChange` | `nws-flood`, `strip` | refresh context (app-local) | `{ cadenceMs: 300000 }` | The NWS chip re-polls for the view; *"No NWS flood watches or warnings in this view as of 10:05"* | `extentChange` ships |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "screening-memo", rows: pinned ∪ filtered }` | PDF + CSV + GeoJSON | `export` has no dispatcher; app-local |
| 11 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (§6c) |

**Keyboard.** `↑`/`↓` move through rows · `Enter` selects / releases · `P` pins / unpins · `1`–`6` toggle a
state filter · `A` enters Add site · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per press (§2.4).
**Deep link:** `?state=&site=&pins=` round-trips (the customer's file is never in the URL; with a file loaded
the link carries only `state`).

### 2.6 The classifier, the stack, the tray and the designed states

**The site point.** A point site is its own site point. A polygon site (a parcel) is screened at its
**centroid** if the centroid lies inside the polygon, otherwise at the **midpoint of the longest horizontal
chord** through the polygon at the centroid's latitude (110 of the 113 stand-in parcels use the centroid, 3 the
chord — §4.9). The polygon is also intersected with the FEMA zones; a parcel that touches more than one state
shows a **"straddles: …"** line in the card and a `straddles` column (12 of the 44 levee-X parcels do). The
state is the site point's; the straddle line is information, never a re-classification.

**The six states — FEMA's map, read from FEMA's own fields** (`FLD_ZONE`, `ZONE_SUBTY`, `SFHA_TF`), from the
full NFHL copy (D1) — first match wins, in this order:

| # | State | Rule | Card / memo text |
|---|---|---|---|
| 1 | **Inside the SFHA** | `SFHA_TF = 'T'` (A, AE, AH, AO, A99, V, VE) | *"Inside FEMA's Special Flood Hazard Area — 1 % annual chance (1-in-100). 'Yes' on the hazard-disclosure flood item."* + BFE where published |
| 2 | **Zone D** | `FLD_ZONE = 'D'` | *"Not studied — possible but undetermined flood hazard (FEMA). Never read as no hazard."* |
| 3 | **X behind a levee** | `FLD_ZONE = 'X'` and `ZONE_SUBTY` contains `LEVEE` | *"Outside the SFHA because of an accredited levee — a 'No' on the hazard-disclosure flood item. Reduced risk, not no risk: a levee reduces the 1 % flood, it does not remove it (FEMA)."* |
| 4 | **Shaded X** | `FLD_ZONE = 'X'` and `ZONE_SUBTY` starts `0.2 PCT` or `1 PCT DEPTH LESS THAN 1 FOOT` | *"Between the 1 % and 0.2 % (1-in-500) floodplains — outside the SFHA, still a mapped flood hazard."* |
| 5 | **Unshaded X** | `FLD_ZONE = 'X'`, any other subtype (`AREA OF MINIMAL FLOOD HAZARD`) | With no DWR or levee-zone hit: *"No mapped flood hazard in the layers shown — not a clearance."* With one: *"Outside FEMA's flood areas — but see the DWR / levee lines below."* |
| 6 | **Unmapped** | no polygon in D1 at the site point (D1 is a full copy: unshaded X is a polygon, so "no polygon" means no FIRM coverage) | *"No FIRM polygon covers this site — no federal answer. Check FEMA MSC."* |

`OPEN WATER` (15 polygons in the copy) is shown as *"FEMA open water"* under state 6's chip colour with its
own text, and is **counted under the Unmapped chip** (the counter keeps six chips); none of the
113 stand-in sites falls in it. **Outside D1's extent** (`[-123.125, 37.3256, -120.0051,
39.5814]`) the zone comes from the reduced statewide mirror (D4), which carries **no unshaded X and no Zone D
polygons in California** (§4.4): there, "no polygon" is the seventh, honest reading — *"No polygon in the
reduced statewide mirror: unshaded X or unmapped — this source cannot tell them apart. Check FEMA MSC."* —
and it is counted under its own chip, **"Mirror can't tell"**, never folded into states 5 or 6. Inside the
Stockton box both sources agree site-for-site on the 96 sites that have a polygon in both (§4.9).

**The stack — one line per layer, each with its producer chip.** FEMA zone + subtype + BFE (ft, datum) ·
zone source + its date · FIRM panel number + **effective date** (D2) · LOMR case number + effective date where
a LOMR polygon covers the site point (D3), else *"No LOMR polygon here — LOMAs are per-structure and not
mapped; check FEMA MSC"* · DWR 200-year composite *inside / outside* (D5, "awareness — not regulatory") ·
DWR awareness floodplain *inside / outside / no awareness mapping in view* (D6) · levee flood protection zone
class, type, depth range and flood source (D7/D8) · nearest levee centreline name (D9/D10; *straight-line,
context only*). Every "outside" line says *"outside this layer"*, never *"safe"*.

**The counter and the aha line.** Six chips (+ "Mirror can't tell" only when non-zero), each `state · n`, in
the fixed table order — never sorted by count. Under them, computed from the tray, exactly: *"N of M sites are
outside the SFHA — a 'No' on the California hazard-disclosure form — because they sit in Zone X behind a
levee. K of those N are inside DWR's 200-year floodplain, where SB 5 can require a city's finding before an
entitlement; J sit in a levee flood protection zone DWR classes as deep (> 3 ft); L of the N sit in a levee
flood protection zone of either class."* With N = 0, and every site screened, the line reads *"No site in this book is in Zone X behind
a levee."* While the FEMA layer is unavailable or still loading, that sentence would claim an absence nobody
checked (SR-4), so the line reads *"U of M sites are not screened — FEMA layer unavailable, so the count behind a
levee is not given."* (or *"still loading (pending)"*). When N > 0 and some rows are unread, it adds *"…, so N may
be low."* Stockton stand-in book: **M 113 · N 44 · K 19 · J 23 · L 41** (§4.9).

**The tray.** One row per site; columns as §5.7's CSV (the tray shows APN/name, acres, state, zone, panel ·
eff., LOMR, DWR 200, LFPZ, pin). Sort by any column the user clicks; **default order is the book's own order
(APN for the stand-in)** — never by state severity. No cap: the tray scrolls, and the title always says the
total (*"113 sites"*); a filtered view says *"showing 44 of 113"*. Pins mark rows for export (*"local — not
shared"*).

**Designed states.**
- **Loading** — *"Screening 113 sites against 7 layers…"* with a determinate count; layers whose fetch is still
  running show *"pending"* in the stack line, never *"outside"*.
- **A layer failed** — the stack line reads *"<layer> unavailable at 10:05 — not screened"* (10:05 is the viewer's local clock, the same clock as the strip and the NWS chip — never UTC here); the site's state is
  computed only if the FEMA zone layer answered; otherwise the row's state is *"Not screened — FEMA layer
  unavailable"* and it is counted under that label, never under a state.
- **Gated FEMA host** — About and the zone source chip say: *"FEMA's own NFHL service refused every connection
  from our network; zones come from a county-published copy of FEMA's data (dated)."*
- **Empty file / no coordinates** — *"0 of 12 rows have coordinates — nothing placed. Columns found: …"*.
- **NWS empty** — *"No NWS flood watches or warnings in this view as of 10:05"*; **NWS failed** — last-good +
  *"last good 10:05 — retrying"*.
- **No DWR awareness mapping here** — the awareness line reads *"No DWR awareness polygon in view"* (Stockton
  has 0), not *"outside"*.
- **Phone** — as §2.1.

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Tray (app-local `screening-tray`) | **The signature** — rows, state chips, pins, export source |
| State counter (app-local) | **The KPI** — six named states + the aha line |
| Stack card (app-local) | The per-site answer with every producer chip |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive) | State colours + layer rows with producer · date; click hides a layer (struck through), shift-click isolates, Esc restores |
| `upload` | The customer's site file — browser only (SR-7) |
| `filter` | The state chips (connection 5) |
| `table` | The tray body |
| `button` + menu | Add site · Export ▾ (PDF · CSV · GeoJSON) |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Stack card (left, 300–520 px) · tray (bottom, 22–70 vh) |
| `text` | Strip, footer, aha line, designed states, About |
| Processing (point-in-polygon, intersection) | In the domain module, in the browser — no server, no engine |
| Live polling (`extentChange` + 5-min poll) | NWS flood watches / warnings only — SR-1 |
| Export / report | Memo PDF + CSV + GeoJSON (§5.7) |
| `setUrlParam` / deep link | `?state=&site=&pins=` |
| `measure` tool | On, imperial (§2.4) |
| `search` · `draw` · `locate` · `print` | Off (§2.4) |
| `kpi` / `gauge` / `chart` | Not used — the counter is six labelled counts; a gauge or bar would imply a target or a ranking |
| Rank numerals / severity sort / score / composite | **Never** — a sibling's device and SR-3/SR-4 |
| `swipe` / `compare` / nested bands / time slider | Not used — sibling devices; the registers are dated, not temporal |
| `carto` / `query` / `date-filter` | Not used — the state filter is the only filter |
| `data-actions` / `share` / `bookmarks` | Not used — pin and Export are the actions; the deep link is the share |
| Routing / drive time | Not used — nothing is routed |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Optional write-back only (§5.9), never in the loop |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`screening-tray`** — a docked, resizable table with a state-chip column, pins, a title that always shows
   the total, row select and `recordsChange`. Props `{ rows, stateField, stateEnum, pinKey }`. **Fallback:**
   `table` with a text `state` column (loses the chip colour, keeps the text).
2. **`state-counter`** — fixed-order labelled counts that act as a single-select filter, plus a computed
   sentence slot. **Fallback:** six `kpi` tiles + a `text` (loses the filter click).
3. **`stack-card`** — a key/value card whose every line carries a producer chip and a status. **Fallback:** the
   site popup with the same lines (`popupInfo` with `fieldInfos`).

## 3. Data sources

Eleven bound layers plus the stand-in book (extracted at build time), all keyless. Every layer answered
`Origin: http://localhost:8170` with CORS on 2026-11-16 (§4), so `server.mjs` proxies nothing. "OID" is what
each service declares — read from `returnIdsOnly`, never assumed (the DWR MapServer layers declare **no**
`objectIdField` in their layer JSON). Every query asks `outSR=4326` and pages by `resultOffset`.
**Per-request budget:** 60 s for every source except D5 (DWR 200-year), which pages by **250**
under a **180 s** budget — one 1,000-feature Stockton page of D5 is about 13 MB and can take more than 90 s, so a
shared 60 s budget would fail it while the host is up.

| # | Role (layer id) | Authority | URL | Fields bound | OID | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|---|
| D1 | **FEMA zones — the classifier** (`fema-zones`) | FEMA NFHL data, **republished by a county GIS account** (Solano County, ArcGIS Online item "FEMA National Flood Hazard Layer") | `https://services8.arcgis.com/yZMpWjUY470LlO5I/arcgis/rest/services/fema_nfhl/FeatureServer/0` | `DFIRM_ID` `FLD_ZONE` `ZONE_SUBTY` `SFHA_TF` `STATIC_BFE` `V_DATUM` | `agol_objectid` | copy edited 2026-11-11; item modified 2026-11-12 | outside its extent → D4 | T1 T2 T3 |
| D2 | **FIRM panels** (`firm-panels`) | as D1 | `…/fema_nfhl/FeatureServer/3` | `FIRM_PAN` `PANEL_TYP` `EFF_DATE` `DFIRM_ID` | `agol_objectid` | as D1; Stockton panels effective 2009-10-16 | no panel → state 6 corroborated | T4 |
| D3 | **LOMRs** (`lomr`) | as D1 | `…/fema_nfhl/FeatureServer/4` | `LOMR_ID` `CASE_NO` `EFF_DATE` `STATUS` | `agol_objectid` | as D1; newest in Stockton 26-09-0283P, eff. 2026-09-28 | *"No LOMR polygon here …"* | T4 T5 |
| D4 | **FEMA zones — statewide reduced mirror** (`fema-zones-statewide`) | Esri Living Atlas "USA Flood Hazard Areas" (source FEMA), **Esri Master License Agreement** | `https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0` `where DFIRM_ID LIKE '06%'` | `DFIRM_ID` `FLD_ZONE` `ZONE_SUBTY` `SFHA_TF` | `OBJECTID` | edited 2026-04-15 | "Mirror can't tell" (§2.6) | T2 |
| D5 | **DWR 200-year composite** (`dwr-200`) | California DWR, Best Available Maps (LFPZ/BAM service) — awareness, not regulatory | `https://utility.arcgis.com/usrsvcs/servers/ca7565ca7eaf4130b46a82f063c515b5/rest/services/Boundaries/LFPZBAM/MapServer/2` | geometry only (`OBJECTID` `Id`) | `OBJECTID` (ids only) | no edit date published — "DWR BAM, date not stated by the service" | *"outside this layer"* | T6 T7 |
| D6 | **DWR awareness floodplain** (`dwr-awareness`) | California DWR, BAM "DWR Awareness" (100-year) | `https://utility.arcgis.com/usrsvcs/servers/69889c3b9c13475eb3fdb3c78363a369/rest/services/Boundaries/BAM/MapServer/8` | `Source` `Folder` | `OBJECTID` (ids only) | not stated by the service | *"No DWR awareness polygon in view"* (Stockton 0) | T6 T7 |
| D7 | **Levee flood protection zone — deep** (`lfpz-deep`) | California DWR (consultants named in the copyright), republished by Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Levee_Flood_Protection_Zone_Deep/FeatureServer/9` | `TYPE` `Flood_Type` `Depth_Rang` `Depth_Clas` `Flood_Sour` | `OBJECTID` | edited 2023-11-16 | *"outside this layer"* | T8 |
| D8 | **Levee flood protection zone — shallow** (`lfpz-shallow`) | as D7 | `…/Levee_Flood_Protection_Zone_Shallow/FeatureServer/10` | as D7 | `OBJECTID` | edited 2023-11-16 | as D7 | T8 |
| D9 | **Federal levee centrelines** (`levee-federal`, context) | California Levee Database extract, republished by Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Federal_Levee_Centerline/FeatureServer/0` | `LEVEE_ID` `FEATURE_NAME` `LEVEE_TYPE_D` `FLOOD_SOURCE` | `OBJECTID` | edited 2023-02-13 | none in view → no line | T9 |
| D10 | **Non-federal levee centrelines** (`levee-nonfederal`, context) | as D9 | `…/Non_Federal_Levee_Centerline/FeatureServer/0` | as D9 | `OBJECTID` | edited 2023-02-13 | as D9 | T9 |
| D11 | **NWS flood watches / warnings** (`nws-flood`, SR-1 context) | NOAA National Weather Service | `https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1` `where prod_type LIKE '%Flood%'` | `prod_type` `phenom` `sig` `issuance` `expiration` `wfo` `url` | `objectid` (ids only) | live; polled every 5 min | *"No NWS flood watches or warnings in this view as of …"* | T10 |
| S | **Stand-in site book** (`sites`, `site-parcels`) | San Joaquin County Assessor parcels, published by San Joaquin County Public Works — **licence not stated** (ruled usable as a labelled stand-in) | `https://services2.arcgis.com/GQhSReJEO6f7tsvy/arcgis/rest/services/Parcels/FeatureServer/0` `where DESCRIPTION LIKE 'VAC%' AND LANDSIZE_ACRES>=5` in the Stockton box `-121.4,37.9,-121.2,38.05` → `app/data/standin-book.geojson` | **only** `OBJECTID` `APN` `DESCRIPTION` `LANDSIZE_ACRES` — never `LAND_VALUE`, owner, `MAILING_ADDRESS` or any other field | `OBJECTID` | layer edited 2026-11-09; roll year 2026 | replaced by the customer's file | T11 |

**Proprietary lane (the customer's own).** The customer's site book (CSV with `lat`/`lon` and an id, or
GeoJSON points / polygons) loads in the browser and replaces S. It is never sent anywhere; no geocoder is
wired.

**Not bound, and why.** **FEMA's own NFHL service** (`hazards.fema.gov`) and the **Map Service Center**
(`msc.fema.gov`) — refused every connection from our network (TCP reset or TLS timeout, 12 of 12
attempts across two sessions, plus this part's): named in About as the authority, never called. **The Cal OES
copy of FEMA flood hazard areas** (`FEMA_Flood_Hazard_Areas/FeatureServer/3`, edited 2025-01-07): stale, and its
`ZONE_SUBTY` values do not match its `FLD_ZONE` (3,892 "AE · Area of Minimal Flood Hazard", 137 "AE · Area With
Reduced Flood Risk Due To Levee" — §4.4, T3) — not usable for a classifier. **DWR's LFPZ "Parcel" layer**
(its copyright names a commercial parcel-data vendor as originator; licence ruled out). **Cal OES 2023 levee-break incidents** (9 points, 0 in Stockton) and
**DINS structures in the SFHA** (344, LA County only) — outside the demo region and not part of the question.
**Commercial flood models** (First Street, Fathom and similar) — paid; named in About as what the customer may
bring. **Dam-inundation maps** — an NHD item but not a FEMA / DWR floodplain; out of scope this release.

## 4. Verify — commands and literal responses

Probed **2026-11-16 08:46–08:50Z** (10:46–10:50 local) by Python 3.12 `urllib` with `Origin:
http://localhost:8170` and `User-Agent: strata-hy06-probe/1.0`. For each layer: `?f=json`, `returnIdsOnly`,
`returnCountOnly` with the bound `where`, the Stockton box count, an empty `where 1=0`, group-by statistics on the
bound fields, an `OPTIONS` preflight, and the ArcGIS Online item (`/sharing/rest/content/items/<serviceItemId>`).
The same layers were probed twice earlier the same morning (06:45–07:12Z and 07:41–08:14Z) with identical counts.
Fields and a two-row sample were read in a second pass (08:51Z).

### 4.1 D1 — FEMA zones, the full NFHL copy

```
### D1 solano-fema-nfhl-zones  2026-11-16T08:47:52+00:00
URL https://services8.arcgis.com/yZMpWjUY470LlO5I/arcgis/rest/services/fema_nfhl/FeatureServer/0
name 'Flood Hazard Zones' · HTTP 200 · 4.9s · ACAO * · objectIdField agol_objectid · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2026-11-11T07:03:21+00:00 · copyright 'Federal Emergency Management Agency (FEMA)'
returnIdsOnly objectIdFieldName agol_objectid · ids 23015
where 1=1 → count 23015
Stockton box -121.4,37.9,-121.2,38.05 → count 203
empty where 1=0 → features 0 error None
group FLD_ZONE @Stockton [('X', 108), ('A', 35), ('AE', 30), ('AH', 18), ('AO', 12)]
group ZONE_SUBTY @Stockton [(None, 90), ('AREA OF MINIMAL FLOOD HAZARD', 46), ('0.2 PCT ANNUAL CHANCE FLOOD HAZARD', 32), ('AREA WITH REDUCED FLOOD RISK DUE TO LEVEE', 28), ('FLOODWAY', 5), ('1 PCT DEPTH LESS THAN 1 FOOT', 2)]
preflight 200 *
item a0b68c25809545439ca86623f78f5cce: title 'FEMA National Flood Hazard Layer' · owner sage_solano · modified 2026-11-12 · licenseInfo ' For official flood zone determinations use FEMA's Flood Map Service Center (https://msc.fema.gov) or the County floodplain administrator.  Terms of use required by FEMA for the NFHL: Unknown (not rec' · accessInformation 'Federal Emergency Management Agency (FEMA), National Flood Hazard Layer: https://www.fema.gov/flood-'
D1 fields ['agol_objectid', 'GFID', 'src_OBJECTID', 'DFIRM_ID', 'VERSION_ID', 'FLD_AR_ID', 'STUDY_TYP', 'FLD_ZONE', 'ZONE_SUBTY', 'SFHA_TF', 'STATIC_BFE', 'V_DATUM', 'DEPTH', 'LEN_UNIT', 'VELOCITY', 'VEL_UNIT', 'AR_REVERT', 'AR_SUBTRV', 'BFE_REVERT', 'DEP_REVERT', 'DUAL_ZONE', 'SOURCE_CIT', 'GlobalID', 'source_SHAPE_STArea', 'source_SHAPE_STLength', 'Shape__Area', 'Shape__Length']
D1 sample [{'FLD_ZONE': 'X', 'ZONE_SUBTY': 'AREA OF MINIMAL FLOOD HAZARD', 'SFHA_TF': 'F', 'STATIC_BFE': -9999, 'V_DATUM': '', 'DFIRM_ID': '06077C'}, {'FLD_ZONE': 'AH', 'ZONE_SUBTY': None, 'SFHA_TF': 'T', 'STATIC_BFE': 26, 'V_DATUM': 'NAVD88', 'DFIRM_ID': '06077C'}]
whole-copy FLD_ZONE × ZONE_SUBTY (HY.06 08:5xZ): [('X', '0.2 PCT ANNUAL CHANCE FLOOD HAZARD', 9637), ('AE', None, 5942), ('X', 'AREA OF MINIMAL FLOOD HAZARD', 4416), ('A', None, 929), ('AE', 'FLOODWAY', 757), ('AO', None, 517), ('VE', None, 305), ('AH', None, 245), ('X', 'AREA WITH REDUCED FLOOD RISK DUE TO LEVEE', 150), ('D', None, 65), ('X', '1 PCT DEPTH LESS THAN 1 FOOT', 27), ('OPEN WATER', None, 15), ('A99', None, 7), ('AE', 'FLOODWAY CONTAINED IN CHANNEL', 2), ('V', None, 1)]
layer extent (HY.03): [-123.125, 37.3256, -120.0051, 39.5814]
```

**T1** The copy is a **county user's republication** of FEMA data; its own licence text says FEMA's terms are
"Unknown (not recorded with the source)" and points official determinations to FEMA MSC — state both (SR-6),
never call it FEMA's service. **T2** Subtype strings are **UPPER CASE** here and Title Case in D4 (`AREA WITH
REDUCED FLOOD RISK DUE TO LEVEE` vs `Area With Reduced Flood Risk Due To Levee`) — match case-insensitively on
`LEVEE`, `0.2 P`, `1 P`. **T3** `STATIC_BFE = -9999` is the "no BFE" sentinel and `V_DATUM` is `''` there — never
print −9999. The copy's extent covers the Bay–Delta region only; outside it the classifier switches to D4 and says
so.

### 4.2 D2 / D3 — FIRM panels and LOMRs (same copy)

```
### D2 solano-fema-nfhl-firm-panels  2026-11-16T08:48:19+00:00
URL https://services8.arcgis.com/yZMpWjUY470LlO5I/arcgis/rest/services/fema_nfhl/FeatureServer/3
name 'FIRM Panels' · HTTP 200 · 0.6s · ACAO * · objectIdField agol_objectid · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2026-11-11T07:03:28+00:00 · copyright 'Federal Emergency Management Agency (FEMA)'
returnIdsOnly objectIdFieldName agol_objectid · ids 1341
where 1=1 → count 1341
Stockton box -121.4,37.9,-121.2,38.05 → count 12
empty where 1=0 → features 0 error None
group PANEL_TYP @Stockton [('Countywide, Panel Printed', 12)]
preflight 200 *
D2 fields ['agol_objectid', 'src_OBJECTID', 'DFIRM_ID', 'VERSION_ID', 'FIRM_ID', 'ST_FIPS', 'PCOMM', 'PANEL', 'SUFFIX', 'FIRM_PAN', 'PANEL_TYP', 'PRE_DATE', 'EFF_DATE', 'SCALE', 'PNP_REASON', 'BASE_TYP', 'SOURCE_CIT', 'GFID', 'source_SHAPE_STArea', 'source_SHAPE_STLength', 'GlobalID', 'Shape__Area', 'Shape__Length']
D2 sample [{'FIRM_PAN': '06077C0340F', 'PANEL_TYP': 'Countywide, Panel Printed', 'EFF_DATE': 1255651200000, 'DFIRM_ID': '06077C'}, {'FIRM_PAN': '06077C0435F', 'PANEL_TYP': 'Countywide, Panel Printed', 'EFF_DATE': 1255651200000, 'DFIRM_ID': '06077C'}]
Stockton panels: 06077C0295F 0315F 0320F 0340F 0435F 0445F 0455F 0460F 0465F 0470F 0480F 0490F — all EFF_DATE 1255651200000 (2009-10-16)

### D3 solano-fema-nfhl-lomrs  2026-11-16T08:48:47+00:00
URL https://services8.arcgis.com/yZMpWjUY470LlO5I/arcgis/rest/services/fema_nfhl/FeatureServer/4
name 'LOMRs' · HTTP 200 · 0.53s · ACAO * · objectIdField agol_objectid · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2026-11-11T07:03:30+00:00 · copyright 'Federal Emergency Management Agency (FEMA)'
returnIdsOnly objectIdFieldName agol_objectid · ids 153
where 1=1 → count 153
Stockton box -121.4,37.9,-121.2,38.05 → count 12
empty where 1=0 → features 0 error None
group STATUS @Stockton [('Effective', 12)]
preflight 200 *
D3 fields ['agol_objectid', 'src_OBJECTID', 'DFIRM_ID', 'VERSION_ID', 'LOMR_ID', 'EFF_DATE', 'CASE_NO', 'SCALE', 'STATUS', 'SOURCE_CIT', 'source_SHAPE_STArea', 'source_SHAPE_STLength', 'GFID', 'GlobalID', 'Shape__Area', 'Shape__Length']
Stockton LOMRs (CASE_NO · EFF_DATE ms): 10-09-3842P 1301443200000 · 11-09-3890P 1318291200000 · 11-09-3002P 1314921600000 (×4 polygons: _28 _29 _30 _34) · 12-09-1923P 1351468800000 · 16-09-2351P 1498176000000 · 22-09-0749P 1694390400000 · 25-09-0082P 1761523200000 · 25-09-0442P 1770595200000 · 26-09-0283P 1790553600000
```

**T4** `EFF_DATE` is epoch milliseconds (UTC midnight) — format as a date, never local time (2009-10-16, not
"Oct 15"). **T5** One LOMR case can be several polygons (11-09-3002P × 4) — group by `CASE_NO` in the card; the
panel effective date (2009) is older than all twelve LOMR polygons (nine cases, 2011–2026), which is exactly the SR-6 point:
the panel alone is not "the map".

### 4.3 D4 — the statewide reduced mirror

```
### D4 esri-usa-flood-hazard-areas-view  2026-11-16T08:48:52+00:00
URL https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0
name 'USA_Flood_Hazard_Areas' · HTTP 200 · 5.45s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2026-04-15T13:56:21+00:00 · copyright ''
returnIdsOnly objectIdFieldName OBJECTID · ids 96245
where DFIRM_ID LIKE '06%' → count 96245
Stockton box -121.4,37.9,-121.2,38.05 → count 157
empty where 1=0 → features 0 error None
group FLD_ZONE @Stockton [('X', 61), ('A', 36), ('AE', 30), ('AH', 18), ('AO', 12)]
preflight 200 *
item ccd29fb4bd5e4b44a2d61638829a5d7e: title 'USA Flood Hazard Areas' · owner esri_landscapes · modified 2026-07-20 · licenseInfo '   This work is licensed under the Esri Master License Agreement. &nbsp;    View Summary   |   View Terms of Use   ' · accessInformation 'Source: FEMA, Esri'
D4 fields ['OBJECTID', 'DFIRM_ID', 'VERSION_ID', 'FLD_AR_ID', 'STUDY_TYP', 'FLD_ZONE', 'ZONE_SUBTY', 'SFHA_TF', 'STATIC_BFE', 'V_DATUM', 'DEPTH', 'LEN_UNIT', 'VELOCITY', 'VEL_UNIT', 'AR_REVERT', 'AR_SUBTRV', 'BFE_REVERT', 'DEP_REVERT', 'DUAL_ZONE', 'SOURCE_CIT', 'GFID', 'esri_symbology', 'SHAPE__Area', 'SHAPE__Length']
D4 sample [{'FLD_ZONE': 'X', 'ZONE_SUBTY': '0.2 Percent Annual Chance Flood Hazard', 'SFHA_TF': 'F', 'DFIRM_ID': '06077C'}, {'FLD_ZONE': 'X', 'ZONE_SUBTY': 'Area With Reduced Flood Risk Due To Levee', 'SFHA_TF': 'F', 'DFIRM_ID': '06077C'}]
CA DFIRM_ID LIKE '06%' AND FLD_ZONE='X' AND (ZONE_SUBTY IS NULL OR ZONE_SUBTY LIKE '%Minimal%') {'count': 0}
CA DFIRM_ID LIKE '06%' AND FLD_ZONE='D' {'count': 0}
CA DFIRM_ID LIKE '06%' AND FLD_ZONE LIKE 'AREA NOT%' {'count': 0}
```

### 4.4 The trap that decides the zone source — reduced mirror and stale copy

The reduced mirror carries **no unshaded X and no Zone D in California** (§4.3, last three lines): a site with
no polygon there could be minimal-hazard X or unmapped, and a Zone D site would read as "no polygon". The Cal OES
copy (not bound) pairs zones with impossible subtypes:

```
caloes FLD_ZONE × ZONE_SUBTY (whole layer, 2026-11-16 08:5xZ): [('X', '0.2 Percent Annual Chance Flood Hazard', 36641), ('AE', '0.2 Percent Annual Chance Flood Hazard', 13876), ('A', '0.2 Percent Annual Chance Flood Hazard', 5206), ('AE', 'Area of Minimal Flood Hazard', 3892), ('AE', 'Floodway', 2284), ('AO', '0.2 Percent Annual Chance Flood Hazard', 1837), ('A', 'Area of Minimal Flood Hazard', 1409), ('VE', '0.2 Percent Annual Chance Flood Hazard', 988), ('X', 'Area With Reduced Flood Risk Due To Levee', 618), …, ('AE', 'Area With Reduced Flood Risk Due To Levee', 137), …]
caloes stockton [('X', '0.2 Percent Annual Chance Flood Hazard', 31), ('A', '0.2 Percent Annual Chance Flood Hazard', 27), ('X', 'Area With Reduced Flood Risk Due To Levee', 24), ('AE', '0.2 Percent Annual Chance Flood Hazard', 19), ('AH', '0.2 Percent Annual Chance Flood Hazard', 13), ('A', 'Area of Minimal Flood Hazard', 8), …]
```

Hence D1 (full copy, consistent pairs, panels and LOMRs from the same release) is the classifier wherever it
covers, and D4 the labelled fallback.

### 4.5 D5 / D6 — DWR 200-year composite and awareness

```
### D5 dwr-lfpz-bam200-composite  2026-11-16T08:49:21+00:00
URL https://utility.arcgis.com/usrsvcs/servers/ca7565ca7eaf4130b46a82f063c515b5/rest/services/Boundaries/LFPZBAM/MapServer/2
name 'BAM 200 Year Composite' · HTTP 200 · 1.4s · ACAO http://localhost:8170 · objectIdField None · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
returnIdsOnly objectIdFieldName OBJECTID · ids 32756
where 1=1 → count 32756
Stockton box -121.4,37.9,-121.2,38.05 → count 580
empty where 1=0 → features 0 error None
preflight 200 http://localhost:8170
D5 fields ['OBJECTID', 'Shape', 'Id', 'SQMI_PBSJ', 'Shape_Length', 'Shape_Area']
D5 sample [{'OBJECTID': 16598, 'Id': 0}, {'OBJECTID': 16600, 'Id': 0}]

### D6 dwr-bam-awareness-100  2026-11-16T08:49:29+00:00
URL https://utility.arcgis.com/usrsvcs/servers/69889c3b9c13475eb3fdb3c78363a369/rest/services/Boundaries/BAM/MapServer/8
name 'DWR Awareness' · HTTP 200 · 1.23s · ACAO http://localhost:8170 · objectIdField None · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
returnIdsOnly objectIdFieldName OBJECTID · ids 5820
where 1=1 → count 5820
Stockton box -121.4,37.9,-121.2,38.05 → count 0
empty where 1=0 → features 0 error None
preflight 200 http://localhost:8170
D6 fields ['OBJECTID', 'Shape', 'Source', 'Folder', 'Shape_Length', 'Shape_Area']
```

**T6** The DWR layers sit behind an `utility.arcgis.com/usrsvcs/servers/<id>` proxy URL; the layer JSON declares
**no `objectIdField`** — read `objectIdFieldName` from `returnIdsOnly` (`OBJECTID` here), or the
`esriFieldTypeOID` field, per layer; sibling layers in the same service differ (`OBJECTID_1` elsewhere in BAM). **T7** No edit date and no
copyright are published — the chip says *"DWR Best Available Maps — date not stated by the service"*; the CORS
header echoes the `Origin` rather than `*` (works; preflight 200). The 200-year composite is 580 small polygons in
the Stockton box — fetch by view extent and page; never cap at 2,000 silently.

### 4.6 D7 / D8 — levee flood protection zones

```
### D7 caloes-lfpz-deep  2026-11-16T08:49:35+00:00
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Levee_Flood_Protection_Zone_Deep/FeatureServer/9
name 'Levee Flood Protection Zone (Deep)' · HTTP 200 · 0.65s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2023-11-16T07:09:33+00:00 · copyright 'California Department of Water Resources, with consulting services from HDR, RBF, CH2M-Hill, Wood Rodgers, and Atkins (f'
returnIdsOnly objectIdFieldName OBJECTID · ids 92
where 1=1 → count 92
Stockton box -121.4,37.9,-121.2,38.05 → count 11
empty where 1=0 → features 0 error None
group Depth_Clas @Stockton [('Deep', 11)]
group TYPE @Stockton [('Two Leveed Streams', 7), ('Ring Levees', 4)]
preflight 200 *
item 1bac38dc145247c399c8f289b82cabb5: title 'Levee Flood Protection Zone Deep' · owner SHMP_DM · modified 2023-11-16 · licenseInfo 'Levee Flood Protection Zones estimate the maximum area that may be inundated if a project levee fails when the water surface elevation is at the top of a project levee. Zones depicted in this dataset ' · accessInformation 'California Department of Water Resources, with consulting services from HDR, RBF, CH2M-Hill, Wood Ro'
D7 fields ['OBJECTID', 'TYPE', 'Flood_Type', 'Depth_Rang', 'Depth_Clas', 'Flood_Sour', 'Lfpzid', 'Sqfeet', 'Shape__Area', 'Shape__Length']
D7 sample [{'TYPE': 'Ring Levees', 'Flood_Type': 'Ponding Area Zone', 'Depth_Rang': "11' - 29'", 'Depth_Clas': 'Deep', 'Flood_Sour': 'San Joaquin River'}, {'TYPE': 'Ring Levees', 'Flood_Type': 'Ponding Area Zone', 'Depth_Rang': "3' - 13'", 'Depth_Clas': 'Deep', 'Flood_Sour': 'Calaveras River'}]

### D8 caloes-lfpz-shallow  2026-11-16T08:49:42+00:00
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Levee_Flood_Protection_Zone_Shallow/FeatureServer/10
name 'Levee Flood Protection Zone (Shallow)' · HTTP 200 · 0.61s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2023-11-16T07:10:10+00:00 · copyright 'California Department of Water Resources, with consulting services from HDR, RBF, CH2M-Hill, Wood Rodgers, and Atkins (f'
returnIdsOnly objectIdFieldName OBJECTID · ids 155
where 1=1 → count 155
Stockton box -121.4,37.9,-121.2,38.05 → count 15
empty where 1=0 → features 0 error None
group Depth_Clas @Stockton [('Shallow', 15)]
group TYPE @Stockton [('Shallow', 8), ('Two Leveed Streams', 6), ('Ring Levees', 1)]
preflight 200 *
D8 sample [{'TYPE': 'Shallow', 'Flood_Type': 'Perched Levee Zone', 'Depth_Rang': '<3ft', 'Depth_Clas': 'Shallow', 'Flood_Sour': 'Calaveras River, Stockton Diverting Canal'}, {'TYPE': 'Shallow', 'Flood_Type': 'Perched Levee Zone', 'Depth_Rang': '<3ft', 'Depth_Clas': 'Shallow', 'Flood_Sour': 'Bear Creek'}]
```

**T8** The item's own description: LFPZs "estimate the maximum area that may be inundated if a project levee
fails when the water surface elevation is at the top of a project levee" — quote it in About; it is a
levee-failure awareness zone, not a FEMA zone and not a flood probability. `Depth_Rang` is free text (`"11' -
29'"`, `"<3ft"`) — print it verbatim (SR-5), never parse it into a number.

### 4.7 D9 / D10 — levee centrelines (context)

```
### D9 caloes-federal-levee-centerline  2026-11-16T08:49:47+00:00
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Federal_Levee_Centerline/FeatureServer/0
name 'Federal Levee Centerline' · HTTP 200 · 0.94s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolyline · lastEditDate 2023-02-13T20:32:04+00:00 · copyright ''
returnIdsOnly objectIdFieldName OBJECTID · ids 4117
where 1=1 → count 4117
Stockton box -121.4,37.9,-121.2,38.05 → count 98
preflight 200 *
item 9711346ba3c04efbb5f509e020175f85: title 'Federal Levee Centerline' · owner Jessica.Chavez@CalOES.ca.gov_CalEMA · modified 2024-10-04 · licenseInfo '' · accessInformation ''
D9 sample [{'LEVEE_ID': 9243, 'FEATURE_NAME': 'Mormon Slough Unit 15b', 'LEVEE_TYPE_D': 'Mainline', 'FLOOD_SOURCE': 'Calaveras River'}, {'LEVEE_ID': 9244, 'FEATURE_NAME': 'Mormon Slough Unit 15b', 'LEVEE_TYPE_D': 'Mainline', 'FLOOD_SOURCE': 'Calaveras River'}]

### D10 caloes-nonfederal-levee-centerline  2026-11-16T08:49:53+00:00
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Non_Federal_Levee_Centerline/FeatureServer/0
name 'Non-Federal Levee Centerline' · HTTP 200 · 0.79s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolyline · lastEditDate 2023-02-13T20:33:19+00:00 · copyright ''
returnIdsOnly objectIdFieldName OBJECTID · ids 6951
where 1=1 → count 6951
Stockton box -121.4,37.9,-121.2,38.05 → count 92
preflight 200 *
D10 sample [{'LEVEE_ID': 13896, 'FEATURE_NAME': 'RD 2074 Unit 3', 'LEVEE_TYPE_D': 'Mainline', 'FLOOD_SOURCE': 'Fourteen Mile Slough'}, {'LEVEE_ID': 13897, 'FEATURE_NAME': 'RD 2074 Unit 3', 'LEVEE_TYPE_D': 'Mainline', 'FLOOD_SOURCE': 'Fourteen Mile Slough'}]
```

**T9** Item owners are personal state-agency accounts and the licence fields are blank — the About row says
*"California Levee Database extract republished by Cal OES; licence not stated"*. Both layers exceed 2,000
statewide (4,117 / 6,951) — fetch by view extent, page, and assert.

### 4.8 D11 — NWS flood watches and warnings (SR-1)

```
### D11 nws-wwa-watch-warn-adv  2026-11-16T08:49:58+00:00
URL https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1
name 'WatchesWarnings' · HTTP 200 · 3.52s · ACAO http://localhost:8170 · objectIdField None · maxRecordCount 4000 · geometryType esriGeometryPolygon · lastEditDate None · copyright ''
returnIdsOnly objectIdFieldName objectid · ids 21
where prod_type LIKE '%Flood%' → count 21
Stockton box -121.4,37.9,-121.2,38.05 → count 0
empty where 1=0 → features 0 error None
group prod_type @Stockton []
preflight 200 http://localhost:8170
D11 fields ['objectid', 'prod_type', 'msg_type', 'phenom', 'url', 'expiration', 'onset', 'ends', 'issuance', 'event', 'sig', 'wfo', 'idp_filedate', 'idp_ingestdate', 'cap_id', 'shape']
D11 sample [{'prod_type': 'Flood Warning', 'phenom': 'FL', 'sig': 'W', 'issuance': '2026-11-15T21:54:00-08:00', 'expiration': '2026-11-16T06:00:00-08:00', 'wfo': 'KSEW', …}, {'prod_type': 'Flood Warning', 'phenom': 'FL', 'sig': 'W', 'issuance': '2026-11-15T19:36:00-06:00', 'expiration': '2026-11-16T10:45:00-06:00', 'wfo': 'KCRP', …}]
whole-layer count (all products) at 07:52Z / 08:12Z: 827 / 835 (moves — live)
```

**T10** The demo region's normal state is **empty** (0 in Stockton) — the empty sentence is the screen the demo
shows; a fixture must prove a non-empty render. `issuance` / `expiration` are ISO strings with the issuing
office's offset — show them as given plus the fetch time in local time.

### 4.9 S — the stand-in book, and the computed reading (the headline numbers)

```
### S sjc-pw-parcels (stand-in book)  2026-11-16T08:50:08+00:00
URL https://services2.arcgis.com/GQhSReJEO6f7tsvy/arcgis/rest/services/Parcels/FeatureServer/0
name 'Parcels' · HTTP 200 · 0.43s · ACAO * · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · lastEditDate 2026-11-09T18:30:26+00:00 · copyright "San Joaquin County Assessor's Office"
returnIdsOnly objectIdFieldName OBJECTID · ids 487
where DESCRIPTION LIKE 'VAC%' AND LANDSIZE_ACRES>=5 → count 487
Stockton box -121.4,37.9,-121.2,38.05 → count 113
empty where 1=0 → features 0 error None
group CATEGORY @Stockton [('INDUSTRIAL', 66), ('RESIDENTIAL', 21), ('UTILITIES & GOVERNMENT', 14), ('COMMERCIAL', 12)]
preflight 200 *
item 03f97b03d2614a6b8505dd16962a0922: title 'Parcels' · owner SanJoaquinCountyPW · modified 2026-11-05 · licenseInfo '' · accessInformation 'San Joaquin County Department of Public Works'
S sample (outFields=APN,DESCRIPTION,CATEGORY,LANDSIZE_ACRES) [{'APN': '16819007', 'DESCRIPTION': 'VAC COMMERICAL LAND - UNDEVELOPED', 'CATEGORY': 'COMMERCIAL', 'LANDSIZE_ACRES': 19.35}, {'APN': '16819015', 'DESCRIPTION': 'VAC COMMERICAL LAND - UNDEVELOPED', 'CATEGORY': 'COMMERCIAL', 'LANDSIZE_ACRES': 12.9}]
```

The computed reading — every layer fetched by the Stockton box with `f=geojson`, paged, count asserted against
`returnIdsOnly`; site point as §2.6; point-in-polygon with `covers` (boundary counts as inside). Run 08:36–08:46Z
(Python 3.12 + Shapely 2.1 as the reference implementation; the app re-implements it in JS and the live suite must
match). The last five lines are a second read of the same saved result:

```
run 2026-11-16T08:36:51+00:00
nfhl oid OBJECTID n 157
panels oid agol_objectid n 12
lomr oid agol_objectid n 12
bam200 oid OBJECTID n 580
deep oid OBJECTID n 11
shallow oid OBJECTID n 15
book oid OBJECTID n 113
solano zones in box 203
run 2026-11-16T08:45:50+00:00
book M 113 site point {'centroid': 110, 'chord': 3} multi-zone hits 0
states (full copy) {'levee_x': 44, 'shaded_x': 22, 'sfha': 30, 'unshaded_x': 17}
states (Esri reduced view) {'levee_x': 44, 'shaded_x': 22, 'sfha': 30, 'no_polygon': 17}
agreement full vs view {'levee_x|levee_x': 44, 'shaded_x|shaded_x': 22, 'sfha|sfha': 30, 'unshaded_x|no_polygon': 17}
N levee_x 44 K in BAM200 19 J in LFPZ deep 23 in LFPZ shallow 18 in any LFPZ 41
N acres 519.88 book acres 1442.88
  levee_x 44 bam200 19 deep 23 shallow 18 lomr 6 straddle>1 12
  shaded_x 22 bam200 0 deep 2 shallow 7 lomr 0 straddle>1 10
  sfha 30 bam200 30 deep 4 shallow 3 lomr 2 straddle>1 9
  unshaded_x 17 bam200 0 deep 5 shallow 0 lomr 0 straddle>1 9
panels hit [('06077C0470F', 27), ('06077C0490F', 24), ('06077C0460F', 19), ('06077C0480F', 11), ('06077C0455F', 9), ('06077C0465F', 7), ('06077C0320F', 7), ('06077C0315F', 6), ('06077C0340F', 1), ('06077C0295F', 1), ('06077C0435F', 1)] no panel 0
lomr hit [('25-09-0442P', 3), ('11-09-3002P', 2), ('10-09-3842P', 1), ('12-09-1923P', 1), ('11-09-3890P', 1)]
unshaded_x with no DWR/LFPZ 12
largest 5 levee_x [('16817007', 50.02, True, True, False), ('07117005', 50, False, True, False), ('12002036', 41.1, False, False, True), ('16334009', 27.56, True, True, False), ('14523013', 22.11, True, True, False)]
unshaded in deep [('14519016', 10.57), ('13310002', 5.93), ('13310003', 6.74), ('13306006', 28.81), ('14519021', 11.2)]
levee_x neither bam nor lfpz 2
levee_x bam200 and deep 18
```

**Reading.** M **113** · N **44** (X behind a levee, 519.88 of 1,442.88 acres) · K **19** of 44 inside DWR's
200-year composite · J **23** of 44 in a deep LFPZ · L **41** of 44 in an LFPZ of either class · 18 in both
DWR 200-year and deep LFPZ · 2 in neither. Zone D 0 · Unmapped 0 (every site under a printed 2009-10-16 panel).
A second finding the demo can use: **5 of the 17 unshaded-X sites sit in a deep LFPZ** (12 are "no mapped flood
hazard in the layers shown"). Every SFHA site (30) is inside the 200-year composite. Six levee-X sites lie under a
LOMR polygon (one under 25-09-0442P, effective 2026-02-09). Both zone sources agree on every site that has a
polygon in both (96 of 96); the 17 "no polygon" sites in the reduced mirror are unshaded X in the full copy — the
reason D1 leads.

**T11** The parcel layer carries assessed values, owner care-of and **mailing addresses** of private owners —
the extract names its `outFields` explicitly and the live suite asserts no other field is in the file; never
`outFields=*`. `DESCRIPTION` is free text with the Assessor's spelling (`VAC COMMERICAL LAND`) — filter with
`LIKE 'VAC%'`, print verbatim.

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from a
CDN, the map controls vendored. Port **8170** (the app's server); a busy port steps to 8171, then 8172; nothing
else listens.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Region | Stockton box `-121.4,37.9,-121.2,38.05` (San Joaquin County, DFIRM 06077C) |
| Book | stand-in: vacant land ≥ 5 acres (113 parcels) until a file is loaded |
| State filter | none (all six) |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |
| Tools | measure (imperial) + scale bar (imperial) |

### 5.1 Prerequisites and vendoring

Node 22 (on Node 20, `drive.mjs` needs `node --experimental-websocket`). Vendor the
controls: `node strata/packages/map-controls/scripts/vendor.mjs <app>/map-controls` (version 1.0.4), then
`node <app>/map-controls/check-drift.mjs` → **OK**.

### 5.2 Extract the stand-in book (build time, `build-book.mjs`)

1. Query S with the §3 `where`, the Stockton envelope, `outFields=OBJECTID,APN,DESCRIPTION,LANDSIZE_ACRES` (never
   `*`), `outSR=4326`, `f=geojson`, paged by `resultOffset`; assert the row count equals `returnIdsOnly` (113 on
   2026-11-16; a moved count is reported, not failed, and recorded in the manifest).
2. Write `data/standin-book.geojson` (each feature `properties`: `site_id = "apn:<APN>"`, `apn`, `description`,
   `acres`, `standin: true`) and `data/manifest.json` (URL, `where`, fetch time, layer `lastEditDate`, row count,
   the field list actually received).
3. Nothing else is extracted: every regulatory layer is fetched live by the browser for the sites' extent.

### 5.3 Files

```
app/
  index.html               shell, theme tokens, the inline module
  screen.mjs               the domain: site point, point-in-polygon, six-state classifier, stack lines, counter + aha line, tray model, exports — DOM-free, fetch injectable
  layers.mjs               the map spec as ESRI Web Map JSON (drawingInfo per §2.3), layer fetch + paging, LayerDescriptors with producer/status/date
  server.mjs               zero-dependency static server on :8170
  build-book.mjs           §5.2
  pdf.mjs                  dependency-free one-page-per-site PDF writer (text + one embedded JPEG snapshot)
  data/                    standin-book.geojson + manifest.json (generated, never hand-edited)
  map-controls/            VENDORED @strata/map-controls 1.0.4
  test-screen.mjs          LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `screen.mjs` — the domain

Exports `sitePoint(geom)` (§2.6 centroid-or-chord); `pointInPolygon(pt, geom)` (even-odd over rings, boundary
inclusive); `classify(zoneProps, source)` → one of `sfha · zone_d · levee_x · shaded_x · unshaded_x · unmapped
· mirror_cant_tell · not_screened` (case-insensitive subtype match, T2); `stack(site, layers)` → the lines of
§2.6, each `{ layer, value, producer, status, date }`; `straddles(geom, zones)`; `counter(rows)` and
`ahaLine(rows)` (N/M/K/J/L exactly as §2.6); `toCsv`, `toGeoJSON`, `memoModel`. No function averages, unions or
ranks two hazard layers (SR-3); no string contains "safe", "clear", "no risk", "low risk" (SR-4) — the offline
suite greps the module and the rendered DOM.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` per §2.4's list (top first), each a feature layer fetched by the current view extent (plus
the sites' extent at load), paged by `resultOffset` against `returnCount`, rendered with genuine ESRI
`drawingInfo` (`uniqueValue` on the computed `state` for zones and sites; `simple` for DWR, LFPZ, levees, NWS) and
`popupInfo` (zone popup: zone, subtype, BFE + datum, DFIRM, source + date; LFPZ popup: class, type, depth range,
flood source, the T8 sentence). Each `LayerDescriptor.about` carries `producer`, `study`, `aep`, `datum`,
`date`, `status` (`effective-copy` · `mirror` · `awareness` · `live`) and `licence` — the SR-3 / SR-6 fields the
live suite asserts. `baseMap` = `vt-gray`; `initialState.viewpoint` = the Stockton box.

### 5.6 The tray, the counter, the card

The tray renders from the domain's rows (virtualised past 200 rows, never truncated — the title holds the
total). Pins are kept in `sessionStorage` under `hy-fhmp-pins` (try/catch) and in the deep link for stand-in
rows only. The tray title and the pin column header say *"local — not shared"*.

### 5.7 The export

**CSV** (UTF-8 with BOM) — first row: *"Screening only — not a FEMA flood zone determination; order an SFHDF or
Elevation Certificate. Not a Letter of Map Change, not an NFIP rating, not a Natural Hazard Disclosure statement,
not a ULOP finding, not a hydraulic study."*, *local — not shared*; columns `site_id,apn_or_name,acres,standin,
state,state_text,fema_zone,fema_subtype,sfha_tf,bfe_ft,bfe_datum,zone_source,zone_source_date,firm_panel,
firm_panel_eff,lomr_case,lomr_eff,dwr200,dwr200_source,dwr_awareness,lfpz_depth_class,lfpz_type,
lfpz_depth_range,lfpz_flood_source,lfpz_source,nearest_levee_name,nearest_levee_ft_straight_line,straddles,
site_point_method,nws_products_in_view,nws_record_time,nws_fetch_time,screened_at`. **GeoJSON** — the exported
sites (site point + parcel geometry where present) with the same properties and a top-level `metadata`
{ `notOfRecord`, `sources[]` with producer · URL · date · status, `screenedAt`, `book` }. **PDF** — page 1 the
summary (counter, aha line, sources box, standards box, map snapshot); then one page per exported site (the stack
card's lines, a site snapshot — **up to 12 sites**; above that the memo says the snapshots are omitted — *"Order next: SFHDF / Elevation Certificate / ULOP check with the city"* as plain
text, never a recommendation); every page footer carries the SR-2 line. *"Your file stays on this machine"* on
page 1 when a customer file is loaded.

### 5.8 Local state

The book, the added sites, pins, filter: **local — not shared**, held in the browser only; the customer's file
lives in memory and is gone on reload.

### 5.9 Optional write-back — coexistence only

A customer that keeps a due-diligence GIS may push the exported sites as a layer to **its own** writable,
authenticated ArcGIS service via `@strata/auth-arcgis` (`assertEsriBackend`; a short-lived, referer-bound token;
never store or print a password). It is a separate button behind a configuration flag, off by default, never part
of the signature loop; with no backend configured the app is read-only and the button is absent.

### 5.10 Run

`node build-book.mjs && node server.mjs` → `http://localhost:8170/`. Suites: `node test-screen.mjs` (live) ·
`node test-render.mjs` (offline) · with the server up, `CDP_PORT=9170 node drive.mjs 8170` (browser; app port +
1000). Screenshots with CDP `Page.captureScreenshot` — Chrome's `--screenshot` flag paints before the map loads.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-screen.mjs` | Every §4 contract re-probed: identity, OID from `returnIdsOnly` (`agol_objectid` ×3, `OBJECTID` from ids for the DWR proxies, `objectid` for NWS), counts (D1 23,015 · D2 1,341 · D3 153 · D4 96,245 CA · D5 32,756 · D6 5,820 · D7 92 · D8 155 · D9 4,117 · D10 6,951 — a moved count is reported with old → new, a 0 fails), Stockton box counts (203 · 12 · 12 · 157 · 580 · 0 · 11 · 15 · 98 · 92), CORS with `Origin: http://localhost:8170`; D4 still has 0 unshaded-X / 0 D in CA; the extract carries only the four named fields (T11); every layer descriptor has `producer`/`study`/`date`/`status` (SR-3/SR-6); NWS answers and its record/fetch/cadence fields are filled (SR-1); **§4.9 recomputed in JS** from live layers — 113 · 44 · 19 · 23 · 41, states 30 / 22 / 44 / 0 / 0 / 17, 110 centroid + 3 chord — any difference is printed beside the recipe value |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and a synthetic fixture with **one site per state** (SFHA · D · levee X · shaded X · unshaded X with and without a DWR hit · unmapped · mirror-can't-tell · OPEN WATER · not screened) asserting each label and text (SR-4); case-insensitive subtypes (T2); −9999 never printed (T3); epoch dates as UTC dates (T4); LOMR grouped by case (T5); chord site point for a concave parcel; straddle line; counter fixed order; aha line for N = 0, N > 0 and unread rows (FEMA layer failed or pending, §2.6); no "safe/clear/no risk/low risk" in module or DOM; SR-2 line in footer, CSV first row, GeoJSON metadata, every PDF page; CSV columns exactly §5.7; NWS empty sentence, last-good after a failed poll, degraded chip (SR-1); no request leaves the page while a customer file is parsed (fetch stub counts 0) (SR-7); designed states of §2.6 |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: { measure: true }, expect: { minLayers: 12, scale: { units: "imperial" } } })`; Esc order popup → measure → drawer → Add site → Export menu → stack card → state filter → legend filter (tray kept); tray and card resize by drag and by arrow keys within their bounds; drawer resizable; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`; contrast re-measured in the page (≥ 4.5:1 both modes); a customer CSV and a GeoJSON loaded through the file input → the request log shows **0 requests** carrying any row value (SR-7); no request to any OpenFreeMap host; console clean; phone viewport 390 × 844 — no horizontal scroll, chips ≥ 44 px |

**Sector checks.** The SR-2 footer on every screen state and never dismissible · a producer · date chip on every
hazard layer row and legend entry (SR-3) · the six-state legend matches §2.6 text (SR-4) · BFE with unit + datum
or absent (SR-5) · the zone source chip says "copy" or "mirror" with its date, never "FEMA live" (SR-6) · "Your
file stays on this machine" visible; stand-in chip on book, layer and rows (SR-7) · About lists the SR-8
standards with the dates read.

**Demo path (browser, scripted).** (1) Open → the tray reads *"113 sites"* with the stand-in chip; the strip names
the NFHL copy and its 2026-11-11 date, DWR "awareness — not regulatory" and the NWS chip (empty sentence); the
legend shows the six states and every layer's producer. (2) The counter reads **SFHA 30 · Shaded X 22 · X behind a
levee 44 · Zone D 0 · Unmapped 0 · Unshaded X 17**, and the aha line reads exactly the §2 moment-2 sentence with
**44 · 113 · 19 · 23 · 41**; click **X behind a levee** → *"showing 44 of 113"*; select APN **16817007** → the map
flashes it, the card shows X · reduced risk due to levee · panel 06077C0470F eff. 2009-10-16 · DWR 200-year inside
· LFPZ Deep. (3) Pin three rows → **Export** → PDF (summary + 3 site pages = **5 pages**: the summary runs to two
pages with the counter, aha line, sources and standards boxes and the map snapshot), CSV (first row = SR-2 line, 3 data rows),
GeoJSON (`metadata.notOfRecord`) exist and are read back. Screenshots of each moment, light and dark, are **looked
at** before the gate.

**Known limits to design for.** At 1080 p the legend (a scroll box, at most 55 % of the map height) can hide its last
rows (*Mirror can't tell · Not screened*) below the fold — it must scroll. At phone width the strip stacks one source
per line without its "·" separators. The §4 item metadata (`/sharing/rest/content/items/…`), the group-by statistics,
the empty `where 1=0` answer and the `OPTIONS` preflight were read by hand for §4 and are outside the live suite.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A reduced NFHL mirror cannot classify** — Esri's Living Atlas view carries no unshaded-X and no Zone D polygons
  in California (0 / 0, §4.3); "no polygon" there is ambiguous. Use a full NFHL copy for any state classifier, or
  label the ambiguity.
- **A stale NFHL copy with mismatched subtypes** — the Cal OES copy pairs AE with "Area of Minimal Flood Hazard"
  (3,892) and with "Reduced Flood Risk Due To Levee" (137) (§4.4) — check zone × subtype pairs before binding any
  copy.
- **NFHL subtype case differs between copies** (UPPER vs Title) — match case-insensitively (T2); `STATIC_BFE =
  -9999` is the null sentinel (T3).
- **DWR `utility.arcgis.com` proxy layers declare no `objectIdField`** and publish no edit date (T6, T7).
- **A parcel layer with owner mailing addresses** — name `outFields` explicitly; never `*` (T11).
- **Library gap** — the `draw` tool of `@strata/map-controls` downloads a sketch but exposes no geometry callback
  to a vanilla app, so it cannot feed an app's own list (§2.4); the app adds point sites with an app-local mode.
- **Library gap** — no tray / state-counter / stack-card widgets (§2.8); a vanilla build implements them app-locally.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D1–D3 FEMA NFHL — county GIS republication (zones, FIRM panels, LOMRs) — `data_sources_national.md`, section
  [hazards] flood, entry "FEMA NFHL third-party mirror with S_LOMR and S_FIRM_PAN (Northern California clip)".
- D4 Esri Living Atlas "USA Flood Hazard Areas" view — `data_sources_national.md`, the FEMA NFHL entries (the
  reduced-mirror limitation is in `strata/docs/troubleshooting.md` after the merge, "A reduced NFHL mirror cannot
  classify").
- D5–D6 DWR Best Available Maps (200-year composite, awareness) — `data_sources_ca.md`, section [hazards] flood,
  entries "DWR Best Available Maps (BAM) — 100/200/500-year floodplains" and "DWR Levee Flood Protection Zones +
  BAM 200-year composite (LFPZBAM)".
- D7–D8 Levee Flood Protection Zones (Cal OES republication of the same DWR polygons) and D9–D10 levee
  centrelines — `data_sources_ca.md`, the LFPZBAM entry above (which names the Cal OES layers).
- D11 NWS watches / warnings MapServer — `data_sources_national.md`, the NWS watches / warnings / advisories entry.
- S San Joaquin County Assessor parcels (County Public Works) — `data_sources_ca.md`, section [parcels] county,
  entry "San Joaquin County Public Works parcels".
- Not bound: FEMA `hazards.fema.gov` / `msc.fema.gov` (gated) — `data_sources_national.md`, the FEMA NFHL
  entries; the Cal OES copy of FEMA flood hazard areas (stale, mismatched subtypes) — `strata/docs/troubleshooting.md`
  after the merge, "A stale NFHL copy with mismatched subtypes".
- Standards read 2026-11-16: as listed in §1.3 (44 CFR §59.1 and §65.10; FEMA zone, levee and NFHL pages; FEMA
  LOMC page; Gov Code §§65007(k), 65865.5, 65962, 66474.5; Civil Code §1103.2).
- Benchmarks read 2026-11-16: as listed in §1.2.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3b, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/docs/troubleshooting.md`.
