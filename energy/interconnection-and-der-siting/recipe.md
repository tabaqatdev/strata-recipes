# Recipe — Interconnection & DER Siting (Energy)

> **State: Built** (EN.25, 2026-11-12, opening view z 14 applied: live 176/0 · offline 1,126/0 · browser 397/0 incl. conformance 25/0 = 1,699; EN.10, 2026-10-29: live 176/0 · offline 1,120/0 · browser 394/0 incl. conformance 25/0 = 1,690; check-drift OK 1.0.4; offline re-run 1,120/0 on 2026-11-12). §1 written 2026-10-29 (study); §2–§8 written 2026-10-29 (recipe step), every source re-probed
> 2026-10-29 07:32–07:35 UTC (§4). Template: **`chart-board`**. Market: **US-California**. No old recipe exists, so nothing
> is archived. Builds with the public template plus `.private/data_sources/data_sources_ca.md` and `data_sources_national.md`.

## 1. Study

### 1.1 The question the buyer asks

*"For each site on our shortlist, which distribution feeder segments within a stated straight-line distance
publish a generation hosting capacity at or above the project size, in which months and hours, as of which
utility publication — and which sites have no such segment and would need a study anyway?"*

**The decision it drives:** which shortlisted sites go forward to a Rule 21 Pre-Application Report request
or an Interconnection Request this cycle (fees and study deposits, §1.2), and which are dropped before that
money is spent. The decision belongs to the **interconnection or development lead at a distributed solar
and storage developer, independent power producer or aggregator**, or to an application-services firm acting
for one. The shortlist is local to the browser and exported as a draft site screen.

**Not this app:** it never says a site "can connect", "passes" a screen or is "approved", because only the
utility's review says so (§1.2). It never estimates, interpolates or recomputes hosting capacity, never
scores land, zoning or market, and binds no live feed.

#### Sibling collisions

- **The pipeline evidence app in this sector** reads the public record about one pipeline along a milepost
  ruler, in stacked evidence lanes, with a broken axis and a per-reach dossier. This app is about the
  electric distribution grid, not pipelines. It must not use a ruler, an evidence-lane stack or a dossier.
- **The right-of-way app in this sector** compares what stands beside a pipeline across two dated imagery
  or footprint vintages, with an A|B swipe and a per-mile change list. This app has no swipe, no second
  vintage to compare and no corridor band.
- **A real-estate site-selection app** ranks candidate sites on land and market factors in a scored slate.
  This app scores no land and ranks no market. Its only question is what the utility has published about
  the grid near each site the user brings.
- **A real-estate land-screening app** draws a screen area and collects the parcels inside it into a tray.
  This app draws no screen area and has no parcels. The sites are the user's own points.
- **A utilities operations app** shows live outages, a stress rail and a containment lens over
  transmission lines, power plants, territories and substations. This app may show the same base layers as
  context, but nothing in it is live, and it has no outage, stress or containment device.
- **Chart boards in other sectors** brush their own subjects. This app's charts brush only published
  hosting-capacity values and the published month × hour profile.

### 1.2 The rules that decide it (read, 2026-10-29)

