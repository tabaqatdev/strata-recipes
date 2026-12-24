# Recipe — Saudi Market Data Explorer (Saudi Arabia)

> v1. §1 and §2–§8 written 2026-11-19, own probe 11:41–12:02 UTC. Template `open-design` — **"district-dossier"**;
> ports 8240–8242. **Market: Kingdom of Saudi Arabia** (ruling R-KSA, below). **Language: English chrome, place
> names as published in Arabic and English** (ruling R-LANG, below). Status: **RECIPE COMPLETE — not built.**
>
> **Rulings this recipe was written under.**
> - **R-KSA (2026-11-19, the user):** the market is Saudi Arabia, not the house default of California. Every
>   source in §3 was probed from this machine on 2026-11-19 (§4). One market per app: Saudi Arabia only.
> - **R-LANG (open):** the chrome is English, as the build standard requires. District, city and region names are
>   **data**: both the published source fields (`name_ar`, `name_en`) are shown, because the source carries both
>   and neither is a translation made by the app. A full Arabic, right-to-left chrome is **not built**. §2.7 lists
>   what it would change. Ruling it in is the user's decision.
> - **R-NC (open):** the mobile-speed layer (S9) is licensed **CC BY-NC-SA 4.0 (non-commercial)**. It ships
>   behind a deploy flag, off by default (§5.0). Turning it on in a commercial deployment needs the licensor's
>   commercial terms. The default connectivity figure is now **mapped mobile cells** (S16, OpenCelliD), which has
>   no such restriction.
> - **R-GDS (2026-11-19, the user; provenance open):** the **Strata GeoDataSource store**
>   (`GeoDataSource/data_saudi/`, already published by Strata Server as the `Saudi/*` FeatureServers) may be used.
>   Four of its layers are bound, each measured in §4.12:
>   - **S13 districts** (4,769; the primary geography)
>   - **S14 health centres** (14,675)
>   - **S15 Foursquare places** (543,865)
>   - **S16 OpenCelliD mobile cells** (14,521)
>
>   The store's own documents do not record where each file came from or under which licence. **That must be
>   written into `data_sources_ksa.md` before any external demo.** Until then, the public fallbacks stay wired:
>   S1 (CC0 districts) and S6 (OSM health), selected by `--geography sna` / `--health osm`. Three layers of the
>   store are deliberately **not** used:
>   - its `population_2022` field sums to 12 × the census (§4.12)
>   - its bank layer is stale
>   - its Balady investment-assets layer holds personal data

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For any district in Saudi Arabia: how many people live there, what is mapped there, what property sells for,
> which health services are mapped, and whether a weather warning is in force now? Every figure carries its
> source, its date and how much of the district the source covers. How does that district compare with another?**

The app is the **orientation step** before deeper work: one map, one card per district, one comparison, built
only from public sources that answered this probe. It answers *"is this district worth a closer look, and
what does the open record say about it?"* It does not answer *"where exactly do I put the store"* or *"what is
this plot worth"*.

### 1.1 The decision it drives, and who makes it

- **The buyer's decision:** the **expansion or strategy lead** of a multi-branch business (retail, pharmacy,
  banking, food and beverage), or the **research or land lead** of a developer, chooses **which districts to
  shortlist for a closer study**. Three to ten districts out of 188 in Riyadh, or 4,769 nationally. Today
  that is done from memory, broker talk and spreadsheets built per question.
- **A second decision:** a **data or GIS lead** judging **how much the open Saudi record covers** before buying
  data. The app shows coverage beside every figure: how many sales matched a district, how many places carry a
  brand, which districts have no figure at all.
- **Market:** Saudi Arabia (R-KSA). The data is verifiable here because each source was probed from this
  machine (§4). English chrome; names in both published forms (R-LANG).

### 1.2 How the market does this today — benchmarks read 2026-11-19

The benchmark facts below come from **search-engine page extracts read on 2026-11-19**. They are not full page
reads. Each is a lead to re-verify by opening the page before any of it is quoted outside this file.

