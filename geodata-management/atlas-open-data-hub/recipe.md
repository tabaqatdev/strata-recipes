# Recipe — Open-Data Hub Portal ("California Geo Atlas") (Geodata Management)

> v2. §1 written at GD.17 (2026-11-17), after v1 was archived; §2–§8 written at GD.18 (2026-11-17, own re-probe 06:36–06:45 UTC). Binding inputs: the
> sector's positioning (boundaries, sector rules SR-1…SR-8, buyer brief), the allocation (purpose, rulings
> R5 California-only and R6, template, inline pack) and the GD.03/GD.04 probe of the California estate.
> Template `open-design` — "geo-atlas" (kept from v1); ports 8186–8188.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a body of published California datasets: what is there, what actually covers my area, and how do I
> use it right now — see any layer live, count what intersects a named place, read its licence and its API,
> and leave with a working `layers.json` and a DCAT-US record?**

The published line — *"Branded public catalogue: search, facets, dataset pages, downloads, API links"* — is
answered by the geo-atlas design: the rail and shelves are search and facets, the dossier is the dataset page,
downloads leave from the publisher's own endpoint, and the API link is a working playground. What v2 adds is
**honesty about the catalogue itself**: when it was crawled, which entries still answer, where each value
came from, and which licence travels with each dataset.

### 1.1 The decision it drives, and who makes it

- **The buyer's decision:** a **regulated publisher** (a California electric utility that must run a public
  data portal — integration-capacity and distribution-planning layers — under state orders) or a
  **consultancy that builds data portals for clients** decides whether to stand up a **map-first,
  ArcGIS-REST-native public catalogue beside their existing hub**, over their own services, branded as theirs.
  The buyer is the publisher's **data-portal lead** or the consultancy's **GIS practice lead**.
- **The visitor's decision** (the buyer's audience — a developer siting a project, an analyst, a consultant
  doing due diligence): **which dataset to use for my site**, decided in minutes from what actually covers it,
  its licence and a working query — not from a title and a zip.
- **Market:** US-California only. **The market is where the data is verifiable, not necessarily where the
  buyer is.** The demo catalogue is the public California estate (state servers, hosted organisations, the
  State Geoportal's DCAT-US feed) plus one private publisher's public DCAT-US feed as a federation example.
  English only.

### 1.2 How the market does this today — benchmarks read 2026-11-17

Pages read 2026-11-17 (a research pass over 54 URLs, 33 readable; the ckanext-spatial and Hub download pages
re-read by hand). Unreadable pages are listed and not cited as findings.

| Benchmark (page read) | What it does | What it lacks for this question |
|---|---|---|
| **ArcGIS Hub** — "Federate data" and "Data download settings" docs | Publishes a DCAT-US 1.1 feed at `<site>/api/feed/dcat-us/1.1.json`, schema customisable; "Hub uses the last edit date on a service to know when a service's data was updated"; "Hub will always serve cached files (if they exist)"; "Filtered downloads of `.csv` files are not supported" | Downloads are Hub's cached copies, not the publisher's live query; no public health ping or fetch time; the explore/preview page did not render for reading |
| **CKAN** — data viewer, DataStore docs | Geo viewer "renders various spatial formats like GeoJSON, WMS or shapefiles in an interactive map"; `datastore_search` API, "by default 100 rows" | Preview is per resource on its own page, not a shared canvas; the API covers only data loaded into CKAN |
| **ckanext-spatial** — spatial search docs | A map widget filters "by an area of interest"; the default backend "always indexes just the extent of the provided geometries"; it can sort by bounding-box closeness | Matches **extents, never features**: a dataset whose box covers the place counts as covering it |
| **data.gov** — catalogue page | "Draw and drag to set the area"; "Catalog Last Checked: November 11, 2026"; "Dataset Last Updated" | Area filter on metadata extents; no live layer preview; no composition |
| **Socrata / Tyler** — developer endpoints (the primer page answered 403) | Per-dataset SODA endpoint; "API Documentation" under Export | Tabular-first; nothing on map-first discovery, coverage or composition |
| **Opendatasoft (now Huwise)** — map visualisation ("Legacy") and Explore API docs | A map tab where a dataset has a geographic field; Explore API with `in_bbox` filters | Per-dataset tab; the API serves the platform's hosted copy, not the publisher's service |
| **GeoNetwork 4.2/4.4** — map viewer and discovery docs | Draw a polygon to filter (intersect / within); add a record's service to a map viewer; "Export a context to a local file" (OWS Context) | Extent matching; one record at a time onto the viewer; the take-away is OWS Context, not a web-map spec a GIS client opens |
| **GeoBlacklight** — home, README; **OGM Aardvark** metadata | "Searches through a map interface, keyword searches, and faceted browsing"; bounding box as `ENVELOPE(W,E,N,S)`; licence field for "URIs of known licenses"; modified date is the **metadata's**, not the resource's | Box search only; freshness is metadata age; docs pages 404; a university GeoBlacklight instance answered 403 (not read) |
| **Koordinates** — find-and-export, query API help | Map viewer, crop an export to a box or the view; "Licences … are set by the publisher, and are shown on each dataset's data sheet"; change history | Hosts the data; API needs a key; crop limits the export, it does not rank datasets |
| **Felt** — upload, refresh, share help | Adds files and ArcGIS services to a map; "Turn on Live to refresh … on a schedule"; on failure it "emails the person who added it"; public link sharing | An authoring tool, not a catalogue: no dataset search, no coverage; failures visible to the author only |
| **Overture Maps Explorer** — docs | Toggle layers, inspect features, download from Explorer; "pinned to a specific Overture release"; attribution guidance | One curated data family, not a multi-publisher catalogue |
| **Microsoft Planetary Computer** — Explorer doc source (the site did not render) | Search the catalogue and visualise results; a code snippet "recreates your exact search covering the map viewport" | STAC raster collections; licence display not described |
| **Source Cooperative** — home, docs | Files at standard URLs, "no custom portals, no proprietary APIs"; "Published on" dates | Files, not services; no preview, spatial search or licence display described |
| **data.world** — product page | Enterprise catalogue: search, enrichment, lineage | No geospatial preview, spatial search or API described |
| *A utility's public ICA portal* | One IOU page says it "is retiring the ICA map and the DIDF map" in favour of a newer portal (not opened); the other IOU's portal host failed DNS | Context only — the regulated publisher's own portals are in flux |

**What none of them does.** No product read **ranks datasets by how many of their features fall inside a
named place** — every spatial search read (data.gov, ckanext-spatial, GeoNetwork, GeoBlacklight) matches a
metadata bounding box. No product renders **the publisher's live service on hover in one shared map**;
previews are a per-dataset tab or the platform's own hosted copy. No product shows the public **a live health
ping with its fetch time** — freshness is a metadata date or a pinned release. No take-away pairs **a web-map
spec a GIS client opens with a DCAT-US 1.1 record of the chosen layers** (GeoNetwork exports OWS Context, Felt
a hosted link). The atlas does all four over services it does not host.

### 1.3 The standards it answers — read 2026-11-17

- **DCAT-US 1.1** (Project Open Data Metadata Schema v1.1, resources.data.gov): **catalog** — `conformsTo`
  and `dataset` required (`@context`, `@id`, `@type`, `describedBy` optional). **Dataset, required** — title,
  description, keyword, modified, publisher, contactPoint, identifier, accessLevel (bureauCode and programCode
  for federal agencies only — not applicable to a state or private publisher). **Required-if-applicable** —
  license, rights (when access is restricted or non-public), spatial (spatial data — every dataset here),
  temporal, distribution (when there is an access or download URL). **Distribution** — `downloadURL` "must be
  the direct download URL" and should carry `mediaType`; `accessURL` "should not be a direct download URL"
  (an API or landing page). → The atlas's DCAT export writes an ArcGIS REST endpoint as `accessURL` (never as
  `downloadURL`), carries a `downloadURL` only where the publisher's record gives one, and never fills a
  required field it did not read: a missing value is left out and listed in a `_gaps` note.
- **schema.org/Dataset** — `name`, `description`, `license`, `spatialCoverage`, `distribution`
  (DataDownload), `dateModified`, `creator`, `publisher`, `includedInDataCatalog`: the vocabulary of the
  dossier's optional JSON-LD block (the old design's per-dataset JSON-LD, kept as an export, not a claim of
  search-engine indexing).
- **OGC API – Records — Part 1: Core 1.0.0** (approved): named as the federation standard the atlas does not
  serve in this release (a static app has no records endpoint); DCAT-US is the federation shape it exports.
- **California open data** — the state's open-data handbook: "open data, public data accessible by anyone
  that can be freely shared"; the licence publishers list is "generally Public Domain". The atlas still shows
  each dataset's licence **as stated** — the probe found CC-BY URLs, HTML disclaimers and blanks in the same
  feed — never the handbook's default.
- **ArcGIS REST** (the wire): `query?returnCountOnly=true` with an envelope geometry (coverage), `f=geojson`
  with `outSR=4326` (preview; field names lowercased), MapServer `export` (image preview), layer `f=json`
  (fields, extent, `objectIdField`, `copyrightText`), portal item JSON (`licenseInfo`, `accessInformation`).