**PG&E Electric Rule 21, *Generating Facility Interconnections*** (tariff book, Advice 7692-E, effective
29 Aug 2025; read in full text at
<https://www.pge.com/tariffs/assets/pdf/tariffbook/ELEC_RULES_21.pdf>):

- **Definitions (§C).** *"Integration Capacity Analysis (ICA) Values: Values which represent the maximum
  capacity that can be interconnected at a given Point of Interconnection without exceeding Distribution
  Provider equipment thermal limits or any of the Distribution System voltage, power quality, protection,
  and operational flexibility (safety) limits."* There are two profiles. **ICA-SG 576** ("Static Grid") is
  the minimum of the thermal, voltage, power-quality and protection values. **ICA-OF 576** ("Operational
  Flexibility") also includes operational flexibility. Each profile is *"composed of 576 hours"*: 12 months
  × 24 hours × two load scenarios.
- **Screen M (§G.1.m, Sheet 153–154)** is where the published ICA enters the review. For a request based
  on Gross Nameplate Rating, the screen asks whether the aggregate rating is *"less than or equal to 90% of
  the lowest value in the ICA-SG 576 Profile"* **and** of the ICA-OF 576 profile. For a request based on a
  typical PV profile (PVWatts or equivalent), it asks the same at 90 % *"in any hour"*. A no on either
  question means the request *"fails Screen M and must be evaluated under the Supplemental Review"*. Where
  ICA values are not available at the Point of Interconnection, the older test applies: aggregate generation
  *"less than 15% of Line Section peak load"*.
- **The utility re-checks the number itself.** *"As part of the evaluation of Screen M … Distribution
  Provider will determine if Integration Capacity Analysis Values at the proposed Point of Interconnection
  need to be updated"*, and updates them if so. **So the published map value is an input the developer
  reads, not the value the screen will use.** This is the core reason for SR-8 here.
- **The tariff points developers at the map.** Under Fast Track eligibility (§E): *"Applicants are encouraged
  to review the Integration Capacity Analysis for information relevant to their project."*
- **The money at stake (Table E.1).** For a non-NEM facility above 1 MW: Interconnection Request fee
  **$800**; Supplemental Review fee **$2,500**. Detailed Study deposit: **$10,000** for a System Impact
  Study and **$15,000** for a Facilities Study (5 MW or less), or **$50,000 + $1,000/MW up to $250,000**
  above 5 MW.
- **The utility's own pre-screen (§E.1).** An **Optional Pre-Application Report** costs a *"non-refundable
  processing fee of $300"* per Point of Interconnection and arrives *"within ten (10) Business Days"*. It
  includes, *"if available"*, 13 items: circuit capacity, allocated, queued and available capacity, voltages,
  distance to the substation, peak and minimum load, *"whether or not three-phase power is available at the
  site"*, the limiting conductor and known constraints.

**CPUC Resolution E-5440** (adopted 9 Apr 2026, issued 13 Apr 2026; ICA remediation plans under
D.24-10-030 OP 36; read in full at
<https://docs.cpuc.ca.gov/PublishedDocs/Published/G000/M604/K867/604867161.PDF>):

- **Registration is gone.** Table 1, OP 30: *"PG&E and SDG&E must remove all customer registration
  requirements for data portal access"*. Status: *"PG&E and SDG&E removed their registration
  requirements. It did not apply to SCE as they have no registration requirements."* So a keyless app is
  allowed. It does not hand out anything the IOUs restrict.
- **Monthly refresh is the rule.** The Commission *"holds that the IOUs shall update all triggered circuits
  every month"* (circuits triggered three or more business days before the batch). It also supports
  publishing **trigger dates** on the ICA maps. An IOU that misses 98 % of triggered circuits in three of six
  months must file a Tier 2 advice letter. So the stated cycle for SR-1 is **monthly**, by order.
- **Redaction under the 15/15 rule.** Load profile and the operational-flexibility value may be redacted
  for circuits that implicate the 15/15 rule. SDG&E was found to over-redact and ordered to align with PG&E
  and SCE. Redacted values are **not public — held by the utility** (SR-3), never blank and never zero.
- **The ICA map can disagree with the outcome — the Commission says so.** Table 4 defines *concordant* and
  *discordant* cases: *"ICA Value (kW) > Application Size (kW)"* yet upgrade required, or the reverse. The
  IOUs must track discordance for every engineering review. **The app's comparison, published value against
  project size, is the Commission's own framing, and it says on the record that the comparison can fail.**
- E-5440 also orders tracking of how many projects had ICA *"sufficiently updated to be used in Screens M
  and N"*. Being stale is a recognised failure, not an edge case.

**Named, not claimed (SR-6):** IEEE 1547-2018 (Rule 21 §B.5 applies it; it is equipment interoperability,
not siting) · FERC Order 2023 and the CAISO interconnection queue (transmission level, context only,
§1.4) · D.17-09-026 and D.24-10-030 (the ICA orders E-5440 enforces). The app claims conformance to none of
them. It quotes them.

### 1.3 Findings, measured (PG&E Fresno Division, probed 2026-10-28 and re-read 2026-10-29)

All counts come from PG&E's public GRIP feature service (`LGP_API`, layer 0 "LineDetail" and layer 1, the
576-hour table), keyless, with `Access-Control-Allow-Origin: *`. The literal responses go into §4 at the
recipe step.

1. **142,952 segments on 300 feeders publish ICA** in the Fresno Division (196,586 segments in all; the
   rest carry no ICA value or date). **84.5 %** of the published segments in Fresno County publish **0 kW**
   generation capacity. That zero is a real published value (evaluated, none), not missing data.
2. **The project size changes the answer sharply.** Fresno Division segments publishing
   `GenCapacity_kW` of at least **500 kW: 4,175**; at least **1,000 kW: 1,584** (on **36** feeders); at
   least **1,112 kW**, the level Screen M's 90 % test implies for a 1 MW nameplate request: **1,249**;
   at least **3,000 kW: 0**. The division maximum is 2,820 kW. **No feeder segment in the division
   publishes room for a 3 MW flat-generation project.** On the PV-profile value the same cuts give 5,479 ·
   2,312 · 1,994 · **105** (max 4,106.7 kW), so the project type changes the answer too (re-read 2026-10-29, §4.2).
3. **Two published values, two project types.** Each segment carries a flat-generation value
   (`GenCapacity_kW`) and a PV-profile value (`GenericPVCapacity_kW`), and the PV value is the higher one.
   Samples: 1,331 vs 1,706 kW · 1,044 vs 1,303 · 1,180 vs 1,542. This matches Screen M's two paths
   (nameplate vs typical PV profile). The app must show the value for the user's project type, labelled,
   and never mix the two. In Fresno, with/without op-flex agree at the 1,112 kW cut (1,249 = 1,249).
4. **One utility, 21 vintages.** The published Fresno segments carry **21 distinct `ICA_Analysis_Date`
   values, Aug 2024 → Sep 2026**. **31,319 (21.9 %)** are dated Sep 2025 or earlier, more than 12 months
   old against the monthly order. Only 4,377 carry Aug or Sep 2026. **So the SR-1 vintage cannot be one
   chip per utility: it is per segment, as published**, and the lane chip summarises the spread. This is the
   finding that most changes the design.
5. **The edit stamp is not the vintage.** PG&E's compliance twin service is rewritten overnight, but its
   newest ICA vintage lags the main service by a month (Aug vs Sep 2026). The app dates ICA by the
   per-segment `ICA_Analysis_Date`, never by a layer edit date.
6. **Three utilities, three shapes.** SCE publishes ICA in **MW** on circuit segments, keyless. Its newest
   `changed_date` is **2025-09-08** (about 13 months, "overdue" under SR-1), with the literal string
   `"Redacted"` in op-flex fields. SDG&E publishes **privacy grid polygons, not line segments**, in MW
   rounded to 0.1, including negative values. Units, geometry and redaction differ by utility, and the app
   normalises **units only** (MW → kW, labelled). Values are never smoothed, and SDG&E's grids are never
   drawn as lines.
7. **Three-phase is published.** 141,467 of 142,952 Fresno published segments are `phase_cnt = 3`. That is
   item 10 of the utility's Pre-Application Report, readable for free from the map.
8. **The utility's hourly profile is public.** 576 values per line section (288 month-hour columns × load
   scenarios 10th/90th percentile). The value **-99.99 is a sentinel, not kW**, and the table is keyed by
   line section, not OID.

### 1.4 Evidence states per lane (SR-3)

| Lane | Published and shown | Evaluated, none | Not public (held by …) | Never evaluated / not published |
|---|---|---|---|---|
| PG&E generation ICA (segments + 576 profile) | value with its per-segment vintage | **0 kW** is shown as 0, its own class | load profile redacted under 15/15: *held by PG&E* | segments in PG&E's "ICA not available" layer: *not evaluated by PG&E* |
| SCE generation ICA | value (MW → kW), vintage 2025-09-08, **overdue** | 0 | `"Redacted"` strings: *held by SCE* | SCE's "unavailable circuit segments" layer |
| SDG&E generation ICA (grids) | grid value (MW → kW) | 0 / negative shown as published | redacted fields: *held by SDG&E* | — |
| Municipal / other utilities | — | — | — | *not published by <utility>*, never "no capacity", using the non-IOU territories layer |
| Planned generation (context) | **EIA-860M "Planned" sheet** (the September 2026 release, published 23 Oct 2026; CA 217 generators, Fresno 22) | — | — | **CAISO queue: not verified**, shown with its citation (user ruling, 2026-10-29) |
| Transmission lines · power plants · territories · counties | as published, with vintage | — | substations from the state energy agency are login-gated: *restricted by the publisher, not shown* | — |
| Substations | OSM pre-extract, dated, ODbL, *"not the utility's record"* | — | — | — |

**Ruling recorded (2026-10-29):** the CAISO public queue report could not be read from the build host.
DNS failed 5 times over 2 sessions, so no columns, row count or date were seen. The planned-projects
context lane therefore ships **EIA-860M Planned** with a visible *"CAISO queue — not verified"* state. A
third-party copy of the queue found on ArcGIS Online (not the publisher, no licence, 4.5 months old) is
**not bound**, because binding it would be a silent substitute.

### 1.5 Reference solutions (read 2026-10-29)

- **The three IOU ICA portals**, the free publication this app has to out-answer. PG&E GRIP (keyless,
  bulk download per Division, 576-hour CSVs), the SCE DRP map and the SDG&E ICA map. Each covers one
  utility, has its own schema, and is built around one feeder at a time. None takes a developer's list of
  sites, applies a project size, or shows the spread of vintages across the segments the developer is
  looking at.
- **Paces** (paces.com, home and Software pages read). Pitches "grid, environmental, and permitting
  insights in one view" and "Power and Permitting Reports". The pages read make **no specific hosting
  capacity, source or vintage claim**. Pricing is not published.
- **LandGate** (ATC data page read). Its transmission-side capacity is **computed by LandGate**
  (*"In-house expertise and analysis"*, *"AC-Extended Optimal Power Flow (AC-XOPF)"*), including an
  *"Estimated Network Upgrade Cost"*. **No refresh frequency or as-of date is stated.** Its distribution
  hosting capacity (per its Esri partner listing) was not opened. This is the opposite of this app: a
  modelled number versus the utility's published one with its date.
- **Pearl Street Technologies** (bylined article, *Renewable Energy World*, 21 Sep 2023, read). Calls
  hosting-capacity maps *"a handy tool for getting a rough, initial idea"*, warns *"the data gets stale very
  quickly"* and says static maps can create false confidence. Its answer is its own queue modelling. **The
  staleness critique is exactly what SR-1's per-segment vintage answers without modelling.**
- **IREC** (hosting-capacity programme page, read). *"The usefulness of an HCA is highly contingent on
  having confidence that its results"* reflect real conditions, and an HCA is *"a snapshot in time"*. IREC
  is the protestant that won the monthly-refresh and over-redaction rulings in E-5440.
- **Kevala** (2026 headroom study, coverage read). Substation-level modelled headroom for a trade
  association. A planning study, not a site screen.
- **Anza, Transect, GridStatus, Enverus:** the pages were not readable, or did not describe a
  hosting-capacity feature (GridStatus 403). Not cited as findings.

### 1.6 Our edge — the new number

What no benchmark above says:

> **"Of the N published feeder segments within X km of your five sites, K publish ≥ your project size
> for the profile type you chose, and J of those K are dated more than 12 months ago. Site 4 has none:
> it needs a study anyway."**

That one sentence combines the **project size** (Rule 21's own comparison, E-5440 Table 4), the **vintage
spread** (finding 4, which no portal summarises), and the **sites with no qualifying segment** (the money
not spent). It can be measured today: in the Fresno Division, a 1 MW project has 1,584 qualifying segments
on 36 feeders out of 142,952. A 3 MW flat-generation project has **none** (on the PV profile, 105).

The export, a **draft site screen** for each site, fills the subset of the 13 Pre-Application Report items
that the public map already answers: voltage, three-phase, published capacity, limiting criteria and
month-hour, vintage. It marks the rest *"ask the utility — Pre-Application Report, $300, 10 business
days"*. It does not replace that report: it shows which sites are worth $300 and which are worth $2,500.

### 1.7 Standards and how each binds

| Standard | How the app uses it |
|---|---|
| Rule 21 §C ICA definitions, Screen M (§G.1.m) | The chart's rule line is the user's project size. A second, labelled reference shows the size ÷ 0.9, with the caption *"Screen M compares at 90 % of the lowest published value — quoted, not run; the utility may update the value first"*. **No site is labelled pass or fail.** |
| Rule 21 §E.1 Pre-Application Report | The shape of the draft export. Its title is *"Draft site screen — for a Rule 21 Pre-Application Report request"*, never "report" (SR-4) |
| Rule 21 Table E.1 | Quoted in the help text only. No cost estimate per site |
| E-5440 OP 30, the monthly refresh, 15/15 | Keyless binding, the SR-1 "overdue" rule (monthly), the SR-3 redaction state |
| E-5440 Table 4 (concordance) | The not-of-record line and the caveat on every capacity figure |
| IEEE 1547-2018 · FERC Order 2023 · CAISO queue | Named only |

### 1.8 Honest scope

- **Never the system of record.** It is not a Rule 21 application, Pre-Application Report, interconnection
  study, queue position or agreement. It is not the utility's ICA of record, not a CAISO study, and it runs
  no power-flow or hosting-capacity simulation. This line is on screen and in every export.
- **Write rule:** no shared write. The shortlist, the project size and type per site, keep/drop marks and
  notes are **local — not shared**, exported as CSV + PDF. The question needs no shared writes, so no
  reshape is needed. No write-back is documented: the hand-off is the export into the developer's own
  pipeline tracker.
- **No seeded state.** Demo sites are placed live by the presenter. Nothing is generated.
- **Distance** from a site to a segment is straight-line and geodesic, measured on the utility's published
  segment geometry. The circuit distance to the substation (Pre-Application item 7) is *ask the utility*.
- **Market:** US-California, because all three IOUs publish ICA under CPUC order and keyless. The market is
  where the data is verifiable, not necessarily where the buyer is.
- **English only.** No second-language audience was found for this question. i18n / bilingual is
  deliberately not used, as an English-only product decision.

**Verdict:** the pick stands, and the purpose matches the ruled purpose. **Three design changes** follow from
the study:

1. Vintage is shown **per segment**, and the lane chip summarises the spread (finding 4).
2. The chart and filter use the **published value for the chosen project type**, flat or PV profile
   (finding 3).
3. The export is shaped as the **public subset of the Rule 21 Pre-Application Report** (§1.6), and the
   Screen M 90 % reference is **quoted, never run**.

Nothing invalidates the pick.

## 2. UI design spec

`Template: chart-board` — Chart Board (the map plus a right rail of brushable charts that cross-filter it).
Family: **analytics**. Light analyst theme by default (a development desk shortlisting sites, not a control
room). Vanilla build (house pattern, §5); the `AppLayout` in §2.2 is the record of the design.

**The signature loop.** Place or import the shortlist (local) → set the **project size (kW)**, the **project
type** (flat generation · PV profile) and the **distance** → every published segment within that distance of
any site loads → chart ① (**the ICA distribution** of those segments, a project-size rule line and the quoted
size ÷ 0.9 reference) is brushed → the map, the site list and chart ② filter to the brushed range → select a
site → its segments ranked by published value, nearest qualifying first → select a segment → chart ③ (**the
published month × hour profile**, 12 × 24, both load scenarios) and its feeder facts → chart ② (**per site:
segments ≥ size, split by vintage age**) lands the headline → **Draft site screen** exports every site.

**The three demo moments this must make possible** (figures measured 2026-10-29, §4.4). (1) *Orient* — the
map opens on PG&E's Fresno Division with the IOU and non-IOU territories, CEC transmission lines and power
plants, OSM substations and the published feeder segments shaded by published generation ICA; the lane chips
read *"PG&E ICA · per-segment vintages Aug 2024 → Sep 2026 · fetched <time> · monthly (CPUC E-5440)"*, *"SCE
ICA · data of record 2025-09-08 · overdue"* and *"CAISO queue — not verified"*. (2) *The number* — five sites
placed (the §4.4 demo inputs), 1,000 kW, flat generation, 2 km: **"Of 8,033 published segments within 2 km of
your 5 sites, 121 publish ≥ 1,000 kW (flat generation), and 7 of those 121 are dated more than 12 months ago.
Sites C and E have none: they need a study anyway."** (the app's sentence carries the project type, §2.6). Site D shows 9 segments ≥ 1,000 kW and **none ≥ 1,112 kW** (the quoted
Screen M reference). Select the CLOVIS 2110 segment at line section 5705449 → its published static-grid
profile bottoms out at **2,698 kW at April 03:00**. (3) *The export* — "Draft site screen — for a Rule 21
Pre-Application Report request", one block per site, watermarked.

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
tracker. **No seeded lane**: the shortlist is the user's own input, placed by click or imported.

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Publication cycle** (headline) | Each ICA lane shows publisher · date of record · date fetched · stated cycle. PG&E dates ICA **per segment** (`ICA_Analysis_Date`, text "Mon YYYY"), so the PG&E chip summarises the **spread** ("21 vintages, Aug 2024 → Sep 2026; newest Sep 2026") and every segment, row and chart bar carries its own vintage. A segment is **"> 12 months old"** when (fetch year × 12 + month) − (vintage year × 12 + month) > 12. A **lane** is **"overdue"** when its newest date of record is more than two cycles (the order is monthly) before the fetch date — SCE today (2025-09-08). A layer's edit stamp is **never** used as the ICA vintage (T5) | Lane chip per utility in the legend and the header; vintage column in every list; chart ② splits bars into "≤ 12 months" and "> 12 months" | Per lane: publisher · as-of · fetched · cycle; per segment: `ica_vintage`, `vintage_age_months` |
| **Not of record** | *"Not a Rule 21 application, Pre-Application Report, interconnection study, queue position or agreement; not the utility's ICA of record; not a CAISO study; no power-flow or hosting-capacity simulation. The utility may update a published value before it screens a request (Rule 21 Screen M), and the CPUC records that map and outcome can disagree (Res. E-5440, Table 4)."* | Persistent notice line under the header, never dismissible | First row of each CSV; footer of every PDF page |
| **Four evidence states** | **Published and shown**: a published value with its vintage. **Evaluated, none**: a published **0 kW** is its own class and its own swatch, never blank. **Not public — held by <utility>**: SCE's literal `"Redacted"` op-flex strings; PG&E's feeder load profile where `Load_Profile_Redaction = YES` (the app shows the flag, never a profile). **Never evaluated / not published**: PG&E's "ICA Not Available" segments → *"not evaluated by PG&E"*; SCE's "Unavailable Circuit Segments" → *"not evaluated by SCE"*; a site in a non-IOU territory → *"<utility> publishes no ICA"*, never "no capacity" | Swatch + text per state in the legend, the site list and the profile card; "not public" and "never evaluated" draw dashed or hatched, never clear | Column `evidence_state` (`published` \| `evaluated_none` \| `not_public:<holder>` \| `not_evaluated:<publisher>` \| `not_published:<utility>`) + citation |
| **Drafts in the record's shape** | One export: **"Draft site screen — for a Rule 21 Pre-Application Report request"**. Per site, the subset of the 13 Pre-Application Report items the public map answers (§2.6); the rest marked *"ask the utility — Pre-Application Report ($300, 10 business days)"* | Button reads **"Draft site screen"**; never "report", "screen result" or "study" | Title, corner tag, diagonal and footer **"DRAFT — not a filing / not a study"**; first CSV row says it |
| **Measured on the published geometry** | Site → segment distance is **straight-line, geodesic, to the nearest point of the utility's published segment geometry**; the search radius is a straight-line circle. Circuit distance to the substation is *ask the utility*. `Shape__Length` is never shown | Method line under the site list and chart ②: *"straight-line distance to the published segment geometry — not circuit distance"* | Column `distance_m` + the method line |
| **Standards named, not claimed** | The value is the utility's field, shown as published, never recomputed, interpolated or smoothed. Units are the only normalisation (SCE and SDG&E MW × 1,000 → kW, labelled "converted from MW"). Rule 21 Screen M's 90 % test is **quoted, never run**: a dashed reference at size ÷ 0.9 captioned *"Screen M compares at 90 % of the lowest published value — quoted, not run; the utility may update the value first."* PG&E's own `ScreenL` field is shown verbatim as *"PG&E's published Screen L indicator: <text>"*, never as the app's verdict | Legend entries carry standard + publisher + vintage | A "Standards" note: Rule 21 §C, §E.1 and Screen M quoted with the tariff citation |
| **Restricted stays restricted** | No login-gated ICA download, no CEII. The state energy agency's substation layer is token-gated ⇒ *"restricted by the publisher — not shown"*; substations come from an OSM pre-extract, dated, ODbL, *"not the utility's record"*. The utility's QA / test twins are never bound (T9) | Gated lanes say so in Layer information | Same |
| **Siting is not interconnection** | A site is **"near a segment with published ICA of N kW (vintage)"**, never "can connect", "passes", "approved", "available capacity" | Site list wording; chart ② caption | Same wording + method line |

**Sibling devices this app must not carry.** The pipeline evidence app in this sector reads one pipeline
along a milepost ruler in stacked evidence lanes, with a broken axis and a per-reach dossier: nothing here is
a ruler, a lane stack or a dossier, and no pipeline is drawn. The right-of-way app in this sector compares
what stands beside a pipeline across two dated vintages with an A|B swipe and a per-mile change list: there is
no swipe, no second vintage of anything and no corridor band here. A real-estate site-selection app ranks
candidate sites on land and market factors in a scored slate: this app scores no land, zoning, parcel or
market, and the site list is ordered by the published grid value, never by a score. A real-estate
land-screening app draws a screen area and collects parcels into a tray: this app draws no area and holds no
parcels; the sites are the user's own points. A utilities operations app shows live outages, a stress rail
and a containment lens: nothing here is live, and there is no outage, stress or containment device. Chart
boards in other sectors brush their own subjects; this app's charts brush only published hosting-capacity
values and the published month × hour profile.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header and notice on top; the map fills the left; the **chart rail** docks to the
**right of the map** (never over it), so the standard cluster at the map's top-right is never covered; the
**site list** docks below both. The Layers / Basemap drawer opens beside the cluster, inside the map.

```
┌ HEADER: Interconnection & DER Siting · lanes ▾ (PG&E · SCE · SDG&E) · size [1,000] kW · type (●flat ○PV) · within [2] km · [＋ Add site] [Import] · [Draft site screen] · ◐ ┐
├ NOTICE (persistent): Not a Rule 21 application, Pre-Application Report, interconnection study, queue position or agreement; not the utility's ICA   ┤
│ of record; not a CAISO study; no power-flow or hosting-capacity simulation. The utility may update a published value before it screens a request. │
├──────────────────────────────────────────────────────────────────────────────┬─────────────────────────────────────────────────────────────────────┤
│ MAP                                                   ┌ map-controls ──────┐ │ CHART RAIL (resizable 340–640 px)                                   │
│ territories (IOU / non-IOU) · CEC lines · plants      │ + − ⌂ │ ☰ ▦ ◧ ⛶   │ │ ① PUBLISHED GENERATION ICA — 8,033 segments within 2 km of 5 sites │
│ OSM substations (dated, ODbL)                         └────────────────────┘ │    histogram (kW, log bins) · 0 kW bar = "evaluated, none"          │
│ PG&E segments by published ICA (flat | PV)                                   │    ┆size 1,000┆  ┆÷0.9 1,112┆   brush ━━━━━━━━━━  [clear]          │
│   · 0 kW grey · ICA Not Available dashed                                     │ ② PER SITE — segments ≥ size (≤ 12 mo ▇ · > 12 mo ▒)                 │
│ SCE segments (MW→kW, overdue) · SDG&E grids (MW→kW)                          │    A ▇▇▇▇▇▇▇▇▒ 70 · B ▇▇▇▇▇▒ 42 · C — none · D ▇ 9 · E — none        │
│ EIA-860M planned generators (context, off)                                   │ ③ MONTH × HOUR — selected segment (static grid, kW)                 │
│ ● your sites (local) with the radius ring                                    │    12 × 24 grid · scenario [10th ▾ | 90th] · min 2,698 @ Apr 03:00  │
│                                                                              │    CLOVIS 2110 · 21 kV · 3-phase · existing DG 4,227 kW ·           │
│ [scale bar]                       LANE CHIPS: PG&E · SCE overdue · CAISO n/v │    queued 4,932 kW · load profile not redacted · vintage Nov 2025   │
├──────────────────────────────────────────────────────────────────────────────┴─────────────────────────────────────────────────────────────────────┤
│ SITE LIST (local — not shared): site · nearest segment ≥ size (feeder · kW · vintage · m) · ≥ size · ≥ size÷0.9 · oldest vintage · state · keep/drop · note │
│  A  WEST FRESNO 1108 · 1,389 kW · Apr 2026 · 18 m · 70 · 70 · Aug 2024 · published                 ✓ keep  ✎                          │
│  C  — no published segment ≥ 1,000 kW within 2 km · 454 "not evaluated by PG&E" segments nearby · needs a study anyway   ✗ drop       │
└ STATUS (transient only) ───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (size, type, distance and Draft stay); the notice wraps and is
never hidden; the map takes 55 vh with the cluster top-right inside it; the chart rail and the site list
become one bottom sheet with three tabs ("Distribution", "Sites", "Profile"); controls ≥ 44 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry's `chart` emits `categorySelect` only (no range brush) and has no 12 × 24 grid kind, so the
two rail charts that carry the signature are app-local, named here as placeholders with their fallbacks
(§2.8).

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "screen", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Interconnection & DER Siting" } } },
      { "kind": "widget", "widget": { "id": "lanes", "type": "filter", "props": { "label": "Utility lanes", "options": ["PG&E", "SCE", "SDG&E"], "multiple": true } } },
      { "kind": "widget", "widget": { "id": "size", "type": "placeholder", "props": { "label": "project size kW (number input) — app-local" } } },
      { "kind": "widget", "widget": { "id": "ptype", "type": "filter", "props": { "label": "Project type", "options": ["Flat generation", "PV profile"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "radius", "type": "placeholder", "props": { "label": "within km (number input) — app-local" } } },
      { "kind": "widget", "widget": { "id": "add-site", "type": "button", "props": { "label": "＋ Add site" } } },
      { "kind": "widget", "widget": { "id": "import", "type": "button", "props": { "label": "Import" } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "button", "props": { "label": "Draft site screen", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not a Rule 21 application, Pre-Application Report, interconnection study, queue position or agreement; not the utility's ICA of record; not a CAISO study; no power-flow or hosting-capacity simulation. The utility may update a published value before it screens a request (Rule 21 Screen M), and the CPUC records that map and outcome can disagree (Res. E-5440, Table 4)." } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
              "config": { "$ref": "layers.json" },
              "mapControls": { "$ref": "§2.4" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Publisher · vintage · state" } } } ] },
        { "kind": "panel", "dock": "right", "width": 420, "minWidth": 340, "maxWidth": 640, "title": "Published hosting capacity", "children": [
          { "kind": "widget", "widget": { "id": "ica-dist", "type": "placeholder", "props": { "label": "ica-histogram (§2.8 — fallback: carto histogram, categorySelect per bin)" } } },
          { "kind": "widget", "widget": { "id": "per-site", "type": "chart", "props": { "charts": [
            { "id": "per-site", "kind": "bar", "title": "Segments ≥ size, per site (≤ 12 mo · > 12 mo)", "data": [] } ] } } },   // data: computed (§2.6)
          { "kind": "widget", "widget": { "id": "profile", "type": "placeholder", "props": { "label": "month-hour-grid (§2.8 — fallback: chart line, 12 series × 24 h)" } } },
          { "kind": "widget", "widget": { "id": "feeder", "type": "feature-info", "props": { "title": "Feeder (as published)" } } } ] } ] },
      { "kind": "panel", "dock": "bottom", "height": 220, "minHeight": 140, "maxHeight": 420, "title": "Sites — local, not shared", "children": [
        { "kind": "widget", "widget": { "id": "sites", "type": "table", "dataSource": { "sourceId": "shortlist" },
            "props": { "columns": ["site", "nearest_feeder", "nearest_kw", "nearest_vintage", "distance_m", "n_ge_size", "n_ge_size_ref90", "oldest_vintage", "evidence_state", "keep", "note"], "oidField": "site_id" } } } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** An analyst's desk: cool paper, one electric-blue accent, tabular numerals; the green "≥ size"
class and the rule line are the only loud things on screen.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0b57a4", "secondary": "#4f5968", "success": "#1a6b3c", "info": "#2f5d7c",
              "warning": "#7a4a00", "danger": "#a1261c", "light": "#f2f4f7", "dark": "#0e1217" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone
("≥ 1,000 kW", "> 12 months", "not evaluated by PG&E"). **Measured** 2026-10-29 (WCAG 2.x relative
luminance, text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f2f4f7` | Dark | on panel `#161b22` | on bg `#0e1217` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#141a22` | 17.49 | 15.87 | `#e6ebf1` | 14.43 | 15.68 |
| `--muted` | secondary, "local — not shared" | `#4f5968` | 7.09 | 6.44 | `#a7b2c0` | 8.05 | 8.74 |
| `--accent` | primary, brush, size rule | `#0b57a4` | 7.21 | 6.54 | `#72b3ff` | 7.91 | 8.60 |
| `--meets` | ≥ project size | `#1a6b3c` | 6.54 | 5.93 | `#5fd28f` | 9.14 | 9.93 |
| `--ref90` | size ÷ 0.9 reference (quoted) | `#7a4a00` | 7.48 | 6.79 | `#e8b45a` | 9.15 | 9.94 |
| `--stale` | vintage > 12 months / "overdue" | `#9a3b0c` | 6.99 | 6.34 | `#ff9a5c` | 8.26 | 8.97 |
| `--held` | not public — held by | `#6b3fa0` | 7.38 | 6.70 | `#c9a7ff` | 8.61 | 9.36 |
| `--none` | no segment ≥ size (site state) | `#a1261c` | 7.47 | 6.78 | `#ff8a7a` | 7.55 | 8.20 |
| `--local` | shortlist (local) | `#2f5d7c` | 7.05 | 6.40 | `#8fc1e3` | 8.98 | 9.76 |
| `--draft` | Draft button, watermark tag | `#5e3a8c` | 8.54 | 7.75 | `#d0a8f5` | 8.73 | 9.49 |
| notice | `--fg` on `--notice-bg` | `#141a22` on `#e8f0fa` | 15.22 | | `#e6ebf1` on `#1d2733` | 12.60 | |

**Worst case 5.93:1** (light `--meets` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** Segments by **published generation ICA** for the
chosen type, ESRI `classBreaks` on `GenCapacity_kW` (flat) or `GenericPVCapacity_kW` (PV), fixed breaks:
**0 kW** (evaluated, none) `#9aa3ad` 0.8 px · 1–249 `#c7e9c0` 1.2 px · 250–499 `#74c476` 1.4 px · 500–999
`#31a354` 1.6 px · 1,000–1,999 `#006d2c` 2 px · ≥ 2,000 `#00441b` 2.4 px. A segment **≥ the project size**
gets a 4 px `--accent` casing under it (a filter, not a re-class). **ICA Not Available** (PG&E) and
**Unavailable Circuit Segments** (SCE): 1 px dashed `#6b7280`, labelled *"not evaluated by <utility>"*. SCE
segments use the same ramp at 75 % opacity + the chip "overdue". SDG&E grids: the same ramp as polygon fill
alpha 40/255, outline 0.5 px; a negative published value draws in the 0 class and is labelled with its
published value. Territories: IOU outline `#868e96` 1 px, no fill; non-IOU fill `#adb5bd` alpha 30 with the
label *"<utility> — publishes no ICA"*. CEC transmission: `#495057` 1 px (`kV_Sort` ≥ 200 → 1.6 px), off below
z 8. CEC power plants: `esriSMSCircle` 5 px, `#495057` outline only. OSM substations: `esriSMSSquare` 6 px
`#343a40`. EIA-860M planned generators: `esriSMSDiamond` 8 px, `#7a4a00` outline 1 px (off by default).
Sites: `esriSMSCircle` 12 px `--local`, white halo, letter label; the radius ring 1.5 px dashed `--local`.
Selected segment: `flash` + 5 px `--accent`. Halos `#ffffff` light / `#0e1217` dark. Both grounds are checked
by screenshot (§6).

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "tools": { "search": true },
  "scale": true,
  "basemap": {
    "initial": "auto",          // Follow the theme on the vt-gray pair (corrected at EN.10 — was "vt-gray")
    "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-10-29), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The chart rail docks right of the map and the site list below it; neither overlaps the cluster or its drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-imagery` — to see what stands on a candidate site; `usgs-topo` — terrain and named places at site scale; `osm` — streets and addresses for a site visit. All keyless; USGS public domain; OSM `commercial-ok` with ODbL credit |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the content is a dense green ramp of thin feeder lines that a colourful ground drowns; chosen against `osm` by screenshot in §6 (kept). `initialBasemap: "auto"` — the map mounts on the light pair `vt-gray` with the *Follow the theme* switch **on**; light ↔ dark swaps the pair; an explicit pick outranks the theme. (Built first with `initialBasemap: "vt-gray"`: the pair still swapped, but the switch read **off**, because an authored id is held as an explicit pick — corrected at EN.10) |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **`search` on** (keyless Photon) — a developer arrives with an address or a town and must get there to place a site. **`draw` off** — sites are placed by the app's own *＋ Add site* mode (one click → one site, then identify), because the draw tool sketches and downloads GeoJSON and does not feed the shortlist. `locate`, `measure`, `print` off — the site distance is computed and labelled (SR-5), and the Draft print sheet is the print product |
| Scale bar | **On** (metric, bottom-left) — the search radius is the app's subject; the reader judges a 2 km ring against it |
| Interaction mode | *＋ Add site* sets a placing mode (crosshair cursor); one click adds a site and **reverts to identify**; Esc cancels it |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → search tool → drawer), then the app's steps: cancel *Add site* → close the profile card → clear the selected site → clear the legend filter → clear the brush. Esc never deletes a site |
| Legend | The app's legend card (opened by the cluster's legend button) lists publisher · vintage · state per layer, the lane chips and the cited absences. Its four segment evidence states are **filters on the map**: a click hides one, a shift-click shows it alone (again restores all), Enter / Space from the keyboard, Esc clears. The filter is the MAP only (`ica_ev` on every ICA layer) — the charts, the headline, the site list and the draft keep every segment, so no denominator shrinks. *"Not published"* (non-IOU territories) carries no segment and is a key, not a filter. (Added at EN.10 — the app-design §7 gate walk failed on a legend that did not filter) |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage · evidence state), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The CAISO queue and the state substation layer appear as **cited absences** (no toggle). `topLayers: ["flash", "selected", "sites"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the print sheet embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { search: true }, expect: { minLayers: 8, scale: true } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `ica-dist` | `rangeSelect` | `map` | `filter` | `{ layerId: "pge-segments" }` — `<value field> BETWEEN a AND b` on the loaded set | Segments outside the brushed range fade; SCE / SDG&E follow on their own value field | no range-brush chart in the registry — app-local (§2.8) |
| 2 | `ica-dist` | `rangeSelect` | `sites`, `per-site` | recompute (app-local) | `{ min: a, max: b }` | Counts per site narrow to the brushed range; the caption says *"brushed a – b kW"* | app-local |
| 3 | `size` / `ptype` / `radius` | `filterChange` | `ica-dist`, `per-site`, `sites`, `map` | recompute (app-local) | `{ sizeKw, type, radiusM }` | The rule line, the ÷ 0.9 reference, the ≥ size casing, every count and the headline move together | app-local |
| 4 | `sites` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "sites" }` + its ring | The map frames the site and its radius | `AttributeTablePanel` emits `source:"table"` |
| 5 | `sites` | `rowSelect` | `map` | `flash` | `{ layerId: "pge-segments" }` — the site's segments ≥ size | The qualifying segments flash | dispatcher ships |
| 6 | `sites` | `rowSelect` | `per-site`, `ica-dist` | scope (app-local) | `{ siteId }` | The histogram shows that site's segments; its bar is highlighted. A second click releases the selection | app-local |
| 7 | `map` | `featureSelect` | `profile` | load month × hour (app-local) | segment → `CSV_LineSection` + `globalid` → hourly table (T3) | The profile card opens on that segment, both scenarios | the map is a bus sink; app-local |
| 8 | `map` | `featureSelect` | `feeder` | load feeder facts (app-local) | `FeederId` → feeder detail (T4) | Feeder name, substation, kV, phases, existing and queued DG, redaction flag, trigger date | `feature-info` tracks the source's selection |
| 9 | `map` | `featureSelect` | `map` | `flash` | `{ layerId: "pge-segments" }` | Flash ring on the segment | dispatcher ships |
| 10 | `lanes` | `filterChange` | `map`, `ica-dist`, `sites` | `filter` | `{ lanes: ["PG&E","SCE","SDG&E"] }` | A utility lane hides; counts say which lanes are in them | one `filter` per emitter |
| 11 | `draft` | `buttonClick` | — | `export` (app-local) | `{ shape: "draft-site-screen" }` | CSV ×2 + GeoJSON + print sheet, watermarked | `export` has no dispatcher; app-local |
| 12 | `size` / `ptype` / `radius` / `sites` | `filterChange` / `rowSelect` | — | `setUrlParam` | `{ keys: ["kw","type","km","site"] }` | `?kw=1000&type=flat&km=2&site=C` round-trips (the sites themselves are never put in the URL — they are local) | dispatcher ships |