| Benchmark (source read) | What it does | What it lacks for this question |
|---|---|---|
| **Esri Demographics — Saudi Arabia** (data from a demographics vendor; docs page and 2026 release notes) | Standard demographics for **13 regions and 154 governorates**; 2026 projections; 127 attributes; refreshed about every two years; uses GASTAT and UN inputs. The 2024 release notes say national population **fell about 6 %** once Census 2022 was added | Licensed; **governorate is the finest level** (no district); no property prices, places, health or live warnings beside it |
| **REGA Real Estate Indicators Platform** (`rei.rega.gov.sa`: home, cities, FAQ, methodology) | Official sale and rental indicators for **cities and provinces**; interactive dashboards with filter and compare; figures are "average prices of sale or rental transactions … in the specified geographic and time scope"; disclaims individual decisions | One theme only (property). No district map confirmed in what was read. No people, places or services beside the price |
| **A private district-price site built on MOJ sales** (district pages read via search) | District pages with average SAR/m², number of deals and yearly change, from Ministry of Justice data. Flags **"insufficient data (fewer than 5 valid transactions in the last 36 months)"** | One theme. Its "limited data" flag is good practice and is adopted here (§2.6). Commercial site |
| **Commercial location-data vendors for Saudi Arabia** (two vendors' product pages and marketplace listings) | 100 m grid demographics, brand POIs with openings and closures in 9 retail categories, about 295 k retail POIs; quote-based | Paid; no open provenance per figure; no coverage share shown; property and live warnings not combined |
| **MOH interactive map of hospitals and health centres** (`moh.gov.sa` e-services) | Facilities filtered by region, city and type | A lookup, with no bulk download and no district view. Nothing beside it |

**What none of them does.** None read puts **people, mapped places, property sales, health services and live
weather warnings on one district card**, with **the source, its date and its coverage share printed beside each
figure**: for example *"6,535 of 6,964 Riyadh residential sales matched a district"*, or *"Riyadh pharmacies
mapped: Foursquare 1,524 · Overture 596 — the open sources disagree"*. None offers a side-by-side comparison of two districts across all of those themes on
open data. The vendors sell more depth on one theme. This app sells breadth, honesty about coverage and zero
licence cost, and it points to where paid data would add the most.

### 1.3 The standards and licences it answers — read 2026-11-19

- **KSA Open Data License** (National Data Management Office, SDAIA). Redistribution and derivative works are
  allowed. Attribution to the publishing body is required, and the Ministry of Justice asks to be cited in
  references. The source quotes the platform as "free of charge" and lists its restrictions (political use, criminal
  activity, discrimination). → The MOJ and REGA figures carry *"Source: Ministry of Justice / REGA, KSA Open Data
  License"* on screen and in every export. The raw CSVs are kept unmodified in the build cache; the app shows
  derived aggregates only, labelled as such.
- **Saudi National Address district identifier** (SPL scheme). The 11-digit `district_id` = prefix `1`,
  `region_id` (2 digits), `city_id` (5 digits), sequence (3 digits) (§4.1). → It is the join key and the export
  key.
- **CAP 1.2** (OASIS Common Alerting Protocol). NCM publishes alerts as CAP 1.2 with `info/area/polygon`
  (§4.6). → The warning badge shows `event`, `severity`, `urgency`, `certainty`, `effective` and `expires` as
  published, and links the original CAP file. The app is **not** a warning channel (§1.4).
- **Licences carried per layer:** CC0 1.0 (district and region polygons) · CC BY 4.0 (Kontur population; NCM
  alerts) · CC BY-IGO (Census 2022 region totals via HDX) · ODbL 1.0 (OpenStreetMap health facilities) · the
  Overture Places licence, read from the release's `sources[].license` at build (§5.2, step 5) · CC BY-NC-SA 4.0
  (Ookla open data, R-NC) · US public domain (USGS earthquakes) · Copernicus Sentinel data terms (imagery) ·
  OpenCelliD CC BY-SA 4.0 (mobile cells, S16) · Foursquare Open Source Places Apache 2.0 (S15, *if* R-GDS
  confirms that is its origin) · S13 and S14 **as R-GDS records them**.
- **REGA methodology:** rental and sale indicators are averages over an area and period, not the price of a
  property. The same wording is used for the MOJ medians here.

### 1.4 Honest scope — and the write rule

- **Orientation copy — not of record.** On every screen and in every export: *"Orientation copy. Every figure is
  from the public source named beside it. It is not a valuation, not a census count, not a business register and
  not a weather-warning channel."*
- **Not a valuation.** The district price is a **median SAR/m² of registered residential sales** in a stated
  window, with its sale count, trimmed by stated rules (§2.6). It is never "the value" of anything.
- **Not a census.** District population is **Kontur's modelled 400 m grid (2023)**, summed by cell centre. Its
  national total (36,957,819) differs from Census 2022 (32,175,224, §4.3). The app prints both at national and
  region level, and never presents the model as the census.
- **Not a business register.** Places are **mapped places** from two open sources, shown side by side and never
  added together: Overture (S5) and the Foursquare places in the GeoDataSource store (S15). Inside Riyadh's
  districts they disagree by 2.6×: **1,524 pharmacies in Foursquare against 596 in Overture** (confidence ≥ 0.5,
  §4.12). In the Riyadh box, Overture brands 39 of its 651 pharmacies, and at least one Overture "pharmacy" is an
  embassy (§4.4). Every places figure says *"mapped places, not every business"*.
- **Not a warning channel.** NCM is the authority. The badge reads *"NCM warning in force — see ncm.gov.sa"*,
  with fetch time, and links the CAP original.
- **Read-only, no write path.** Pinned districts, the comparison, the active theme and ranking rules live in the
  browser (*"local — not shared"*) and the share link. They leave only as exports (district CSV, comparison JSON,
  share link). There is no write-back of any kind.
- **No distance claims.** Nothing is "near" or "within N minutes". Every count is *inside the district polygon*.
- **Not built:** scores or "best district" rankings (the user's own rules rank, and each rule is printed);
  drive-time catchments; brand market share; parcel-level anything; flood or hazard zones (no open Saudi source
  answered); postcodes (not open); the GDELT news layer (stale, §3); an Arabic chrome (R-LANG).

### 1.5 The new number — the demo story's "aha"

From the 2026-11-19 probe of Riyadh city on the S13 geography (188 districts, §4.12). The build re-measures;
none is quoted before it is read again:

> **"Kontur puts 6,866,185 people inside Riyadh's 188 districts, and 6,535 of the 6,964 residential sales of
> Q4 2025 – Q1 2026 match a district (94 %). 36 districts of 50 km² or less hold at least 50,000 people each. In 7
> of them, Foursquare maps two or fewer pharmacies. Al Mishael, for example: 74,737 people on 31.7 km², 0 mapped
> pharmacies in either open source, 3 health centres in the MOH list, median 1,940 SAR/m² on 18 sales. The card
> also says what the record cannot see: the two place sources disagree (1,524 against 596 pharmacies city-wide),
> so a gap is a lead to check, not a fact."**

And the comparison: **Al Malqa** (73,621 people on 21.9 km², median **10,354 SAR/m²** on 40 sales, 38 Foursquare
pharmacies) against **Tuwaiq** (275,112 people on 60.4 km², median **2,968 SAR/m²** on 123 sales, 8 Foursquare
pharmacies). Nearly four times the people at under a third of the price per m², with a fifth of the mapped
pharmacies. Side by side, each figure with its source and date.

**The demo's three moments:**
1. **Orient.** Riyadh opens shaded by population. The freshness strip shows *"NCM: 33 warnings in force ·
   fetched hh:mm"*, and the footer shows the not-of-record line.
2. **Aha.** In the rail, *"Find districts where…"*: people ≥ 50,000 **and** area ≤ 50 km² **and** pharmacies
   (Foursquare) ≤ 2 → *"7 of 188 districts"*. Open Al Mishael's card. Every row has its source chip and date; the
   places row shows **both** sources (*"Foursquare 0 · Overture 0 — mapped places, not every business"*); the
   price row says *"18 sales · median of trimmed SAR/m²"*. Three of the seven are industrial districts, and their
   cards say *"modelled population in an industrial district — check on the ground"*. That is the honesty moment.
3. **Compare and export.** Pin Al Malqa and Tuwaiq. The comparison opens side by side. Export the CSV, whose first
   line is the not-of-record line, with a source and vintage column for every figure.

### 1.6 Prior art and what is reused

There is no earlier app for this question. Design patterns reused from the house standard, described as prose:
- the full-bleed map with a floating rail and a dossier sliding over it, from the house atlas silhouette
- glyph + word + colour for every state, never colour alone
- the freshness line on every live read
- "+N more" and "capped, not complete" wording

The district card is new.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**Site Selection** (real estate) scores **candidate sites** against weighted criteria and shows how far the
weights must move before another site wins. Here there is **no site, no score, no weights and no winner**. The
user's own filter rules select districts, and each rule is printed verbatim.

**Catchment & Market-Share Analyzer** (marketing) draws trade areas and computes share against a denominator.
Here there are **no catchments, no drive-time and no share**. Every figure is *inside the district polygon*.

**Competitor & Whitespace Map** (marketing) is about brands: whose outlets are where, and the gaps between them.
Here places are **counted by category per district**. The brand field appears only as a coverage figure ("brand
recorded on n of m"), never as a brand comparison.

**Transaction & Market Activity** (real estate) is a deep dive into individual sales. Here **only district
medians, counts and quarters** appear. No single sale is listed or mapped.

**Open-Data Hub / Geo Atlas** (geodata management) is a catalogue of many datasets from many publishers. This
app is a **fixed, curated pack of sources (S1–S16) joined to one geography**: no dataset search, no catalogue, no
dataset pages.

**Hazard & Impact-Zone Analyzer** (emergency management) answers "who is inside this hazard zone?". Here the
NCM warning is **only a badge on a district card**, with no impact counting.

**Verdict:** the pick holds on open Saudi data. Two figures need coverage honesty built in (places and sales
matching). Two layers are deliberately excluded (news: stale; hazard: no open source). No fallback.

## 2. UI design spec

`Template: open-design` — **"district-dossier"**. Family: **full-bleed map + floating rail + dossier**. The map
is the page, with districts shaded by the **active theme**:
- People (density per km²)
- Places (mapped places per 10,000 people, for one category group)
- Property (median SAR/m²)
- Health (mapped facilities per 10,000 people)
- Mobile cells (mapped cells per km², S16); Ookla speed only behind the R-NC flag

A translucent **rail** floats left: city picker, district search (a local index of names in both forms, with no
geocoder), theme chips, *"Find districts where…"* rules, and the ranked result list. Clicking a district opens
the **dossier** (the district card) over the rail. **⊕** pins it into the **compare tray** at the bottom (2–4
districts). A thin **freshness strip** under the header carries the live sources. Nothing is scored, owned or
written.

**The signature loop.** *Pick a theme → the map shades → click a district → read its card → pin → compare →
export.* The aha loop: *write a two-condition rule → the rail ranks matching districts → open the top one →
pin.*

**The three demo moments this must make possible** are §1.5's: orient (Riyadh by population, freshness strip),
aha (people ≥ 50,000, area ≤ 50 km², Foursquare pharmacies ≤ 2 → 7, open Al Mishael), compare and export (Al Malqa
vs Tuwaiq, then CSV).

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. It shows public figures about Saudi districts, and
> beside each one the source, the date of record and the share of the district the source covers. It never
> edits a source and never publishes. Everything the user builds in it (a shortlist, a comparison, a theme, a
> rule) lives in the browser, is labelled "local — not shared", and leaves only as an export or a share link the
> user chooses to send. Missing data is a designed state, never a zero. Places are mapped places, population is
> modelled, prices are medians of registered sales, and warnings belong to NCM. Every map carries the standard
> map controls (the fixed top-right cluster and the full keyless basemap gallery), untouched. Saudi data;
> English chrome; names as published in Arabic and English.

**General rules restated.**
- **No shared write path, no write-back.**
- **Never the authority:** the not-of-record line on every screen and export.
- **Seeded state:** none. Every figure is read from a source.
- **Vintage on every figure:** each source chip carries its date of record (Overture release, Kontur 2023-11-01,
  MOJ quarters, OSM extract date, Ookla quarter) and each live read its fetch time.
- **"No data here" is a designed state** (§2.6).
- **No distance is claimed.**
- **Never truncate silently:** *"showing 50 of 214 — show 50 more"*; *"capped, not complete"* where a cap applies.
- **Keyless only:** a keyed source (OpenCelliD) is not bound and is named in About as such.

**The rules this app binds** (numbered here because no sector file carries them; they are restated, not
referenced):

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **KSA-1 Source and vintage on every figure** | Every number has a source id (S1–S11) and a date of record; live reads add `fetchedAt` | A source chip after each card row (`S7 · MOJ · Q4 2025–Q1 2026`); About lists the sources | `source`, `vintage` columns per figure; JSON `metadata.sources[]` |
| **KSA-2 Coverage beside the figure** | A figure that depends on matching or tagging prints its coverage: sales matched / sales in window (city and district), places with brand / places, Kontur cells inside / total, tests behind a speed figure | A muted line under the figure: *"6,535 of 6,964 sales in the window matched a district (Riyadh)"*; places show both sources' counts | `coverage_num`, `coverage_den` columns |
| **KSA-3 Thin is a state** | A district median needs **≥ 5 sales** in the window; a speed figure **≥ 20 tests**; a per-10,000 ratio needs **≥ 1,000 people** | *"too few sales (3) — not shown"*, never a number | The value cell is empty and `state` = `too-few` |
| **KSA-4 Modelled, mapped, registered — said so** | Population = *modelled*; places = *mapped*; sales = *registered*; warnings = *issued by NCM* | The word appears in each row's label | `basis` column |
| **KSA-5 Not of record** | *"Orientation copy. Every figure is from the public source named beside it. It is not a valuation, not a census count, not a business register and not a weather-warning channel."* | Footer, never dismissible; About | Line 1 of every CSV; JSON `metadata.notOfRecord` |
| **KSA-6 Licences travel** | Each source's licence and attribution as in §3 | About · map attribution · card source chips | `metadata.licences[]`; the CSV footer lists them |
| **KSA-7 Names as published** | `districtname_ar` / `districtname_en` exactly as S13 publishes them (or `name_ar` / `name_en` on the S1 fallback); never machine-translated; search matches either | Card title: English, with the Arabic below it | Both columns |

**Sibling devices this app must not carry:**
- no score, weight, "winner" or swing (Site Selection)
- no catchment ring, drive-time or share (Catchment)
- no brand-versus-brand view (Competitor & Whitespace)
- no individual sale listed or mapped (Transaction & Market Activity)
- no dataset catalogue, search or dataset page (Atlas)
- no impact count inside a warning (Hazard & Impact)
- no KPI strip; figures are sentences and card rows with denominators

### 2.1 The skeleton

**Desktop (≥ 1280 px).**
- One header row, then the freshness strip (24 px), then the **map filling the page**.
- The **rail** floats over the map's left edge. It opens at 360 px and resizes between 300 and 520 px by its
  right-edge grip (drag or arrow keys), 12 px in from the top and above the tray.
- The **dossier** slides over the rail at the same width, with the same grip.
- The **compare tray** docks at the bottom: a 44 px bar when empty, 220 px with 2–4 pinned columns.
- The standard cluster sits **top-right inside the map**, untouched, with the scale bar bottom-left above the
  tray.
- The not-of-record line sits at the tray bar's right end and is never hidden.

```
┌ HEADER: Saudi Market Data Explorer · city [Riyadh ▾] · theme [People ▾] · [Export ▾] · ◐ · About ─────────────────┐
├ FRESHNESS: NCM 33 warnings in force · fetched 14:05 │ USGS 0 quakes ≥ 2.5 in 30 d · 14:05 │ pack built 2026-11-19 ─┤
│┌ RAIL (floating, 94 % panel, 360 px) ───────┐                                         ┌ + − ⌂ │ ☰ ▦ ◧ ⛶ ┐       │
││ Riyadh · 188 districts · 6.87 M people ◇   │                                          └────────────────┘       │
││ [ search a district — العربية or English ] │      FULL-BLEED MAP (vt-gray)                                    │
││ theme: ●People ○Places ○Property ○Health   │      districts shaded by the active theme                        │
││        ○Mobile cells                       │      hatched = no data / too few                                 │
││ Find districts where…                      │      NCM warning polygons: amber outline                         │
││  [people ≥] [50,000]  and [area ≤] [50]    │                                                                  │
││  and [pharmacies (Foursquare) ≤] [2] [Find]│                                                                  │
││ ── 7 of 188 districts match (rule above)   │                                                                  │
││ ▸ New Industrial City · المدينة الصناعية… ⚙│                                                                  │
││ ▸ Al Manakh · المناخ        76,176 · 0     │                                                                  │
││ ▸ Al Mishael · المشاعل      74,737 · 0     │                                                                  │
││   showing 7 of 7                           │                                              scale ▭ 0 — 2 km     │
│└────────────────────────────────────────────┘                                                                  │
├ COMPARE TRAY: pinned 2 · [Al Malqa ×] [Tuwaiq ×] · Share · Export ▾ ─────────────────────────────────────────────┤
│ local — not shared            Orientation copy — every figure is from the public source named beside it …      │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
  DOSSIER (slides over the rail) — Al Mishael / المشاعل · Riyadh · district 00101001nnn
   People      74,737 modelled · 31.7 km² · 2,358 /km²                     S3 Kontur · 2023-11-01
   Places      Foursquare: pharmacies 0 · all n           ◇ two sources,   S15 Foursquare (GeoDataSource)
               Overture:   pharmacies 0 · all n             never summed    S5 Overture · 2026-11-18.0
               "mapped places, not every business" · sources disagree city-wide (1,524 vs 596 pharmacies)
   Property    median 1,940 SAR/m² · 18 registered residential sales        S7 MOJ · Q4 2025–Q1 2026
               trimmed: area ≥ 20 m², 50–100,000 SAR/m² · city match 6,535 of 6,964
   Rent (city) apartment 25,238 SAR/yr avg · 158,213 contracts (Riyadh)    S8 REGA · 2024-Q1 … Q4
   Health      3 health centres in the MOH list                             S14 MOH centres (GeoDataSource)
   Mobile      11 mapped cells (LTE n · GSM n) · network 01 / 03 / 04       S16 OpenCelliD · upd. ≤ 2026-03-11
   Warnings    none in force · fetched 14:05                                S10 NCM CAP
   [⊕ pin]  [zoom to]  [copy card]
```
(People, area, pharmacies, health, cells and the sale median for Al Mishael are measured, §4.12. The district id
digits and "all n" counts are layout only. The build re-measures everything.)

**Phone (≤ 640 px).**
- The rail becomes a **bottom sheet** (peek at 30 vh, drag to 85 vh).
- The compare tray becomes a chip in the sheet header; the comparison opens full-sheet as stacked cards.
- A tap on a district opens its card; ⊕ pins.
- The cluster stays top-right. The not-of-record line and *"local — not shared"* stay in the sheet header.
- No horizontal scroll at 390 px. The sheet grip is drag- and key-operable (↑ ↓ Home End, `aria-valuenow`).

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "explorer", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Saudi Market Data Explorer" } } },
      { "kind": "widget", "widget": { "id": "city", "type": "filter", "props": { "label": "City", "multiple": false } } },
      { "kind": "widget", "widget": { "id": "theme-pick", "type": "filter", "props": { "label": "Theme", "multiple": false } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "mode", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "section", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "freshness", "type": "text", "props": {} } },
      { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
          "config": { "$ref": "layers.json" },
          "mapControls": { "scale": { "units": "metric" },
                           "basemap": { "recommendedExtras": ["osm", "esri-imagery", "esri-topo"],
                                        "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
      { "kind": "panel", "dock": "left", "width": 360, "minWidth": 300, "maxWidth": 520, "title": "Districts", "children": [
        { "kind": "widget", "widget": { "id": "search", "type": "search", "props": { "placeholder": "Search a district — Arabic or English" } } },
        { "kind": "widget", "widget": { "id": "rules", "type": "filter", "props": { "label": "Find districts where…" } } },
        { "kind": "widget", "widget": { "id": "rail", "type": "list", "props": { "emptyText": "No district matches this rule — loosen one condition" } } } ] },
      { "kind": "window", "id": "dossier", "children": [
        { "kind": "widget", "widget": { "id": "card", "type": "feature-info", "props": {} } } ] },
      { "kind": "row", "id": "tray", "children": [
        { "kind": "widget", "widget": { "id": "compare", "type": "table", "props": { "title": "Compare" } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share", "props": {} } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Orientation copy. Every figure is from the public source named beside it. It is not a valuation, not a census count, not a business register and not a weather-warning channel." } } }
  }],
  "connections": [ "§2.5 — the wiring contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A calm, cool off-white atlas with a deep-green accent; amber for vintage and thin data, red only
for NCM warnings. Every state uses **glyph + word + colour**:
- ● figure
- ◌ too few
- ▨ no data
- ◇ modelled
- ⌖ mapped
- ⚖ registered
- ⚠ warning in force

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0a6b4f", "secondary": "#8a5300", "success": "#0a6b4f", "info": "#24477a",
              "warning": "#8a5300", "danger": "#a3261b", "light": "#eef2ef", "dark": "#0b120e" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "8px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-19T12:02:08Z (WCAG 2.x relative luminance;
Python; text on the panel, the app background, the selected row, and the rail composited at 94 % over a white
and over a black underlay — the extremes any basemap can put behind it — literal):

```
# measured 2026-11-19T12:02:08Z (WCAG 2.x relative luminance, python; rail = panel at 94 % over white / black)
light fg       #17211c panel 16.06 · bg 14.62 · selected 13.41 · rail/white 16.06 · rail/black 14.07
light muted    #4c5a53 panel 7.05 · bg 6.42 · selected 5.89 · rail/white 7.05 · rail/black 6.18
light accent   #0a6b4f panel 6.32 · bg 5.76 · selected 5.28 · rail/white 6.32 · rail/black 5.54
light vintage  #8a5300 panel 6.15 · bg 5.60 · selected 5.14 · rail/white 6.15 · rail/black 5.39
light alert    #a3261b panel 7.16 · bg 6.52 · selected 5.98 · rail/white 7.16 · rail/black 6.27
light info     #24477a panel 9.04 · bg 8.23 · selected 7.55 · rail/white 9.04 · rail/black 7.92
light nodata   #525b66 panel 6.70 · bg 6.10 · selected 5.59 · rail/white 6.70 · rail/black 5.87
light local    #24477a panel 9.04 · bg 8.23 · selected 7.55 · rail/white 9.04 · rail/black 7.92
light sample   #7a3e9a panel 6.84 · bg 6.23 · selected 5.71 · rail/white 6.84 · rail/black 5.99
dark  fg       #e7efe9 panel 15.28 · bg 16.19 · selected 11.74 · rail/white 13.07 · rail/black 15.42
dark  muted    #a9b8ae panel 8.66 · bg 9.17 · selected 6.65 · rail/white 7.40 · rail/black 8.74
dark  accent   #6fd3ad panel 9.89 · bg 10.48 · selected 7.59 · rail/white 8.46 · rail/black 9.98
dark  vintage  #f2b65e panel 9.91 · bg 10.50 · selected 7.61 · rail/white 8.48 · rail/black 10.01
dark  alert    #ff9c8a panel 8.84 · bg 9.37 · selected 6.79 · rail/white 7.56 · rail/black 8.93
dark  info     #8db4ee panel 8.44 · bg 8.94 · selected 6.48 · rail/white 7.21 · rail/black 8.52
dark  nodata   #b3bccb panel 9.35 · bg 9.91 · selected 7.19 · rail/white 8.00 · rail/black 9.44
dark  local    #8db4ee panel 8.44 · bg 8.94 · selected 6.48 · rail/white 7.21 · rail/black 8.52
dark  sample   #d4a6f2 panel 8.98 · bg 9.52 · selected 6.90 · rail/white 7.68 · rail/black 9.07
worst 5.14 light vintage
```

Backgrounds: light panel `#fbfcfa`, bg `#eef2ef`, selected `#dcebe4`; dark panel `#111914`, bg `#0b120e`,
selected `#183229`. **Worst case 5.14:1** (light `vintage` on the selected row). Every pair clears 4.5:1 in both
modes, over either underlay. The build re-measures in the browser: each pair is painted into a 1×1 canvas, and
anything below 4.5:1 fails. (`sample` is reserved; no sample data ships in v1.)

**Map colours (follow the theme; repaint on every theme swap).**
- **Choropleth:** 5 quantile classes per theme on a single-hue sequential ramp. Light: `#e3f1ea #b5dccb #7cc0a5
  #3f9a7a #0a6b4f`. Dark: `#1a3a2f #23564a #2f7a63 #4aa685 #6fd3ad`. Fill opacity 0.72, with a 0.6 px outline in
  the panel colour.
- **No data / too few:** a 45° hatch in `nodata` at 0.5 opacity, never a ramp colour.
- **Selected district:** 2.5 px accent outline. **Pinned:** a 1.5 px dashed accent outline.
- **NCM warning polygons:** 2 px amber outline (`#b86e00` / `#f2b65e`), no fill, drawn above districts.
- **Places points (one district, on open):** amber circles r = 3.5 with a 1 px panel halo, `esriSMSCircle`
  equivalent.
- **Health points:** info-blue squares r = 4.
- **Earthquakes:** red rings, radius by magnitude (8 + 2·(M−2.5) px).

### 2.4 Map controls — **mandatory** (one map)

```jsonc
"mapControls": {
  "scale": { "units": "metric" },        // district areas are read in km²; a Saudi audience reads metric
  "basemap": {
    "recommendedExtras": ["osm", "esri-imagery", "esri-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (the version in `strata/packages/map-controls/package.json` on 2026-11-19), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The rail, dossier, freshness strip and tray never cover it (asserted in §6). Home = the selected city's district extent (Saudi Arabia when "All cities") |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (3) | `osm`: street names to read a district by; `esri-imagery`: imagery for Saudi cities (the USGS imagery set is US-only); `esri-topo`: wadis and terrain around city edges |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: the choropleth is the content and needs a quiet ground. Confirmed by screenshot in §6 against `osm` |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **search: off.** The rail's district search is a local index over S13 names in both forms; the probe found Nominatim returns **0 results** for an Arabic district query (§4.10), so a geocoder would mislead. **draw: off** (districts are the unit). **locate: off** (nobody is located). **measure: off** (no distance is claimed). **print: off** (the exports are the take-away) |
| Scale bar | **On, metric** |
| Drawer | The controls' drawer: resizable, arrow-key operable. The rail and dossier grip: 300–520 px, drag and arrow keys, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps in order: close About → close the Export menu → close the comparison panel → close the dossier → clear the rule result (rules stay typed) → clear the selection. Esc never unpins and never changes city or theme |
| Layers | `LayerDescriptor`s, top first: `quakes`, `ncm-warnings`, `health` (shown with an open card), `places` (with an open card), `districts` (the choropleth, legend by the active theme's classes), and `imagery-riyadh` (S11, off by default, listed). `topLayers: ["ncm-warnings-line", "selected-line"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs`. District labels appear from zoom 12, `name_en` with `name_ar` on a second line (R-LANG, data) |
| Map | `transformRequest: basemapTransformRequest(catalog)`; `onRestyle` re-adds the app layers from memory, with no refetch |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 1, scale: { units: "metric" } } })`, then opens a card and re-asserts that the places and health layers join the list |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees |
|---|---|---|---|---|---|---|
| 1 | `city` | `filterChange` | whole app | load the city slice + `zoomTo` | `{ city_id }` | Rail header, choropleth classes and home extent switch; pins from another city stay in the tray with their city named |
| 2 | `theme-pick` | `filterChange` | `map` + `rail` | restyle choropleth + re-sort | `{ theme: "people"\|"places"\|"property"\|"health"\|"connectivity" }` | New shading and legend (classes + the hatched no-data swatch); rail sorted by the theme figure |
| 3 | `search` | `filterChange` (text) | `rail` | `filter` | `{ fields: ["name_ar","name_en"], normalise: "arabic-letters" }` | Districts narrow as you type, in either script; Enter opens the top match |
| 4 | `rules` | Find (`buttonClick`) | `rail` + `map` | `filter` + highlight (app-local) | `{ conditions: ≤ 3, join: "and" }` | *"7 of 188 districts match (people ≥ 50,000 and area ≤ 50 km² and pharmacies (Foursquare) ≤ 2)"*; non-matching districts fade to 30 %; districts with no figure for a condition are listed apart: *"10 not tested — no figure"* |
| 5 | `map` district | `click` | `dossier` | `showHide` + card (app-local) | — | The card slides in; the places and health points for that district draw |
| 6 | `rail` row | `hover` / focus | `map` | highlight outline | — | The district outline brightens |
| 7 | `dossier` ⊕ | `buttonClick` | `tray` | `recordsChange` (app-local) | `{ max: 4 }` | The tray column appears; a 5th pin says *"compare holds 4 — unpin one"* |
| 8 | `tray` | Compare (`buttonClick`) | comparison panel | `viewInTable` | — | Side-by-side rows by theme; each cell has its chip; thin cells say *"too few (n)"* |
| 9 | `export` / `tray` | `buttonClick` | — | `export` + `setUrlParam` | `{ shape: "district-csv"\|"compare-json"\|"rail-csv"\|"share" }` | Files download, each opening with the KSA-5 line; Share copies `?city=&theme=&d=<ids>&pin=<ids>&rule=` |
| 10 | timer (5 min) | `refresh` | freshness strip + `ncm-warnings` + `quakes` | re-read S10, S12 (app-local) | `{ cadenceMs: 300000 }` | *"fetched hh:mm"* advances; a failed read keeps last-good and says *"last good hh:mm — <reason>"* |
| — | `mode` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark`; the ramp repaints |

**Keyboard.**
- `/` focuses search; `↑`/`↓` move through rail rows; `Enter` opens the card; `P` pins
- `1`–`5` switch theme; `L` `B` `G` `F` the map keys
- `Esc` unwinds one step per press (§2.4)

**Deep link.** `?city=&theme=&d=&pin=&rule=` round-trips. Live reads are re-fetched on load, never restored.

### 2.6 The classifiers, the rules and the designed states

**Population (`popOf(district)`), modelled.** The sum of S3 `population` over the H3 cells whose **centre**
falls inside the district polygon. The cells are EPSG:3857 in the source, transformed with `always_xy` (trap
T-4). Density = population / spheroidal area in km². **Large district flag:** area > 50 km² → *"large district —
people are spread over n km²"* (§4.12: on S13 the airport district is 234.1 km² and carries 136,666 modelled
people). Area is S13's `areakm` (S1 fallback: spheroidal area). At city level the
card prints *"Kontur cells inside city districts: n of m"*. At national and region level it prints the
Census 2022 total beside the modelled total.

**Places (`placesOf(district)`), mapped.** S5 points inside the polygon, grouped by `basic_category` into 8
groups. The groups and their source values:
- Pharmacy = `pharmacy_and_drug_store`
- Bank = `bank_or_credit_union`
- Grocery = `taxonomy.primary` ∈ {`grocery_store`, `supermarket`} or `basic_category` = `food_and_beverage_store`
- Café = `coffee_shop`, `cafe`
- Restaurant = `restaurant`, `casual_eatery`, `fast_food_restaurant`
- Fashion = `fashion_and_apparel_store`
- Fuel = `gas_station`
- Hospital (mapped) = `hospital`

Other values are counted only in *"all mapped places"*. **Confidence filter:** `confidence ≥ 0.5`, stated on the
card (*"places with confidence ≥ 0.5: n of m"*). The probe distribution shows 11,121 of 45,490 Riyadh rows below
0.5 (§4.4). Operating status `permanently_closed` is excluded and counted. The brand coverage line counts
non-null `brand.names.primary` per group.

**The second places source (S15, Foursquare in the GeoDataSource store).** The same 8 groups, mapped from its
category hierarchy (`main_type` › `subtype_level1` › … › `subtype_level4`). Only **Pharmacy =
`subtype_level1` = `Pharmacy`** is measured (3,699 nationally; 1,524 inside Riyadh districts, §4.12). For the other
seven groups, the build lists the distinct `subtype_level1` values under `Dining and Drinking`, `Retail`,
`Health and Medicine` and `Travel and Transportation`, writes the chosen mapping into the manifest, and the
About panel prints it. **No mapping is assumed in this recipe.**

**The two sources are never added, deduplicated or blended.** The card shows them as two lines. The rule builder
and the choropleth use the source the user picks. The default is Foursquare, which is larger in both counts
probed in Riyadh: pharmacies 1,524 against 596, and all places 170,216 against 32,494 (Overture at confidence ≥ 0.5). The city header prints the disagreement: *"pharmacies mapped in Riyadh: Foursquare 1,524 · Overture 596"*.
S15 has no confidence field, so none is applied, and the card says so.

**Property (`priceOf(district, window)`), registered.**
- **Rows:** S7 rows where `تصنيف العقار` = `سكني` (residential).
- **Trim:** `المساحة` ≥ 20 m² and 50 ≤ `السعر` / `المساحة` ≤ 100,000. Probe Q4 2025: 68 rows < 20 m², 2,668
  < 50 SAR/m², 3 > 100,000 of 40,387 residential rows (§4.7).
- **Unit:** price per m² per deal.
- **Statistic:** the median per district.
- **Thin:** **n ≥ 5** or the figure shows *"too few sales (n)"* (KSA-3).
- **Window:** the last **two published quarters** by default (wizard).
- **Join:** the district part of `المدينة / الحي` (after the `/`) is normalised (strip a leading `حي`; أ إ آ → ا;
  ة → ه; ى → ي; collapse spaces) and matched to S13 `districtname_ar` within the same normalised `city_name_ar`
  (S1 fallback: `name_ar` within the S2 city). Measured on Q4 2025 (§4.12): **S13 matches 58.2 % nationally**
  (Riyadh 94.2 %, Jeddah 82.0 %, Makkah 33.1 %, Madinah 43.3 %, Dammam 77.7 %), against **51.7 % on S1** (Riyadh
  83.2 %, Makkah 16.9 %, Dammam 89.4 %). S13 is better everywhere probed except Dammam. The build runs S13 first;
  a sale unmatched on S13 is never re-matched onto a different geography.
- **Unmatched:** sales labelled `أخرى` ("other") or `خارج حدود الاحياء` ("outside district limits") are counted
  as *unmatched — no district in the record*. All unmatched counts appear in the city coverage line.
- **City rent (S8):** the REGA city average per property type for the latest quarter in the mirror, labelled
  *"city average — not this district"*.

**Health (`healthOf(district)`), listed.** The default is S14: health centres from the GeoDataSource store, whose
`description` names the issuing MOH health directorate (14,675 nationally; 3,369 inside Riyadh districts against
328 in OSM). It is labelled *"health centres in the MOH directorates' list (via GeoDataSource)"*, and the
directorate is shown on the point popup. S14 has no type field, so hospital and clinic are not split: the point
name is shown as published (`servicename_ar` / `servicename_en`). The S6 fallback (OSM) splits by `amenity`.
There are **no bed counts** in either source, and nothing is ever presented as beds.

**Mobile cells (`cellsOf(district)`), mapped.** S16 cells inside the polygon, counted by `radio` (LTE · GSM ·
UMTS · NR) and by mobile network code `net` (`01`, `03`, `04` under MCC 420). The card shows the codes as
published and does not name operators. Labelled *"mapped cells — crowd-sourced (OpenCelliD), not a coverage map;
last update ≤ <max(updated)>"*. Per km² for the choropleth.

**Connectivity speed (`speedOf(district)`, R-NC flag).** The tests-weighted mean `avg_d_kbps` / 1000 over S9 tiles
whose centre (`tile_x`, `tile_y`) is inside the polygon. Needs ≥ 20 `tests`; labelled *"crowd-sourced speed
tests, quarter <Q>"*.

**Warnings (`warningsFor(district)`), issued by NCM.** CAP items from S10 whose `info/area/polygon` intersects the
district polygon and whose `expires` is in the future at fetch time → a ⚠ badge with `event`, `severity`,
`effective`–`expires` and a link to the CAP file. An expired item is dropped and counted (*"2 expired since last
read"*).

**Rule builder (`match(rule)`).** At most 3 conditions joined by **and**. Fields: people, area, density, any places
group count (with its source named: Foursquare or Overture), places per 10,000, median SAR/m², health count,
mobile cells, speed (if on). Operators: ≥, ≤. A district with **no
figure** for a condition is **not tested** and listed apart, never counted as a match or a miss. The result line
prints the rule verbatim and both counts.

**Choropleth classes.** Quantiles (5) of the active theme over the selected city's districts that **have** a
figure. The legend prints the class breaks and *"▨ no data / too few: n"*.

**Designed states.**
- *Pack missing.* *"No data pack built — run the pack build (README)."* The basemap shows; no fake district.
- *Pack older than 100 days.* Freshness strip: *"pack built <date> — a newer MOJ quarter may exist"*.
- *District with no population cells.* People row: *"▨ no modelled population inside — likely non-residential
  (airport, industrial, desert edge)"*.
- *District with no mapped places.* *"⌖ 0 mapped places — the open record has none here; not proof of none"*.
- *Too few sales.* *"◌ too few registered sales (n) in <window> — not shown"*.
- *City with no MOJ district names matched.* *"No sale in this city could be matched to a district — the MOJ
  names differ from the district record"*, plus the top unmatched names.
- *NCM unreachable.* *"NCM warnings: last good hh:mm — <reason>"*. Badges keep the last-good set, marked stale.
- *NCM: none in force.* *"NCM: no warning in force for <city> · fetched hh:mm"*: a result, not an error.
- *USGS empty.* *"No earthquakes ≥ M2.5 in the last 30 days in this box · fetched hh:mm"*.
- *Connectivity off.* The row says *"off — licence (non-commercial) not enabled in this deployment"*.
- *Search: nothing.* *"No district named '<q>' in <city> — try the other script, or 'All cities'"*.
- *Rule: nothing.* *"0 of 188 districts match (rule) — n not tested"*.
- *Industrial or airport district with modelled people.* When the district name or the dominant Foursquare
  `main_type` marks it industrial, or the district is an airport, the people row adds *"modelled population in
  an industrial district — check on the ground"*. In §4.12, 3 of the 7 rule matches are industrial.

**Forbidden strings** (asserted absent in the DOM and in app-written export text): "valuation", "market value",
"worth", "census count", "official", "score", "best district", "recommended district", "drive time", "nearest",
"within N minutes", "all businesses".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `map` + `mapControls` | The page; §2.4 |
| Floating `panel` (rail) + `window` (dossier) | District list and district card; resizable 300–520 px |
| `search` | Local district-name index in both scripts (no geocoder) |
| `filter` | City, theme, the rule builder |
| `list` | Rail rows, 50 at a time with *"show 50 more"* |
| `feature-info` | The district card, with a source chip on each row |
| `table` | The comparison (2–4 columns) |
| `legend` | Theme classes plus the hatched no-data swatch |
| `share` + `setUrlParam` | Deep link §2.5 |
| Live reads | NCM CAP (S10) and USGS (S12) every 5 minutes, with last-good |
| Raster overlay | S11 Sentinel-2 Riyadh (PMTiles, PNG z12–16), off by default |
| Export / report | District CSV · comparison JSON · rail CSV · share link (§5.7) |
| `kpi` / stat strip / `chart` / gauge | **Not used**: figures are card rows with denominators. A quarter sparkline for price was considered and left out because two quarters are too few |
| Scores, weights, catchments, brand share, single sales | **Never** (the siblings' devices, §1.1) |
| draw · locate · measure · print · search tool | Off (§2.4) |
| Write-back / editing / publishing | **Never** |
| Arcade · Ask (AI) | Not used / off in this release |
| **i18n / bilingual** | **Chrome deliberately English-only** (build standard). District, city and region **names are shown as published in both scripts** because the source carries both (R-LANG). An Arabic RTL chrome would add `dir="rtl"` on the shell, mirror the rail to the right and the cluster to the left, use an Arabic web font (local, no external fonts), and translate every label and state string. Not built; the user decides |

### 2.8 New-widget blocks — each ships with its fallback

1. **`district-card`** `{ sources, thresholds }` → card rows with source chips, coverage lines and thin states.
   **Fallback:** `feature-info` with an app-local row renderer.
2. **`rule-builder`** `{ fields, max: 3 }` → emits `filterChange` with the rule. **Fallback:** three `filter`
   rows plus a Find button.
3. **`freshness-strip`** `{ feeds }` → fetch times, counts and last-good. **Fallback:** a header text line updated
   by the timer.

---

## 3. Data sources

The app reads **a data pack built once by the operator** (§5.2) plus **two live feeds and one raster overlay**
read by the browser. The pack is derived aggregates and per-city point files. No source is re-hosted raw, and
the raw downloads stay in the build cache. Every browser-read source answered with `Access-Control-Allow-Origin:
*` (§4).

| # | Source | Role | Authority / licence | URL | Fields used | Vintage / cadence | Empty / failure state | Trap |
|---|---|---|---|---|---|---|---|---|
| S1 | **Saudi districts** (`districts.geojson`) | **Fallback geography** (`--geography sna`): 3,732 district polygons. Used when S13's provenance is not confirmed (R-GDS) | Compiled from National Address data; repo MIT, **data CC0 1.0** (`LICENSE-DATA`) | `https://raw.githubusercontent.com/yasseralsamman/saudi-national-address/main/data/dist/districts.geojson` | `district_id` (11-digit SNA), `city_id`, `region_id`, `local_seq`, `name_ar`, `name_en`; Polygon / MultiPolygon | Repo pushed 2026-06-02; 24,556,021 B; the pack records the commit | Download fails → keep the last pack | T-1, T-2 |
| S2 | **Saudi cities and regions** (`cities.csv`, `regions.geojson`) | City names and centres; 13 region polygons | Same repo, CC0 1.0 | `…/data/dist/cities.csv` · `…/data/dist/regions.geojson` | `city_id`, `region_id`, `name_ar`, `name_en`, `center_lat`, `center_lon`; regions `code`, `population` (not used — S4 is the census) | As S1 | As S1 | — |
| S3 | **Kontur Population — Saudi Arabia, 400 m H3** | Modelled population per district | Kontur, **CC BY 4.0** (HDX `kontur-population-saudi-arabia`) | `https://geodata-eu-central-1-kontur-public.s3.amazonaws.com/kontur_datasets/kontur_population_SA_20231101.gpkg.gz` | layer `population`: `h3`, `population`, `geom` (EPSG:3857) | 2023-11-01; 16,777,824 B gz → 42.7 MB; 217,669 cells; Σ 36,957,819 | — (static) | T-4 |
| S4 | **Census 2022 population by region** (COD-PS) | The official total beside the model (national, region) | GASTAT via OCHA HDX, **CC BY-IGO** | `https://data.humdata.org/dataset/4f40ced2-b095-4489-bd1c-52e785ed6c2f/resource/e5e20775-057c-446b-aa4d-aab2dc5a79db/download/sau_admpop_adm1_2022.csv` | `ADM1_EN`, `ADM1_PCODE`, `T_TL` | Census 2022; 13 rows; Σ 32,175,224 | — | T-5 |
| S5 | **Overture Places, release 2026-11-18.0** | Mapped places per district (8 groups) | Overture Maps Foundation; licence **read at build from `sources[].license`** and printed | `s3://overturemaps-us-west-2/release/2026-11-18.0/theme=places/type=place/*` (anonymous; the build reads a Saudi bbox) | `id`, `names.primary`, `basic_category`, `taxonomy.primary`, `taxonomy.hierarchy`, `confidence`, `operating_status`, `brand.names.primary`, `addresses[1].country`, `geometry`, `bbox` | Monthly releases; latest per `https://stac.overturemaps.org/catalog.json` (`"latest":"2026-11-18.0"`) | Release unreachable → keep the last pack, and the chip says which release | T-3, T-6 |
| S6 | **Health facilities of Saudi Arabia (OSM, HOT export)** | **Fallback health layer** (`--health osm`); also the only source that splits hospital and clinic | OpenStreetMap contributors, **ODbL 1.0** | `https://production-raw-data-api.s3.amazonaws.com/ISO3/SAU/_layers/osm/health_facilities.parquet` | `id`, `name`, `name_en`, `name_ar`, `amenity`, `healthcare`, `operator_type`, `capacity_persons` (shown as is, never as beds), `geom` (OGC:CRS84) | `Last-Modified` 2026-10-14; 2,284 features | — | T-7 |
| S7 | **MOJ real-estate sales** (quarterly CSVs) | District median SAR/m², sale counts, match coverage | Ministry of Justice via the National Open Data Platform, **KSA Open Data License**; read from a public **mirror** (the portal did not answer from the probe host, T-9) | `https://raw.githubusercontent.com/civillizard/Saudi-Real-Estate-Data/main/moj/sales/MOJ-Sales-<YYYY>-Q<n>.csv` (some quarters `.csv.gz`) | `المنطقة` region · `المدينة` city · `المدينة / الحي` city/district · `الرقم المرجعي للصفقة` reference · `تاريخ الصفقة ميلادي` date · `تاريخ الصفقة هجري` Hijri date · `تصنيف العقار` class · `عدد العقارات` property count · `السعر` price (with thousands commas) · `المساحة` area m² | 2020-Q1 … **2026-Q1** in the mirror; Q4 2025 = 44,490 rows; Q1 2026 = 32,587 rows | A missing quarter → the window says which quarters are in it | T-8, T-9, T-10 |
| S8 | **REGA rental indicators by city** | City average rent per property type (context row) | REGA, KSA Open Data License; same mirror | `…/rega/Rental-indicators-for-Cities-in-Riyadh-region.csv` (one file per region) | `السنة` year · `الربع` quarter · `المنطقة` region · `المدينة` city · `نوع العقار` property type · `مجموع الصفقات` contracts · `المتوسط` average | Latest quarter in the mirror **2024-Q4**; Riyadh region file 4,486 rows | City not in file → *"no REGA city figure"* | T-8 |
| S9 | **Ookla open data — mobile performance tiles** (R-NC) | Crowd-sourced mobile speed per district | Ookla, **CC BY-NC-SA 4.0 (non-commercial)** | `s3://ookla-open-data/parquet/performance/type=mobile/year=2026/quarter=3/2026-07-01_performance_mobile_tiles.parquet` | `quadkey`, `tile_x`, `tile_y`, `avg_d_kbps`, `avg_u_kbps`, `avg_lat_ms`, `tests`, `devices` | Quarterly; latest 2026-Q3 | Flag off → the row is off and says why | T-11 |
| S10 | **NCM early-warning CAP feed** (live) | Warnings in force per district | National Center for Meteorology, **CC BY 4.0** (feed `<copyright>`) | `https://www.ncm.gov.sa/en/cap-alerts` (RSS index, redirected from `ncm.gov.sa`) → items `https://www.ncm.gov.sa/cap/en/alerts/<uuid>.xml` | RSS `item/{guid,title,link,description,pubDate}`; CAP 1.2 `identifier`, `sent`, `status`, `msgType`, `info/{event,urgency,severity,certainty,effective,expires,headline,senderName}`, `info/area/{areaDesc,polygon}` | Live; read every 5 minutes; 33 items at probe | Unreachable → last-good + reason; empty → *"no warning in force"* | T-12 |
| S11 | **Sentinel-2 RGB, Riyadh governorate (PMTiles)** | Optional imagery overlay | Tabaqat-hosted on Source Cooperative; Copernicus Sentinel data (July 2024) | `https://s3.us-west-2.amazonaws.com/us-west-2.opendata.source.coop/tabaqat/riyadh-sentinel-pmtiles/riyadh_governorate.pmtiles` | PMTiles v3 header: PNG tiles, z12–16, bounds 46.2657 24.2032 47.4298 25.4777 | Captured July 2024; file 2024-12-01 | Outside the bounds → the layer is listed as *"Riyadh only"* | T-13 |
| S12 | **USGS earthquakes** (live) | Quakes ≥ M2.5 in the last 30 days in the Saudi box | USGS, public domain | `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&minlatitude=16&maxlatitude=32.2&minlongitude=34.5&maxlongitude=55.7&starttime=<today−30d>&minmagnitude=2.5` | `features[].properties.{mag,place,time,url}`, geometry | Live; every 5 minutes | Empty → the designed state | — |
| S13 | **Districts — Strata GeoDataSource** (`ADMIN_Districts.parquet`; served as `Saudi/admin` layer 3) | **The primary geography**: 4,769 district polygons with area and the region › amana › governorate › municipality › city hierarchy | Tabaqat GeoDataSource store; **origin and licence to be recorded (R-GDS)** | `GeoDataSource/data_saudi/ADMIN_Districts.parquet` · Strata Server `…/rest/services/Saudi/admin/FeatureServer/3` | `district_id` (11-char string, region 3 digits), `districtcode`, `districtname_ar`, `districtname_en`, `region_id`, `amana_id`, `governorate_id`, `municipality_id`, `city_id`, `city`, `areakm`, `geometry` (EPSG:4326). City names via `STATS_PopulationAndServicesPerDistrict` `city_name_ar` / `city_name_en` (same 4,769 `district_id`s) | File dated 2026-06-05 (store copy date, not data vintage); 13,962,813 B | Missing → fall back to S1 and say so | T-15, T-16 |
| S14 | **Health centres — MOH directorates' list** (`HEALT_HealthcareCentersPOIs.parquet`; `Saudi/healt` layer 0) | Health centres per district; points on the card | GeoDataSource store; `description` names the issuing MOH health directorate; licence to be recorded (R-GDS) | `GeoDataSource/data_saudi/HEALT_HealthcareCentersPOIs.parquet` | `description`, `district_id`, `services_unified_id`, `servicename_ar`, `servicename_en`, `geometry` | 14,675 points; vintage unknown (file 2026-06-05) | Missing → S6 | T-15 |
| S15 | **Places — Foursquare** (`GENRL_FoursquarePOIs.parquet`; `Saudi/genrl` layer 0) | Second mapped-places source, shown beside S5, never summed | GeoDataSource store; schema is Foursquare's category hierarchy (Foursquare Open Source Places is Apache 2.0); **release and origin to be recorded (R-GDS)** | `GeoDataSource/data_saudi/GENRL_FoursquarePOIs.parquet` | `name`, `address`, `locality`, `region`, `postcode`, `main_type`, `subtype_level1`…`subtype_level4`, `region_id`, `geometry` | 543,865 points; release unknown | Missing → S5 only, and the card says so | T-15 |
| S16 | **Mobile cells — OpenCelliD** (`TLCOM_CellTowers.parquet`; `Saudi/tlcom` layer 0) | Mapped mobile cells per district (default connectivity) | OpenCelliD (columns are the OpenCelliD export schema), **CC BY-SA 4.0** | `GeoDataSource/data_saudi/TLCOM_CellTowers.parquet` | `radio`, `mcc` (420 on all rows), `net`, `area`, `cell`, `range`, `samples`, `created`, `updated` (epoch s), `lon`, `lat`, `geometry` | 14,521 cells; `updated` 2024-09-11 … 2026-03-11 | — | — |

**Not bound in this release (recorded, with the reason).**
- **GDELT-SA daily news** (Tabaqat on Source Cooperative): the bucket's last file is `2026_06_20.parquet`
  (171 files in 2026, none after 20 June, §4.9). A layer described as daily is five months stale, so it is not
  bound until its pipeline runs again.
- **OpenStreetMap Nominatim**: 0 results for an Arabic district query (§4.10). The local name index replaces it.
- **OpenCelliD**: keyed (API key), so not keyless.
- **National Open Data Platform direct** (`open.data.gov.sa`): no answer from the probe host (§4.7). The mirror
  is used and labelled; the operator may point the build at the portal (§5.2).
- **GeoDataSource `STATS_PopulationAndServicesPerDistrict.population_2022`**: sums to **385,767,339** over 4,769
  districts, about 12 × Census 2022 (32,175,224). Riyadh city alone sums to 14,466,969 (§4.12). The field is
  wrong, so it is **never shown**. Its service-count columns are not used either: the app counts S14 and S15
  itself, with a stated method.
- **GeoDataSource `FINAN_Banks`** (769 points): its names include a bank that merged out of existence in 2021,
  so the layer is stale. Banks come from S5/S15.
- **GeoDataSource `URBAN_BaladyInvestmentAssetsPOIs`**: the rows carry **personal data** (individual investors'
  names, e-mail addresses, mobile numbers and ID numbers). It is never read, shown or exported. Reported to the
  data owner as a separate matter.
- **GeoDataSource H3 grids** (`STATS_…H3Grid…`, 10,140 / 6,710 cells across the GCC): too coarse for a district
  (resolution 5).
- **Mining licences, flood or hazard zones, postcodes, zoning, utility networks**: no open source answered.
  Named in About under *"what the open record does not have"*.

**Licences on screen.** Map attribution lists: OpenCelliD (CC BY-SA 4.0) · Foursquare and S13/S14 as R-GDS
records them · OpenStreetMap contributors (ODbL) · Overture Maps Foundation ·
Kontur (CC BY 4.0) · MOJ / REGA (KSA Open Data License) · NCM (CC BY 4.0) · USGS · district data (CC0) ·
Copernicus Sentinel data (when the overlay is on) · Ookla (CC BY-NC-SA 4.0, when on) · basemap per the catalog.

---

## 4. Verify — commands and literal responses

Every block is literal output, probed **2026-11-19 11:41–12:26 UTC** from this machine with curl and
Python 3.12 + DuckDB 1.5.3 (spatial, httpfs). Arabic field names are reproduced from the decoded UTF-8 output.
Where a line was shortened for width, `…` marks the cut.

### 4.1 S1/S2 — districts, cities, regions

```
# 2026-11-19T11:41:47Z GET https://api.github.com/repos/yasseralsamman/saudi-national-address
{'full_name': 'yasseralsamman/saudi-national-address', 'license': {'key': 'mit', …}, 'pushed_at': '2026-06-02T11:29:55Z', 'default_branch': 'main', 'size': 33404}
data/dist/districts.geojson 24556021 · data/dist/regions.geojson 6834926 · data/dist/cities.csv 258462 · LICENSE-DATA 7048
# LICENSE-DATA, line 1-3:  Creative Commons Legal Code / CC0 1.0 Universal
# DATA_REFERENCE.md: regions.json — 13 records · cities.json — 4,581 records · districts.json — 3,732 records
#   district_id: 11-digit composite [P][RR][CCCCC][NNN] — prefix 1, region_id, city_id, per-city sequence

# 2026-11-19T11:41:58Z GET https://raw.githubusercontent.com/yasseralsamman/saudi-national-address/main/data/dist/districts.geojson
http=200 bytes=24556021 s=33.500880
Content-Type: text/plain; charset=utf-8
Access-Control-Allow-Origin: *

features 3732
props {'district_id': 10100003001, 'city_id': 3, 'region_id': 1, 'local_seq': 1, 'name_ar': 'حي العمل', 'name_en': 'Al Amal Dist.'} geom Polygon
geomtypes Counter({'Polygon': 3700, 'MultiPolygon': 32})
by region [(1, 711), (2, 491), (3, 261), (4, 374), (5, 732), (6, 299), (7, 128), (8, 99), (9, 127), (10, 202), (11, 91), (12, 23), (13, 194)]
[('Riyadh', 189), ('Jeddah', 170), ('Sabya', 134), ('At Taif', 118), ('Madinah', 118), ('Al Hafuf', 100), ('Unayzah', 90), ('Dammam', 87)]
distinct cities with districts 152
no name_en 0
cities.csv header: city_id,region_id,name_ar,name_en,center_lat,center_lon
```

### 4.2 S3 — Kontur population, Saudi Arabia

```
# 2026-11-19T11:48:31Z GET https://data.humdata.org/api/3/action/package_show?id=kontur-population-saudi-arabia
Saudi Arabia: Population Density for 400m H3 Hexagons | Creative Commons Attribution International (CC BY) | [2023-07-10T00:00:00 TO 2023-11-01T23:59:59] | 2023-10-31T16:31:15
    kontur_population_SA_20231101.gpkg Geopackage 16777824 https://geodata-eu-central-1-kontur-public.s3.amazonaws.com/kontur_datasets/kontur_population_SA_20231101.gpkg.gz

# 2026-11-19T11:48:40Z GET kontur SA 20231101
http=200 bytes=16777824 s=55.125328
Last-Modified: Tue, 31 Oct 2023 16:31:15 GMT
Content-Type: application/geopackage+sqlite3
gunzip → kontur_sa.gpkg 42725376 B
ST_Read_Meta: layer 'population', feature_count 217669, crs EPSG:3857 (WGS 84 / Pseudo-Mercator)
['fid:BIGINT', 'h3:VARCHAR', 'population:DOUBLE', "geom:GEOMETRY('EPSG:3857')"]
rows, sum pop (217669, 36957819.0)
sample [(1, '8853add715fffff', 1.0), (2, '8853add6edfffff', 17.0)]
geom sample ('POINT (4318039.952519657 2636826.1691946085)',)
```

### 4.3 S4 — Census 2022 by region (COD-PS)

```
# 2026-11-19T11:48:18Z GET …/sau_admpop_adm1_2022.csv
year,ISO3,ADM0_EN,ADM0_PCODE,ADM1_EN,ADM1_PCODE,F_TL,M_TL,T_TL,F_00_04,…
2022,SAU,Saudi Arabia,SA,`Asir,SA14,823254,1201031,2024285,…
2022,SAU,Saudi Arabia,SA,Al Bahah,SA11,144916,194258,339174,…
# 2026-11-19T12:02Z  adm1 rows 13 · Ar Riyad T_TL 8591748 · census 2022 (COD-PS adm1 sum) T_TL 32175224
# (the file starts with a UTF-8 BOM — the first header reads "﻿year"; trap T-5)
```

### 4.4 S5 — Overture Places, release 2026-11-18.0 (Riyadh box)

```
# 2026-11-19T11:45:03Z GET https://stac.overturemaps.org/catalog.json
… {"rel":"child","href":"https://stac.overturemaps.org/2026-11-18.0/catalog.json","type":"application/json","title":"2026-11-18.0 Overture Release","latest":true} … "latest":"2026-11-18.0"

#  2026-11-19T11:45:57Z DESCRIBE s3://overturemaps-us-west-2/release/2026-11-18.0/theme=places/type=place/*
['id', 'geometry', 'confidence', 'websites', 'emails', 'socials', 'phones', 'brand', 'addresses', 'names', 'sources', 'operating_status', 'basic_category', 'taxonomy', 'version', 'bbox', 'theme', 'type']
# (no 'categories' column in this release — a query naming categories.primary fails: Binder Error: Referenced table "categories" not found! — trap T-3)
riyadh bbox 46.45,24.4,47.0,25.1 rows (45490,) secs 105
countries [('SA', 45490)]
top cat [('coffee_shop', 2425), (None, 2083), ('restaurant', 1594), ('fast_food_restaurant', 1216), ('hospital', 968), ('hotel', 926), …, ('pharmacy', 651), ('grocery_store', 591), ('gas_station', 528), …]
top basic [('restaurant', 4972), ('coffee_shop', 2473), ('fashion_and_apparel_store', 2087), (None, 2083), ('casual_eatery', 1520), ('fast_food_restaurant', 1216), …, ('bank_or_credit_union', 672), ('pharmacy_and_drug_store', 651), ('gas_station', 528), …]
opstatus [(None, 44865), ('open', 545), ('temporarily_closed', 78), ('permanently_closed', 2)]
bank (330, 55, 0.78)          # taxonomy.primary='bank': count, with brand, mean confidence
atm (56, 2, 0.7)
pharmacy (651, 39, 0.77)
supermarket (0, 0, None)
grocery_store (591, 74, 0.64)
hospital (968, 14, 0.74)
fast_food_restaurant (1216, 599, 0.79)
coffee_shop (2425, 396, 0.8)
shopping_mall (302, 6, 0.65)
gas_station (528, 328, 0.77)
top banks brand [(None, 275), ('بنك الرياض', 54), ('National Bank of Kuwait', 1)]
top pharmacy brand [(None, 612), ('Boots Middle East', 10), ('صيدليات المتحدة', 10), ('whites_me', 9), ('صيدليات آدم', 4), ('صيدلية الدواء   AlDawaa Pharmacy', 2), ('Boots', 2), ('النهدي', 1)]
confidence dist [(0.0, 63), (0.1, 1189), (0.2, 3379), (0.3, 3672), (0.4, 2818), (0.5, 4148), (0.6, 5766), (0.7, 5503), (0.8, 10566), (0.9, 5164), (1.0, 3222)]
sample [(…, 'سفارة الجمهورية اليمنية', 'pharmacy', 'pharmacy_and_drug_store', ['shopping', 'specialty_store', 'pharmacy_and_drug_store', 'pharmacy'], None, 0.85, None, 'SA', 46.6272430419922, 24.6938152313232)]
# ↑ an embassy filed as a pharmacy at confidence 0.85 — the reason every places row says "mapped places"
```

### 4.5 S6 — HOT OSM health facilities

```
## 2026-11-19T11:48:15Z HOT health parquet
http=200 bytes=278651
Last-Modified: Wed, 14 Oct 2026 04:57:07 GMT
['id:VARCHAR', 'name:VARCHAR', 'name_en:VARCHAR', 'name_ar:VARCHAR', 'amenity:VARCHAR', 'building:VARCHAR', 'healthcare:VARCHAR', 'healthcare_speciality:VARCHAR', 'operator_type:VARCHAR', 'capacity_persons:VARCHAR', 'addr_full:VARCHAR', 'addr_city:VARCHAR', 'source:VARCHAR', 'adm0_pcode:VARCHAR', …, 'adm4_name:VARCHAR', 'name_latin:VARCHAR', 'bbox:STRUCT(xmin DOUBLE, ymin DOUBLE, xmax DOUBLE, ymax DOUBLE)', "geom:GEOMETRY('OGC:CRS84')"]
(2284,)
[('pharmacy', 805), ('hospital', 774), ('clinic', 415), (None, 161), ('doctors', 76), ('dentist', 53)]
# a column literally named "name:en" does not exist — it is name_en (Binder Error on "name:en")
# HDX package hotosm_sau_health_facilities | Open Database License (ODC-ODbL) | last_modified 2026-10-14T04:57:23
```

### 4.6 S10 / S12 — NCM CAP and USGS (live)

```
## 2026-11-19T11:49:52Z NCM CAP
https://ncm.gov.sa/en/cap-alerts http=200 bytes=13889 ctype=application/xml final=https://www.ncm.gov.sa/en/cap-alerts
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
<?xml version="1.0" encoding="UTF-8"?> <rss version="2.0"><channel><title>Early Warning System from National Center of Meteorology, Saudi Arabia</title>…<language>en</language><copyright>Copyright (c) 2026, NCM. Licensed under Creative Commons BY 4.0</cop…
items 33
channel children ['copyright', 'description', 'image', 'item', 'language', 'link', 'pubDate', 'title']
{'guid': '{927bcac9-4219-4391-b945-dd3938337c8b}', 'title': 'Light rain, Makkah', 'link': 'https://www.ncm.gov.sa/cap/en/alerts/927bcac9-4219-4391-b945-dd3938337c8b.xml', 'description': 'Light rain From: Thu, 19 Nov 2026 11:00:00 GMT To: Thu, 19 Nov 2026 17:00:00 GMT, Khulays', 'author': 'cr@ncm.gov.sa', 'pubDate': 'Thu, 19 Nov 2026 06:31:46 GMT'}

## 2026-11-19T11:50:48Z one CAP alert
http=200 bytes=9945 ctype=application/xml; charset=UTF-8
Access-Control-Allow-Origin: *
ns urn:oasis:names:tc:emergency:cap:1.2
{'identifier': '927bcac9-4219-4391-b945-dd3938337c8b', 'sender': 'cr@ncm.gov.sa', 'sent': '2026-11-19T09:31:46+03:00', 'status': 'Actual', 'msgType': 'Alert', 'scope': 'Public'}
{'category': 'Met', 'event': 'Light rain', 'urgency': 'Expected', 'severity': 'Moderate', 'certainty': 'Possible', 'effective': '2026-11-19T14:00:00+03:00', 'onset': '2026-11-19T14:00:00+03:00', 'expires': '2026-11-19T20:00:00+03:00', 'senderName': 'National Center for Meteorology', 'headline': 'Watch, Light rain'}
areaDesc Makkah region - Khulays : The entire governorate polygon pts 361 22.786026,39.938825 22.795220,39.919630 …
params []
# CAP polygon order is "lat,lon" pairs separated by spaces — swap to [lon,lat] (trap T-12)

## 2026-11-19T11:49:55Z USGS quakes KSA bbox 30d
http=200 bytes=8628
Access-Control-Allow-Origin: *
count 12 generated 1795088995000
4.1 23 km WSW of Eilat, Israel 1794389092651
4.3 63 km NE of Keren, Eritrea 1794186691600
# the Saudi box includes neighbours — the strip says "in the Saudi box", not "in Saudi Arabia"
```

### 4.7 S7/S8 — MOJ sales and REGA rents (mirror), and the portal

```
# 2026-11-19T11:43:10Z GET https://api.github.com/repos/civillizard/Saudi-Real-Estate-Data
{'full_name': 'civillizard/Saudi-Real-Estate-Data', 'license': {'key': 'other', …}, 'pushed_at': '2026-09-14T11:34:22Z', …}
moj/sales/MOJ-Sales-2020-Q1.csv 10473807 … MOJ-Sales-2020-Q4.csv.gz 1237170 · MOJ-Sales-2021-Q1.csv.gz 1376542 … MOJ-Sales-2025-Q4.csv 5945523 · MOJ-Sales-2026-Q1.csv 4353377
# LICENSE-DATA.md: "This data is published under the KSA Open Data License … administered by … SDAIA … NDMO"
# docs/MOJ-DATA.md: Publisher MOJ — Organization ID 35c63412-c4ae-4303-8fef-56cfd71303cf; download URL pattern
#   https://open.data.gov.sa/odp-public/{ORG_ID}/{DATASET_ID}/v{N}/{RESOURCE_NAME}.csv

# 2026-11-19T11:43:55Z GET https://raw.githubusercontent.com/civillizard/Saudi-Real-Estate-Data/main/moj/sales/MOJ-Sales-2025-Q4.csv
http=200 bytes=5945523 s=4.613238
Content-Type: application/octet-stream
Access-Control-Allow-Origin: *
sales25q4.csv enc utf-8-sig rows 44490
FIELDS ['المنطقة', 'المدينة', 'المدينة / الحي', 'الرقم المرجعي للصفقة', 'تاريخ الصفقة ميلادي', 'تاريخ الصفقة هجري', 'تصنيف العقار', 'عدد العقارات', 'السعر', 'المساحة']
ROW0 {'المنطقة': 'منطقة مكة المكرمه', 'المدينة': 'الطائف', 'المدينة / الحي': 'الطائف/ حي البوادي ', 'الرقم المرجعي للصفقة': '32389353', 'تاريخ الصفقة ميلادي': '2025/10/01', 'تاريخ الصفقة هجري': '1447/04/09', 'تصنيف العقار': 'سكني', 'عدد العقارات': '1', 'السعر': '100,000', 'المساحة': '619.70'}
classes Counter({'سكني': 40387, 'تجاري': 2677, 'زراعي': 1425, 'سكني تجاري': 1})
sales26q1.csv enc utf-8-sig rows 32587 (one fully empty row — 'empty 1' on every column)

## join of 2025-Q4 to S1 (normalised city + district name; §2.6)
sales 44490 matched 22980 51.7 % value matched 65.9 %
  city جده Jeddah 8069 matched 6757 83.7
  city الرياض Riyadh 4828 matched 4019 83.2
  city مكه المكرمه Makkah 3576 matched 606 16.9
  city المدينه المنوره Madinah 2338 matched 959 41.0
  city حائل Hail 1465 matched 430 29.4
  city الدمام Dammam 1374 matched 1229 89.4
  city حفر الباطن Hafar Al Batin 1230 matched 707 57.5
  city بريده Buraidah 1101 matched 620 56.3
  city تبوك Tabuk 1099 matched 690 62.8
  city الخبر Al Khobar 1086 matched 796 73.3
top misses [('مكة المكرمة/ القناديل', 1593), ('جده/أخرى', 406), ('حفر الباطن/ السلمانية', 392), ('الرياض/الصفاء', 380), ('حائل/أخرى', 294), ('بقعاء/أخرى', 214), ('جده/ خارج حدود الاحياء', 201), ('مكة المكرمة/أخرى', 198), ('الهفوف/أخرى', 189), ('خميس مشيط/ المنصورة', 189), ('الخرج/ الحنيه', 158), ('تبوك/ شمال الجامعة', 151)]

## trim counts, 2025-Q4
sales25q4.csv rows 44490 unparseable 0 area<20m2 68 SAR/m2<50 3728 SAR/m2>100000 3 multi-property deals 310
residential rows 40387 area<20 68 SAR/m2<50 2668 >100000 3

## REGA rents (mirror)
http=200 bytes=311080
rows 4486
['السنة ', 'الربع', 'المنطقة ', 'المدينة ', 'نوع العقار ', 'مجموع الصفقات', 'المتوسط']     # note the trailing spaces in four headers
latest quarters [('2024', '2'), ('2024', '3'), ('2024', '4')]
{'السنة ': '2024', 'الربع': '1', 'المنطقة ': 'الرياض', 'المدينة ': 'الرياض', 'نوع العقار ': 'شقة - سكني', 'مجموع الصفقات': '158213', 'المتوسط': '25238.00867'}

## 2026-11-19T11:59:41Z open.data.gov.sa MOJ org (official portal)
http=000 bytes=0 ctype=          # no answer from the probe host (connect failure) — trap T-9
```

### 4.8 The aha, counted — Riyadh city (S1 × S3 × S5 × S6 × S7)

```
# 2026-11-19T11:58:51Z Riyadh city aggregate test   (DuckDB spatial; ST_Contains; Kontur cell centres transformed EPSG:3857→4326 always_xy)
# (first pass, on the S1 fallback geography; §4.12 repeats it on S13, which is the geography §1.5 quotes)
riyadh districts (189, 2900.0)                                   # count, Σ spheroidal area km²
kontur pop in riyadh districts (179, 6874252.0)                  # districts with ≥1 cell centre inside, Σ population
places inside riyadh districts (45008, 649, 665, 587) of bbox rows (45490,)   # all, pharmacy, bank_or_credit_union, grocery_store
health facilities in riyadh districts (328, 131)                 # all, hospitals
riyadh residential sales Q4-2025+Q1-2026 6964 matched to a district 5824
districts with >=5 sales 117 of 189; city median of district medians SAR/m2 4013
top 8 districts by Kontur pop (name_en, name_ar, pop, pharmacies, banks, health facilities, median SAR/m2, n sales)
   ('Tuwaiq Dist.', 'حي طويق', 275112.0, 13, 5, 2, 2968.0, 123)
   ('Khashm Al An', 'خشم العان', 204098.0, 0, 1, 1, None, None)
   ('King Khalid International Airport', 'مطار الملك خالد', 143357.0, 6, 7, 2, None, None)
   ('Al Arid Dist.', 'حي العارض', 130313.0, 7, 1, 3, 6769.0, 56)
   ('Dhahrat Laban Dist.', 'حي ظهرة لبن', 129318.0, 20, 5, 6, None, None)
   ('Al Sulay Dist.', 'حي السلي', 121643.0, 3, 5, 1, 2581.0, 20)
   ('Al Rimal Dist.', 'حي الرمال', 110452.0, 7, 4, 1, 4523.0, 212)
   ('Al Aziziyah Dist.', 'حي العزيزية', 108720.0, 15, 12, 1, 2659.0, 107)
districts with >=50,000 people (Kontur) and <=2 mapped pharmacies: 14
   ('Khashm Al An', 'خشم العان', 204098.0, 0, 1, 1, None, None)
   ('Al Qairawan Dist.', 'حي القيروان', 86930.0, 1, 0, 1, 7191.0, 28)
   ('Al Haer Dist.', 'حي الحائر', 82900.0, 0, 0, 1, 625.0, 42)
   ('Al Manakh Dist.', 'حي المناخ', 76176.0, 1, 0, 0, 1800.0, 18)
   ('Al Mishael Dist.', 'حي المشاعل', 74737.0, 0, 1, 0, 1940.0, 18)
   ('Al Masani Dist.', 'حي المصانع', 72175.0, 1, 0, 0, None, None)
   ('Al Misfat Dist.', 'حي المصفاة', 71504.0, 1, 0, 0, 1000.0, 131)
   ('Al Faisaliyah Dist.', 'حي الفيصلية', 68472.0, 1, 0, 0, 1556.0, 12)
districts with no Kontur pop 10 ; no mapped places (18,)
# NOTE this probe used no confidence filter and no price trim; the build applies §2.6 (confidence ≥ 0.5, trims)
# and must re-measure every figure above before §1.5 is quoted. "Al Masani" (factories) and the airport district
# show why the large-district flag and the "modelled" label are required.
```

### 4.9 S11 — Sentinel-2 PMTiles; and the GDELT-SA staleness

```
## 2026-11-19T11:57:53Z range 0-126 https://data.source.coop/tabaqat/riyadh-sentinel-pmtiles/riyadh_governorate.pmtiles
http=404 bytes=264                     # the data.source.coop path does not serve this object — trap T-13
## 2026-11-19T11:58:06Z range 0-126 https://s3.us-west-2.amazonaws.com/us-west-2.opendata.source.coop/tabaqat/riyadh-sentinel-pmtiles/riyadh_governorate.pmtiles
http=206 bytes=127
Access-Control-Allow-Origin: *
Access-Control-Expose-Headers: Content-Type, Content-Length, Content-Range, Accept-Ranges, ETag, x-amz-checksum-crc32
Last-Modified: Sun, 01 Dec 2024 20:38:12 GMT
Content-Range: bytes 0-126/1103447750
version 3 addressed_tiles 71347 tile_entries 59221 tile_contents 58706
tile_type 2 (1=mvt,2=png,3=jpeg,4=webp,5=avif) minzoom 12 maxzoom 16
bounds W,S,E,N [46.2657399, 24.2032257, 47.4298019, 25.4776866]

## 2026-11-19T11:57:27Z list tabaqat/gdelt-sa/country=SA/year=2026/
n 171 truncated False
[('tabaqat/gdelt-sa/country=SA/year=2026/2026_06_17.parquet', '148765'), ('…2026_06_18.parquet', '209169'), ('…2026_06_19.parquet', '174543'), ('…2026_06_20.parquet', '84257')]
## 2026-11-19T11:57:03Z GDELT-SA yesterday  https://data.source.coop/tabaqat/gdelt-sa/country=SA/year=2026/2026_11_18.parquet
HTTP/1.1 404 Not Found
```

### 4.10 S9 — Ookla tiles; and Nominatim

```
# 2026-11-19T11:51:07Z Ookla listing  parquet/performance/type=mobile/year=2026/
['…/quarter=1/2026-01-01_performance_mobile_tiles.parquet', '…/quarter=2/2026-04-01_performance_mobile_tiles.parquet', '…/quarter=3/2026-07-01_performance_mobile_tiles.parquet']
# 2026-11-19T11:51:35Z first attempt: IO Error: Timeout was reached … (full-file scan; trap T-11)
# 2026-11-19T11:54:00Z s3://ookla-open-data/parquet/performance/type=mobile/year=2026/quarter=3/2026-07-01_performance_mobile_tiles.parquet   (http_timeout=600)
['quadkey:VARCHAR', 'tile:VARCHAR', 'tile_x:DOUBLE', 'tile_y:DOUBLE', 'avg_d_kbps:BIGINT', 'avg_u_kbps:BIGINT', 'avg_lat_ms:BIGINT', 'avg_lat_down_ms:DOUBLE', 'avg_lat_up_ms:DOUBLE', 'tests:BIGINT', 'devices:BIGINT', 'quarter:BIGINT', 'type:VARCHAR', 'year:BIGINT']
riyadh tiles (4924, 64261, 247.7, 29.5, 19.0) secs 166      # tiles, Σ tests, median down Mbps, median up Mbps, median latency ms
sample [('1230220320003233', 46.46940000000001, 25.0881, 102776, 12875, 18, 1, 1), …]

## 2026-11-19T11:58:18Z Nominatim  q=حي النرجس الرياض  countrycodes=sa
http=200
access-control-allow-origin: *
[]                                      # zero results — the app uses its own S1 name index (§2.4)
```

### 4.11 (reserved)

### 4.12 S13–S16 — the Strata GeoDataSource store, and Riyadh re-counted on it

```
# 2026-11-19T12:20:38Z H:/Shared drives/Strata/GeoDataSource/data_saudi   (DuckDB 1.5.3 spatial, local read)
# DATA_CATALOG.md: "146 layers across 25 services … served at http://localhost:8765/rest/services … All data is EPSG:4326 Parquet / GeoParquet"
#   Saudi folder: 20 services, 84 layers. The catalog and datapublishing_instruction.md carry no per-file source or licence.
===== ADMIN_Districts.parquet 13962813 B 2026-06-05
['objectid:BIGINT', 'district_id:VARCHAR', 'districtcode:VARCHAR', 'districtname_ar:VARCHAR', 'districtname_en:VARCHAR', 'region_id:VARCHAR', 'amana_id:VARCHAR', 'governorate_id:VARCHAR', 'municipality_id:VARCHAR', 'city_id:VARCHAR', 'city:VARCHAR', 'areakm:DOUBLE', "geometry:GEOMETRY('EPSG:4326')"]
rows (4769,)
row0 [(1, '00404001006', '006', 'القادسية', 'Al Qadisiyah', '004', '004001', '00404', '00400123', '00404001', 'البكيرية', 5.39342905)]
===== STATS_PopulationAndServicesPerDistrict.parquet 13879427 B 2026-06-05
[… 'district_id:VARCHAR', 'districtname_ar:VARCHAR', 'districtname_en:VARCHAR', 'culturalservices:BIGINT', …, 'healthcarecenters:BIGINT', …, 'population_2022:BIGINT', 'city_name_en:VARCHAR', 'city_name_ar:VARCHAR', "geometry:GEOMETRY('EPSG:4326')"]
rows (4769,)
===== HEALT_HealthcareCentersPOIs.parquet 907735 B 2026-06-05
['objectid:BIGINT', 'description:VARCHAR', 'district_id:VARCHAR', 'services_unified_id:VARCHAR', 'servicename_ar:VARCHAR', 'servicename_en:VARCHAR', "geometry:GEOMETRY('EPSG:4326')"]
rows (14675,)
row0 [(1, 'المديرية العامة للشؤون الصحية بمنطقة الرياض', '00103001028', None, 'مستشفى الدوادمي العام', 'Al- Dawadmi Hospital')]
===== TLCOM_CellTowers.parquet 680329 B 2026-06-05
['objectid:BIGINT', 'radio:VARCHAR', 'mcc:INTEGER', 'net:INTEGER', 'area:INTEGER', 'cell:BIGINT', 'unit:INTEGER', 'lon:DOUBLE', 'lat:DOUBLE', 'range:INTEGER', 'samples:INTEGER', 'changeable:BOOLEAN', 'created:INTEGER', 'updated:INTEGER', 'averagesignal:BOOLEAN', "geometry:GEOMETRY('EPSG:4326')"]
rows (14521,)
===== GENRL_FoursquarePOIs.parquet 24172181 B 2026-06-05
['objectid:BIGINT', 'name:VARCHAR', 'address:VARCHAR', 'locality:VARCHAR', 'region:VARCHAR', 'postcode:VARCHAR', 'main_type:VARCHAR', 'subtype_level1:VARCHAR', 'subtype_level2:VARCHAR', 'subtype_level3:VARCHAR', 'subtype_level4:VARCHAR', 'region_id:INTEGER', "geometry:GEOMETRY('EPSG:4326')"]
rows (543865,)
===== URBAN_BaladyInvestmentAssetsPOIs.parquet 396628 B 2026-06-05
[… 'pyfullname:VARCHAR', …, 'pyemail1:VARCHAR', …, 'investorid:VARCHAR', 'pymobilephone:VARCHAR', …]   # personal data — values not reproduced here
rows (3780,)

# 2026-11-19T12:24:51Z
pop_2022 sum, districts, null pop, zero pop (385767339, 4769, 0, 397)
top cities by districts [('Riyadh', 188, 14466969), ('Jeddah', 185, 10956180), ('Buraidah', 168, 8663833), ('Taif', 158, 7608035), ('Khamis Mushait', 120, 6853831), ('Madinah', 114, 4028581), ('Makkah', 101, 7160809), ('Najran', 90, 4377068)]
same ids as ADMIN_Districts (4769,)
health description top [('المديرية العامة للشؤون الصحية بمنطقة الرياض', 3975), ('مديرية الشؤون الصحية بمحافظة جدة', 1550), ('المديرية العامة للشؤون الصحية بالمنطقة الشرقية', 1175), …]
banks brand/name top [('بنك الرياض', 133), ('البنك الأهلي التجاري', 92), ('بنك البلاد', 50), ('البنك السعودي الفرنسي', 48), ('بنك الجزيرة', 36), ('البنك السعودي للاستثمار', 31), ('بنك سامبا', 29), ('بنك الإنماء', 23)]
foursquare main_type [('Dining and Drinking', 171464), ('Business and Professional Services', 85600), ('Retail', 69667), ('Community and Government', 64143), ('Landmarks and Outdoors', 63071), ('Travel and Transportation', 43163), ('Health and Medicine', 16516), ('Arts and Entertainment', 11455), ('Sports and Recreation', 10944), ('Event', 7842)]
foursquare pharmacy-like [('Pharmacy', None, 3699)]

# 2026-11-19T12:25:05Z
celltowers radio/net [('LTE', 1, 8184), ('LTE', 3, 2996), ('LTE', 4, 1348), ('GSM', 4, 1149), ('GSM', 1, 434), ('GSM', 3, 185), ('UMTS', 4, 121), ('UMTS', 3, 103), ('NR', 1, 1)] updated min/max epoch (1726048415, 1773187081, 14521)
#   1726048415 = 2024-09-11 · 1773187081 = 2026-03-11 · mcc=420 on all 14,521 rows
riyadh city rows (188, 14466969, 3369, 3118, 12761, 3499)    # districts, Σ population_2022 (wrong field), Σ healthcarecenters, Σ financialservices, Σ restaurants, Σ commercial
MOJ 2025-Q4 vs GeoDataSource districts: matched 25891 of 44490 58.2 %
   جده 8069 6620 82.0
   الرياض 4828 4548 94.2
   مكه المكرمه 3576 1183 33.1
   المدينه المنوره 2338 1013 43.3
   حائل 1465 598 40.8
   الدمام 1374 1067 77.7

# 2026-11-19T12:26:23Z Riyadh on GeoDataSource ADMIN_Districts
riyadh districts, sum areakm (188, 3924.0)
kontur pop inside (178, 6866185.0)
totals in riyadh districts: overture all(conf>=0.5), overture pharm, foursquare all, foursquare pharm, MOH health, cells (32494, 596, 170216, 1524, 3369, 1703)
riyadh residential sales Q4-2025+Q1-2026 6964 matched 6535 districts with >=5 trimmed sales 120 of 188 median of medians 3899
cols: name_en, name_ar, km2, pop(Kontur), pharm Overture(conf>=0.5), pharm Foursquare, MOH health, OpenCelliD cells, median SAR/m2 (trimmed), n
   ('Tuwaiq', 'طويق', 60.4, 275112.0, 11, 8, 83, 34, 2968.0, 123)
   ('Khashm Al An', 'خشم العان', 128.2, 204215.0, 0, 0, 5, 0, None, None)
   ('King Khalid International Airport', 'مطار الملك خالد الدولي', 234.1, 136666.0, 4, 14, 3, 2, 2450.0, 153)
   ('Al Arid', 'العارض', 67.2, 130313.0, 7, 14, 18, 10, 6769.0, 56)
   ('Dhahrat Laban', 'ظهرة لبن', 37.5, 126096.0, 19, 50, 74, 35, None, None)
   ('Al Sulay', 'السلي', 34.6, 121643.0, 3, 4, 32, 2, 2581.0, 20)
   ('Ar Rimal', 'الرمال', 171.8, 110852.0, 7, 5, 32, 6, 4523.0, 212)
   ('Al Aziziyah', 'العزيزية', 20.8, 108720.0, 15, 20, 95, 42, 2659.0, 107)
districts <=50 km2 with >=50,000 people and <=2 Foursquare pharmacies: 7
   ('New Industrial City', 'المدينة الصناعية الجديدة', 33.7, 98868.0, 3, 0, 6, 39, None, None)
   ('Al Manakh', 'المناخ', 18.2, 76176.0, 1, 0, 1, 19, 1800.0, 18)
   ('Al Mishael', 'المشاعل', 31.7, 74737.0, 0, 0, 3, 11, 1940.0, 18)
   ('Al Masani', 'المصانع', 19.1, 72175.0, 1, 2, 3, 54, None, None)
   ('Al Faisaliyah', 'الفيصلية', 9.6, 68472.0, 1, 0, 4, 10, 1556.0, 12)
   ('Al Hada', 'الهدا', 13.8, 65930.0, 0, 1, 3, 18, None, None)
   ('Industrial', 'الصناعية', 5.5, 58256.0, 0, 0, 0, 13, 4181.0, 12)
districts <=50 km2 with >=50,000 people: 36 ; of them Overture pharm<=2: 8 ; Foursquare pharm<=2: 7
  pick ('Al Arid', 'العارض', 67.2, 130313.0, 7, 14, 18, 10, 6769.0, 56)
  pick ('Tuwaiq', 'طويق', 60.4, 275112.0, 11, 8, 83, 34, 2968.0, 123)
  pick ('Al Malqa', 'الملقا', 21.9, 73621.0, 12, 38, 31, 17, 10354.0, 40)
# This run applies the §2.6 trims and the Overture confidence floor (0.5); places are the Overture Riyadh-box
# extract of §4.4 and the S15 rows inside 46.3–47.2 E, 24.3–25.2 N.
```

### 4.13 Traps

| # | Trap | What the build does |
|---|---|---|
| T-1 | S1 GeoJSON is served `text/plain` from raw GitHub (24.6 MB) | The build downloads it once; the browser never loads it raw (§5.2 simplifies and slices per city) |
| T-2 | 32 of 3,732 districts are MultiPolygon | Point-in-polygon and area handle both; the label goes on the largest part |
| T-3 | Overture renamed its category fields: this release has `basic_category` + `taxonomy` and **no `categories`** | Group on `basic_category` / `taxonomy.primary` only; the build asserts the columns exist and stops with a clear message if not |
| T-4 | Kontur cells are **EPSG:3857**; DuckDB needs `ST_Transform(…,'EPSG:3857','EPSG:4326', always_xy := true)` or lon/lat swap | Transform with `always_xy`; a test asserts a Riyadh cell lands inside the Riyadh box |
| T-5 | COD-PS CSV starts with a UTF-8 BOM (`﻿year`) | Read with `utf-8-sig` |
| T-6 | Overture places in Riyadh: 11,121 of 45,490 rows have confidence < 0.5; some are miscategorised (an embassy as a pharmacy, 0.85) | Confidence ≥ 0.5 filter, stated; "mapped places" label everywhere |
| T-7 | DuckDB refuses `ST_Contains` across CRSs: S6 is `OGC:CRS84`, S1 read as `EPSG:4326` (*"Cannot call function 'ST_Contains' with geometries of different coordinate reference systems"*) | `ST_SetCRS(geom,'EPSG:4326')` on S6 (same axis order in practice for lon/lat points) |
| T-8 | MOJ/REGA headers are Arabic, with a UTF-8 BOM; four REGA headers carry **trailing spaces**; prices carry thousands commas | Read `utf-8-sig`, `strip()` headers, remove commas before parsing |
| T-9 | The official portal `open.data.gov.sa` did not answer from the probe host (`http=000`); the mirror answered | Default to the mirror and label it *"MOJ open data (mirror of open.data.gov.sa)"*; the operator may set `MOJ_BASE` to the portal pattern (§5.2) |
| T-10 | MOJ district names differ from S1: Makkah 16.9 % matched, Riyadh 83.2 %, Dammam 89.4 %; "other" and "outside district limits" rows exist | Normalise (§2.6); print coverage per city (KSA-2); list the top unmatched names in About for that city; never force a fuzzy match silently |
| T-11 | The Ookla quarterly file is not spatially clustered: a box filter reads the whole file (166 s; the first attempt timed out) | `SET http_timeout=600`, retries; run once per quarter in the pack build, never in the browser |
| T-12 | CAP polygons are `"lat,lon"` pairs; the NCM index redirects `ncm.gov.sa` → `www.ncm.gov.sa` | Swap to `[lon, lat]`; fetch `https://www.ncm.gov.sa/…` directly (one request fewer) |
| T-13 | `data.source.coop/tabaqat/riyadh-sentinel-pmtiles/…` answers 404; the S3 path-style URL answers 206 with CORS | Use the S3 path-style URL (S11) |
| T-15 | The GeoDataSource store records no origin, licence or data vintage per file. Every file is dated 2026-06-05, which is the copy date, not the data date | The card chip says *"GeoDataSource · vintage not recorded"* until R-GDS fills it. The build refuses `--public` while any bound S13–S16 entry lacks a licence in `data_sources_ksa.md` |
| T-16 | Two district coding schemes: S13 `district_id` is an 11-character **string** with a 3-digit region (`00101001…`); S1 `district_id` is an 11-digit **number** with prefix `1` and a 2-digit region (`10100003001`). They do not cross-walk by arithmetic | One geography per build (`--geography gds\|sna`); never join S13 to S1 by id. Exports carry the scheme name in a `district_scheme` column |
| T-17 | S13 names carry no `حي` prefix (`القادسية`), while S1 and MOJ often do (`حي العمل`, `الطائف/ حي البوادي`) | The §2.6 normalisation strips the prefix on both sides before matching |
| T-18 | Shell heredocs on this Windows host dropped single backslashes in Python string literals (`'{G}\ADMIN…'` → a syntax error) | Build scripts use forward slashes in paths |
| T-14 | The same Source Cooperative account publishes stray tool folders beside datasets (`.aws/`, `.dotnet/`, `.conda/`, `.vscode/` paths in the listing) | **Never** reference or fetch anything outside the named dataset files. Reported to the data owner as a separate matter |

### 4.14 Build ledger — 2026-11-29 (the `/recipe` build in `app/`)

Re-probed while building; the full source ledger is in `app/README.md` ("Source ledger"). What changed since §4.6/§4.12:

| # | Finding | Effect on the build |
|---|---|---|
| T-19 | `population_2022` exists in `STATS_PopulationAndServicesPerDistrict` (confirmed by `DESCRIBE`) | Never read; absent from the catalog, pack, DOM and exports — asserted by all three suites |
| T-20 | `ST_SimplifyPreserveTopology(…, 0.0002)` collapsed a tiny district to an empty geometry | The pack falls back to the full ring when the simplified one is empty |
| T-21 | **S10 no longer sends `Access-Control-Allow-Origin`** (19 Nov: `*`; 29 Nov: absent, HTTP 200) | `server.mjs` relays two fixed NCM paths (GET, no redirects, 2 MB, 20 s, one retry); the app tries the relay, then direct, then keeps last-good. The live suite re-measures the posture each run |
| T-22 | S13 has one 3-character `district_id`: `006` (Dst 2C, Al Lith, 0.011 km²); the other 4,768 are 11 characters | Kept; the deep link and pin store accept it |
| — | Re-count on S13: Riyadh **188** districts, **6,866,185** modelled people; Foursquare pharmacies **1,524** vs Overture **596**; the rule matches **7** (3 industrial); sales matched **6,509 of 6,912**; Overture `latest` = **2026-11-18.0**; NCM **47** warnings in force at the run | Matches §1.5 and §4.12 |

**Additions — owner request, 2026-11-29** (regions and governorates with names, region data, schools, banks,
hotels, the population outlook; the NCM layer hidden by default). New sources, all on the GeoDataSource drive,
licence and vintage not recorded (R-GDS open):

| Id | Source | Count | Finding |
|---|---|---|---|
| S17 | `EDUCA_EducationalServicesPOIs` | 43,850 (28,647 inside districts) | 13,860 rows have no `district_id`: assigned by position |
| S18 | `FINAN_Banks` | 769 | **T-24: an incomplete register** — Al Rajhi listed 3 times; 8 of 13 regions list none. Shown as "branches listed" |
| S19 | `TURSM_HotelsLocationsPOIs` | 8,815 | hotels (فندق) and furnished units (وحدات سكنية مفروشة) counted apart as well |
| S20 · S21 | `ADMIN_Regions` · `ADMIN_Governorates` | 13 · 150 | **T-25:** `ST_Area_Spheroid` reads [lat, lon]; flipped, Riyadh Region = 378,113 km² |
| S22 | `STATS_PopulationAndBuildingStatisticsAcrossGCC` (H3) | 7,721 hexagons in the Kingdom | a projection, model not recorded; region level only (2025: 37.3 M → 2050: 47.3 M) |

Region figures count everything inside each region outline, not the sum of its districts (districts are urban only).

---

## 5. Build steps — the house vanilla pattern

### 5.0 Guided wizard — the answers that set the defaults

| Question | Options (default first) | Sets |
|---|---|---|
| Which city opens? | **Riyadh** · Jeddah · Dammam · Makkah · Madinah · All cities | `params.city`, home extent |
| Sales window | **last 2 published quarters** · last 4 · last 8 | `params.salesWindow` (the n ≥ 5 rule stays) |
| Places confidence floor | **0.5** · 0.3 · 0.7 | `params.minConfidence` (printed on the card) |
| Mobile speed layer (S9, non-commercial licence) | **off** · on (non-commercial deployment only) | `params.connectivity` (R-NC) |
| Riyadh imagery overlay (S11) | **listed, off** · on at load | `layers.imagery.visible` |
| Live feeds cadence | **5 min** · 15 min | `params.cadenceMs` |
| Theme on load | **People** · Places · Property · Health · Mobile cells | `params.theme` |
| Geography | **GeoDataSource districts (S13, 4,769)** · SNA districts (S1, 3,732, CC0) | `--geography gds\|sna`. Use `sna` for any public deployment while R-GDS is open |
| Health layer | **MOH directorates' list (S14)** · OpenStreetMap (S6) | `--health moh\|osm` |
| Places source for rules and shading | **Foursquare (S15)** · Overture (S5) | `params.placesSource`. Both always show on the card |
| Read point layers from | **pack files** · Strata Server FeatureServers (`Saudi/healt/0`, `Saudi/genrl/0`, `Saudi/tlcom/0`) | `params.serve` (§5.10) |

The wizard collects properties only. It never adds a source, never widens scope and never invents a figure.

### 5.1 Prerequisites and vendoring

- **Pack build (operator, once per refresh):** Python 3.12 with `duckdb` 1.5 (extensions `spatial`, `httpfs`).
  This is the only non-Node step, because the joins need a spatial engine. It writes only into `app/data/`.
- **App:** Node 20 (`node server.mjs`), MapLibre GL JS from its CDN, PMTiles JS from its CDN for S11 (pin exact
  versions in `index.html`), no bundler, no npm install.
- **Map controls:** `node strata/packages/map-controls/scripts/vendor.mjs app/map-controls` → `check-drift.mjs`
  prints **OK**.

### 5.2 The pack build (`build-pack.py`)

Steps, each logged with its time and counts into `app/data/pack-manifest.json`:

0. **Geography choice.** `--geography gds` (default) reads S13 from `GDS_ROOT/data_saudi/ADMIN_Districts.parquet`
   and joins city names from `STATS_PopulationAndServicesPerDistrict.parquet` (only `district_id`, `city_name_ar`,
   `city_name_en`; never `population_2022`). `--geography sna` runs step 1 instead. `GDS_ROOT` defaults to the
   shared-drive path in `data_sources_ksa.md`.
1. **S1/S2 (only with `--geography sna`).** Download districts, cities, regions; record the repo commit
   (`GET /repos/…/commits/main`).
   Normalise names into `name_norm` (§2.6).
2. **Simplify and slice.** `ST_SimplifyPreserveTopology(geom, 0.0002)` (about 20 m). Write
   `data/districts-<city_id>.geojson` per city (152 cities with districts) and `data/cities.json` (id, names,
   bbox, district count). Keep full-precision geometry only in the cache for the joins.
3. **S3.** Download and gunzip; transform cell centres (T-4); `ST_Contains` join →
   `pop_modelled`, `cells_inside`. Area → `area_km2` (`ST_Area_Spheroid`), `density`, `large` (> 50 km²).
4. **S4.** Region census totals → `data/regions.json` (modelled Σ beside census Σ).
5. **S5.** Read the latest release id from the STAC catalog. Query the Saudi box (34.5–55.7 E, 16.0–32.2 N) with
   `addresses[1].country = 'SA'`. Keep `id`, `names.primary`, `basic_category`, `taxonomy.primary`,
   `confidence`, `operating_status`, `brand.names.primary`, lon/lat. Record the distinct `sources[].license`
   values into the manifest (they are printed in About). Apply §2.6 groups and the confidence floor. Write
   per-district counts plus brand-coverage counts, and per-city point files `data/places-<city_id>.json`
   (compact arrays `[lon, lat, group, name, brand|null, confidence]`). A city over 25,000 points writes per-district
   chunks instead.
5b. **S15.** Read `GENRL_FoursquarePOIs.parquet`; write the distinct `main_type › subtype_level1` table into the
   manifest; apply the chosen group mapping (§2.6); per-district counts per group; per-city point files
   `data/fsq-<city_id>.json`.
5c. **S16.** Read `TLCOM_CellTowers.parquet`; per-district counts by `radio` and `net`; `max(updated)` into the
   manifest as the vintage.
5d. **S14 (default health).** Read `HEALT_HealthcareCentersPOIs.parquet`; per-district counts; per-city point files
   `data/health-<city_id>.json` carrying `servicename_ar`, `servicename_en` and `description` (the directorate).
6. **S6 (only with `--health osm`).** Download the parquet; `ST_SetCRS` (T-7); join → counts by `amenity`; per-city point files
   `data/health-<city_id>.json`.
7. **S7.** For each quarter in the window, download from `MOJ_BASE` (default: the mirror). Read `utf-8-sig`; strip
   headers; residential filter; trims; normalised join (§2.6). Write per district `price_median`, `sales_n`,
   `sales_window`, and per city `sales_total`, `sales_matched`, `top_unmatched[10]`. The raw CSVs stay in
   `cache/` unmodified (MOJ licence request).
8. **S8.** REGA city averages for the latest quarter per city and property type → `data/rents.json`.
9. **S9 (only if `connectivity` is on).** Read the quarter file (T-11); per-district tests-weighted mean down/up,
   Σ tests.
10. **Write** `data/districts-metrics.json` (one record per `district_id`: every figure, its source id, vintage,
    coverage and state) and the manifest (`builtAt`, every source URL, vintage, licence, counts).
11. **Self-check.** It fails the build if Σ Riyadh districts = 0, if any figure lacks a source or vintage, or if
    the column assertions of T-3 fail. It prints the §1.5 figures recomputed with the §2.6 rules.

### 5.3 Files

```
app/
  index.html               shell, theme tokens, the inline module
  ksa.mjs                  domain: popOf, placesOf, priceOf, healthOf, speedOf, warningsFor, match, classes — DOM-free, net.fetch injectable
  layers.mjs               ESRI Web Map JSON spec: districts choropleth, places, health, quakes, ncm-warnings, imagery
  server.mjs               zero-dependency static server, port 8240
  build-pack.py            §5.2 (operator step)
  data/                    generated by build-pack.py — never hand-edited
    pack-manifest.json · cities.json · regions.json · rents.json · districts-metrics.json
    districts-<city_id>.geojson · places-<city_id>.json · fsq-<city_id>.json · health-<city_id>.json
  map-controls/            vendored @strata/map-controls 1.0.4
  test-ksa.mjs             live suite (S10, S12, S11 header; arithmetic of §2.6 on fixtures)
  test-render.mjs          offline suite (DOM + MapLibre stub)
  drive.mjs                browser suite (headless Chrome over CDP), ports 8241–8242 for the harness
  README.md                the record
```

### 5.4 `ksa.mjs` — the domain

`popOf`, `placesOf`, `priceOf`, `healthOf` and `speedOf` read `districts-metrics.json`. They return
`{ value, state: "ok"|"too-few"|"no-data"|"off", source, vintage, coverage: {num, den}, basis }`.

`warningsFor(districtGeom, capItems, now)` intersects CAP polygons (swapped to lon/lat) with the district, drops
expired items and counts them.

`match(rule, records)` returns `{ matched[], notTested[], line }`, where `line` reprints the rule.

`classes(values, 5)` computes quantiles over non-null values only.

`readNcm(net)` fetches the RSS, then each item's CAP. It runs 6 at a time with an 8 s timeout and one retry, and
returns last-good on failure with `{ reason, fetchedAt }`. `readUsgs(net)` is the same pattern.

### 5.5 `layers.mjs` — the map spec

Genuine ESRI Web Map JSON for every layer:
- `districts` (feature collection from the city slice, a class-breaks renderer on the active theme's field,
  regenerated on theme change)
- `places`, `health` (feature collections from the point files, simple renderers)
- `ncm-warnings` (polygons, outline only)
- `quakes` (graduated rings)
- `imagery-riyadh` (a PMTiles raster source through the `pmtiles://` protocol, off by default)

Every layer carries `copyright` with its source and licence.

### 5.6 The rail, the dossier and the comparison

- **Rail:** city header (*"Riyadh · 188 districts · 6.87 M people ◇ modelled · pharmacies mapped: Foursquare 1,524
  · Overture 596"*), search, theme chips, rule
  builder, ranked list, 50 rows per page.
- **Dossier:** the card of §2.1. Each row has its chip `S<n> · <publisher> · <vintage>`, and a coverage line
  where KSA-2 applies.
- **Comparison:** rows = the card rows, columns = 2–4 pinned districts. A thin cell shows its state, never a
  number.

### 5.7 The exports

Every export opens with the KSA-5 line, then `exported_at`, `pack_built_at` and the city.

- **District CSV** (one or the pinned set): `district_id, name_en, name_ar, city, theme, figure, value, unit,
  state, basis, source, vintage, coverage_num, coverage_den`.
- **Comparison JSON:** `metadata {notOfRecord, sources[], licences[], rules[]}`, `districts[]`.
- **Rail CSV:** the current rule result, with the rule verbatim, matched and not-tested.
- **Share link:** deep link §2.5.

The licences are listed at the end of every CSV.

### 5.8 Local state

Pins, the comparison, the theme, the rule and the city are held in `localStorage` (try/catch, with an in-memory
fallback) and the URL. The tray says *"local — not shared"*.

### 5.9 Run

```
python -I build-pack.py --geography gds --health moh --city-default Riyadh --window 2 --min-confidence 0.5 --connectivity off
# public deployment while R-GDS is open:
python -I build-pack.py --geography sna --health osm --public ...
node server.mjs            # http://localhost:8240/?city=3&theme=people
```

### 5.10 Publishing the pack to Strata Server (optional, operator path)

S13–S16 are **already served** by Strata Server from the GeoDataSource store (`Saudi/admin/3`, `Saudi/healt/0`,
`Saudi/genrl/0`, `Saudi/tlcom/0`; default port 8765 per the store's catalog). With `params.serve` set, the app
reads those point layers live through `query?where=district_id='…'&outSR=4326&f=geojson` (S14, which carries
`district_id`) or an envelope query (S15, S16). This is the demo path that shows Strata Server feeding a Strata
app. Before it is shown, check that the layer advertises `Query`, the CORS answer and `maxRecordCount` (not probed
here: `GET http://localhost:8765/rest/services?f=json` answered `http=000` on 2026-11-19, so the server was not
running on this machine). The pack's district metrics can also be written as
**GeoParquet** (`--geoparquet`) and served
by Strata Server as FeatureServers, so ArcGIS Pro and other ArcGIS-REST clients read the same figures. The app
then reads `districts`, `places` and `health` from those FeatureServer URLs (`query?f=geojson&outSR=4326`)
instead of `data/`. The UI, rules and labels are unchanged. This is an operator deployment step, not required by
the signature loop.

## 6. Verify the app

**Offline suite (`test-render.mjs`).**
- Boots against the stub and loads the Riyadh slice.
- Asserts 188 districts on S13 (189 on the S1 fallback), the classes, and the hatched no-data class count.
- Asserts `population_2022` appears nowhere in the pack, the DOM or any export, and no
  `URBAN_BaladyInvestmentAssets` field is read.
- Asserts every card row has `source` and `vintage`, the KSA-5 footer, the forbidden strings absent, and the Esc
  order.
- Asserts the rule *people ≥ 50,000 and pharmacies ≤ 2* returns the build's recomputed count, and that its
  not-tested list is non-empty when a district lacks a figure.

**Live suite (`test-ksa.mjs`).**
- S10 index answers with CORS `*`; one CAP item parses as CAP 1.2 with a polygon; the lat/lon swap puts the
  polygon inside the Saudi box.
- S12 answers.
- S11 range `0-126` answers 206 with the PMTiles magic.
- The manifest's Overture release equals the STAC `latest`, or the freshness strip says it is behind.

**Browser suite (`drive.mjs`).**
- `runMapControlsConformance` per §2.4.
- First paint under 3 s on the Riyadh slice. Light/dark swap repaints the ramp and the basemap pair.
- Rail and dossier grips work by drag and keys. The cluster is never covered.
- Phone width 390 px: no horizontal scroll, the bottom sheet works.
- No request to OpenFreeMap or any host outside §3 and the basemap catalog appears in the network log.
- Contrast is re-measured in the canvas (≥ 4.5:1).

**Demo path (the three moments, in the browser).**
1. Load `?city=3&theme=people` → the freshness strip shows an NCM count and fetch time; the footer is visible.
2. Type the rule → the result line prints the rule and *"n of 188"*. Open the Al Mishael row (as in the
   probe) → the card shows people (modelled), places (mapped, with brand coverage), property (n sales, trims
   named) and health, each with a chip.
3. Pin Al Malqa and Tuwaiq → Compare → export the CSV → its line 1 is KSA-5 and every row has `source` and
   `vintage`.

**Sector checks.**
- KSA-1…KSA-7 each asserted.
- R-NC: with `connectivity` off, no request to the Ookla bucket appears and the row says why.
- R-LANG: both name fields render; no machine translation is called.

**As built:** record final counts here after the first build. Every §1.5 figure is re-measured with the §2.6
rules and the recipe is corrected.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (to merge):
- **Overture 2026 schema: `categories` replaced by `basic_category` + `taxonomy`.** Symptom: *Binder Error:
  Referenced table "categories" not found*. Fix: §4.4 columns.
- **DuckDB spatial: CRS mismatch `EPSG:4326` vs `OGC:CRS84` blocks `ST_Contains`.** Fix: `ST_SetCRS`.
- **Kontur GeoPackages are EPSG:3857.** Transform with `always_xy := true`.
- **Source Cooperative: some objects 404 on `data.source.coop` but serve on the S3 path-style URL with CORS.**
- **Arabic CSVs from Saudi open data:** a UTF-8 BOM, trailing spaces in headers, thousands commas in numbers.
- **Ookla open-data parquet is not spatially clustered;** a box filter scans the full file. Raise the HTTP
  timeout; do it offline.
- **Python `-I` ignores `PYTHONIOENCODING`;** on Windows, write Arabic output with `open(…, encoding='utf-8')`
  or `sys.stdout.reconfigure(encoding='utf-8')`.

Data-source entries for `.private/data_sources/data_sources_ksa.md` (S1–S12, with probe dates) are written
there.

## 8. Sources

- Strata GeoDataSource store (S13–S16): `GeoDataSource/data_saudi/`, published by Strata Server as `Saudi/*`
  (`DATA_CATALOG.md`, `datapublishing_instruction.md` in the store). Location in `data_sources_ksa.md`
- OpenCelliD (licence of the cell data): https://opencellid.org
- Foursquare Open Source Places: https://docs.foursquare.com/data-products/docs/access-fsq-os-places
- Districts, cities, regions (CC0): https://github.com/yasseralsamman/saudi-national-address
- Kontur Population, Saudi Arabia: https://data.humdata.org/dataset/kontur-population-saudi-arabia
- Census 2022 by region (COD-PS): https://data.humdata.org/dataset/cod-ps-sau
- Overture releases: https://stac.overturemaps.org/catalog.json · https://docs.overturemaps.org/guides/places
- Health facilities (HOT OSM export): https://data.humdata.org/dataset/hotosm_sau_health_facilities
- MOJ and REGA open data (mirror): https://github.com/civillizard/Saudi-Real-Estate-Data · portal
  https://open.data.gov.sa · MOJ open data https://moj.gov.sa/english/opendata/pages/reports.aspx
- REGA Real Estate Indicators Platform: https://rei.rega.gov.sa/en
- Ookla open data: https://github.com/teamookla/ookla-open-data
- NCM early warning (CAP): https://www.ncm.gov.sa/en/cap-alerts · WMO alerting authorities
  https://alertingauthority.wmo.int/rss.xml
- USGS earthquake API: https://earthquake.usgs.gov/fdsnws/event/1/
- Sentinel-2 Riyadh PMTiles: https://source.coop/tabaqat/riyadh-sentinel-pmtiles
- Benchmarks (search extracts, 2026-11-19): Esri Demographics Saudi Arabia
  https://doc.esri.com/en/arcgis-data/latest/esri-demographics/saudi-arabia.html · 2026 release notes
  https://www.esri.com/content/dam/esri_content_doc/dbl/int/asia/2026/sau-mbr-2026-release-notes.pdf · REGA FAQ
  https://rei.rega.gov.sa/en/frequently-questions/ · MOH interactive map
  https://www.moh.gov.sa/en/eservices/interactive-maps/pages/default.aspx
- Standards: CAP 1.2 (OASIS) · KSA Open Data License https://open.data.gov.sa/en/pages/policies/license