- **ESRI Web Map JSON** — the `layers.json` exit artifact (`operationalLayers`, `baseMap`, attribution in
  each layer's copyright).

### 1.4 Honest scope — and the write rule

- **Discovery copy — the publisher's service is the record** (SR-2). The atlas is not the publisher's
  catalogue of record, not its DCAT-US `data.json` of record, not a data.gov harvest of record, not a licence
  determination and not a regulatory filing. It says so on every screen and in every export.
- **Read-only, no write path.** Pins, the drawn or named area, shelf and search state live in the browser
  ("local — not shared") or in the share link; they leave only as exports — a `layers.json`, a DCAT-US 1.1
  record for the shown catalogue, a share link. Publishing a dataset to a server is an operator action outside
  the app.
- **Downloads and API links point at the publisher** (SR-6). The app never re-hosts a dataset; a download is
  the publisher's own query URL, so whatever the publisher caps, the user sees capped — with the cap named.
- **Licence as stated, or "licence not stated"** — never assumed open (SR-6). The feed's licence text travels
  into every export.
- **Every value says where it came from** (SR-3): *read* (from the service or a feed), *authored* (a DCAT or
  CKAN record) or *inferred* (a shelf from keyword classification of service names, a title prettified from a
  service name). v1 showed inferred shelves and titles as if authored.
- **Crawl date on the catalogue, fetch time on every live read, unreachable is a state** (SR-1). A catalogue
  entry that no longer answers is shown as *unreachable as of hh:mm* with its reason, never silently dropped
  and never counted as "no features here".
- **A public export never carries an internal endpoint** (SR-7): a customer catalogue may flag endpoints
  internal; the public `data.json` withholds them and says "+N withheld".
- **Coverage is counted, not guessed — and the cap is printed.** Coverage search is a feature-level
  `returnCountOnly` intersect per dataset; when the candidate list exceeds the run cap, the rail says
  "checked N of M — capped, not complete".
- **Distance is never claimed.** Coverage is "features intersecting this area", not proximity.
- **Not built:** scores, owner or stale columns, a completeness legend (the sibling apps own them); Arabic or
  right-to-left chrome (English only — the v1 EN/AR switch is an out-of-scope finding, not carried forward);
  the Maryland, District of Columbia and Virginia catalogues (archived with v1).

### 1.5 The new number — the demo story's "aha"

What no benchmark gives in one step: **for a named place, how many features of each dataset are actually
inside it — counted live against the publisher's own service, with the bounding-box guess kept apart from
the real count.**

From the GD.03/GD.04 probe of the California estate:

> **"The State Geoportal's DCAT-US feed lists 4,020 datasets; 1,097 of the 2,338 that expose a
> FeatureServer have a bounding box covering Paradise (Butte County). Counted feature by feature, about three
> in four of them actually have data there (45 of a random 60) — the other quarter only *looked* relevant."**

And for the federation example: **34 of 47** datasets in a California utility's public DCAT-US feed have a
bounding box covering Lancaster; the counts there are real (8 substations, 7,530 integration-capacity circuit
segments, 1 service-territory polygon intersect its box) — but **28 of the 47** distributions point at a host
that does not resolve from here, so the atlas shows them as *unreachable as of hh:mm*, not as empty.

The honesty number the old app hid: **913 of the 2,339 entries in v1's July catalogue (39 %) no longer
answered in November** (deleted or secured). v1 presented a four-month-old crawl as the catalogue; v2 shows
the crawl date on the catalogue and a reach state on every entry.

The exact per-place figures are re-measured in §4 at GD.18 and by the build; none is quoted before it is read.

**The demo's three moments:** **orient** (the full-bleed map with the rail; hover a card and the real layer
draws; crawl chip and "Discovery copy" line visible) → **aha** (type "Paradise" — the rail re-ranks by real
feature counts, bbox-only candidates set apart, cap stated) → **export** (pin three layers; leave with a
`layers.json` that carries each publisher's attribution, and a DCAT-US record of the shown catalogue).

### 1.6 What v1 got right, what it got wrong, what changes — the salvage read

Read 2026-11-17 from the archived v1 app (`index.html`, 698 lines), its recipe, the old project's design
proposal and crawler, and the deployed website copy (identical `index.html` length; catalogues regenerated
separately in each copy).

**Right — kept:**
- **The inversion:** a map that has a search box, not a search box that occasionally shows a map. The
  full-bleed canvas, the floating rail, the bottom tray and the dossier drawer.
- **Hover-to-preview** with a short debounce (220 ms) and removal on hover-out unless pinned; a MapServer-only
  service previews as an exported image with a badge.
- **Pin → tray → leave with a map:** a genuine Web Map JSON `layers.json` (vector basemap as
  `VectorTileLayer` + `styleUrl`, raster as `WebTiledLayer` + `templateUrl`) and a share link that restores
  the pinned set and view.
- **Coverage search** as a bounded fan-out (8 workers, 9 s timeout per request) with a run cap.
- **The dossier:** live count, fields, geometry, a timed health ping, an API playground with a copyable
  `fetch()` call.
- **The `?catalog=` folder contract** — a catalogue is one folder; the app re-brands from its `params`.
- **Map controls already vendored** (1.0.4) with redraw of previews and the area after a basemap change, and
  Esc closing the dossier.

**Wrong — fixed in v2:**
1. **Authored basemap was OpenFreeMap** (deny-listed) plus retired ids; v2 uses the catalog `vt-gray` pair,
   theme-following, full gallery.
2. **A four-month-old crawl shown as the catalogue** — crawl date only on the Developer page; 39 % of entries
   gone by November. v2: crawl chip on the catalogue, regenerated catalogue, reach state per entry.
3. **Unreachable counted as "no coverage"** — coverage errors were swallowed (`catch {}`), so a dead service
   looked like an empty one. v2: reach is a state in the coverage result.
4. **Silent truncation in downloads** — GeoJSON/CSV were built from the 1,200-feature preview cache and saved
   as the dataset. v2: downloads are the publisher's own query URL with the cap named.
5. **No licence anywhere, and no attribution in `layers.json`** — v2 shows the licence as stated (or "not
   stated") and carries attribution into every export.
6. **The DCAT-US export invented values** — `description` was the title plus agency, `keyword` the inferred
   shelf, `accessLevel` assumed; required fields (`modified`, `contactPoint`) missing. v2 writes only what was
   read or authored, marks the rest, and names the gaps.
7. **Inferred shown as authored** — keyword shelves and prettified service names ("cdfadmin23 1") with no
   origin. v2 marks them inferred.
8. **Layer 0 assumed** for preview, count and dossier on every service. v2 resolves the dataset's own layer.
9. **"Open as app" was a stub** (it hid the rail and said "Production: opens a full app"). v2 opens the
   composed `layers.json` for real, or the button does not ship.
10. **Internal commercial tags on public cards** (priority badges from other sectors' solution maps). Dropped.
11. **Python server, no tests.** v2: `server.mjs` on the house pattern, three suites.
12. **Four state catalogues** (ca · dc · md · va) — California only, English only (archived, not carried forward).
    The old recipe and the archive note also name an EN/AR switch; the v1 code has none (no Arabic, no RTL —
    checked at GD.21/GD.22).

**Changes for the private buyer:** the user is the publisher's portal lead or the consultancy's practice lead
(the public visitor second); the catalogue is the regenerated California estate plus the State Geoportal
DCAT-US feed, with a private publisher's public DCAT-US feed as the federation example — the publisher sees
its own data in the atlas.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**Enterprise Layer Registry** (this sector's first app) looks *inward*: an owner governing a whole estate as
one big table, one row per service, with reach-state counts, the last data edit against a stated cadence,
near-duplicate groups, owner and steward notes. This atlas looks *outward*: a visitor discovering and using
datasets. So the atlas has **no table of services, no owner, stale, cadence or duplicate column, and no
reach-state tallies**; reach appears here only as a per-dataset badge (and in the coverage result), never as
a count of the estate. Its unit is the **dataset card**, not the service row.

**Metadata & Alias Governance** (this sector's second app) is the producer's pre-release check: one layer's
record element by element against a named profile, five states, draft fixes, a pager. This atlas **consumes**
finished records: it shows a dataset's metadata as published, with its origin, and **never scores it, never
shows a five-state legend, never drafts a fix and never pages through a set**. A missing licence is simply
"licence not stated". The two share the DCAT-US field names — a shared vocabulary, not an overlap.

**Disaster Data Exchange** (emergency management) is an event-scoped exchange: who shares which datasets with
whom, at which tier, for one incident, with lifecycle pages and a grant matrix. This atlas is a **standing,
general, public** catalogue: no event, no tiers, no grants, no request queue.

**Public Information Map** (local government, not yet rebuilt) is a city's curated themed map of its own
layers. This atlas is a catalogue of **datasets** — one card per dataset, a dossier, an API, coverage counts —
not a curated theme map. To be re-checked when that app is designed.

**Verdict:** the rebuild holds; nothing invalidates it. Re-implement the geo-atlas on the current standard,
California only, English only, with the SR-1/3/6/7 additions and the twelve v1 faults fixed (§1.6). One
reshape inside the allocation for GD.18: the catalogue becomes **two `?catalog=` folders** — the California
state estate (the State Geoportal's DCAT-US records, authored, plus services crawled from the state roots
that no feed describes, inferred) and a private publisher's public DCAT-US feed as the federation example —
and coverage search **separates bbox candidates from feature-level counts**. No fallback, no drop.

## 2. UI design spec

`Template: open-design` — **"geo-atlas"** (kept from v1, re-implemented). Family: **full-bleed map + floating
rail**. **The map is the page.** A translucent **catalogue rail** floats on the left (search, shelves, the
"in view" line, the place box, dataset cards); hovering a card draws **that real layer, live from its
publisher**, on the map; ⊕ pins it into the **workbench tray** docked at the bottom; ℹ opens the **dossier**,
which slides over the rail. Naming a place or drawing an area **re-ranks the rail by how many features of each
dataset are actually inside it**, with the box-only guesses, the tables and the unreachable set apart and the
cap printed. Nothing is scored, nothing is owned, nothing is written. Light theme by default (a public
catalogue; §6 screenshots check dark).

**The signature loop.** *hover → see it live → pin → leave with a working map.* The aha loop: *name a place →
real counts re-rank the rail → open the top dataset's dossier → pin.*

**The three demo moments this must make possible.**
1. *Orient.* The atlas opens on the **California** catalogue (`?catalog=ca`): full-bleed `vt-gray` map, the
   rail line *"<N> datasets · 2 sources · crawled <date>"* with the crawl chip, the footer **"Discovery copy —
   the publisher's service is the record."** Hovering *California Land Ownership* draws its polygons live;
   the legend says *"preview: first 1,500 of N"* when capped.
2. *The aha.* The presenter types **Paradise** in the place box: the map frames the town's bounding box
   (OpenStreetMap Nominatim, credited), the rail re-ranks and prints the coverage line of §2.6 — features
   here · none here though the box covers it · tables not counted · not counted (unreachable) · checked n of
   m. §4.4 holds the literal Paradise figures; the build re-measures them. Switching to the federation
   catalogue (`?catalog=ca-utility`) and naming **Lancaster** shows the integration-capacity circuit segments
   with thousands of features here, and the distributions on the host that does not resolve as
   **⊘ unreachable as of hh:mm — host not found** (or *connect timeout*: in a browser a DNS lookup can hang past
   the 9 s deadline — the card names the reason the read saw), never as zero.
3. *The export.* Pin three datasets → tray → **Export ▾**: *layers.json* (each operational layer carries its
   publisher's attribution and licence note) · *DCAT-US 1.1 record of the pinned set* · *DCAT-US 1.1 of the
   shown catalogue* · *coverage CSV* · *share link*. Every file opens with the "Discovery copy" line, the
   catalogue, its crawl date and the export time.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. It reads what servers, portals and catalogues
> publish about their layers and shows where each value was read from and when; it never edits a layer, a
> metadata record, an alias, a licence, a sharing level or a feed, and it never publishes. Everything the
> user builds in it — a shelf of pinned layers, a drawn area, a named place, a search — lives in the browser,
> is labelled "local — not shared", and leaves only as an export or a share link the user chooses to send.
> An organisation's internal layer list, service addresses and owner names are never sent to any third-party
> service. Every metadata value says whether it was read, authored or inferred; a value that is missing or
> unreadable is shown as exactly that. Every catalogue shows its crawl date and every live read its fetch
> time; an unreachable dataset is a state, never a row of zeros. Licences and attribution are shown as the
> publisher states them, or "not stated". Downloads and API links point at the publisher. Every map carries
> the standard map controls — the fixed top-right cluster and the full keyless basemap gallery — untouched.
> California data, English only.

**General rules restated.** **No shared write path and no write-back at all** — the sector's apps are all
read-only; publishing a dataset to a server is an operator action outside the app. **Never the authority** —
the SR-2 line on every screen and export. **Seeded state** — none: every card is a real published dataset;
nothing is generated. **Vintage on every figure** — the catalogue's crawl date on the rail, the fetch time on
every dossier, coverage run and preview, the dataset's own `modified` as read. **"No data here" is a designed
state** (§2.6). **Distance** — none is computed; coverage is *features intersecting this area*. **Never
truncate silently** — the rail says *"showing 200 of 6,012 — narrow, or show 200 more"*; a preview says
*"first 1,500 of N"*; a capped coverage run says *"checked 400 of 1,199 — capped, not complete · Continue"*.
**Keyless only** — a secured dataset is *forbidden (token required)*, never fetched with a demo key and never
substituted. **English only.**

**The sector rules, as this app binds them** (SR-1, SR-2, SR-3, SR-6, SR-7, SR-8 bind; SR-4 five states and
SR-5 profiles belong to the sibling apps and are deliberately absent — no score is shown here).

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Crawl time, fetch time, last-good, unreachable is a state** | Each catalogue source carries `crawledAt` (its build read); every live read (preview, count, dossier, coverage) carries `fetchedAt`. Reach is classified **status before body** (§2.6). A failed dossier re-read keeps the last-good profile with *"unreachable as of hh:mm — <reason>"*. A failed coverage request is **not counted** — listed by reason, never 0 | Crawl chip on the rail (warning tone after 7 days); ⊘ badge on a card whose last read failed; fetch line in the dossier; *not counted* term in every coverage line | `crawled_at` in the header; `fetched_at`, `reach`, `reach_reason` per coverage row |
| **SR-2 Not of record** | *"Discovery copy — the publisher's service is the record."* | Persistent footer in the tray bar, never dismissible; About | Line 1 of every CSV; JSON `metadata.notOfRecord`; `layers.json` `strata:notes.notOfRecord` |
| **SR-3 Provenance — read · authored · inferred** | `authored`: a value from a DCAT-US record (title, description, keyword, licence, publisher, modified, spatial). `read`: from the service (`f=json` type, geometry, fields, extent, `objectIdField`, `copyrightText`, counts). `inferred`: a **shelf** (keyword classification), a **title** prettified from a service name (crawled services no feed describes), a **layer index** the app resolved (§2.6). Inferred is never shown as authored | Origin glyph beside the title and shelf on every card and beside every dossier value (● read · ✎ authored · ◇ inferred); the shelf chips row says *"shelves ◇ inferred from keywords"* | DCAT export: `_origin` map per dataset; values only from ● / ✎ — ◇ values never fill a DCAT field |
| **SR-6 Licence and attribution travel; the publisher stays the source** (core) | Licence = the DCAT `license` as stated (a URL, or text with HTML stripped, raw kept); a crawled service with no record → **"licence not stated"**. Attribution = the layer's `copyrightText`, else the record's `publisher.name` (✎, labelled *"publisher (feed)"*), never the host name. Downloads = the publisher's own distribution URLs as listed in its feed, else the service's own `query` URL with its `maxRecordCount` named. The app re-hosts nothing and stores no features | Licence mark on the card (`CC-BY`, `licence text`, `not stated`); licence + attribution rows in the dossier; *"Downloads come from the publisher"* | `layers.json`: each operational layer's attribution + licence in its copyright note; DCAT: `license` only when stated, else named in `_gaps` |
| **SR-7 Internal endpoints never leave in a public export** | A customer catalogue may mark an endpoint `internal: true`; the public DCAT export and the share link **withhold** such rows and print *"+N internal rows withheld"*. Typed place names go to the geocoder; **catalogue rows never do**. No analytics, no external fonts, no AI | *"local — not shared"* on the tray and the drawn area; an *internal* badge on such cards | *"+N withheld"* in the export header |
| **SR-8 Standards spoken** | DCAT-US 1.1 (federation read + export) · schema.org/Dataset (dossier JSON-LD) · ArcGIS REST (the wire) · ESRI Web Map JSON (`layers.json`) · OGC API – Records (named, not served) · California open-data handbook (context) | About lists them with the date read | JSON `metadata.standards` |

**Sibling devices this app must not carry.** The sector's registry app is an owner's **big table** of
services with reach-state counts, last edit against a cadence, near-duplicate groups and owners: **none
appears here** — no table of services, no "stale", no cadence, no duplicate grouping, no owner column, no
reach tallies of the estate. The sector's metadata app scores records against a named profile with five
states and drafts fixes in a pager: **none appears here** — no score, no completeness, no five-state legend,
no draft, no pager. An emergency-management exchange has event lifecycles, sharing tiers and grant matrices:
**none here**. No KPI strip; the "in view" and coverage figures are sentences with their denominators.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** One header row. Below it the **map fills the page**. The **rail** floats over the
map's left edge (opens at 360 px, 300–520 px, resizable by its right-edge grip — drag or arrow keys), 12 px
in from the top and above the tray. The **tray** docks at the bottom across the map (a 44 px bar when empty,
120 px with pins). The **dossier** slides over the rail (same width, same grip). The standard cluster sits
**top-right inside the map**, untouched; the opt-in tool group (draw) under it; the scale bar bottom-left
above the tray. The not-of-record line sits at the tray bar's right end and is never hidden.

```
┌ HEADER: California Geo Atlas · catalogue [California ▾] · [Export ▾] · ◐ · About ─────────────────────────────────┐
├───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│┌ RAIL (floating, 94 % panel, 360 px) ───────┐                                         ┌ + − ⌂ │ ☰ ▦ ◧ ⛶ ┐       │
││ crawled 2026-11-17 · 2 sources · 6,012 ds  │                                          └ ✎ draw ┘              │
││ [ search datasets…              ]          │           FULL-BLEED MAP (vt-gray)                               │
││ What covers… [ a California place ] [Go]   │   hover a card → the real layer draws live                       │
││   or ✎ draw an area, then [Count here]     │   pinned layers stay; the area outline                           │
││ shelves ◇: Water & Flood 389 · Wildlife…   │                                                                   │
││ in view: 1,214 of 6,012 (by extent)        │                                                                   │
││ ── Paradise · 08:41: 500 have features ·   │                                                                   │
││    380 none though the box covers it ·     │                                                                   │
││    31 tables not counted · 3 not counted · │                                                                   │
││    checked 400 of 1,199 — capped [Continue]│                                                                   │
││ ▸ California Land Ownership  20 here  CC-BY│                                                                   │
││   ✎ CAL FIRE · polygon · ● ok   [⊕] [ℹ]    │                                                                   │
││ showing 200 of 1,199 · [show 200 more]     │                                              scale ▭ 0 — 5 mi     │
│└────────────────────────────────────────────┘                                                                   │
├ TRAY: pinned 3 · [Land Ownership ×] [Fire Perimeters ×] [ICA segments ×] · Share · Export ▾ ────────────────────┤
│ local — not shared                                Discovery copy — the publisher's service is the record.       │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
  DOSSIER (slides over the rail): title ✎ · publisher ✎ · licence ✎ "CC-BY 4.0" / "licence not stated" ·
  fetched 08:41:12 · ● ok 412 ms · type Feature Layer ● · features 2,113 ● (count) · geometry polygon ● ·
  extent ● · OID OBJECTID ● · attribution ● copyrightText / ✎ publisher (feed) · fields (23) ● ·
  description ✎ (folded, "more") · keywords ✎ · modified ✎ · API playground (where · outFields · Run →
  first 15 rows · Copy fetch() · Copy curl) · Downloads from the publisher (as listed in its feed) ·
  JSON-LD (schema.org) · [⊕ pin] [Re-read]
```
(The coverage figures in the sketch are illustrative layout only; §4.4 holds the measured ones. There is no
*Open map* button: a static app has no second viewer to open `layers.json` in, so per §1.6 #9 it does not ship —
the `layers.json` export is the take-away.)

**Phone (≤ 640 px).** The rail becomes a **bottom sheet** (peek 30 vh, drag to 85 vh); the tray collapses to
a chip in the sheet header; hover becomes **tap** (first tap previews, second opens the dossier; ⊕ pins);
the dossier opens full-sheet; the cluster stays top-right; the not-of-record line stays visible in the sheet
header. No horizontal scroll at 390 px. The sheet header carries the *"pinned N"* chip, *"local — not shared"* and the
SR-2 line; the sheet's grip is drag- and key-operable (↑ ↓ Home End, `aria-valuenow`); the header row wraps to
three rows (≈ 110 px) at 390 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "atlas", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "California Geo Atlas" } } },
      { "kind": "widget", "widget": { "id": "catalogue", "type": "filter", "props": { "label": "Catalogue", "multiple": false } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "section", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
          "config": { "$ref": "layers.json" },
          "mapControls": { "tools": { "draw": true }, "scale": { "units": "both" },
                           "basemap": { "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
                                        "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
      { "kind": "panel", "dock": "left", "width": 360, "minWidth": 300, "maxWidth": 520, "title": "Catalogue", "children": [
        { "kind": "widget", "widget": { "id": "search", "type": "search", "props": { "placeholder": "Search datasets…" } } },
        { "kind": "widget", "widget": { "id": "place", "type": "search", "props": { "placeholder": "What covers… a California place" } } },
        { "kind": "widget", "widget": { "id": "shelves", "type": "filter", "props": { "label": "Shelves (inferred)", "multiple": false } } },
        { "kind": "widget", "widget": { "id": "rail", "type": "list", "props": { "emptyText": "No datasets match — clear the search or the shelf" } } } ] },
      { "kind": "window", "id": "dossier", "children": [
        { "kind": "widget", "widget": { "id": "profile", "type": "feature-info", "props": {} } },
        { "kind": "widget", "widget": { "id": "playground", "type": "table", "props": {} } } ] },
      { "kind": "row", "id": "tray", "children": [
        { "kind": "widget", "widget": { "id": "pins", "type": "layer-panel", "props": { "title": "Pinned" } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share", "props": {} } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Discovery copy — the publisher's service is the record." } } }
  }],
  "connections": [ "§2.5 — the wiring contract" ]
}
```

The coverage search, the tray and the health line are new-widget blocks with fallbacks (§2.8); the hover
preview is app-local. The rail is a floating panel over the map, which the house vanilla build draws directly.

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A light, luminous atlas: a cool off-white panel at 94 % over the map (no blur dependency, so
contrast is measurable), the Chesapeake-teal accent kept from v1 (darkened to clear 4.5:1 on the selected
card), amber for the crawl chip and "licence not stated". Reach and origin are **glyph + word + colour**,
never colour alone: ● ok · ⊘ unreachable · ⊘ forbidden · ∅ not found · ⚠ challenge; origin ● read ·
✎ authored · ◇ inferred.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0b6a7a", "secondary": "#8a5300", "success": "#23693a", "info": "#24477a",
              "warning": "#8a5300", "danger": "#a3261b", "light": "#eef3f4", "dark": "#0b1216" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "8px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-17T06:37:46Z (WCAG 2.x relative
luminance; Node; text on the panel, the app background, the selected card, and the rail composited at 94 %
over a white and over a black underlay — the extremes any basemap can put behind it — literal):

```
# measured 2026-11-17T06:37:46.108Z (WCAG 2.x relative luminance, node; rail = panel at 94 % over white / black)
light fg          #14212b panel 16.04 · bg 14.63 · selected 13.48 · rail/white 16.04 · rail/black 14.06
light muted       #4d5b66 panel 6.85 · bg 6.25 · selected 5.76 · rail/white 6.85 · rail/black 6.00
light accent      #0b6a7a panel 6.13 · bg 5.59 · selected 5.15 · rail/white 6.13 · rail/black 5.37
light crawl       #8a5300 panel 6.20 · bg 5.65 · selected 5.21 · rail/white 6.20 · rail/black 5.43
light ok          #23693a panel 6.52 · bg 5.95 · selected 5.48 · rail/white 6.52 · rail/black 5.72
light unreachable #a3261b panel 7.22 · bg 6.58 · selected 6.07 · rail/white 7.22 · rail/black 6.33
light forbidden   #6b3d8c panel 7.70 · bg 7.02 · selected 6.47 · rail/white 7.70 · rail/black 6.75
light authored    #24477a panel 9.11 · bg 8.31 · selected 7.66 · rail/white 9.11 · rail/black 7.99
light inferred    #7a3e9a panel 6.90 · bg 6.29 · selected 5.80 · rail/white 6.90 · rail/black 6.04
light notstated   #8a5300 panel 6.20 · bg 5.65 · selected 5.21 · rail/white 6.20 · rail/black 5.43
light bboxonly    #4a5568 panel 7.37 · bg 6.72 · selected 6.20 · rail/white 7.37 · rail/black 6.46
light local       #24477a panel 9.11 · bg 8.31 · selected 7.66 · rail/white 9.11 · rail/black 7.99
light count       #0b6a7a panel 6.13 · bg 5.59 · selected 5.15 · rail/white 6.13 · rail/black 5.37
dark  fg          #e6eef1 panel 14.98 · bg 16.06 · selected 11.50 · rail/white 12.76 · rail/black 15.25
dark  muted       #a9b7bf panel 8.56 · bg 9.18 · selected 6.57 · rail/white 7.30 · rail/black 8.72
dark  accent      #6fd0de panel 9.86 · bg 10.57 · selected 7.56 · rail/white 8.40 · rail/black 10.03
dark  crawl       #f2b65e panel 9.75 · bg 10.45 · selected 7.48 · rail/white 8.31 · rail/black 9.93
dark  ok          #86cf95 panel 9.54 · bg 10.22 · selected 7.32 · rail/white 8.13 · rail/black 9.71
dark  unreachable #ff9c8a panel 8.70 · bg 9.33 · selected 6.68 · rail/white 7.41 · rail/black 8.86
dark  forbidden   #d4a6f2 panel 8.84 · bg 9.47 · selected 6.78 · rail/white 7.53 · rail/black 8.99
dark  authored    #8db4ee panel 8.30 · bg 8.90 · selected 6.37 · rail/white 7.07 · rail/black 8.45
dark  inferred    #d4a6f2 panel 8.84 · bg 9.47 · selected 6.78 · rail/white 7.53 · rail/black 8.99
dark  notstated   #f2b65e panel 9.75 · bg 10.45 · selected 7.48 · rail/white 8.31 · rail/black 9.93
dark  bboxonly    #b3bccb panel 9.20 · bg 9.86 · selected 7.06 · rail/white 7.84 · rail/black 9.37
dark  local       #8db4ee panel 8.30 · bg 8.90 · selected 6.37 · rail/white 7.07 · rail/black 8.45
dark  count       #6fd0de panel 9.86 · bg 10.57 · selected 7.56 · rail/white 8.40 · rail/black 10.03
worst 5.15 light accent on selected
```

Backgrounds: light panel `#fbfdfd`, bg `#eef3f4`, selected card `#dcecef`; dark panel `#111a20`, bg
`#0b1216`, selected `#17323a`. **Worst case 5.15:1** (light `accent` on the selected card); every pair clears
4.5:1 in both modes, over either underlay. The build re-measures in the browser (each pair painted into a
1×1 canvas; fail below 4.5:1).

**Map colours (follow the theme; repaint on every theme swap).** Preview accents fixed per geometry so any
three layers compose legibly: polygon fill teal at 40/255 + 1 px outline (`#0b6a7a` light, `#6fd0de` dark);
line indigo 1.5 px (`#3b4fc4` / `#9aa8ff`); point amber circle radius 4 with a 1 px panel-colour halo
(`#b86e00` / `#f2b65e`) — `esriSMSCircle`-equivalent, never `esriSMSPath`. A **pinned** layer keeps its
preview; a **hovered** one fades in at 85 % and leaves on hover-out unless pinned. The **area** (place box or
drawn polygon): 2 px dashed amber outline, no fill. Image previews (MapServer without query) at 75 % opacity.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**, and it carries the standard controls.

```jsonc
"mapControls": {
  "tools": { "draw": true },            // the area for "Count here" (§2.5 #6)
  "scale": { "units": "both" },          // the area's size is read against it; a place box can be 10 km or 100 km
  "basemap": {
    // no "initial": the theme pair's light half renders on load; an initial basemap would be an explicit
    // pick and stop the light↔dark swap
    "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-17), **re-vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The rail, the dossier and the tray never cover it — asserted in §6. Home = the catalogue's `params.bounds` (California) |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced.** v1's authored basemaps (an OpenFreeMap style and retired ids) are **dropped** |
| `recommendedExtras` (3) | `osm`: street names to read a place; `usgs-topo`: terrain and agency geography for state layers; `usgs-imagery`: public-domain imagery instead of the non-commercial Esri imagery |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: previews in three accents on a neutral ground; chosen by screenshot in §6 against `osm` (the busier street palette fought the teal polygons) |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **draw** — on: the user's area for coverage. **search** — off: the rail's own place box is the coverage device and calls the geocoder only with what the user typed; a second place search in the cluster would duplicate it and its pick gives the app no area. **locate** — off: nobody is located. **measure** — off: no distance is claimed. **print** — off: the exports are the take-away |
| Scale bar | **On** (`units: "both"`): the coverage area's size is judged against it |
| Drawer | The controls' Layers/Basemap drawer: resizable, arrow-key operable. The app's own grip on the rail/dossier edge: 300–520 px, drag and arrow keys, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps in order: close the About → close the Export menu → close the catalogue picker → close the dossier → clear the hover preview → clear the coverage result and the area (asks nothing; pins stay). Esc never removes a pin, the search text or the catalogue |
| Layers | `LayerDescriptor`s, top first: `area`, then one per **pinned** dataset (title, attribution, licence in `about`, legend swatch by geometry, `zoomTo()` its extent), then the **hover** preview (listed while shown). `topLayers: ["area-line"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `transformRequest: basemapTransformRequest(catalog)`; `onRestyle` redraws previews and the area from memory (no refetch) after a basemap change |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { draw: true }, expect: { minLayers: 0, scale: { units: "both" } } })` (the library reads `scale: true` as metric-only; this app's bar shows both) — then pins one dataset and re-asserts the layer list holds it |

### 2.5 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `search` | `filterChange` (text) | `rail` | `filter` | `{ fields: ["title","publisher","keyword","service"] }` | Cards narrow as you type; *"showing 200 of N"*; empty → the designed empty state | `search` + `filter` ship |
| 2 | `shelves` | `categorySelect` | `rail` | `filter` | `{ field: "shelf" }` | One shelf (◇ inferred) scopes the rail and the coverage candidates | `filter` ships |
| 3 | `rail` card | `hover` (220 ms debounce) | `map` | `showHide` (preview, app-local) | `{ cap: 1500 }` | The real layer fades in live; legend *"preview: first 1,500 of N"* when capped; leaves on hover-out unless pinned; a failed preview says why on the card | `hover` trigger ships; preview app-local |
| 4 | `rail` card ⊕ | `buttonClick` | `tray` | `recordsChange` (app-local) | — | Card ✓; tray chip; the layer stays on the map and joins the Layers drawer | app-local (`layer-tray` block) |
| 5 | `place` | `search` | geocoder → `map` + `rail` | `zoomTo` + coverage (app-local) | `{ provider: "nominatim", viewbox: params.viewbox, bounded: 1 }` | The map frames the place's box (credited *"© OpenStreetMap contributors, ODbL"*); the rail re-ranks as counts stream in; the coverage line updates | `zoomTo` ships; coverage app-local |
| 6 | `map` draw tool | Count here (`buttonClick`) | `rail` | coverage (app-local) | `{ geometry: last drawn polygon or the place box }` | Same as #5 with *"your drawn area"* | draw ships; coverage app-local |
| 7 | `rail` card ℹ | `buttonClick` | `dossier` | `showHide` + profile read (app-local) | — | The dossier slides over the rail, reads the layer live (fetch line, health ms), previews it | `showHide` ships |
| 8 | `playground` | Run (`buttonClick`) | `playground` table + `map` | `viewInTable` + preview | `{ where, outFields, cap: 200 }` | First 15 rows; the result drawn; *Copy fetch()* / *Copy curl* | `viewInTable` ships |
| 9 | `map` | `extentChange` | `rail` header | `showStatistics` (app-local) | `{ by: "dataset box" }` | *"in view: 1,214 of 6,012 (by dataset box)"* — box-based, labelled so | `extentChange` ships |
| 10 | `tray` / `export` | `buttonClick` | — | `export` + `setUrlParam` (app-local) | `{ shape: "layers-json" \| "dcat-pinned" \| "dcat-catalogue" \| "coverage-csv" \| "share" }` | Files download, each opening with the SR-2 line; Share copies a link with `?catalog=&pin=&v=` | `setUrlParam` ships; export app-local |
| 11 | `catalogue` | `filterChange` | whole app | reload catalogue (app-local) | `{ catalog: "ca" \| "ca-utility" }` | Rail, crawl chip, bounds and title switch; pins of the other catalogue are kept in the URL only if they exist in this one (*"2 pins belong to the other catalogue — not shown"*) | `filter` ships |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark`; previews repaint in the dark accents | built in |

**Keyboard.** `/` focuses search · `↑`/`↓` move through cards (focus previews, like hover) · `Enter` opens the
dossier · `P` pins the focused card · `C` focuses the place box · `L` `B` `G` `F` the map keys · `Esc`
unwinds one step per press (§2.4). **Deep link:** `?catalog=&q=&shelf=&pin=<ids>&v=<lng,lat,zoom>&place=`
round-trips (a `place` in the link re-runs the geocoder and the coverage on load, never restores stale
counts).

### 2.6 The classifiers, the coverage rule and the designed states

**Reach (`classifyReach(response)`) — status before body** (the sector's shared rule). 1. No response
(timeout, reset, DNS — `ENOTFOUND`, `EAI_AGAIN`, connect timeout) → `unreachable` (retry once after 1.5 s;
only a second failure stands). 2. HTTP ≥ 500 → `unreachable`. 3. HTTP 401/403 → `forbidden`. 4. HTTP 404 (any
body) → `not-found`. 5. HTTP 200 with an HTML body (`content-type` text/html or the body starts with `<`) →
`challenge`. 6. HTTP 200 JSON with `error.code` ∈ {498, 499, 403} → `forbidden`; ∈ {400, 404} → `not-found`
(§4.4: three Geoportal records answer **200 + error 400 Invalid URL** — deleted services still listed in the
feed); other code → `unreachable` with the code. 7. HTTP 200 JSON without `error` → `ok`. 8. Anything else →
`unreachable` (*non-JSON body*). In a browser a CORS refusal looks like rule 1; the reason then says
*"no answer the browser may read (network or CORS)"* — never a guess.

**The dataset's layer (`resolveLayer(record)`).** The record's ArcGIS distribution URL ends in
`/FeatureServer/<n>` or `/MapServer/<n>` → that layer (● read from the record, ✎). Without an index (§4.1:
**202** of 2,709 Geoportal and **9** of 47 utility records) → read the service `f=json`: one layer → that layer
(◇ inferred, *"the service's only layer"*); several → the first layer whose `type` is *Feature Layer* (◇
inferred, *"first feature layer of n — the record names none"*) and the dossier lists the others. Never
`/0` silently (v1's fault).

**Coverage (`coverage(area, candidates)`) — counted, never guessed.**
1. *Candidates* = the rail's current filter (search + shelf) ∩ datasets whose **box** (the record's
   `spatial`, ✎) intersects the area, plus datasets with **no box** (they may cover it). Order: smallest box
   first (the most local datasets answer first).
2. *Type gate*: the dataset's layer `type` from the catalogue build (● read). **Tables are never counted** —
   a geometry filter on a table returns every row (§4.4: 81 tables in Paradise "reported" up to 12,108,444
   hits). MapServer layers without the `Query` capability → *"box only — image preview"*, not counted. A
   **FeatureServer** layer whose `capabilities` lack `Query` → *"query switched off — not counted"* (gate
   `no-query`): it answers **200 + error 400 "This operation is not supported"**, which rule 6 would file under
   *not found* and read as deleted (113 Paradise candidates at the GD.20 run, Cal OES and CAL FIRE survey
   layers) — it is gated without a request instead.
3. *Count*: `{layer}/query?where=1%3D1&geometry=<area>&geometryType=esriGeometryEnvelope|esriGeometryPolygon
   &inSR=4326&spatialRel=esriSpatialRelIntersects&returnCountOnly=true&f=json`, 12 in flight, 9 s timeout,
   retry once; classified by `classifyReach`.
4. *Cap*: **400 per run**; *Continue* runs the next 400. The line always prints the run's size.
5. *The coverage line* (one sentence, every term always printed, zeros included):
   **"<place> · hh:mm — <a> have features here · <b> have none though their box covers it · <t> tables and
   <i> image-only or query-off layers not counted · <u> not counted (unreachable <x> · forbidden <y> · not found <z>) ·
   checked <n> of <m>"** + *"— capped, not complete · Continue"* when `n < m`.
6. *The rail re-ranks*: datasets with features by count (descending), then *none here*, then *not counted*
   (with their reason), then the unchecked rest in candidate order. A count is a **number of features
   intersecting the area**, never "relevance", never a distance.

**Shelves (`shelfOf(record)`) — inferred, and said so.** A keyword table maps a record's title and keywords
(✎) — or a crawled service's name — to one of 14 human shelves (*Water & Flood · Wildlife & Habitat · Fire ·
Land & Ownership · Boundaries · Getting Around · Energy & Utilities · Hazards & Safety · People & Health ·
Economy & Tax · Geology & Soils · Climate & Coast · Imagery · Other*). The chip row is headed *"shelves ◇
inferred from keywords"*; the dossier says *"shelf ◇ inferred — the publisher's theme is 'geospatial' on
every record"* (§4.1: the feed's `theme` is `geospatial` on 3,628 records and blank on 392).

**Titles.** A record's `title` is ✎ authored. A crawled service no record describes gets a title from its
service name (`cdfadmin23_1` → *"cdfadmin23 1"*), marked ◇ *"title inferred from the service name"*.

**Licence class (card mark).** `CC-BY` (a creativecommons.org `by` URL) · `licence link` (another URL) ·
`licence text` (text or HTML, stripped) · `not stated` (blank or absent). §4.1: Geoportal 2,065 URLs ·
1,355 HTML text · 405 text · 195 not stated; utility feed 8 HTML text · 39 not stated.

**Designed states.**
- *Catalogue file missing.* *"No catalogue built — run the catalogue build (README)."* Map shows the
  basemap; the rail shows that sentence; never a fake card.
- *Catalogue older than 7 days.* Crawl chip warning: *"crawled 9 days ago — rebuild"*.
- *No dataset matches.* *"No datasets match '<q>' in <shelf> — clear the search or the shelf."*
- *No service to preview* (a record with downloads but no ArcGIS distribution). Card badge *"no live service
  — downloads only"*; hover draws nothing and says so on the card.
- *Preview failed.* Card: *"preview failed — <reach reason>"*; the rail keeps working.
- *Table.* Card badge *"table — no geometry"*; hover draws nothing; dossier shows fields and the playground.
- *Place not found.* *"No California place matched '<q>' — try a city or county name, or draw an area."*
- *Geocoder unreachable.* *"Place search is unavailable (OpenStreetMap Nominatim did not answer) — draw an
  area instead."* Never a substituted geocoder.
- *Coverage: none here.* *"<place>: 0 of 214 checked have features here"* — a result, never "no results".
- *Coverage: all not counted.* The line says so with the reasons; the rail is not re-ranked.
- *Dossier re-read failed.* Last-good kept, *"unreachable as of hh:mm — <reason>"*.
- *A long description.* Folded at 360 characters with *"more"*; HTML stripped (raw link to the record).

**Forbidden strings** (asserted absent in the DOM and app-written export text): "score", "completeness",
"compliant", "certified", "official record", "stale", "owner", "relevance", "nearest", "drive time".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `map` + `mapControls` | The page; §2.4 |
| Floating `panel` (rail) + `window` (dossier) | The catalogue and the dataset page; resizable 300–520 px |
| `search` | Dataset search (rail) and the place box (geocoder, typed text only) |
| `filter` | Shelves (inferred), catalogue picker |
| `list` | The rail's cards — paged 200 at a time with *"show 200 more"* |
| `feature-info` | The dossier's profile rows with origin glyphs |
| `table` | The playground's first 15 rows |
| `legend` | Pinned + hover previews, with *"first 1,500 of N"* |
| `layer-panel` + `share` | The tray (fallback of the `layer-tray` block) and the share link |
| Live preview | `f=geojson`, `outSR=4326`, `maxAllowableOffset` by zoom, `geometryPrecision=5`, `resultRecordCount=1500` (§4.3: 1,500 of 57,404, 539 KB, 1.5 s); MapServer without query → `export` image (§4.3: two boxes, two different PNGs) |
| Coverage | §2.6 — the signature; `returnCountOnly` with the area geometry |
| Health line | The dossier's fetch time + ms + reach (fallback of the `service-health` block) |
| Export / report | `layers.json` · DCAT-US 1.1 (pinned set · shown catalogue) · coverage CSV · share link (§5.7) |
| schema.org JSON-LD | A copyable block in the dossier (kept from v1) |
| `setUrlParam` / deep link | §2.5 |
| draw tool · scale bar | On (§2.4) |
| search tool · locate · measure · print | Off (§2.4) |
| `kpi` / stat strip / `chart` / gauge | **Not used**: figures are sentences with denominators |
| Big table · owner / stale / duplicate columns · reach tallies | **Never** (the registry sibling's) |
| Score · completeness · five-state legend · pager · drafts | **Never** (the metadata sibling's) |
| Home (editorial) and Developer pages of v1 | **Folded**: the About panel carries the "how it works" lines, the standards, the per-host notes and the feed exports; the atlas is the only page (one URL to demo, one to test) |
| Downloads | Links to the publisher's own distributions; the app builds no file of features |
| `updateRecord` / `edit` / `@strata/auth-arcgis` write-back / publishing | **Never** — no write path of any kind (sector rule) |
| Token entry for secured services | **Not in this release** — a public catalogue; a secured dataset is *forbidden (token required)* |
| Strata Serve mirror (v1 §6.5) | Not in the app; an operator path named in §5.10 |
| Arcade · Ask (AI) | Not used / off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** (v1's EN/AR switch and RTL are not carried forward) |

### 2.8 New-widget blocks — each ships with its fallback

1. **`coverage-search`** `{ catalogSource, cap: 400, concurrency: 12 }` → emits `recordsChange` (ranked ids +
   counts) and the coverage line. **Fallback:** the place box + the draw tool + an app-local fan-out that
   writes counts onto the cards.
2. **`layer-tray`** `{ store }` → emits `recordsChange` / `buttonClick`. **Fallback:** `layer-panel` + `share`
   + the export menu.
3. **`service-health`** `{ url }` → fetch time, ms, reach word. **Fallback:** a dossier text row computed on
   open and on Re-read.

---

## 3. Data sources

The atlas is **two catalogues**, each one folder (`catalogs/<id>/catalog.json`, the `?catalog=` contract kept
from v1), built from public sources by the catalogue build (§5.2) and **read live** by the browser for every
preview, count and dossier. All sources answered keylessly with CORS for `Origin: http://localhost:8186`
(§4). The app stores **metadata only — never features**.

| # | Source | Role | Authority | URL | Fields used | Vintage / cadence | Empty / failure state | Trap |
|---|---|---|---|---|---|---|---|---|
| S1 | **California State Geoportal DCAT-US 1.1 feed** | `ca` catalogue — the **authored** records | California Department of Technology (State Geoportal, ArcGIS Hub) | `https://gis.data.ca.gov/api/feed/dcat-us/1.1.json` | `dataset[].{title, description, keyword, modified, publisher.name, contactPoint.fn, identifier, accessLevel, license, spatial, landingPage, distribution[].{title, format, mediaType, accessURL}}` | 4,020 datasets, 21.7 MB, `modified` per record (2014-10-13 … 2026-11-16); regenerated by the hub; the build's read time = `crawledAt` | Feed unreachable at build → keep the last build, chip *"crawl failed hh:mm — showing <date>"* | T-3, T-4, T-6, T-8 |
| S2 | **State roots — services directories** | `ca` catalogue — services **no feed describes** (◇ inferred titles and shelves) | Caltrans · DWR · CAL FIRE (on-prem + hosted org) · Cal OES (hosted org) · Department of Conservation · CPUC · City of Los Angeles · State Water Resources Control Board · State Geoportal | the ten roots of §4.2 | `services[].{name, type}`, `folders[]` (depth 3); per service `f=json` → `layers[]`, `serviceItemId`, `copyrightText` | 2,725 FS + MS listed 2026-11-17 06:44Z; 2,547 of them in no feed | A root that does not answer keeps its last-good entries, marked *"listing unreachable at crawl hh:mm"*; removed only after two misses | T-1, T-2, T-5 |
| S3 | **An investor-owned utility's public DCAT-US 1.1 feed** | `ca-utility` catalogue — the **federation example**: a regulated publisher's own public distribution-planning data | the utility's public ArcGIS Hub site | `https://drpep-sce2.opendata.arcgis.com/api/feed/dcat-us/1.1.json` | as S1 | 47 datasets, `modified` 2024-06-04 … 2026-11-16 | 28 of 47 distributions point at a host that does not resolve → *"⊘ unreachable as of hh:mm — host not found"* on the card; never dropped | T-7 |
| S4 | **Each dataset's ArcGIS REST layer** (live) | preview, count, coverage, dossier | the publisher | the record's distribution URL (layer resolved, §2.6) | layer `f=json` → `type`, `geometryType`, `objectIdField` (else the `esriFieldTypeOID` field), `fields[].{name,type,alias}`, `extent`, `copyrightText`, `maxRecordCount`, `capabilities`; `query` → `count`, `f=geojson` features (preview), `returnCountOnly` with geometry (coverage); MapServer `export` (image preview) | live; every read carries `fetchedAt` | §2.6 reach states | T-1, T-2, T-9 |
| S5 | **OpenStreetMap Nominatim** | the place box → the place's bounding box | OpenStreetMap Foundation; data ODbL | `https://nominatim.openstreetmap.org/search?format=jsonv2&limit=10&countrycodes=us&viewbox=-124.6,42.1,-113.9,32.4&bounded=1&q=<typed text>` — the first result **inside California** is kept (the viewbox also covers parts of Nevada: a bare *"Paradise"* ranks Paradise, NV first); none in California → *place not found* | `name`, `display_name`, `boundingbox`, `licence` | live, one request per Enter (usage policy: ≤ 1 request/s, no autocomplete, a real Referer — the browser sends the app's) | *Place not found* / *geocoder unavailable* (§2.6) — never a substituted geocoder | T-10 |

**The OID** is never assumed — read per layer (`objectIdField`, else the field of type `esriFieldTypeOID`);
the playground's `outFields` default names it. **Reprojection** — none in the client: every query asks for
`outSR=4326`.

**Not bound in this release (recorded, with the reason).** `data.ca.gov` CKAN (`package_search`, 4,696
packages, CORS `*`, §4.1) — its spatial records point at the same hosted services as S1 (1,468 of its
FeatureServer distributions on the same organisation, recorded at the sector's probe), so a third catalogue
would show the same datasets twice; named in About as a federation candidate. `data.cnra.ca.gov` CKAN —
**gated** (HTTP 403, Cloudflare, §4.1), labelled, not substituted.

**Licences.** Each dataset's own terms, shown as stated (S1/S3 `license`; a crawled S2 service has no record
→ *"licence not stated"*). The catalogue file is the app's own derived index of public metadata (titles,
boxes, endpoints); descriptions are kept as stated, folded on screen. Place search: *"© OpenStreetMap
contributors, ODbL 1.0"* beside the place box. Basemaps per the catalog's licence tags.

**Customer catalogue (the buyer's own estate, empty in the demo).** A publisher replaces S1–S3 with its own
DCAT-US feed URL and/or a list of ArcGIS REST roots in the build's sources file (§5.2); an endpoint may be
marked `internal: true` (SR-7). The build runs on the deployer's side; nothing about the list goes to any
third party.

---

## 4. Verify — commands and literal responses

Every block is literal (re-probed 2026-11-17 06:36–06:45 UTC). Origin header `http://localhost:8186`, a plain
Node `fetch` with a descriptive User-Agent.

### 4.1 The catalogue sources — DCAT-US feeds, CKAN, the dead host, the places

```
# 2026-11-17T06:36:14.903Z GET https://gis.data.ca.gov/api/feed/dcat-us/1.1.json
http=200 ms=18252 bytes=21677278 ctype=application/json; charset=utf-8 acao=*
conformsTo=https://project-open-data.cio.gov/v1.1/schema datasets=4020 arcgis_distribution=2709 (FeatureServer 2338, MapServer 371; no layer index 202)
spatial bbox parsable=3628 · licence {"url":2065,"not stated":195,"text":405,"html text":1355} · modified 2014-10-13T00:00:00.000Z … {{modified:toISO}}
arcgis hosts (top 8) [["services2.arcgis.com",1429],["services7.arcgis.com",528],["gispublic.waterboards.ca.gov",329],["services3.arcgis.com",149],["gis.conservation.ca.gov",71],["caltrans-gis.dot.ca.gov",66],["services1.arcgis.com",58],["services6.arcgis.com",30]]
# theme: "geospatial" on 3,628 records, "" on 392 · publishers: California Department of Fish and Wildlife 1,867 ·
#   California State Board of Equalization 465 · California Water Boards 389 · California Energy Commission 195 ·
#   California Department of Forestry and Fire Protection 119 · California Department of Conservation 103 · description empty 3
# one record's distributions (literal, trimmed to 110 chars):
{'title': 'ArcGIS Hub Dataset', 'format': 'Web Page', 'mediaType': 'text/html', 'accessURL': 'https://gis.data.ca.gov/datasets/CDFW::snags-spears-and-didion-ranches-ds317'}
{'title': 'ArcGIS GeoService', 'format': 'ArcGIS GeoServices REST API', 'mediaType': 'application/json', 'accessURL': 'https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds317_fmu/FeatureServer/0'}
{'title': 'CSV', 'format': 'CSV', 'mediaType': 'text/csv', 'accessURL': 'https://gis.data.ca.gov/api/download/v1/items/23579d36554b4536a7c99eba693babbb/csv?layers=0'}
{'title': 'Shapefile', 'format': 'ZIP', 'mediaType': 'application/zip', 'accessURL': 'https://gis.data.ca.gov/api/download/v1/items/23579d36554b4536a7c99eba693babbb/shapefile?layers=0'}
{'title': 'GeoJSON', 'format': 'GeoJSON', 'mediaType': 'application/vnd.geo+json', 'accessURL': 'https://gis.data.ca.gov/api/download/v1/items/23579d36554b4536a7c99eba693babbb/geojson?layers=0'}
{'title': 'KML', 'format': 'KML', 'mediaType': 'application/vnd.google-earth.kml+xml', 'accessURL': 'https://gis.data.ca.gov/api/download/v1/items/23579d36554b4536a7c99eba693babbb/kml?layers=0'}
{'title': 'None', 'format': 'None', 'accessURL': 'https://filelib.wildlife.ca.gov/Public/BDB/GIS/BIOS/Public_Datasets/300_399/ds317.zip', 'description': 'None'}

# 2026-11-17T06:36:33.723Z GET https://drpep-sce2.opendata.arcgis.com/api/feed/dcat-us/1.1.json
http=200 ms=1034 bytes=111395 ctype=application/json; charset=utf-8 acao=*
conformsTo=https://project-open-data.cio.gov/v1.1/schema datasets=47 arcgis_distribution=47 (FeatureServer 47, MapServer 0; no layer index 9)
spatial bbox parsable=34 · licence {"html text":8,"not stated":39} · modified 2024-06-04T16:41:28.000Z … 2026-11-16T18:56:52.277Z
arcgis hosts (top 8) [["drpep.sce.com",28],["services5.arcgis.com",19]]

# 2026-11-17T06:36:34.760Z GET https://data.ca.gov/api/3/action/package_search?rows=1
http=200 ms=1041 acao=* count=4696
# 2026-11-17T06:36:35.802Z GET https://data.cnra.ca.gov/api/3/action/package_search?rows=1
http=403 ms=489 acao=null count=undefined

# 2026-11-17T06:36:47.591Z dns.lookup drpep.sce.com -> ENOTFOUND

# 2026-11-17T06:36:47.592Z GET https://nominatim.openstreetmap.org/search?format=jsonv2&limit=1&countrycodes=us&viewbox=-124.6,42.1,-113.9,32.4&bounded=1&q=Paradise%2C%20Butte%20County%2C%20California
http=200 ms=672 acao=*
{"name":"Paradise","display_name":"Paradise, Butte County, California, 95969, United States","osm_type":"relation","osm_id":3983857,"boundingbox":["39.7253610","39.8015430","-121.6556520","-121.5644520"],"licence":"Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright"}
# 2026-11-17T06:36:48.264Z GET https://nominatim.openstreetmap.org/search?format=jsonv2&limit=1&countrycodes=us&viewbox=-124.6,42.1,-113.9,32.4&bounded=1&q=Lancaster%2C%20Los%20Angeles%20County%2C%20California
http=200 ms=541 acao=*
{"name":"Lancaster","display_name":"Lancaster, Los Angeles County, California, United States","osm_type":"relation","osm_id":112096,"boundingbox":["34.6309639","34.8064484","-118.3251790","-117.9386690"],"licence":"Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright"}
```

### 4.2 The state roots — services directories (the second `ca` source)

```
# 2026-11-17T06:44:07.843Z  services?f=json, folder recursion depth 3 (one retry after 1.5 s)
geoportal       FS=    0 MS=   0 other=  0 root_http=0 acao=- bad_listings=1 [/ UND_ERR_CONNECT_TIMEOUT]
caltrans        FS=  111 MS= 115 other=  0 root_http=200 acao=http://localhost:8186 bad_listings=2 [/Test 499; /Utilities 499]
dwr             FS=   55 MS=  82 other=  7 root_http=200 acao=http://localhost:8186 bad_listings=0
calfire-onprem  FS=    0 MS=   0 other=  0 root_http=404 acao=- bad_listings=1 [/ HTML]
calfire-hosted  FS=  418 MS=   0 other=  0 root_http=200 acao=* bad_listings=0
caloes-hosted   FS=  967 MS=   0 other=  0 root_http=200 acao=* bad_listings=0
doc             FS=   63 MS=  86 other= 32 root_http=200 acao=http://localhost:8186 bad_listings=3 [/DMR 499; /DO 499; /Test 499]
cpuc            FS=    0 MS=  35 other=  0 root_http=200 acao=http://localhost:8186 bad_listings=0
lacity          FS=    3 MS=  36 other=  1 root_http=200 acao=http://localhost:8186 bad_listings=1 [/Internal HTML]
swrcb           FS=  568 MS= 186 other=  3 root_http=200 acao=http://localhost:8186 bad_listings=16 [/CIWQS_401 499; /Drought 499; /Elevation 499; /eWRIMS 499; +12 more]
# end 2026-11-17T06:45:11.310Z
# roots (services directory URLs):
#   geoportal       https://services.gis.ca.gov/arcgis/rest/services
#   caltrans        https://caltrans-gis.dot.ca.gov/arcgis/rest/services
#   dwr             https://gis.water.ca.gov/arcgis/rest/services
#   calfire-onprem  https://egis.fire.ca.gov/arcgis/rest/services
#   calfire-hosted  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services
#   caloes-hosted   https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services
#   doc             https://gis.conservation.ca.gov/server/rest/services
#   cpuc            https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC
#   lacity          https://maps.lacity.org/lahub/rest/services
#   swrcb           https://gispublic.waterboards.ca.gov/portalserver/rest/services
# matched against both feeds' ArcGIS distributions (host + path, layer index dropped, /arcgis/ folded):
{'geoportal': (0, 0), 'caltrans': (226, 171), 'dwr': (137, 137), 'calfire-onprem': (0, 0), 'calfire-hosted': (418, 383),
 'caloes-hosted': (967, 964), 'doc': (149, 106), 'cpuc': (35, 35), 'lacity': (39, 39), 'swrcb': (754, 712)}
crawled FS+MS 2725 not described by a feed 2547 feed services 1881
```

The State Geoportal's services root **did not answer** (connect timeout, twice) at 06:44 — it answered at the
sector's earlier probes (19 services). The build keeps its last-good entries and marks them (SR-1, two-miss
rule); its *feed* (S1) answered at 06:36.

### 4.3 Live preview and image preview

```
# 2026-11-17T06:42:22.534Z GET https://jujyio9tsa7ehvfz.svcs1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Public_Land_Ownership_view/FeatureServer/0/query?where=1%3D1&outFields=*&returnGeometry=true&outSR=4326&maxAllowableOffset=0.001&geometryPrecision=5&resultRecordCount=1500&f=geojson
http=200 ms=1467 bytes=539357 acao=* features=1500 exceededTransferLimit=true first props keys=["OBJECTID","Own_Level","Own_Agency","Own_Group","Shape__Area","Shape__Length"]
total count {"count":57404,"extent":{"xmin":-13850570.957899999,"ymin":3833704.838600002,"xmax":-12705057.3994,"ymax":5162403.993100002,"spatialReference":{"wkid":102100,"latestWkid":3857}}}

# MapServer image preview — https://gispublic.waterboards.ca.gov/portalserver/rest/services/GAMA/All_Wells_on_the_GAMA_Groundwater_Information_System/MapServer
# 2026-11-17T06:42:25.954Z GET …/MapServer/export?bbox=-122.6,37.6,-122.2,37.9&bboxSR=4326&imageSR=3857&size=512,512&format=png32&transparent=true&f=image
http=200 ms=1211 ctype=image/png bytes=21429 sha1=7516613fdf55 png=true
# 2026-11-17T06:42:27.324Z GET …/MapServer/export?bbox=-118.5,33.9,-118.1,34.2&bboxSR=4326&imageSR=3857&size=512,512&format=png32&transparent=true&f=image
http=200 ms=1370 ctype=image/png bytes=44421 sha1=476072e896ed png=true
two bboxes differ: true
```

The preview is capped and says so: **1,500 of 57,404** (*"preview: first 1,500 of 57,404"*). The image
preview is keyless as a behaviour — two different boxes return two different PNGs.

### 4.4 Coverage — the aha, counted (Paradise on `ca`, Lancaster on `ca-utility`)

```
## coverage paradise-geoportal env=-121.6557,39.7254,-121.5645,39.8015   (the place's Nominatim bounding box)
# 2026-11-17T06:36:48.814Z candidates: bbox covers=1356 · no bbox=52 · FeatureServer candidates=1199 (MapServer extent-only 209)
counted 1199 in 129.7 s (concurrency 8): features>0 735 · 0 features 461 · not counted 3 {"not found: HTTP 200 + error 400 Invalid URL":3}
top 8 by count: [["Terrestrial Species List - ACE [ds2700] Extended",12108444],["Positive Detection Breeding Bird Survey Routes -",1048575],["Vegetation Survey Points - CDFW [ds1020] Extende",670632],["Aquatic Species List - ACE [ds2740] Extended Tab",92119],["CNDDB-tracked Elements by Quad [ds2853] Extended",85445],["Bird Species of Special Concern [ds463] Extended",67619],["LeaseUse",25307],["California Native Fish Species by Watershed [ds1",18778]]
latency ms p50=653 p90=1303 max=9987

## layer type per counted candidate — paradise-geoportal
# 2026-11-17T06:40:34.246Z GET {layer}?f=json for 1199 candidates (concurrency 8)
layer types {"Feature Layer":1115,"Table":81,"no type (400)":3}
feature layers counted 1115: features>0 654 · 0 features 461
tables (not spatial — a geometry filter returns every row) 81: of which reported count>0 81; largest [["Terrestrial Species List - ACE [ds2700] Exte",12108444],["Positive Detection Breeding Bird Survey Rout",1048575],["Vegetation Survey Points - CDFW [ds1020] Ext",670632]]
not counted 3 [["Department of Pesticide Regulation Enfor","HTTP 200 + error 400 Invalid URL"],["ECM Community Support Data Tables for Qu","HTTP 200 + error 400 Invalid URL"],["CA SalesandUseTaxRates 2017toPresent Pub","HTTP 200 + error 400 Invalid URL"]]
layer index assumed 0 (feed gave none): 41
top 10 feature layers by count: [["CAL FIRE Damage Inspection (DINS) Data",17186],["Medi-Cal Managed Care Provider Listing",1388],["Public Road Functional Classification",1030],["California All Public Roads Network",1008],["California Statewide Zoning North",897],["Hazardous Waste Tracking System - Inactive Facil",873],["SWTG Subgrids 5x5 forpublicuse",675],["California General Plan Land Use",628],["Vegetation - Sierra Nevada Compilation [ds3271]",581],["Vegetation - Northern Sierra Nevada Foothills [d",581]]
land ownership rows: [["California Land Ownership Public",18,"Feature Layer","https://jujyio9tsa7ehvfz.svcs1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Public_Land_Ownership_view/FeatureServer/0"]]
copyrightText empty on 705 of 1115 feature layers counted

## coverage lancaster-sce env=-118.3252,34.6310,-117.9387,34.8064
# 2026-11-17T06:38:58.545Z candidates: bbox covers=34 · no bbox=13 · FeatureServer candidates=47 (MapServer extent-only 0)
counted 47 in 46.1 s (concurrency 8): features>0 19 · 0 features 0 · not counted 28 {"unreachable: UND_ERR_CONNECT_TIMEOUT":8,"unreachable: EAI_AGAIN":20}
latency ms p50=828 p90=10573 max=10576
## layer type per counted candidate — lancaster-sce
layer types {"Feature Layer":13,"Table":6,"no type (UND_ERR_CONNECT_TIMEOUT)":24,"no type (EAI_AGAIN)":4}
feature layers counted 13: features>0 13 · 0 features 0
tables (not spatial — a geometry filter returns every row) 6: of which reported count>0 6; largest [["Circuit Load Profile",1231196],["Substation Load Profile",214560],["ICA Single Consolidated Table",5724]]
layer index assumed 0 (feed gave none): 9
top 10 feature layers by count: [["ICA - Circuit Segments, Non-3 Phase",9481],["LNBA Mid-term, Planning",8542],["LNBA Long-term, Planning",8542],["LNBA Short-term, Planning",8542],["ICA - Circuit Segments",7530],["DER Growth Scenario, Planning",59],["LNBA Layer",59],["RAM - Circuits",48],["Transmission Circuits",36],["ICA - Unavailable Circuit Segments",14]]
copyrightText empty on 13 of 13 feature layers counted
```

**The coverage lines these reads give (the build must reproduce the structure; counts may move):**
- **Paradise · `ca` (S1 records only):** *"654 have features here · 461 have none though their box covers it ·
  81 tables and 209 image-only/MapServer layers not counted · 3 not counted (not found 3) · checked 1,199 of
  1,199"* — of the 1,115 feature layers whose box covers Paradise, **654 (58.7 %) have features there and 461
  (41.3 %) only looked relevant**; counted as v1 counted, the 81 tables would have put 12,108,444 "hits" at the
  top of the rail. (The sector's earlier sample of 60 gave 45 with features — a sample, now replaced by the
  full count.) The build adds the S2 crawled services and the MapServer layers that allow query to the
  candidates, so the app's own Paradise line will differ from this one and §6.1 records it.
- **Lancaster · `ca-utility`:** *"13 have features here · 0 none · 6 tables not counted · 28 not counted
  (unreachable 28 — host not found / connect timeout) · checked 47 of 47"*; *ICA – Circuit Segments: 7,530
  features here* (unchanged from the sector's earlier read).
- **Timing:** 1,199 counts took 129.7 s at 8 in flight (p50 653 ms) → the app caps a run at **400** with
  12 in flight (≈ 30–45 s) and offers *Continue*; a dead host costs up to two 9 s timeouts per dataset, so the
  utility catalogue's 28 dead distributions are why the cap and the retry are per request, not per run.
- **Attribution:** `copyrightText` empty on **705 of 1,115** Paradise feature layers and **13 of 13** utility
  layers → attribution falls back to the record's publisher (✎ *"publisher (feed)"*), never the host name.

### 4.5 Traps

- **T-1 The OID is per layer.** Read `objectIdField`, else the `esriFieldTypeOID` field; never assume
  `OBJECTID` (the sector's probe saw `FID`, `objectid`, `OBJECTID_1` beside a non-OID `OBJECTID`).
- **T-2 Status before body.** Secured folders answer **HTTP 200 with `error.code` 499** (§4.2: Caltrans,
  Conservation, Water Board folders); deleted services answer **200 + error 400 Invalid URL** (§4.4). A
  hidden directory answers **404 HTML** while its services still serve (CAL FIRE on-prem, §4.2).
- **T-3 The feed's layer index can be missing** — 202 of 2,709 Geoportal and 9 of 47 utility ArcGIS
  distributions end at the service (§4.1). Resolve the layer (§2.6); never append `/0` silently (41 of the
  Paradise candidates needed it).
- **T-4 A geometry filter on a table counts every row.** 81 tables "matched" Paradise with up to 12,108,444
  rows (§4.4). Gate by layer `type` before counting.
- **T-5 Most services on the state roots are in no feed** — 2,547 of 2,725 (§4.2). A catalogue built from a
  feed alone misses them; a catalogue built from a crawl alone has no licence, description or keyword. The
  atlas merges both and marks which is which (SR-3).
- **T-6 Unresolved template values in a feed** — `modified` = `{{modified:toISO}}` on 4 records and publisher
  `{{source}}` on 77 (the sector's earlier read). Treat a `{{…}}` value as *absent*, never display it.
- **T-7 A distribution host can vanish** — 28 of 47 utility distributions on a host that fails DNS
  (`ENOTFOUND`, `EAI_AGAIN`) or times out; show them as unreachable with the time, never drop them.
- **T-8 Licence text is HTML** — 1,355 Geoportal records; strip for display, keep the raw for export.
- **T-9 The preview cap is silent in the response body** — the query returns `exceededTransferLimit:
  true` at the requested 1,500; the legend must say *"first 1,500 of N"* from a separate `returnCountOnly`.
- **T-10 Nominatim's usage policy** — one request per user action (no type-ahead), the browser's Referer,
  the ODbL credit beside the box; never send it a catalogue row (SR-7).
- **T-11 `data.cnra.ca.gov` is gated** (HTTP 403, §4.1) — labelled, not substituted.
- **T-12 Query switched off looks like deleted.** A FeatureServer layer without `Query` in `capabilities`
  answers `query` with **200 + error 400 "This operation is not supported"** — the same code a deleted service
  gives. Gate on `capabilities` (read at the build) before counting; never file it under *not found*.
- **T-13 A bounded viewbox is not a state filter.** California's viewbox overlaps Nevada; with `limit=1` a
  bare *"Paradise"* framed Paradise, NV. Ask for 10 and keep the first result inside California.
- **T-14 A dead host fails differently in Node and in the browser** — Node reports `ENOTFOUND` at once; the
  browser's lookup can hang past the 9 s deadline and reads as *connect timeout*. Print the reason observed.

---

## 5. Build steps — the house vanilla pattern

The house pattern (`strata/docs/guide/building-apps.md` §1): `index.html` + a domain module + `layers.mjs` +
`server.mjs` + `test-atlas.mjs` (live) + `test-render.mjs` (offline) + `drive.mjs` (real headless Chrome over
CDP) + `README.md` + `shots/`. Vanilla JS, no framework. The new `app/` **replaces** v1's wholesale — no v1
file sits beside it.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Title | **California Geo Atlas** — *"see it live before you use it"* |
| Catalogues | **`ca`** (State Geoportal DCAT-US + the state roots) and **`ca-utility`** (a utility's public DCAT-US feed); opening `ca` |
| Coverage run | **400 per run, 12 in flight, 9 s timeout, one retry** |
| Preview cap | **1,500 features**, `maxAllowableOffset` by zoom |
| Exports | **layers.json · DCAT-US (pinned) · DCAT-US (catalogue) · coverage CSV · share link** |
| Theme | **light**, the basemap follows |
| Port | **8186** (sector range 8186–8188 for this app; CDP 9186) |

### 5.1 Prerequisites and vendoring

`strata/packages/map-controls/dist/` must exist (the library is built once, before the wave — do not rebuild
it here). Then:

```bash
cd strata
node packages/map-controls/scripts/vendor.mjs <app dir>
node packages/map-controls/scripts/check-drift.mjs <app dir>    # must print OK
```

MapLibre GL JS from the app's `vendor/` (copied from `strata/node_modules/maplibre-gl/dist/`), never a CDN at
runtime (v1 loaded it from a CDN).

### 5.2 The catalogue build (`build-catalog.mjs`)

`node build-catalog.mjs [--sources sources.json] [--only ca|ca-utility]` reads `sources.json`
(`{ "ca": { name, region, tagline, bounds, viewbox, feeds:[S1 url], roots:{id:url…} }, "ca-utility": { …,
feeds:[S3 url], roots:{} } }`) and writes `catalogs/<id>/catalog.json`:
1. **Feeds.** GET each DCAT-US feed (timeout 240 s). For each `dataset`: `id` = a stable hash of
   `identifier`; `title`, `description` (HTML stripped; raw kept to 4,000 chars), `keyword[]`, `modified`,
   `publisher`, `contact`, `licence` {`raw`, `text`, `class`}, `box` from `spatial` (W,S,E,N), `landingPage`,
   `downloads[]` = every distribution that is not the ArcGIS service or the Hub web page (`{title, format,
   url}`), `arcgis` = the ArcGIS distribution URL; each value tagged `origin: "authored"`. A `{{…}}` template
   value is dropped as absent (T-6).
2. **Roots.** List each root's services directory (depth 3, one retry; T-2 classifies folders). Every
   FeatureServer / MapServer **not** matched by a feed distribution (host + path, layer index dropped,
   `/arcgis/` folded — §4.2) becomes an entry with `title` ◇ from the service name, `origin: "inferred"`,
   `licence.class: "not stated"`, `publisher` = the root's agency name (◇ *"host agency"*). A FeatureServer
   and a MapServer of the same service are **one** entry (FeatureServer kept, MapServer as the image fallback).
   A root that fails keeps its previous build's entries with `listing: "unreachable at <time>"`; an entry is
   removed only after it is missing from **two** consecutive builds.
3. **Layer read** (concurrency 8, one retry): for every entry with an ArcGIS endpoint, GET the service `f=json`
   (layers, `copyrightText`, `serviceItemId`, `maxRecordCount`, `capabilities`) and the resolved layer
   `f=json` (§2.6 `resolveLayer`) → `layer` {`url`, `index`, `indexOrigin`}, `type`, `geometryType`,
   `oid`, `fieldsCount`, `extent4326` (`query?returnExtentOnly=true&outSR=4326`), `copyrightText`,
   `queryable` (`Query` in capabilities), `reach` + `reason` + `fetchedAt` per entry. **No features.**
4. `shelf` ◇ by the keyword table of §2.6; `internal` false unless the sources file says so.
5. Write `{ meta:{ id, name, region, tagline, bounds, viewbox, crawledAt, sources:[{url, kind, http,
   datasets, at}], counts:{datasets, arcgis, featureLayers, tables, mapserverOnly, noService, unreachable,
   inferred, authored}, notOfRecord }, shelves:[{name, count}], datasets:[…] }` and print the counts.
   Never patch a catalogue by hand: rebuild it.

### 5.3 Files

```
app/
  index.html          header · map · rail · dossier · tray · footer · About (inline CSS)
  atlas.mjs           domain (pure; imported by build-catalog, the page and the tests): classifyReach,
                      stripHtml, licenceClass, isTemplateValue, resolveLayer, shelfOf, titleFromService,
                      serviceKey, mergeSources, coverageCandidates, coverageLine, rankByCoverage, previewUrl,
                      countUrl, toLayersJson, toDcatCatalog, toCoverageCsv, shareLink/parseShareLink, jsonLd
  build-catalog.mjs   §5.2
  sources.json        the two catalogues' sources (§3)
  catalogs/ca/catalog.json · catalogs/ca-utility/catalog.json
  layers.mjs          LayerDescriptors (§2.4): area, pinned previews, hover preview; legend HTML
  coverage.mjs        the browser fan-out (cap, concurrency, timeout, retry, progress, abort on Esc) + the geocoder
  dossier.mjs         live read, health line, profile rows with origins, downloads, playground, JSON-LD
  exports.mjs         the five export files and the share URL
  rail.mjs            the rail's page model and card HTML (every designed state)
  serve-v1.mjs        optional, comparison only: serves an earlier version read-only on 8188 when one exists
                      beside the app (GET/HEAD only); never part of the build
  OLD-VS-NEW.md       the §1.6 comparison, observed (GD.21)
  server.mjs          static server, port from argv/env (default 8186), serves app/ and catalogs/
  map-controls/       vendored (never edited)
  vendor/             maplibre-gl.js/.css
  test-atlas.mjs      live suite
  test-render.mjs     offline suite (fixtures under tests/fixtures/: §4 reads saved as JSON)
  drive.mjs           browser suite
  README.md · package.json · shots/
```

### 5.4 `atlas.mjs` — the domain

Pure functions only (no DOM, no fetch), exactly the rules of §2.6. `classifyReach({status, contentType,
body, error})` → `{reach, reason}`. `coverageCandidates(datasets, area, filter)` → ordered candidates with
the type gate applied (`count` · `table` · `image-only` · `no-query` · `no-service`). `coverageLine(results, run)` → the
§2.6 sentence with every term. `rankByCoverage(datasets, results)` → the §2.6 order. `toLayersJson(pins,
view, basemap)` → ESRI Web Map JSON: `operationalLayers[]` (`ArcGISFeatureLayer` with `url` = the resolved
layer, `title`, `visibility`, `opacity`, and the attribution + licence in the layer's copyright note),
`baseMap` from the catalog entry (vector → `VectorTileLayer` + `styleUrl`; raster → `WebTiledLayer` +
`templateUrl`), `initialState.viewpoint` from the view, `spatialReference` 4326, `strata:notes` {notOfRecord,
catalogue, crawledAt, exportedAt}. `toDcatCatalog(datasets, {withheld})` → a DCAT-US 1.1 catalog (§5.7).

### 5.5 `layers.mjs` — the map spec

`area`: one GeoJSON source (the place box or the drawn polygon), dashed outline. Each pinned dataset and the
hover preview: a GeoJSON source filled from `previewUrl(layer, zoom)` = `{layer}/query?where=1%3D1&
outFields=<oid>,<up to 6 short fields>&returnGeometry=true&outSR=4326&maxAllowableOffset=<by zoom>&
geometryPrecision=5&resultRecordCount=1500&f=geojson`, styled by geometry type (§2.3); `exceededTransferLimit`
→ *"preview: first 1,500 of N"* with N from `returnCountOnly` (T-9). MapServer without query → an `image`
source from `export` for the current view (redrawn on `moveend`, labelled *"image preview"*). Each
descriptor's `about` holds title · publisher · licence · attribution · *"live from the publisher"*. Popups on a
previewed feature show its first six attributes and the dataset title; Esc closes them first.

### 5.6 The rail, the dossier and coverage

The rail renders **200 cards at a time** (*"showing 200 of N · show 200 more"*); search and shelf filter on
`title · publisher · keyword · service`. Hover (220 ms) previews; leaving removes the preview unless pinned.
The dossier reads live on open: layer `f=json` + `returnCountOnly` + timing → the health line (*"● ok · 412 ms
· fetched 08:41:12"*), the profile rows with origin glyphs, the fields, the description (folded), keywords,
licence, attribution, downloads (the publisher's own URLs, each opening in a new tab), the playground
(`where`, `outFields`, Run → first 15 rows, *Copy fetch()*, *Copy curl* — both naming the publisher's URL,
never the app's), the JSON-LD block, *Re-read*. Coverage (`coverage.mjs`) runs §2.6 in the browser; the run
is abortable (Esc or a new place) and its partial result keeps its line (*"stopped — checked 212 of 400"*).

### 5.7 The exports

- **`layers.json`** (pinned set): §5.4; first key `"strata:notes"` carries the SR-2 line. Opens in
  `<StrataMap>` and in any ESRI Web Map JSON reader.
- **DCAT-US 1.1 — pinned set** and **— shown catalogue** (the rail's current filter): `{ "@context":
  "https://project-open-data.cio.gov/v1.1/schema/catalog.jsonld", "@type": "dcat:Catalog", "conformsTo":
  "https://project-open-data.cio.gov/v1.1/schema", "describedBy": "https://project-open-data.cio.gov/v1.1/
  schema/catalog.json", "dataset": [...] }` — each dataset carries **only authored or read values**
  (`title`, `description`, `keyword`, `modified`, `publisher`, `contactPoint`, `identifier`, `accessLevel`
  as the record states, `license` only when stated, `spatial` from the record's box, `distribution` with the
  ArcGIS REST endpoint as **`accessURL`** + `mediaType: application/json` and the publisher's listed
  downloads as given), `_origin` per field, and `_gaps` naming the required fields it could not fill (an
  inferred crawled entry lists most of them — honest, not invented). Top-level `_notes`: SR-2 line, catalogue,
  crawl date, *"+N internal rows withheld"*.
- **Coverage CSV**: line 1 `# Discovery copy — the publisher's service is the record.`; line 2 `# <place or
  drawn area> · area <W,S,E,N> · run hh:mm:ss–hh:mm:ss · catalogue <name> crawled <date>`; line 3 the coverage
  line; header `dataset,publisher,layer_url,type,state,count,reach,reason,fetched_at,licence`; one row per
  checked candidate (state ∈ `features here` · `none here` · `table — not counted` · `image only — not
  counted` · `not counted`).
- **Share link**: `?catalog=&pin=&v=&q=&shelf=&place=` — never a drawn polygon's vertices beyond 64, never
  an internal endpoint.
- Filenames: `geo-atlas-<catalogue>-<kind>-<yyyymmdd-hhmm>.<ext>`.

### 5.8 Local state

Pins, the drawn area, the place, the search and the shelf live in the URL and in `localStorage` under `atlas:`
keys (try/catch; the app works without storage), labelled **"local — not shared"** on the tray. *Clear local
state* in About removes them.

### 5.9 Run

```bash
cd app
node build-catalog.mjs           # before a demo (≈ 6–10 min: two feeds, ten roots, ~5,000 layer reads)
node server.mjs 8186
# open http://localhost:8186/?catalog=ca
node test-atlas.mjs              # live
node test-render.mjs             # offline
CDP_PORT=9186 node drive.mjs 8186  # browser
```

### 5.10 Write-back and publishing

**None.** The atlas reads. A publisher who wants a dataset to load faster or to offer GeoParquet mirrors it
to their own Strata Serve **as an operator action** (convert → publish → restart), then adds that endpoint to
`sources.json` and rebuilds the catalogue — outside the app.

---

## 6. Verify the app

**Live suite (`test-atlas.mjs`)** — against the real hosts, today:
- S1 answers 200 JSON with `conformsTo` DCAT-US 1.1 and ≥ 3,500 datasets; S3 with ≥ 40; their licence classes
  and the no-layer-index counts are printed and compared with §4.1 (a difference is printed, never a silent
  pass).
- Each root of §4.2 is classified; the secured folders classify `forbidden` (200 + 499); CAL FIRE on-prem's
  directory classifies `not-found` (404 HTML) while one of its catalogued services answers `ok`.
- The utility's dead host classifies `unreachable` (DNS); the `ca-utility` coverage at Lancaster reproduces
  the §4.4 structure (13 · 0 · 6 tables · 28 not counted) — counts that moved are printed.
- Land Ownership preview: 1,500 features, `exceededTransferLimit` true; count ≥ 50,000.
- The image preview returns two different PNGs for two boxes.
- The type gate: a table from §4.4 is excluded; a feature layer is counted.
- Nominatim answers Paradise and Lancaster with the §4.1 boxes (± 0.001°).
- A Paradise coverage run on today's `ca` catalogue completes (no cap in the test) and prints its line; the
  §4.4 terms all present.

**Offline suite (`test-render.mjs`)** — `node --check` every `.mjs` first, then the pure functions on saved
fixtures: one per reach state (200 JSON · 200 + error 499 · 200 + error 400 · 404 HTML · 200 HTML · DNS ·
timeout); `resolveLayer` (index given · one layer · several layers with a table first); `licenceClass` on the
four classes; template values dropped; `shelfOf` and the inferred flag; `serviceKey` folding; `mergeSources`
(feed + crawl, FS/MS twin dedupe, two-miss removal); `coverageCandidates` (box filter, no-box kept, type gate,
smallest box first, cap 400, Continue); `coverageLine` with every term on a fixture run and a zero run;
`rankByCoverage`; `toLayersJson` (attribution + licence on each layer, vector basemap as `VectorTileLayer` +
`styleUrl`, the SR-2 note); `toDcatCatalog` (accessURL not downloadURL, no inferred value in a field, `_gaps`,
withheld internal rows); `toCoverageCsv` (SR-2 line 1); share-link round trip; the forbidden strings absent;
the designed states rendered from the page model.

**Browser suite (`drive.mjs`, real headless Chrome over CDP, `CDP_PORT=9186`)**:
- First paint: rail with the crawl chip and counts, the footer line, the map; screenshot light and dark.
- `runMapControlsConformance({ tools: { draw: true }, expect: { minLayers: 0, scale: { units: "both" } } })` — counts into
  the total; the open basemap gallery screenshotted (Follow the theme · Recommended · More basemaps, 33).
- Theme swap `vt-gray` ↔ `vt-gray-dark`, previews repaint; **no OpenFreeMap request** in the network log.
- Hover a card → a preview source appears with features; leave → removed; pin → stays and is in the Layers
  drawer; the cluster is never covered by the rail, the dossier or the tray.
- Esc order (§2.4) step by step; the rail grip by drag and by arrow keys.
- Place *Paradise* → map frames the box, the coverage line appears with every term, the rail re-orders,
  *Continue* advances the run; draw a polygon → *Count here* works; Esc aborts a run.
- **SR-1:** block the host of one pinned dataset with `Network.setBlockedURLs`, *Re-read* in the dossier →
  last-good kept and *"unreachable as of hh:mm"*; a coverage run with that host blocked lists it under *not
  counted*.
- **SR-6:** every dossier shows a licence row (a stated licence or *"licence not stated"*); every download
  link's host is the publisher's.
- **SR-7:** the request log during a place search holds **one** geocoder request carrying only the typed text;
  no request to any host other than `localhost`, the basemap hosts, Nominatim and the dataset hosts.
- Exports: each file opens and begins with the SR-2 line; `layers.json` parses and every operational layer
  carries attribution; the DCAT export parses, uses `accessURL` for the REST endpoint and lists `_gaps`.
- Share link: reload restores catalogue, pins and view.
- Phone 390 px: bottom sheet, no horizontal scroll, cluster visible.
- Contrast re-measured in the page (≥ 4.5:1 both modes).
- **Demo path:** the three moments of §2 (orient + hover → Paradise coverage → pin three + export), each
  screenshotted to `shots/demo-1…3-*.png`.

**General checks, every app**: every local state says *"local — not shared"* and its export opens · no
seeded record (nothing is generated) · the not-of-record line on screen and in every export · vintage (crawl
date + fetch time) on every figure · no distance claimed · no silent truncation (rail pages, preview cap,
coverage cap) · the standard cluster in order, full gallery, `check-drift` OK · the demo-path screenshots.

**Sector checks (SR-1, SR-2, SR-3, SR-6, SR-7, SR-8):** crawl chip + fetch line + the forced-failure test
(SR-1) · the SR-2 line everywhere · an origin glyph on every title, shelf and dossier value; no inferred value
in a DCAT field (SR-3) · licence + attribution on every dossier and every `layers.json` layer, downloads at the
publisher (SR-6) · the request-log test and the withheld-row export test (SR-7) · About lists the standards
(SR-8). **Old vs new (GD.21):** v1 (kept read-only by the project) is served on port 8188 and compared with
v2 on the §1.6 list — nothing v1 did well is lost without a reason here.

### 6.1 As built — final counts and honest limits

*Written at GD.22 (2026-11-17).*

**Suites (all re-run 2026-11-17, 13:02–13:09 local):** live `test-atlas.mjs` **98/98** (2,836 requests, 363 s; the
uncapped Paradise run 260 s) · offline `test-render.mjs` **296/296** · browser `drive.mjs` **360/360**, 0 skipped,
map-controls conformance **21/21** included (269 s; first paint 1.8 s; 2,390 requests seen). `check-drift` OK,
`@strata/map-controls` 1.0.4 (40 files). **0 OpenFreeMap requests**; no host outside localhost, the basemap
catalog, Nominatim and the catalogued dataset hosts; no POST body; console clean except the expected
`ERR_NAME_NOT_RESOLVED` on the utility's dead host.

**Figures today.** Catalogues: `ca` 6,348 datasets (4,020 authored from S1 + 2,328 inferred from the S2 roots;
4,682 feature layers · 276 tables · 654 MapServer-only · 1,311 no service · 4 unreachable) · `ca-utility` 47
(13 feature layers · 6 tables · 28 unreachable). Lancaster on `ca-utility` = §4.4 exactly: *13 have features here
· 0 none · 6 tables not counted · 28 not counted (unreachable 28) · checked 47 of 47*. Paradise on `ca`, uncapped:
*1,409 have features here · 1,257 none · 155 tables and 171 image-only or query-off layers not counted · 88 not
counted (unreachable 84 · forbidden 1 · not found 3) · checked 3,080 of 3,080* — larger than §4.4 by design (the
app's candidates add the crawled S2 services and the queryable MapServer layers to S1's feature layers); the
capped first run in the browser read *112 · 262 · 155 + 171 · 26 · checked 726 of 3,080 — capped, not complete*.
The live suite printed 4 differences from §4 (data moved, not failures): S1 parsable boxes 3,593 vs 3,628; the
State Geoportal services root **answered** today (1 FeatureServer / 18 MapServer) where §4.2 recorded a connect
timeout; the Paradise line above.

**Corrections made at GD.20–GD.21, now in this recipe:** FeatureServers with Query off (200 + `error 400` "not
supported") are gated as `no-query`, not "not found" — the term reads *"image-only or query-off layers not
counted"* (§2.6, T-12); the place box asks Nominatim for `limit=10` and keeps the first result inside California
(§3 S5, T-13); the conformance runs with `scale: { units: "both" }` (§2.4); the dead utility host reads *host not
found* in Node and may read *connect timeout* in the browser (§2 moment 2, T-14); *Open map* does not ship (§2.1);
the phone header wraps to three rows (§2.1). `VERSIONS.md` corrects the archive note on v1 (English only,
authored OpenFreeMap — not EN/AR, not CARTO).

**Screenshots looked at (GD.22):** first paint light + dark, the open basemap gallery (Follow the theme on,
Recommended, 33), demo-1 orient (hover preview *"1,500 of 57,404 drawn"* + legend), demo-2 Paradise (Nominatim box
in the free part of the map, the capped line with every term), demo-3 export (three pins in the tray, the Export
list with five files and the SR-2 note), SR-1 unreachable (last good kept, red reason line), phone 390 dossier.

**Honest limits.**
1. Coverage is counted live from public hosts, so counts move between runs (Paradise: 1,404–1,409 features,
   78–88 unreachable across three runs on 2026-11-17). The line always names what it did not count; it is never
   a complete inventory of a place.
2. A run is capped at 400 candidates (12 in flight, 9 s each, one retry); a full Paradise count needs *Continue*
   about eight times. The uncapped figure above comes from the live suite.
3. Spatial matching starts from each record's own box; a record with no parsable box is kept as a candidate but
   cannot be pre-filtered, and a wrong box in the record is the publisher's.
4. Shelves are inferred from keywords and marked ◇; 2,328 `ca` records are inferred from service directories
   (title, publisher, type only) and never fill a DCAT field.
5. Previews draw at most 1,500 features (*"first 1,500 of N"*); image layers preview as a MapServer export.
6. The place box takes the first California result for the typed text — no picker for ambiguous names.
7. `catalog.json` 8.4 MB loads at first paint (1.8 s on localhost); `details.json` 11.5 MB loads only when a
   dossier or an export needs it. A slow link will feel the first file.
8. 28 of the utility feed's 47 datasets sit on a host that no longer resolves; they stay listed as ⊘ unreachable
   (never zero) until two consecutive crawls miss them.
9. On a phone the dossier sheet (up to 85 vh) covers the map; the header takes three rows at 390 px.
10. In dark mode MapLibre's attribution pill stays white — a `@strata/map-controls` gap (harvested), not themed
    per app.
11. *Open map* is not shipped; the take-away is the `layers.json` export (ESRI Web Map JSON).

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

New entries for the troubleshooting catalogue (they go in through the sector's shared harvest, not edited
here):
1. **A geometry filter on a table returns every row** (T-4) — gate coverage by layer `type`.
2. **A DCAT-US distribution can stop at the service** (T-3) — resolve the layer; never append `/0`.
3. **Most services on a state's roots are in no DCAT feed** (T-5) — merge crawl + feed and mark origins.
4. **Unresolved `{{…}}` template values in Hub feeds** (T-6).
5. **Downloads in a Hub DCAT feed are listed as `accessURL`** (the Hub download API), and Hub serves cached
   files — name them as the publisher's downloads, never as live extracts.

Library gaps (report, do not fix): `coverage-search`, `layer-tray`, `service-health` widgets; a DCAT-US
catalog writer and a JSON-LD helper in `@strata/schema` (only a `dcat?` type exists); a catalogue-crawler
script or skill; a `geo-atlas` template.

---

## 8. Sources

**Data (read 2026-11-17).** The California State Geoportal DCAT-US 1.1 feed; the services directories of the
ten state roots of §4.2 (State Geoportal, Caltrans, DWR, CAL FIRE on-premises and hosted organisation, Cal OES
hosted organisation, Department of Conservation, CPUC, City of Los Angeles, State Water Resources Control
Board); an investor-owned utility's public DCAT-US 1.1 feed; each dataset's ArcGIS REST layer; OpenStreetMap
Nominatim. After the sector's shared-harvest merge these are listed in
`.private/data_sources/data_sources_ca.md` under *ArcGIS servers (roots)*, *Hosted ArcGIS Online orgs* and a
new *Catalogue feeds (DCAT-US)* subsection, with the traps above.

**Standards.** DCAT-US 1.1 (Project Open Data Metadata Schema v1.1, resources.data.gov) — catalog, dataset
required and required-if-applicable fields, distribution `accessURL` vs `downloadURL`. schema.org/Dataset.
OGC API – Records – Part 1: Core 1.0.0 (named, not served). ESRI Web Map JSON (`operationalLayers`,
`baseMap`, `initialState`). ArcGIS REST API — services directory, layer resource, `query` (`returnCountOnly`,
geometry filter, `f=geojson`, `outSR`), MapServer `export`. California open-data handbook (licence
guidance). OpenStreetMap Nominatim usage policy.

**Benchmarks (read 2026-11-17).** ArcGIS Hub (federation, download settings) · CKAN (data viewer, DataStore)
· ckanext-spatial (spatial search) · data.gov catalogue · Socrata developer endpoints · Opendatasoft/Huwise
(map visualisation, Explore API) · GeoNetwork 4.2/4.4 (map viewer, discovery) · GeoBlacklight + OGM Aardvark
· Koordinates (find and export, query API) · Felt (upload, refresh, share) · Overture Maps Explorer docs ·
Microsoft Planetary Computer Explorer doc · Source Cooperative · data.world.

**Library.** `strata/docs/guide/building-apps.md` §1 · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` · `recipes/COMPONENT-MANIFEST.md`
§3b / §6c · `recipes/README.md` "Recipe anatomy" · `@strata/map-controls` README.