Theme mode change → the basemap follows (built in) — not counted.

**Keyboard.** `A` add site · `L` `B` `G` `F` the map keys · `↑`/`↓` move through the site list · `Enter`
selects · `[` / `]` step the selected site's segments by published value · `Esc` unwinds one step per press
(§2.4).

### 2.6 The rules behind the numbers, the designed states and the draft

**The loaded set.** For each site, the app queries every lane in range with `geometry=<lon,lat>`,
`geometryType=esriGeometryPoint`, `distance=<radius m>`, `units=esriSRUnit_Meter`, `inSR=4326`,
`outSR=4326`, pages by `resultOffset` in `OBJECTID` order and **dedupes by OID** (T7). PG&E: `where =
ICA_Analysis_Date IS NOT NULL` for published segments, plus the "ICA Not Available" layer for the
never-evaluated state. The **union** across sites (deduped by lane + OID) is chart ①'s population: *"N
published segments within X km of your K sites"*. Counts come from the features received, never from
`returnCountOnly` (T7).

**The value.** Flat generation ⇒ `GenCapacity_kW` (PG&E; includes operational flexibility) ·
`uniform_generation` × 1,000 (SCE) · `ICAWOF_UNIGENERATION` × 1,000 (SDG&E). PV profile ⇒
`GenericPVCapacity_kW` · `ica_overall_pv` × 1,000 · `ICAWOF_PVGENERATION` × 1,000. The two types are never
mixed in one chart. The "no op-flex" values appear in the feeder card only, labelled.

**Qualifying.** A segment **qualifies** when its value for the chosen type ≥ the project size. The **÷ 0.9
reference** counts segments ≥ size ÷ 0.9 (1,000 kW → 1,112 kW, rounded up) and is captioned as quoted. A
site's state is exactly one of: **published** (≥ 1 qualifying segment) · **none ≥ size** (published segments
in range, none qualifying: *"needs a study anyway"*) · **not evaluated** (only ICA-Not-Available / Unavailable
segments in range) · **no ICA publisher** (the site is in a non-IOU territory) · **outside every lane** (no
segment of any kind in range).

**The headline** (chart ② caption and the export summary): *"Of N published segments within X km of your
K sites, Q publish ≥ S kW (<type>), and J of those Q are dated more than 12 months ago. <sites with none>
have none: they need a study anyway."* Built only from the loaded set; never from a division total.

**The profile card (chart ③).** PG&E only. A 12 × 24 grid of the hourly table's `gica_MM_HH` values for the
segment's line section, scenario toggle 10th / 90th-percentile load. Title: *"Published static-grid ICA
(ICA-SG) by month × hour — <feeder> · line section <id> · vintage <Mon YYYY>"*. **The minimum cell is
marked** with its month and hour. **T2:** this profile is ICA-SG; its minimum equals the segment's *no
op-flex* value, while the headline flat value includes operational flexibility and can be far lower (WEST
FRESNO 1108: headline 2,820 kW, profile minimum 9,790 kW). The card always shows the headline value beside
the grid, with *"the operational-flexibility value (headline) is lower and is not published by hour"* when
they differ. `-99.99` cells render *"no value"* (hatched), never as a number. SCE and SDG&E segments open the
card with *"<utility> publishes no month × hour profile on this service"*.

**The feeder facts.** From PG&E's feeder detail: name, substation, nominal kV, `phase_cnt` from the segment,
`Existing_DG` / `Queued_DG` in kW (*"as published — kW, although the utility's map titles say MW"*),
`Load_Profile_Redaction` (YES ⇒ *"feeder load profile: not public — held by PG&E (15/15 rule)"*),
`Trigger_Date` (null ⇒ *"no trigger date published"*), and from the segment `limiting_criteria` and
`limiting_month_hour` verbatim and `ScreenL` as *"PG&E's published Screen L indicator: <text>"*.

**Designed states.**

| State | Copy |
|---|---|
| No sites yet | *"Add your shortlist: ＋ Add site, or Import a CSV (name, lat, lon) or GeoJSON points. Held in this browser only — local, not shared."* |
| Site with none ≥ size | *"No published segment ≥ 1,000 kW (flat) within 2 km — needs a study anyway. 1,019 published segments in range; the highest is 0 kW."* |
| Site in a non-IOU territory | *"<utility> publishes no hosting capacity — not published by <utility>, never 'no capacity'."* |
| Not evaluated | *"454 segments within 2 km are in PG&E's 'ICA Not Available' layer — not evaluated by PG&E."* |
| SCE lane | *"SCE ICA · data of record 2025-09-08 · fetched <time> · stated cycle monthly — overdue. Op-flex values 'Redacted' are not public — held by SCE."* |
| SDG&E lane | *"SDG&E publishes privacy grid cells, not line segments; values are MW rounded to 0.1, converted to kW; negative values shown as published."* |
| Brush leaves nothing | *"No published segment in 2,500–3,000 kW within 2 km of your sites."* + "clear brush" |
| Profile sentinel | *"no value"* (the utility's −99.99 marker) |
| CAISO queue | *"CAISO interconnection queue — not verified: the publisher's file could not be read when this app was built. Planned generators are shown from EIA-860M instead — context, not a queue."* |
| Substations | *"Substations: OpenStreetMap extract of <date>, ODbL — not the utility's record. The state energy agency's substation layer is restricted by the publisher — not shown."* |
| List capped | the site list shows 25 sites, *"+N more"* beyond; a site's segment list shows 10, *"+N more"* |

**The draft** — *"Draft site screen — for a Rule 21 Pre-Application Report request"*. One CSV row per site
(+ a second CSV of the qualifying segments, + GeoJSON of the sites and their qualifying segments) and one
print-sheet block per site. Columns follow the Pre-Application Report items where the public map answers
them and say *"ask the utility"* where it does not:

| Rule 21 §E.1 item | Column | Filled from |
|---|---|---|
| circuit / feeder | `nearest_feeder_id`, `nearest_feeder_name` | segment `FeederId`, `FeederName` |
| total / allocated / queued / available capacity | `published_ica_kw` (+ `ica_type`), `existing_dg_kw`, `queued_dg_kw` | segment value; feeder detail. Available capacity: *"ask the utility"* |
| substation | `substation` | feeder detail `Substation` |
| voltage | `voltage_kv` | segment `voltage_kv` |
| distance to the substation | `circuit_distance` | *"ask the utility"* (SR-5) |
| peak / minimum load | `load` | *"ask the utility"*; `load_profile_redacted` from the flag |
| three-phase available | `phase_cnt` | segment `phase_cnt` |
| limiting conductor / known constraints | `limiting_criteria`, `limiting_month_hour` | segment, verbatim |
| — (not an item) | `ica_vintage`, `vintage_age_months`, `distance_m`, `n_ge_size`, `n_ge_size_ref90`, `evidence_state`, `keep`, `note` | app (local marks labelled) |

Every block carries the lane chips, the not-of-record line, the Screen M quote with *"quoted, not run"*, the
distance method line and *"DRAFT — not a filing / not a study"*.

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Brushable histogram (app-local `ica-histogram`) | **The signature.** Chart ① |
| `chart` (bar) | Chart ② per site, split by vintage age |
| Month × hour grid (app-local `month-hour-grid`) | Chart ③ |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive) | Publisher · vintage · evidence state per entry |
| `table` | The site list (sortable by count, kW, distance) |
| `feature-info` | Feeder facts, as published |
| `filter` | Utility lanes; project type |
| `button` | ＋ Add site · Import · Draft site screen |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Chart rail (340–640 px) and site list (140–420 px) |
| `text` | Notice line, designed states, the Screen M quote |
| Upload (local import) | Shortlist CSV / GeoJSON — browser only, never uploaded |
| Processing (geodesic point-to-line) | Site → segment straight-line distance (SR-5); nothing else |
| Export / report | CSV ×2 + GeoJSON + print-sheet PDF (§2.6) |
| `setUrlParam` / deep link | `?kw=&type=&km=&site=` |
| `kpi` | Not used — the headline is a sentence with its denominator, not a lone number |
| `carto` | Not used — fallback only (§2.8) |
| `gauge` / `sparkline` | Not used — a gauge implies a target the utility has not set |
| `data-actions` | Not used — the site row holds keep / drop / note |
| `share` / `bookmarks` / `views` | Not used — the deep link is the share; sites stay local |
| `splash` | Not used — the notice line carries the caveat |
| `swipe` / `compare` / insets | Not used — one publication, one map (a sibling's device) |
| `measure` · `draw` · `locate` · `print` | Off (§2.4); `search` and the scale bar on |
| Routing / isochrones / buffer layer | Not used — the radius is a query distance drawn as a ring, not a buffer product |
| Hexbin / hotspot / weighted overlay / site score | **Never** — no land or market scoring, no estimated capacity (sector rules) |
| Live polling / `StreamDataSource` | **Never** — ICA is a monthly publication; nothing is live |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used — no write-back documented; the draft is the hand-off |
| Time slider | Not used — vintage is shown per segment, not animated |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`ica-histogram`** — a log-binned histogram of the loaded set's published value (bins 0 · 1–99 ·
   100–249 · 250–499 · 500–999 · 1,000–1,499 · 1,500–1,999 · 2,000–2,999 · ≥ 3,000 kW; the 0 bin labelled
   "evaluated, none"), a solid rule at the project size, a dashed quoted reference at size ÷ 0.9, a drag
   brush. Props `{ values, sizeKw, ref90: true, bins }`. Emits `rangeSelect { min, max }`. **Fallback:**
   `carto` histogram, which emits `categorySelect` per bin (loses the free range and the rule lines).
2. **`month-hour-grid`** — 12 rows × 24 columns of published kW, sequential ramp, minimum cell outlined and
   labelled, scenario toggle, `-99.99` hatched. Props `{ cells, scenario, minLabel }`. Emits nothing.
   **Fallback:** `chart` line with 12 series over 24 hours (loses the at-a-glance minimum).

## 3. Data sources

Twelve bound ArcGIS layers and two build-time extracts, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8110` on 2026-10-29 (§4), so `server.mjs` opens no sockets; the two extracts are
built once at build time because their hosts send no CORS header (EIA) or are intermittent (Overpass). "OID"
is what each service declares — never assumed. Every query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Vintage · cycle | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **PG&E published ICA by line section** (`pge-segments`) — the headline | PG&E GRIP (Rule 21 / CPUC ICA publication) | `https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/LGP_API/FeatureServer/0` `where ICA_Analysis_Date IS NOT NULL` | `FeederId` `FeederName` `CSV_LineSection` `globalid` `GenCapacity_kW` `GenericPVCapacity_kW` `GenCapacity_no_OpFlex_kW` `GenericCapacity_no_OpFlex_kW` `voltage_kv` `phase_cnt` `limiting_criteria` `limiting_month_hour` `ICA_Analysis_Date` `ScreenL` `Division` · OID `OBJECTID` · polyline · **sr 26910** | per segment `ICA_Analysis_Date` (Fresno: Aug 2024 → Sep 2026); layer edit 2026-10-09; **monthly** (CPUC E-5440; GRIP change log) | 0 kW = "evaluated, none"; null ICA ⇒ not loaded (D4 carries the state) | T1 T2 T5 T6 T7 T8 |
| D2 | **PG&E 576-hour profile** (`pge-hourly`, table) | PG&E GRIP | `…/LGP_API/FeatureServer/1` `where linesecid='<CSV_LineSection>'` | `linesecid` `linesecglobalid` `loadscenario` (`"10"` \| `"90"`) `gica_01_00` … `gica_12_23` (288) · OID `OBJECTID` · no geometry | as D1 (edit 2026-10-09) | `-99.99` ⇒ "no value"; no rows ⇒ "no profile published for this line section" | T2 T3 T8 |
| D3 | **PG&E feeder detail** (`pge-feeders`) | PG&E GRIP compliance service | `https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/DRPComplianceRelProd/FeatureServer/2` `where FeederID='<FeederId>'` | `FeederID` `Feeder_Name` `Substation` `Nominal_Voltage` `Load_Profile_Redaction` `Existing_DG` `Queued_DG` `Total_DG` `Trigger_Date` · OID `OBJECTID` | rewritten overnight (edit 2026-10-29) — **not** an ICA vintage | null `Trigger_Date` ⇒ "no trigger date published" | T4 T5 |
| D4 | **PG&E "ICA Not Available"** (`pge-not-evaluated`) | PG&E GRIP compliance service | `…/DRPComplianceRelProd/FeatureServer/4` | `feeder_id` `numberofphases` `division` · OID `OBJECTID` | one stamp on every row (2025-06-02) | — (it *is* the never-evaluated state) | T5 |
| D5 | **SCE published ICA by circuit segment** (`sce-segments`) | SCE DRPEP backing service | `https://services5.arcgis.com/z6hI6KRjKHvhNO0r/arcgis/rest/services/ICA_Layer/FeatureServer/2` | `circuit_name` `section_id` `uniform_generation` (MW) `ica_overall_pv` (MW) `uniform_generation_op_flex` `ica_overall_pv_op_flex` (String, may be `"Redacted"`) `changed_date` (String MM/DD/YYYY) `phase` `circuit_voltage` · OID **`objectid`** | newest `changed_date` 2025-09-08; edit 2025-09-17 ⇒ **overdue** | `"Redacted"` ⇒ not public — held by SCE; `01/01/9999` ⇒ no date | T10 T11 |
| D6 | **SCE unavailable circuit segments** (`sce-not-evaluated`) | SCE | `…/ICA_Layer/FeatureServer/1` | `CIRCT_NAM` `CIRCUIT_ID` · OID `OBJECTID` | edit 2025-09-17 | — | T10 |
| D7 | **SDG&E published ICA grids** (`sdge-grids`) | SDG&E ICA map (PROD view) | `https://services.arcgis.com/S0EUI1eVapjRPS5e/arcgis/rest/services/ICA_MAP_PROD_GenerationCapacityGrids_VW/FeatureServer/0` | `CIRCUIT_NAME` `VOLTAGE` `ICAWOF_UNIGENERATION` `ICAWOF_PVGENERATION` (MW, 0.1, may be negative) `RESTRICTED` · OID `OBJECTID` · polygon | edit 2026-10-16; no per-row date ⇒ the chip uses the edit date, labelled *"layer edit date — SDG&E publishes no per-row vintage"* | 0 in Fresno (SDG&E territory only) | T9 T11 T12 |
| D8 | **IOU territories** (`iou`) | Cal OES (CEC-derived) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | `Name` · OID `OBJECTID` · 6 | edit 2024-08-28 | — | — |
| D9 | **Non-IOU territories** (`pou`) — the "publishes no ICA" state | Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | `Utility` `Acronym` `Type` · OID `OBJECTID` · 53 | edit 2024-08-28 | — | — |
| D10 | **Counties** (`counties`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County` · OID `OBJECTID` · 58 · `maxRecordCount 1000` | static | — | T13 |
| D11 | **CEC transmission lines** (`cec-tx`) | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2` | `Name` `kV` (String) `kV_Sort` `Owner` `Status` · OID `OBJECTID` · 6,839 | edit 2025-07-10 | — | T13 |
| D12 | **CEC power plants** (`cec-plants`) | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Power_Plant/FeatureServer/0` | `PlantName` `Capacity_Latest` `PriEnergySource` `County` `Retired_Plant` · OID `OBJECTID` · 2,378 · sr 4269 | edit 2026-06-12 | — | — |
| X1 | **OSM substations** (`substations`, build-time extract) | OpenStreetMap contributors (ODbL 1.0) | Overpass `area["ISO3166-2"="US-CA"]` `power=substation` (nodes, ways as centroids, relations) → `app/data/substations.geojson` + `.meta.json` (`extractedAt`, `osmBase`, `count`, `licence`) | `name` `operator` `voltage` | dated by `osmBase`; re-extract at build | — | T14 |
| X2 | **EIA-860M planned generators** (`eia-planned`, build-time extract, context) | U.S. EIA (Form EIA-860M) | the newest live `https://www.eia.gov/electricity/data/eia860m/xls/<month>_generator<year>.xlsx` (2026-10-29: `september_generator2026.xlsx`), sheet **Planned**, `Plant State = 'CA'` → `app/data/eia860m-planned-ca.geojson` | `Entity Name` `Plant Name` `County` `Nameplate Capacity (MW)` `Technology` `Status` `Planned Operation Month/Year` `Latitude` `Longitude` | the release's "as of" month; **monthly** | — | T15 |
| L1 | **GRIP downloads** (link only) | PG&E GRIP | `https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/PresignedURLPROD/FeatureServer/0` (one row of presigned S3 links) | read at runtime for the *"Get PG&E's own files"* link in Layer information; never fetched | presigned 7 days | — | T16 |
| A1 | **CAISO interconnection queue** — cited absence | CAISO | `https://www.caiso.com/PublishedDocuments/PublicQueueReport.xlsx` | — | not verified | *"not verified"* (§2.6) | T17 |
| A2 | **CEC substations** — cited absence | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Substation/FeatureServer/0` | — | token-gated | *"restricted by the publisher — not shown"* | T14 |

**Not bound, and why.** `DRPDec2023FS` on another ArcGIS organisation (a PG&E "Not for Public use — For
Testing Purposes Only" copy, data to 2024-05-07) and SDG&E's `ICA_MAP_QA_*` views — test twins (T9). The
compliance twin `DRPComplianceRelProd/3` of D1 — lags D1 by one ICA vintage and fills `Division` on 14 % of
rows (T5). PG&E's feeder load-profile table (`DRPComplianceRelProd/23`) — the app shows only the redaction
flag and computes nothing from load. A national "power plants" layer on ArcGIS Online built from EIA data —
Feb 2025 data under an Esri licence, superseded by X2 and D12. A third-party ArcGIS copy of the CAISO queue —
not the publisher, no licence, no vintage (T17). The SDG&E substations view (107 rows) — a lead, not probed
by this recipe.

**Proprietary lane (the customer's own).** The **shortlist** — placed by click or imported CSV / GeoJSON,
held in this browser only, labelled "local — not shared". **No seeded lane.**

## 4. Verify — commands and literal responses

Probed **2026-10-29 07:32:54Z–07:35Z** by Node 22 scripts (`fetch`) with `Origin: http://localhost:8110` and a
browser User-Agent. For each layer: `?f=json` (name, OID, geometry, edit date, `maxRecordCount`), then
`query?where=1=1&returnCountOnly=true`, then POST `query` with the bound `where`, `outFields`,
`returnGeometry=false` unless stated. The same layers were probed on 2026-10-28 13:05–13:40Z and re-probed on
2026-10-29 06:56–07:08Z with the same counts (moves noted in T5).

### 4.1 Identity, OID, count and CORS — every bound layer

```
probed 2026-10-29T07:32:54.462Z · Origin http://localhost:8110
lgp0 200 name "LineDetail" · OID OBJECTID · geom esriGeometryPolyline · count 2088456 · dataLastEditDate 2026-10-09T04:59:37.065Z · maxRecordCount 2000 · ACAO *
lgp1 200 name "LGPProcessedDeltaData" · OID OBJECTID · geom - · count 3272260 · dataLastEditDate 2026-10-09T08:08:16.522Z · maxRecordCount 2000 · ACAO *
fd 200 name "FeederDetail" · OID OBJECTID · geom esriGeometryPolyline · count 3256 · dataLastEditDate 2026-10-29T04:16:31.152Z · maxRecordCount 2000 · ACAO *
na 200 name "ICA Not Available" · OID OBJECTID · geom esriGeometryPolyline · count 734746 · dataLastEditDate 2026-10-29T01:27:02.887Z · maxRecordCount 2000 · ACAO *
sce 200 name "ICA - Circuit Segments" · OID objectid · geom esriGeometryPolyline · count 524522 · dataLastEditDate 2025-09-17T16:02:15.348Z · maxRecordCount 2000 · ACAO *
sceu 200 name "ICA - Unavailable Circuit Segments" · OID OBJECTID · geom esriGeometryPolyline · count 1186 · dataLastEditDate 2025-09-17T14:58:41.321Z · maxRecordCount 2000 · ACAO *
sdge 200 name "Generation Capacity MW (ICA)" · OID OBJECTID · geom esriGeometryPolygon · count 501628 · dataLastEditDate 2026-10-16T13:14:22.573Z · maxRecordCount 2000 · ACAO *
iou 200 name "CAInvestorOwnedUtilityServiceTerritories_ExportFeatures" · OID OBJECTID · geom esriGeometryPolygon · count 6 · dataLastEditDate 2024-08-28T17:16:43.281Z · maxRecordCount 2000 · ACAO *
pou 200 name "CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures" · OID OBJECTID · geom esriGeometryPolygon · count 53 · dataLastEditDate 2024-08-28T17:14:47.158Z · maxRecordCount 2000 · ACAO *
cty 200 name "CA_Counties" · OID OBJECTID · geom esriGeometryPolygon · count 58 · dataLastEditDate - · maxRecordCount 1000 · ACAO http://localhost:8110
tx 200 name "TransmissionLine_CEC" · OID OBJECTID · geom esriGeometryPolyline · count 6839 · dataLastEditDate 2025-07-10T17:37:53.225Z · maxRecordCount 2000 · ACAO *
pp 200 name "California Power Plants" · OID OBJECTID · geom esriGeometryPoint · count 2378 · dataLastEditDate 2026-06-12T18:12:21.802Z · maxRecordCount 3000 · ACAO *
dl 200 name "geomartdcm.drpdata.presignedurldataview" · OID id · geom - · count 1 · dataLastEditDate 2026-10-26T05:00:57.347Z · maxRecordCount 2000 · ACAO *
```

D1's full field list, sr and the first-page facts (2026-10-28, unchanged since — same edit date and count):

```
URL https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/LGP_API/FeatureServer/0
probed 2026-10-28T13:13:15.425Z · Origin http://localhost:8110
1 IDENTITY name "LineDetail" · type Feature Layer · geom esriGeometryPolyline · OID OBJECTID · maxRecordCount 2000 · wkid 26910 · capabilities Query,Extract · dataLastEditDate 2026-10-09T04:59:37.065Z · currentVersion 12
  fields OBJECTID(OID), FeederId(String), FeederName(String), globalid(String), CSV_LineSection(String), LoadCapacity_kW(Integer), voltage_kv(Double), phase_cnt(Integer), limiting_month_hour(String), limiting_criteria(String), ICA_Analysis_Date(String), lica_analysis_date(String), Division(String), GenCapacity_kW(Double), GenericPVCapacity_kW(Double), GenCapacity_no_OpFlex_kW(Double), GenericCapacity_no_OpFlex_kW(Double), limiting_criteria_of(String), limiting_month_hour_of(String), limiting_criteria_noof(String), limiting_month_hour_noof(String), limiting_criteria_pvof(String), limiting_month_hour_pvof(String), limiting_criteria_pvnoof(String), limiting_month_hour_pvnoof(String), ScreenL(String), Publish(Integer), Last_Update_On_Map(Date), Shape__Length(Double)
2 COUNT 200 2088456 · ids 1000000 · idField OBJECTID
3 PAGE asked 5000 → returned 2000 · exceededTransferLimit true
4/5 FIELD Division (String) populated 1926567 · distinct 20 · sample [null,"Central Coast","De Anza","Diablo","East Bay","Fresno","Humboldt","Kern"]
4/5 FIELD ICA_Analysis_Date (String) populated 1290292 · distinct 43 · sample [null,"Apr 2021","Apr 2022","Apr 2024","Apr 2025","Apr 2026","Aug 2024","Aug 2026"]
4/5 FIELD GenCapacity_kW (Double) populated 1284390 · distinct 2000 · sample [null,0,0.1,0.2,0.3,0.4,0.5,0.9]
4/5 FIELD GenericPVCapacity_kW (Double) populated 1283626 · distinct 2000 · sample [null,0,0.2,0.4,0.5,0.7,0.9,1]
6 EXTENT 4326 [-124.4235, 34.4623, -118.3242, 41.3861]
7 CORS GET ACAO * · OPTIONS 200 ACAO *
licenseInfo: "This Feature service is to make the ICA and DIDF data available for general public consumption."
caveat: "The information on these maps is illustrative and is likely to change or be modified over time. PG&E's electric distribution system is dynamic. ... Over time, a single location may have different results due to these changes."
Refresh: GRIP ChangeLog.pdf: "ICA monthly data update" May 11, Jun 12, Jul 09, Aug 07, Sep 11, Oct 07 2026
Units (DataDictionary.xlsx): LoadCapacity_kW / GenCapacity_kW / GenericPVCapacity_kW are kW; ICA_Analysis_Date = "GICA Analysis date ... shows the vintage of the ICA results"
```

D5 and D7 fields and value shapes (2026-10-28):

```
sce: fields download_link_microgrid(String), changed_date(String), lgp_flag(String), most_limiting_factor(String), circuit_name(String), section_id(Double), node_id(String), phase(String), circuit_voltage(String), substation_name(String), substation_voltage(String), system_name(String), ica_overall_load(String), ica_overall_pv_op_flex(String), ica_overall_pv(Double), uniform_generation_op_flex(String), uniform_generation(Double), note(String), download_link(String), disclaimer(String), objectid(OID), Shape__Length(Double)
changed_date (String MM/DD/YYYY) groups: newest 09/08/2025 (39954), 08/08/2025 (75605) ...; sentinel "01/01/9999" (4309)
sample: circuit_name Agave · section_id 207621115 · ica_overall_load "2.14" · ica_overall_pv 4 · ica_overall_pv_op_flex "Redacted" · uniform_generation 3.0444 · uniform_generation_op_flex "Redacted"
licenseInfo: "While Southern California Edison makes every effort to ensure the accuracy of DRPEP, the data provided is for information purposes only. Southern California Edison makes no guarantee, expressly or implied, for the outcome of an interconnection request."
sdge: fields OBJECTID(OID), VOLTAGE(SmallInteger), LINE_SEGMENT_NUMBER(Integer), ICAWOF_UNIGENERATION(Double), ICAWOF_UNILOAD(Double), ICAWOF_PVGENERATION(Double), OHUG(String), CIRCUIT_NAME(String), LABELTEXT(String), ICAWNOF_UNIGENERATION(Double), ICAWNOF_UNILOAD(Double), ICAWNOF_PVGENERATION(Double), LABELTEXT_ICA(String), RESTRICTED(String), SUBID(String), ICAWOF_UNIGENERATION_LC(String), ICAWOF_UNILOAD_LC(String), ICAWNOF_UNIGENERATION_LC(String), Shape__Area(Double), Shape__Length(Double)
4/5 FIELD ICAWOF_UNIGENERATION (Double) populated 501628 · distinct 51 · sample [-0.6,-0.4,-0.3,-0.2,-0.1,0,0.1,0.2]
4/5 FIELD RESTRICTED (String) populated 501628 · distinct 1 · sample ["N"]
2 COUNT 200 501628 · ids 400000 · idField OBJECTID
Item 957420b2470c49348e044ef5a0c5ba3c "Generation Capacity Grids", owner SDGE_ICA, public, modified 2026-05-26; description, licenseInfo and accessInformation are empty
```

D2–D4, D6, D8–D12 as read on 2026-10-28 (edit dates and counts unchanged in the block above, except D3 −3
rows and the D3/D4 overnight stamps, T5):

```
probed 2026-10-28 (EN.03 seven-step probe, Origin http://localhost:8110) — URL · identity · fields
URL https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/LGP_API/FeatureServer/1
1 IDENTITY name "LGPProcessedDeltaData" · type Table · geom  · OID OBJECTID · maxRecordCount 2000 · wkid  · capabilities Query,Extract · dataLastEditDate 2026-10-09T08:08:16.522Z · currentVersion 12
  fields OBJECTID(OID), linesecid(String), feederid(String), linesecglobalid(String), loadscenario(String), division(String), gica_01_00(Double) … gica_12_23(Double)  [288 gica_MM_HH columns; elided here, listed in full in the probe]
URL https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/DRPComplianceRelProd/FeatureServer/2
1 IDENTITY name "FeederDetail " · type Feature Layer · geom esriGeometryPolyline · OID OBJECTID · maxRecordCount 2000 · wkid 3857 · capabilities Query,Extract · dataLastEditDate 2026-10-08T23:16:54.902Z · currentVersion 12
  fields Trigger_Date(Date), OBJECTID(OID), Substation(String), FeederID(String), Feeder_Name(String), Nominal_Voltage(String), Load_Profile_Redaction(String), ResCust(Integer), ComCust(Integer), IndCust(Integer), AgrCust(Integer), OthCust(Integer), Existing_DG(Integer), Queued_DG(Integer), Total_DG(Integer), Division(String), VOLTNUM(Integer), Publish(Integer), Last_Update_On_Map(Date), Shape__Length(Double)
URL https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/DRPComplianceRelProd/FeatureServer/4
1 IDENTITY name "ICA Not Available" · type Feature Layer · geom esriGeometryPolyline · OID OBJECTID · maxRecordCount 2000 · wkid 3857 · capabilities Query,Extract · dataLastEditDate 2026-08-27T00:31:46.925Z · currentVersion 12
  fields OBJECTID(OID), feeder_id(String), numberofphases(Integer), globalid(GlobalID), division(String), publish(Integer), last_update_on_map(Date), show(Integer), Shape__Length(Double)
URL https://services5.arcgis.com/z6hI6KRjKHvhNO0r/arcgis/rest/services/ICA_Layer/FeatureServer/1
1 IDENTITY name "ICA - Unavailable Circuit Segments" · type Feature Layer · geom esriGeometryPolyline · OID OBJECTID · maxRecordCount 2000 · wkid  · capabilities Query · dataLastEditDate 2025-09-17T14:58:41.321Z · currentVersion 12
  fields CIRCUIT_ID(String), CIRCUIT_NO(String), CIRCT_NAM(String), CIRCUIT_VOLTAGE(Double), SUBSTATION_VOLTAGE(String), SUB_NAME(String), SYS_NAME(String), OBJECTID(OID), Shape__Length(Double)
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
1 IDENTITY name "CAInvestorOwnedUtilityServiceTerritories_ExportFeatures" · type Feature Layer · geom esriGeometryPolygon · OID OBJECTID · maxRecordCount 2000 · wkid 3857 · capabilities Query · dataLastEditDate 2024-08-28T17:16:43.281Z · currentVersion 12
  fields OBJECTID(OID), Name(String), GlobalID(GlobalID), Shape__Area(Double), Shape__Length(Double)
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
1 IDENTITY name "CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures" · type Feature Layer · geom esriGeometryPolygon · OID OBJECTID · maxRecordCount 2000 · wkid 3857 · capabilities Query · dataLastEditDate 2024-08-28T17:14:47.158Z · currentVersion 12
  fields OBJECTID(OID), Acronym(String), Utility(String), Type(String), Shape__Area_2(Double), Shape__Length_2(Double), GlobalID(GlobalID), Shape__Area(Double), Shape__Length(Double)
URL https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
1 IDENTITY name "CA_Counties" · type Feature Layer · geom esriGeometryPolygon · OID OBJECTID · maxRecordCount 1000 · wkid 3857 · capabilities Query · dataLastEditDate  · currentVersion 10.71
  fields OBJECTID(OID), AREA_ID(Integer), NM_AREA_ID(Integer), POLYGON_NM(String), NM_LANGCD(String), POLY_NM_TR(String), TRANS_TYPE(String), FEAT_TYPE(String), DETAIL_CTY(String), FEAT_COD(Integer), COVERIND(String), CLAIMED_BY(String), CONTROL_BY(String), STATE_NM(String), County(String), FIPS(String), Population(Double)
URL https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2
1 IDENTITY name "TransmissionLine_CEC" · type Feature Layer · geom esriGeometryPolyline · OID OBJECTID · maxRecordCount 2000 · wkid 3857 · capabilities Query,Extract · dataLastEditDate 2025-07-10T17:37:53.225Z · currentVersion 12
  fields OBJECTID(OID), Name(String), kV(String), kV_Sort(Double), Owner(String), Status(String), Circuit(String), Type(String), Legend(String), Length_Mile(Double), Length_Feet(String), TLine_Name(String), Source(String), Comments(String), Creator(String), Creator_Date(Date), Last_Editor(String), Last_Editor_Date(Date), GlobalID(GlobalID), Shape__Length(Double)
URL https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Power_Plant/FeatureServer/0
1 IDENTITY name "California Power Plants" · type Feature Layer · geom esriGeometryPoint · OID OBJECTID · maxRecordCount 3000 · wkid 4269 · capabilities Query,Extract · dataLastEditDate 2026-06-12T18:12:21.802Z · currentVersion 12
  fields OBJECTID(OID), CECPlantID(String), PlantName(String), Retired_Plant(Double), OperatorCompanyID(String), County(String), Capacity_Latest(Double), Units(String), PriEnergySource(String), StartDate(Date), CEC_Jurisdictional(String)
```


### 4.2 The Fresno Division — the measured findings

```
probed 2026-10-29T07:32:54Z (LGP_API/0, POST /query, Origin http://localhost:8110)
FRESNO all 196586 · ICA published 142952
GenCapacity_kW>=500 4175 · GenericPVCapacity_kW>=500 5479
GenCapacity_kW>=1000 1584 · GenericPVCapacity_kW>=1000 2312
GenCapacity_kW>=1112 1249 · GenericPVCapacity_kW>=1112 1994
GenCapacity_kW>=3000 0 · GenericPVCapacity_kW>=3000 105
GenCapacity_kW=0 120923
max {"mx":2820,"mpv":4106.7}
vintages Apr 2025 6046 · Apr 2026 8117 · Aug 2024 248 · Aug 2026 2987 · Dec 2024 3854 · Dec 2025 1154 · Feb 2025 7106 · Feb 2026 15304 · Jan 2025 2102 · Jan 2026 11087 · Jul 2026 11946 · Jun 2026 17691 · Mar 2025 4074 · Mar 2026 15009 · May 2025 7876 · May 2026 17203 · Nov 2025 8633 · Oct 2024 10 · Oct 2025 1112 · Sep 2024 3 · Sep 2026 1390
feeders with >=1000 kW segment 36
top {"OBJECTID":521455,"FeederId":"253731108","FeederName":"WEST FRESNO 1108","CSV_LineSection":"5062888","globalid":"{D6B5851A-4157-473E-A232-844B6ABD826E}","GenCapacity_kW":2820,"GenericPVCapacity_kW":3710,"GenCapacity_no_OpFlex_kW":9790,"voltage_kv":12,"phase_cnt":3,"limiting_criteria":null,"limiting_month_hour":null,"ICA_Analysis_Date":"Apr 2025","ScreenL":"Unlikely to pass"} first vertex [-119.79847623734,36.7311862773839]
top {"OBJECTID":504152,"FeederId":"254082110","FeederName":"CLOVIS 2110","CSV_LineSection":"5705449","globalid":"{90A9C8F2-CF78-43FD-BD94-7E3E6A0F2712}","GenCapacity_kW":2698,"GenericPVCapacity_kW":4074,"GenCapacity_no_OpFlex_kW":2698,"voltage_kv":21,"phase_cnt":3,"limiting_criteria":"Thermal","limiting_month_hour":"7_17","ICA_Analysis_Date":"Nov 2025","ScreenL":"Unlikely to pass"} first vertex [-119.699315247741,36.8264227003908]
```

21 vintages; segments dated Sep 2025 or earlier sum to **31,319** (248 + 3 + 10 + 3,854 + 2,102 + 7,106 +
4,074 + 6,046 + 7,876) — 21.9 % of 142,952. Only **4,377** carry the two newest vintages (Aug 2026 2,987 ·
Sep 2026 1,390) — T6.

### 4.3 The profile, the feeder and the never-evaluated state

```
probed 2026-10-29T07:33:48.940Z
hourly 5062888 200 ACAO * rows 2 [{"OBJECTID":471678,"linesecid":"5062888","feederid":"253731108","linesecglobalid":"{D6B5851A-4157-473E-A232-844B6ABD826E}","loadscenario":"10","division":"Fresno","gica_01_12":9930,"gica_07_12":12000,"gica_07_17":12000,"gica_12_03":10080},{"OBJECTID":471847,"linesecid":"5062888","feederid":"253731108","linesecglobalid":"{D6B5851A-4157-473E-A232-844B6ABD826E}","loadscenario":"90","division":"Fresno","gica_01_12":12000,"gica_07_12":12000,"gica_07_17":12000,"gica_12_03":12000}]
hourly 5705449 scen 10 feeder 254082111 glob {90A9C8F2-CF78-43FD-BD94-7E3E6A0F2712} values 288 · sentinel 0 · null 0 · min 2698 · max 9803 · min at gica_04_03
hourly 5705449 scen 90 feeder 254082111 glob {90A9C8F2-CF78-43FD-BD94-7E3E6A0F2712} values 288 · sentinel 0 · null 0 · min 3066 · max 14879 · min at gica_04_03
feederdetail [{"FeederID":"253731108","Feeder_Name":"WEST FRESNO 1108","Substation":"WEST FRESNO","Nominal_Voltage":12,"Load_Profile_Redaction":"YES","Existing_DG":1303,"Queued_DG":1309,"Total_DG":2612,"Trigger_Date":null,"Division":"Fresno"},{"FeederID":"254082110","Feeder_Name":"CLOVIS 2110","Substation":"CLOVIS","Nominal_Voltage":21,"Load_Profile_Redaction":"NO","Existing_DG":4227,"Queued_DG":4932,"Total_DG":9159,"Trigger_Date":null,"Division":"Fresno"}]
ICA-not-available near C r=2000 m → 454
ICA-not-available near E r=2000 m → 193
sce [{"objectid":2086,"circuit_name":"Accent","section_id":24921544,"uniform_generation":0,"ica_overall_pv":0,"ica_overall_pv_op_flex":"0","uniform_generation_op_flex":"0","changed_date":"09/08/2025","phase":"3","circuit_voltage":"12"},{"objectid":2087,"circuit_name":"Accent","section_id":164834420,"uniform_generation":0,"ica_overall_pv":0,"ica_overall_pv_op_flex":"0","uniform_generation_op_flex":"0","changed_date":"09/08/2025","phase":"3","circuit_voltage":"12"}]
sce Redacted op-flex 110110
sdge gen grids <0 64436 · =0 231420 · >=1 MW 104576
```

```
probed 2026-10-29T07:34:52.999Z
linesec 5062888 LineDetail [{"FeederId":"253731108","GenCapacity_kW":2820,"GenCapacity_no_OpFlex_kW":9790,"GenericPVCapacity_kW":3710,"GenericCapacity_no_OpFlex_kW":9790,"LoadCapacity_kW":2310}] | hourly scen 10: min 9790 at gica_01_13 (n=288) | scen 90: min 12000 at gica_01_00,gica_01_01,gica_01_02 (n=288) | overall min 9790
linesec 5705449 LineDetail [{"FeederId":"254082110","GenCapacity_kW":2698,"GenCapacity_no_OpFlex_kW":2698,"GenericPVCapacity_kW":4074,"GenericCapacity_no_OpFlex_kW":4074,"LoadCapacity_kW":976}] | hourly scen 10: min 2698 at gica_04_03 (n=288) | scen 90: min 3066 at gica_04_03 (n=288) | overall min 2698
sentinel sample {"linesecid":"4112595","loadscenario":"10","gica_07_12":-99.99,"gica_01_12":-99.99}
```

Earlier facts on the same layers (2026-10-28): D2 *"division='Fresno' -> 380804 rows ; gica_07_12 = -99.99 ->
109784 rows (sentinel, not a kW value)"*; *"DataDictionary: 'gica_XX_XX: ICA results (kW), calculated as
ICA-SG, for a specific Month_Hour'"*. D3 *"Division='Fresno' -> 300 feeders ; Load_Profile_Redaction NO 233 /
YES 67"*; *"Redaction text (DataDictionary): 'in accordance with the 15-100-15 rule, if one customer's load is
more than 15% of the peak load on the feeder, then the energy usage (load) data will be redacted'"*. D4 *"4/5
FIELD last_update_on_map (Date) populated 734746 · distinct 1 · sample [1748822400000]"*.

### 4.4 The demo inputs — five sites, 1,000 kW, flat generation, 2 km

The five points are **demo inputs** the browser suite types in, as a presenter would (not data, not
seeded): A `-119.795, 36.733` · B `-119.702, 36.829` · C `-120.06, 36.72` · D `-119.61, 36.57` · E `-120.10,
36.20`. Nearest distance = straight-line point-to-segment on the returned geometry (local equirectangular
projection at the site's latitude; the build uses a geodesic point-to-line function and must agree within
1 m). Measured at EN.07: the 1 m agreement holds against an **ellipsoidal** local projection, not a spherical
one (site D: 1,471 m local vs 1,472.3 m geodesic).

```
probed 2026-10-29T07:33:48.940Z (returnCountOnly / outStatistics with geometry + distance=2000 esriSRUnit_Meter)
site A -119.795,36.733 r=2000 m → all 3697 · ICA published 3141 on 17 feeders · flat>=1000 70 · PV>=1000 108 · max flat/PV {"mx":2820,"mpv":3710} · vintages Apr 2025 18, Apr 2026 511, Aug 2024 2, Dec 2024 70, Feb 2025 16, Feb 2026 390, Jun 2026 47, Mar 2025 4, Mar 2026 1029, May 2025 14, May 2026 1035, Nov 2025 4, Oct 2025 1
site B -119.702,36.829 r=2000 m → all 3126 · ICA published 1975 on 18 feeders · flat>=1000 42 · PV>=1000 140 · max flat/PV {"mx":2698,"mpv":4074} · vintages Apr 2025 14, Apr 2026 175, Dec 2024 387, Feb 2025 2, Feb 2026 129, Jan 2025 1, Jan 2026 14, Jul 2026 223, Jun 2026 371, Mar 2026 143, May 2025 32, May 2026 253, Nov 2025 231
site C -120.06,36.72 r=2000 m → all 1519 · ICA published 1021 on 4 feeders · flat>=1000 0 · PV>=1000 0 · max flat/PV {"mx":0,"mpv":0} · vintages Apr 2025 8, Jan 2026 14, Jun 2026 389, Mar 2025 3, Mar 2026 404, Nov 2025 203
site D -119.61,36.57 r=2000 m → all 2184 · ICA published 1467 on 6 feeders · flat>=1000 9 · PV>=1000 21 · max flat/PV {"mx":1075,"mpv":1706} · vintages Apr 2026 440, Dec 2024 4, Feb 2025 170, Jan 2025 122, Mar 2026 466, May 2025 265
site E -120.1,36.2 r=2000 m → all 650 · ICA published 429 on 4 feeders · flat>=1000 0 · PV>=1000 0 · max flat/PV {"mx":0,"mpv":0} · vintages Feb 2025 6, Feb 2026 400, Jan 2026 23
```

```
probed 2026-10-29T07:34:52.999Z (paged features, resultOffset in OBJECTID order, deduped by OBJECTID)
site A: returned 3141 (paged) · flat>=1000 70 · of those >12 mo old 4 · >=1112 70 · nearest qualifying {"d":18,"name":"WEST FRESNO 1108","kw":1389,"v":"Apr 2026","ph":3,"kv":12}
site B: returned 1975 (paged) · flat>=1000 42 · of those >12 mo old 3 · >=1112 6 · nearest qualifying {"d":195,"name":"SHEPHERD 2110","kw":2521,"v":"Nov 2025","ph":3,"kv":21}
site C: returned 1019 (paged) · flat>=1000 0 · of those >12 mo old 0 · >=1112 0 · nearest qualifying none
site D: returned 1469 (paged) · flat>=1000 9 · of those >12 mo old 0 · >=1112 0 · nearest qualifying {"d":1471,"name":"MC CALL 1105","kw":1010,"v":"Mar 2026","ph":3,"kv":12}
site E: returned 429 (paged) · flat>=1000 0 · of those >12 mo old 0 · >=1112 0 · nearest qualifying none
union: N 8033 published segments within 2 km of 5 sites · K 121 flat>=1000 · J 7 dated Sep 2025 or earlier
```

**The headline these give:** *"Of 8,033 published segments within 2 km of your 5 sites, 121 publish ≥ 1,000
kW, and 7 of those 121 are dated more than 12 months ago. Sites C and E have none: they need a study anyway."*
Site D: 9 ≥ 1,000 kW, 0 ≥ 1,112 kW. These figures move with each monthly publication; the live suite
re-derives them and the browser suite asserts the sentence the app builds, not these constants (§6).
**Dated drift, live suite 2026-11-12 14:02 UTC:** N **8,028** · Q 121 · J 7 · C and E none; PG&E Fresno chip
**22 vintages, Aug 2024 → Sep 2026** (statewide 42, Dec 2018 → Sep 2026). A dated figure, not a correction of §4.4.

### 4.5 The extracts and the absences

```
eia860m HEAD 200 · application/vnd.openxmlformats-officedocument.spreadsheetml.sheet · 14013970 · Last-Modified Fri, 23 Oct 2026 15:32:18 GMT · ACAO null
eia860m october_generator2026 HEAD 301 https://www.eia.gov/cneaf/electricity/
eia860m august_generator2026 HEAD 301 https://www.eia.gov/cneaf/electricity/
```
```
EIA-860M (2026-10-28): Page: "Release Date: October 23, 2026" · "Next Release Date: November 24, 2026"
Sheets: Operating, Planned, Retired, Canceled or Postponed, Operating_PR, Planned_PR, Retired_PR ; header on row 3
Planned: CA 217 generators / 132 plants · Fresno 22
first CA row (Operating): 13402 Nevada Irrigation District · Plant 34 "Rollins" · Placer · CISO · IPP Non-CHP · gen 1P · 12.1 MW · Conventional Hydroelectric · WAT/HY · 8/1980 · (OP) Operating · 39.134259, -120.9533
```
```
osm-overpass 2026-10-29T07:04:58Z overpass-api.de area US-CA power=substation → nodes 340 · ways 3,646 · relations 44 · total 4,030 · osm_base 2026-10-29T07:04:00Z
2026-10-28T13:09:36Z overpass-api.de POST (browser-ish UA) → HTTP/1.1 502 "This Overpass API server is currently at capacity" · ACAO *
2026-10-29T07:03:28Z overpass.private.coffee → 000 timeout 40 s · 07:04:09Z overpass.kumi.systems → 000 timeout 40 s
```
```
cec-substations 2026-10-28T13:08:17.436Z IDENTITY 200 425ms {"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}
caiso-public-queue 2026-10-28 ~13:12Z curl -> 000 "Could not resolve host: www.caiso.com" · 13:22Z PowerShell Resolve-DnsName -> "DNS server failure" · WebFetch -> "getaddrinfo EAI_AGAIN www.caiso.com"
2026-10-29T06:59Z re-probe → still no resolution (5 failures over 2 sessions). Columns, row count, report date and CORS NOT checked.
pge-ica-linedetail (do not bind) Item 6da8c13bda394f6680f17be809dabbec "DRPDec2023FS", owner A4K8_geomartawrrqa, public, listed:false; description: "**Not for Public use** **For Testing Purposes Only**" · dataLastEditDate 2024-05-07
GRIP downloads: each field is an S3 presigned URL (X-Amz-Expires=604800 = 7 days) · GET Fresno.zip: HTTP/1.1 206 · Content-Range bytes 0-1023/1359243633 · Access-Control-Allow-Origin: (absent)
```

### 4.6 Traps

- **T1 — 2.09 M segments, id list capped at 1,000,000.** Never page by OID list; page by geometry + distance or
  by `where`. The source sr is UTM 26910: always `outSR=4326`.
- **T2 — the hourly profile is ICA-SG; the headline flat value includes op-flex.** The profile's minimum equals
  `GenCapacity_no_OpFlex_kW` (9,790 kW at WEST FRESNO 1108's line section 5062888), not `GenCapacity_kW` (2,820
  kW). Never present the profile minimum as the headline; show both, labelled.
- **T3 — join the profile by line section, never by feeder.** For line section 5705449 the profile rows say
  `feederid 254082111`; the segment says `FeederId 254082110`. Join on `linesecid = CSV_LineSection` and check
  `linesecglobalid = globalid`.
- **T4 — feeder ids change type and case between layers.** `FeederId` (String) on D1, `FeederID` (String) on
  D3, `feeder_id` on D4, `FeederID` (Integer) on the load-profile table. Compare as trimmed strings.
- **T5 — an edit stamp is not an ICA vintage.** D3/D4 and the compliance twin are rewritten overnight
  (2026-10-29 01:24–04:16Z) while their newest ICA vintage lags D1 by a month. Date ICA only by
  `ICA_Analysis_Date`.
- **T6 — ICA is dated per segment.** One division carries 21 vintages (Aug 2024 → Sep 2026) under a monthly
  order, and only 4,377 of 142,952 Fresno segments carry the two newest. Never stamp a lane with one date; the
  chip shows the spread, and every row carries its own vintage.
- **T7 — a distance query's `returnCountOnly` differs from the features it returns** (site C 1,021 vs 1,019;
  site D 1,467 vs 1,469). Count the paged, OID-deduped features — the set the chart draws.
- **T8 — `-99.99` is a sentinel, not kW** (109,784 Fresno profile rows at July 12:00).
- **T9 — test twins answer keyless.** A "Not for Public use — For Testing Purposes Only" copy of PG&E's ICA and
  SDG&E's `ICA_MAP_QA_*` views pass every REST probe. Bind only the publisher's production services in §3.
- **T10 — SCE is MW, on strings that can say "Redacted", with a 9999 date sentinel**, and its newest data of
  record is 2025-09-08 (overdue). Multiply by 1,000, label "converted from MW", render "Redacted" as not
  public — held by SCE, treat `01/01/9999` as no date. The OID is lower-case `objectid`.
- **T11 — units: never smooth, only convert.** SDG&E values are MW rounded to 0.1 (so 0.1 MW = 100 kW is the
  finest step) and include negatives (64,436 grids < 0). Show as published, converted.
- **T12 — SDG&E publishes grids, not lines,** and no per-row vintage: never draw them as segments, and say the
  chip's date is the layer edit date.
- **T13 — `County` not `POLYGON_NM`; `kV` is a String.** Classify CEC lines on `kV_Sort`.
- **T14 — the state substation layer is token-gated; Overpass is intermittent.** Extract OSM substations at
  build time from whichever Overpass endpoint answers, record `osmBase` and the count (4,030 on 2026-10-29),
  and label them ODbL, not the utility's record. Send an identifying `User-Agent` (Overpass answers **406** to a
  browser-like one — EN.07).
- **T15 — EIA links for future months 301 to a landing page** (`october_generator2026.xlsx` → `/cneaf/
  electricity/`), and the file sends no CORS. Take the newest file that answers 200 with the xlsx content
  type, at build time; rows include trailing footnotes; `Plant State` is a 2-letter code.
- **T16 — GRIP download links expire after 7 days and S3 sends no CORS.** Re-read the presigned row each time;
  link, never fetch.
- **T17 — the CAISO queue was not readable from the build host** (local DNS). Render "not verified" with the
  citation; never bind a third-party copy as the queue.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8110** (the sector's range is 8110–8119; the browser suite's CDP port is **9110** = app port + 1000, runbook P3
— corrected at EN.10, was 8119).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Utility lanes | PG&E · SCE · SDG&E (all three) |
| Project size | 1,000 kW |
| Project type | Flat generation |
| Distance | 2 km (allowed 0.25–10 km) |
| Opening view | West Fresno (`[-119.795, 36.733]`, z 14 — ruling (c) 2026-10-29, applied EN.25); Division overview `DIVISION_VIEW` (`[-119.75, 36.75]`, z 9.2) |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then `node strata/packages/map-controls/scripts/vendor.mjs <app>`
and `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder; the
script writes `<app>/map-controls/` itself).

### 5.2 Build-time extracts (once per release)

`app/build-extracts.mjs` (Node, no dependencies beyond an xlsx reader run locally, e.g. DuckDB's spatial /
excel extension or a small zip+XML reader):

1. **X2** — find the newest EIA-860M file that answers 200 with the xlsx content type (T15), read sheet
   *Planned* (header row 3), keep `Plant State = 'CA'` rows with a latitude and longitude, drop footnote rows,
   write `app/data/eia860m-planned-ca.geojson` and `.meta.json` (`release`, `asOf`, `fetched`, `count`). The
   build **fails** if the CA count is 0 or differs from the sheet's own CA row count.
2. **X1** — POST the Overpass query to `overpass-api.de`, falling back to the two mirrors (T14); nodes as
   points, ways and relations as centroids; write `app/data/substations.geojson` and `.meta.json`
   (`extractedAt`, `osmBase`, `count`, `licence: "ODbL 1.0"`, `attribution: "© OpenStreetMap contributors"`).
   The build **fails** if fewer than 3,500 CA substations come back.

Runtime reads only `app/data/` for these two; every other layer is queried live from §3.

### 5.3 Files

```
app/
  index.html          shell: header · notice · map · chart rail · site list; tokens §2.3
  ica.mjs             domain, DOM-free: value field per lane/type, MW→kW, vintage parse + age, qualifying,
                      site states, the headline sentence, profile grid + min, feeder facts, draft rows
  layers.mjs          ESRI Web Map JSON for D1–D12 + X1/X2 (+ drawingInfo per §2.3), Esri→GeoJSON, LayerDescriptors
  charts.mjs          ica-histogram · per-site bars · month-hour-grid (app-local, §2.8)
  print.mjs           the print-sheet composer (pure: DRAFT corner / diagonal / footer, not-of-record, Screen M quote)
  server.mjs          static server, port 8110 (a busy port steps to 8118 at most), opens no sockets
  build-extracts.mjs  §5.2
  capture-fixtures.mjs  re-captures test-fixtures/ (section4 · demo-sites · live-samples) from the live services
  data/               substations.geojson(+meta) · eia860m-planned-ca.geojson(+meta)
  map-controls/       vendored
  test-ica.mjs        LIVE suite
  test-render.mjs     OFFLINE suite
  drive.mjs           BROWSER suite (CDP 9110)
  README.md · shots/
```

### 5.4 `ica.mjs` — the domain

`valueField(lane, type)` · `toKw(lane, v)` (SCE / SDG&E × 1,000; `"Redacted"` → `{ state: "not_public",
holder }`) · `parseVintage("Apr 2026")` / `parseSceDate("09/08/2025")` (`01/01/9999` → null) · `ageMonths(v,
fetched)` · `laneChip(lane, rows, fetched)` → `{ publisher, asOf | spread, fetched, cycle, overdue }` ·
`loadSet(sites, radiusM, lanes, net)` (paged, OID-deduped, T7) · `nearest(site, segments)` (geodesic
point-to-line) · `siteState(site, set)` · `headline(set, sizeKw, type)` · `profileGrid(rows, scenario)` (min
cell, `-99.99` → null, T2/T8) · `feederFacts(seg, feeder)` (T4) · `draftRows(sites, set)`. Every network
call through an injectable `net.fetch`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` top-first: `selected` · `sites` (local) · `site-rings` · `eia-planned` (off) ·
`substations` · `cec-plants` · `pge-segments` (GeoJSON of the loaded set, `classBreaks` §2.3, with the ≥ size
casing as a filtered line layer under it) · `sce-segments` · `sdge-grids` · `pge-not-evaluated` ·
`sce-not-evaluated` · `cec-tx` · `pou` · `iou` · `counties`. Each with `drawingInfo` (genuine ESRI `simple` /
`classBreaks` renderers per §2.3; no `esriSMSPath`) and a `popupInfo` naming publisher, vintage and evidence
state. `baseMap`: `vt-gray`. `initialState.viewpoint` per §5.0. Before any site exists, the map draws the
segments in the current view at z ≥ 12 only (D1 is 2.09 M lines; T1), with *"zoom in to see published
segments, or add a site"* below z 12.

### 5.6 The rail and the site list

The loaded set rebuilds on any change of sites, size, type, radius or lanes (debounced 300 ms); the
histogram, per-site bars, headline and list recompute from it in < 50 ms for 10,000 segments. The site list
sorts by state (published first), then by nearest-qualifying distance. Selecting a site scopes the rail
(§2.5 row 6); a second click releases it. The same holds for a **segment** — a row of the per-site segment list
or the segment on the map: the first click adopts it (popup + profile card + flash), a second click on the same
one releases it and closes its popup, so nothing stays selected on the map with nothing selected in the list
(added at EN.10 — the gate walk failed on it). The 64 published segments with a null `GenCapacity_kW` are
counted in N and never binned as 0 kW. The ≥ 3,000 kW histogram bin is capped at a 100,000 kW log edge.

### 5.7 The draft

**"Draft site screen — for a Rule 21 Pre-Application Report request"**: `sites.csv` (one row per site, the
§2.6 columns), `segments.csv` (the qualifying segments per site: `site, lane, feeder_id, feeder_name,
line_section, value_kw, ica_type, ica_vintage, vintage_age_months, distance_m, voltage_kv, phase_cnt,
limiting_criteria, limiting_month_hour, screen_l_as_published`), `sites.geojson`, and the **print sheet**
(the browser's print, no PDF library): map snapshot, the headline sentence, one block per site, lane chips,
the Screen M quote, the method line, the cited absences. Both CSVs open with `# DRAFT — not a filing / not a
study` and the not-of-record line; the print sheet carries the tag as corner, diagonal and footer,
`position:fixed` so it repeats on every page; each site block carries the DRAFT tag too. The feeder columns of
`segments.csv` (existing / queued DG, substation, redaction) are filled only for the feeder of the segment whose
profile card is open — the feeder detail is one request per feeder, fetched on selection, never in bulk; every
other row says *"ask the utility"*. The capacity column is named `circuit_capacity`, never "available capacity".

### 5.8 Local state

The shortlist (name, lon, lat, keep / drop, note) and the last size / type / radius in `localStorage`
(try/catch; the app works without it), labelled "local — not shared" wherever shown, and exported only
through the draft. Import accepts CSV (`name,lat,lon` or `name,lon,lat` by header) and GeoJSON points; rows
that do not parse are listed, never dropped silently.

### 5.9 Run

`node app/server.mjs` → `http://localhost:8110/`. `node app/test-ica.mjs` (live) · `node app/test-render.mjs`
(offline) · `node app/server.mjs 8110 &` then `CDP_PORT=9110 node app/drive.mjs 8110` (browser). Host Node v20.20.2 is enough (no Node 22 feature).

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — boots the shipped modules against a DOM + MapLibre stub on fixtures cut
from §4: MW → kW for SCE and SDG&E; `"Redacted"` → not public — held by SCE; `01/01/9999` → no date; `-99.99`
→ "no value"; the profile minimum of the 5705449 fixture is 2,698 at April 03:00 and the 5062888 fixture shows
both 2,820 (headline) and 9,790 (profile minimum) with the op-flex line (T2); the join uses line section, not
feeder (T3 fixture with mismatched `feederid`); vintage age > 12 for "Sep 2025" against a 2026-10-29 fetch and
≤ 12 for "Oct 2025"; a lane fed an old date shows "overdue"; site states for all five kinds; the headline
sentence for a fixture of the five demo sites reproduces **8,033 · 121 · 7 · C and E** and site D's 9 / 0; the
÷ 0.9 reference rounds 1,000 → 1,112; no string "can connect", "approved", "passes", "available capacity" or "encroachment"
in any computed output (`ica.FORBIDDEN`); the not-of-record line in the DOM and in both CSV headers; the watermark in the print
composer; OpenFreeMap absent from every URL in the spec; every evidence state has a swatch and a citation; the legend filter hides / isolates / clears on the map with
the headline unchanged; a second click on a segment (row or map) releases it.

**Live suite (`test-ica.mjs`)** — for D1–D12: name, OID, geometry and the bound fields as in §4.1 (counts may
move; a move of more than 5 % fails loudly so a person re-reads §4); CORS for `Origin: http://localhost:8110`;
D1's newest `ICA_Analysis_Date` within two months of the fetch date, else the test prints "PG&E lane overdue"
(and the app must show it); D5's newest `changed_date` read and the overdue rule applied to it; the T2
relation (profile minimum = `GenCapacity_no_OpFlex_kW`) holds on 5705449 and 5062888; the T3 join resolves
both scenarios for both line sections; the five demo sites re-queried — the headline's terms recomputed and
printed, with **C and E still having none** asserted (the counts themselves are printed, not asserted); the
DRPDec2023FS host and any `ICA_MAP_QA_` URL appear nowhere in the app's runtime files (the three suites name them
to assert them absent and are excluded from that grep); X1 and X2 metadata present and dated.

**Browser suite (`drive.mjs`, CDP 9110, one at a time in the sector)** — first paint with territories, CEC
layers and the lane chips; `runMapControlsConformance({ tools: { search: true }, expect: { minLayers: 8,
scale: true } })`; nothing covers the cluster or its drawer (bounding boxes); the chart rail and site list
resize by drag and arrow keys; *＋ Add site* places one site and the map returns to identify; Esc order popup
→ search → drawer → Add-site mode → profile card → site selection → legend filter → brush; the legend filter by
real clicks (hide · shift-click isolate · Esc clears; the headline unchanged); a second real click on a segment
releases it; light ↔ dark swaps `vt-gray` ↔
`vt-gray-dark`, the map mounts on `vt-gray` and the *Follow the theme* switch reads on; contrast re-measured ≥ 4.5:1 in both modes; the notice
line visible on first paint; no request to OpenFreeMap, to a QA/test twin or to CAISO in the network log;
phone width 390 px without horizontal scroll.

**Demo path (in the browser, screenshots looked at).** (1) Open → Fresno Division, the lane chips read PG&E
"N vintages, Mon YYYY → Mon YYYY; newest Mon YYYY" (21, Aug 2024 → Sep 2026 on 2026-10-29 — asserted by shape,
since it moves with each monthly publish), SCE "overdue", CAISO "not verified"; the legend shows publisher, vintage and
state per entry. (2) Add sites A–E (§4.4), size 1,000 kW, flat, 2 km → the headline sentence appears with the
live-suite terms; C and E read *"needs a study anyway"*; D shows 9 ≥ size and 0 ≥ 1,112; brush the histogram
to 1,000–3,000 kW → the map and list follow; click the CLOVIS 2110 segment → the profile card marks its
minimum (2,698 kW, April 03:00, 10th-percentile scenario) and the feeder card shows existing 4,227 kW and
queued 4,932 kW; click the WEST FRESNO 1108 segment at 5062888 → the card shows 2,820 headline beside the 9,790
profile minimum with the op-flex line; switch to PV → the counts change and the chart title says PV. (3) Draft
site screen → `sites.csv`, `segments.csv`, `sites.geojson` and the print sheet printed to
`shots/demo-3-draft.pdf`; see the watermark, the not-of-record line, the Screen M quote and the "ask the
utility" cells.

**Sector checks.** No polling timer exists (grep `setInterval` / `refreshInterval`); no computed capacity
field (grep for arithmetic on a value field other than × 1,000 and comparison); no figure without a vintage;
every capped list says `+N more`; `Shape__Length` appears in no figure; the words "can connect", "approved",
"passes", "encroachment" appear in no computed result.

### 6.1 Handback — stage 3c-4 (EN.10, 2026-10-29)

**Run.** `cd app` · `node test-ica.mjs` (live) · `node test-render.mjs` (offline) · `node server.mjs 8110` then
`CDP_PORT=9110 node drive.mjs 8110` (browser) · from `strata/`: `node packages/map-controls/scripts/check-drift.mjs
<this app folder>`.

**Counts (all re-run 2026-10-29).** live **176 / 0** · offline **1,120 / 0** · browser **394 / 0** (map-controls
conformance **25 / 0** included, `tools: { search: true }`, `scale: true`, `minLayers: 8`) · check-drift **OK 1.0.4,
40 files**. Total **1,690** — above the 300–580 bar.

**Demo path (shots/, looked at).** `first-paint-light.png` — Fresno Division, territories, CEC context, lane chips (PG&E 21 vintages Aug 2024 → Sep 2026
· SCE overdue · CAISO not verified), no ICA ramp (the open item below); `basemap-gallery.png` — *Follow the theme* on,
`vt-gray` ticked; `demo-2-headline.png` — five sites imported as a real CSV → **8,033 · 121 · 7**, C and E *need a study
anyway*, D 9 / 0 ≥ 1,112 (MC CALL 1105, 1,472 m); brush 1,000–3,000 → 121 · 7; PV → 269 · 20;
`profile-clovis-2110.png` — minimum **2,698 kW at April 03:00**, feeder 4,227 / 4,932 kW; `profile-west-fresno-1108.png`
— 2,820 headline beside 9,790 with the op-flex line; `legend-filter-hidden.png` — "Evaluated, none" struck through and
hidden on the map, headline unchanged; `demo-3-draft.pdf` — 6 pages, one site per page, corner tag + diagonal + footer
clear of the content (rendered and looked at); also `dark.png`, `phone-390-*.png`, `capped-list.png`.

**Gate walk (app-design §7, by hand per the C-4 ruling).** Purpose answered on the first screen — the lane chips,
the notice and the empty states say what the app reads and what it never claims ✓ · silhouette = §2
`chart-board` (map + chart rail right + site list below) ✓ · 12 connections fire; the signature loop sites →
headline → brush → map → segment → profile works end to end ✓ · every layer id and field verified live (§4.1,
live suite) ✓ · phone 390 px: no sideways scroll, three-tab sheet ✓ · rail (340–640), site list (140–420) and
drawer (260–520) resize by drag and keys ✓ · standard cluster, one drawer at a time, only `search` + metric scale;
the gallery ticks `vt-gray` and *Follow the theme* now reads **on** (was off — fixed, `initialBasemap: "auto"`) ✓ ·
**legend filters, isolates on shift-click, clears on Esc — FAILED (the legend only listed states); fixed in EN.10,
map-only so every denominator holds** ✓ · site row and bar adopt and release ✓; **segment row / map segment released
on a second click — FAILED (a second click re-selected); fixed in EN.10** ✓ · one accent, semantic evidence colours
✓ · keyless basemap, first paint not blocked ✓ · no write path ✓ · vanilla house pattern, app-local charts with
fallbacks (§2.8) ✓ · contrast ≥ 4.5:1 measured both modes ✓ · nothing synthesized; caps say `+N more` ✓ ·
**opens on its own signature — OPEN, for the user (below).**

**Open — the opening view (for the user).** The Fresno Division view (z 9.2, §5.0) shows territories, CEC context,
substations and the lane chips, but no ICA ramp: segments load only at z ≥ 12 (D1 is 2.09 M lines, T1), and every
z 12–13 view measured near the demo sites on 2026-10-29 holds **19,720 – 60,267** PG&E segments — above the
10,000-feature view cap (5 pages × 2,000), so even a zoomed opening would be partial. Options: (a) keep the
Division view and accept the exception with this reason (the signature appears with the first site); (b) a
*"Try the five demo sites"* button on the empty state that imports A–E (§4.4) labelled *demo input*, one click to
the headline; (c) open at z ≥ 14 on one neighbourhood (complete, but loses the Division); (d) open at z 12.5 with
the cap labelled *"capped, not complete"*. Not changed without a ruling.
**Ruled by the user 2026-10-29 (at EN.11): (c), open at z ≥ 14 on one neighbourhood** so the ramp is complete on first
paint. **Applied at EN.25 (2026-11-12):** `layers.mjs` `VIEWPOINT` = West Fresno `[-119.795, 36.733]`, z 14 (live
2026-11-12: 3,983–4,345 PG&E segments in a 1440×900 / 1920×1080 view, under the 10,000 cap); the Division overview is kept as
`DIVISION_VIEW` (`[-119.75, 36.75]`, z 9.2), where the browser suite now checks the zoom note and the context layers.
Re-run 2026-11-12: offline 1,126/0 · live 176/0 · browser 397/0 incl. conformance 25/0 = 1,699.

**New #1 checks (runbook 3c).** The build read no `.private` file but `data_sources_*.md` (runtime grep clean: no
`.private`, no OpenFreeMap, no `setInterval`, no test twin) ✓ · silhouette matches §2 ✓ · first screen
answers the purpose sentence — orientation yes, the number only after a site (the open item above). Lessons for N2:
legend filter and segment release from day one; `initialBasemap: "auto"` when the default is the pair's light
member; exclude every suite from runtime greps; decide the opening view against the view cap in 3b.

**Fixed in EN.10.** Legend filter / isolate / Esc (map only) · segment second-click release (row and map) ·
`initialBasemap: "auto"` · `FORBIDDEN` + "encroachment" · `onMapError` classifies bare network resets · drive's
PG&E chip asserted by shape · live grep excludes `drive.mjs` (3 false fails once it existed) · server comment and
recipe CDP 9110 · recipe corrected (§2 headline type, §2.4 basemap + legend + Esc, §4.4 ellipsoidal 1 m, §5.3
files, §5.6 release + null GenCapacity + brush cap, §5.7 feeder columns + `circuit_capacity`, §5.9 / §6 CDP 9110,
§6 suites, T14 User-Agent / 406).

**Honest limits.** The draft's feeder columns are filled only for the feeder whose profile card is open (one
request per feeder, never in bulk; the rest say *ask the utility*) · CAISO queue not verified (EIA-860M Planned
instead, per the user's ruling) · SCE data of record 13 months old, shown as overdue · Screen M is quoted, never
run · distances are straight-line to the published geometry.

**Unverified.** The SCE / SDG&E "no profile" card is covered offline only (no demo site in SCE or SDG&E range) ·
the print sheet was checked in Chrome only · MapLibre loads from unpkg: two browser runs on 2026-10-29 failed to
boot when the CDN script did not load in Chrome (curl answered 200), counted as failures and re-run — never as
passes.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **Library gap — no range-brush chart.** `chart` and `carto` emit `categorySelect` only; the `chart-board`
  silhouette's brush is app-local here (second witness after the other sectors' chart boards — re-confirm).
- **Library gap — no month × hour grid chart kind** (a 12 × 24 heat grid). App-local here.
- **New trap — an hourly hosting-capacity profile and the headline value are different measures** (T2):
  PG&E's 576-hour table is ICA-SG; its minimum equals the no-op-flex value, not the headline.
- **New trap — a related table can name a different feeder for the same line section** (T3): join on the
  line section and its global id.
- **New trap — a distance query's count is not the features it returns** (T7).
- **New trap — future-month download links redirect to a landing page with 301** (T15): select the newest
  file by status and content type, never by the calendar.

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| PG&E GRIP ICA line sections and 576-hour table (D1, D2) | `.private/data_sources/data_sources_ca.md` § PG&E GRIP ICA — line sections (LGP_API) |
| PG&E GRIP feeder detail and "ICA Not Available" (D3, D4); downloads index (L1) | `data_sources_ca.md` § PG&E GRIP compliance layers (DRPComplianceRelProd) |
| SCE ICA circuit segments and unavailable segments (D5, D6) | `data_sources_ca.md` § SCE ICA (ICA_Layer) |
| SDG&E ICA generation grids (D7) | `data_sources_ca.md` § SDG&E ICA grids |
| IOU and non-IOU territories (D8, D9) · counties (D10) · CEC transmission lines (D11) · CEC power plants (D12) | `data_sources_ca.md` (already recorded; re-probed here) |
| OSM substations (X1); CEC substations (A2, gated) | `data_sources_ca.md` § OSM substations via Overpass — EN.04 |
| EIA-860M monthly generator inventory (X2) | `.private/data_sources/data_sources_national.md` § EIA-860M monthly generator inventory |
| CAISO public queue report (A1, not verified) | `data_sources_ca.md` § USDA APFO NAIP and CAISO / SCE DRPEP hosts — EN.04 |

Standards read (§1.2): PG&E Electric Rule 21 (Advice 7692-E, eff. 29 Aug 2025) — §C definitions, §E.1
Pre-Application Report, §G.1.m Screen M, Table E.1 · CPUC Resolution E-5440 (9 Apr 2026) — OP 30, the monthly
refresh, the 15/15 redaction rule, Table 4. Named only: IEEE 1547-2018 · FERC Order 2023 · D.17-09-026 ·
D.24-10-030.
