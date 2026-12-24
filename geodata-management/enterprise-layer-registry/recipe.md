# Recipe — Enterprise Layer Registry (Geodata Management)

> State: RECIPE COMPLETE (study and recipe 2026-11-16).
>
> §1 written at GD.05 (2026-11-16). §2–§8 written at GD.06 (2026-11-16), re-probing the sources they cite (§4.5). Binding inputs: the sector's positioning
> (boundaries, sector rules SR-1…SR-8, buyer brief), the allocation (purpose, sector-rule rulings, template,
> inline pack) and the GD.03/GD.04 probe of the California estate. No old recipe exists for this app; the
> published website line is the only prior copy.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **Across an organisation's whole ArcGIS estate — several ArcGIS Server roots and hosted organisations —
> what layers exist, on which host, is each host reachable today, when was each layer last edited against
> the cadence its owner states, and which layers are near-duplicates of each other?**

Every layer sits in exactly one **reach state** and, where it can be judged, one **freshness state**. They
are the app's classifiers, never a score:

| Reach state | What the wire said | Why it is its own state |
|---|---|---|
| **Reachable** | `f=json` answered with layer JSON | The only state in which anything else about the layer is judged |
| **Unreachable since hh:mm** | Timeout, connection reset, 5xx — **after a retry** | A single failure is not a fact: 33 of 33 failures under load recovered on retry (GD.04) |
| **Challenge page** | HTTP 200 with an HTML body (a web-application firewall) | Looks like success to a status check; it is not a layer |
| **Forbidden / token required** | 401 / 403, or ArcGIS error 499 inside a 200 | The layer exists and is secured — never "missing" |
| **Gone** | Listed in the previous crawl, absent from **two** consecutive listings | One listing can drop a whole folder transiently (GD.04: the State Geoportal listed 0 services once) |

| Freshness state (judged only when reachable) | Rule (visible config, SR-5) |
|---|---|
| **Within cadence** | last data edit ≤ the stated cadence (customer cadence table) or, absent one, the named fallback threshold |
| **Stale** | last data edit older than that cadence / threshold |
| **Inconsistent read** | a later read returned an *earlier* edit date than one already seen — kept as the maximum seen, flagged, never treated as an edit |
| **No cadence to judge** | the stated cadence is `irregular`, `asNeeded`, `notPlanned` or `unknown` (DCAT-US / ISO 19115 vocabularies, §1.3), so the layer is never stale and is counted separately |
| **No edit date published** | the layer carries no `editingInfo` (most on-premises services) — counted separately, never stale |
| **Not checked** | outside the scan (capped, filtered, secured) — counted separately |

The published line — *"One internal registry of every spatial layer, owner, refresh and consumer"* — is
answered as **inventory + reach + freshness + near-duplicates**. *Owner* is shown where it is read (the
portal item's owner) or authored (the customer's file), else "not stated". *Refresh* is the stated cadence
against the measured last edit. *Consumer* has **no keyless public source** anywhere in the estate, so it is
a lane the customer loads from their own usage export; in the demo it is empty, with that citation.

### 1.1 The decision it drives, and who makes it

- **Decision:** for each layer, at the data-governance meeting — **retire** it (gone, duplicated, years
  unedited with no stated reason to persist), **re-own** it (owner not stated, or the owner has left),
  **refresh** it (stale against its own cadence), or **consolidate** it (a near-duplicate group across hosts
  or inside one host). The meeting acts on *rows*, so the output is a list: the registry and a stale /
  duplicate / unreachable list, each row carrying its evidence and its fetch time.
- **Who decides:** the **GIS manager or data-governance lead** at a data-rich enterprise — a regulated
  utility that must answer a regulator's "list every layer you maintain", or a data vendor whose product is
  a refresh-cadence estate — who chairs that meeting and owns the remediation budget. The **user** is their
  GIS administrator or data steward, who today assembles the list by hand from portal item pages, a server
  manager and a spreadsheet.
- **Cadence:** monthly or quarterly with the governance cycle, and on demand the week an auditor or
  regulator asks. Between meetings the registry is re-crawled; the decision is not.
- **Market:** US-California. **The market is where the data is verifiable, not necessarily where the buyer
  is.** The buyer's own estate is private; the demo estate is the public California ArcGIS servers (the
  State Geoportal, Caltrans, DWR, CAL FIRE on-premises and hosted, Cal OES hosted, the Department of
  Conservation, CPUC, the City of Los Angeles, the State Water Board), labelled **stand-in** on every screen
  and export. English only.

### 1.2 How the market does this today — benchmarks read 2026-11-16

Each page was opened on the date above in a research pass, and one page (DCAT-US 1.1) was re-opened and
checked by hand. Claims are the vendor's own words. Columns: **REST** = reads ArcGIS REST services and
layers directly · **Fresh** = compares an update date with an expected cadence · **Dup** = detects near-duplicates ·
**Reach** = tracks whether a host is reachable · **Use** = consumers or lineage.

| Product (page read) | What it inventories, as read | REST | Fresh | Dup | Reach | Use |
|---|---|---|---|---|---|---|
| **Collibra — "ESRI ArcGIS to Collibra" integration** (Collibra Marketplace) | Ingests "ArcGIS Endpoints, Folders, Services, Layers, Fields, Code Sets, Code Values and Spatial References". It is a community template offered "as is", outside the commercial agreement (v1.0.10, May 2024) | yes (template) | — | — | — | "lineage diagrams" |
| **Alation** (2025.3 connector support matrix) | Connectors cover RDBMS, BI, file-system and ELT tools. ArcGIS is not listed | no | — | — | — | — |
| **Atlan** (supported sources; data contracts) | Contracts "define and track data quality expectations, service level agreements". No ArcGIS source found (the page is built by script, so absence is not confirmed) | not found | SLA on tables | — | — | — |
| **Microsoft Purview** (data map sources) | Lists no GIS sources. Each source has a lineage column. The page says data governance is in "maintenance mode through November 12, 2027" | no | — | — | — | lineage |
| **DataHub** (integrations; freshness assertions) | Its freshness assertion checks "whether a Table on the Data Warehouse has been updated". It is a paid Cloud feature, not open source. No ArcGIS source | no | tables, paid | — | — | lineage |
| **OpenMetadata** (connectors; data-quality tests) | The "Table Data to Be Fresh" test takes a datetime column and a "maximum age". This is the nearest match to *edit date vs cadence*, but it runs on warehouse tables. No ArcGIS connector | no | tables | — | — | lineage |
| **ArcGIS Monitor** (introduction; observers) | "information about system health, usage, and performance". Observers include "Check - Service", "Check - Remote Service" (ArcGIS Online and remote Server) and "Inventory - ArcGIS Server" | own deployment | — | — | **yes** | usage |
| **ArcGIS Online organisation reports** (report fields; Esri KB 000026831) | The item report has Owner, Date Created, "Date Modified (the most recent date the item was edited)", views, share level and Date Last Viewed. The KB separates the item "Updated" date from "Data Last Updated" | one org | item date only | — | — | views |
| **ArcGIS Data Pipelines** (scheduling) | Runs refreshes "from every 15 minutes to monthly", with the status Completed / Failed / Paused. It *performs* a refresh; it does not audit whether layers are fresh | its own | schedules | — | run status | — |
| **GeoNetwork 4.4** (harvesting) | Has 16 harvester types and none is ArcGIS REST. Harvesting "is a scheduled process, so local copy and remote metadata are kept aligned" | no | — | — | — | — |
| **Koordinates** (ArcGIS REST source; scheduled updates) | "can scan it for layers". Re-imports daily, weekly or monthly, and "If they haven't changed, nothing happens". It can update only "if Koordinates can reach the source" | **yes** | re-import | — | partial | — |
| **GeoSeer** (about) — *added* | Crawls OGC services (WMS/WFS/WCS/WMTS) and post-processes them, "removing duplicate datasets". The page does not mention ArcGIS REST | not stated | — | **yes** | — | — |
| **The GIS manager's layer spreadsheet** | The list of record in practice: one row per service, filled by hand from portal item pages and the server manager | manual | manual | manual | — | manual |

Not read (failed to load or not reached): ArcGIS Enterprise portal reports, ArcGIS Hub, GeoNode's ArcGIS
REST harvester (404), and the remaining entries on the sector roster (data.world, VertiGIS/Geocortex
Analytics, Voyager).

**What the benchmarks teach the design.**

1. **No product reads all four things together.** None of the pages read combines (a) a cross-host
   ArcGIS REST inventory, (b) each layer's own edit date against a stated cadence, (c) near-duplicates
   across hosts and (d) reach split into challenge / forbidden / unreachable. **That combination is the
   gap.**
2. **The enterprise catalogues do not reach the GIS estate.** Collibra reaches it only through an "as is"
   community template. Alation, Atlan, Purview, DataHub and OpenMetadata list no ArcGIS source. Their
   freshness tests (DataHub, OpenMetadata, Atlan contracts) are the right *idea* (maximum age against a
   stated expectation), but they run on warehouse tables. This app applies that idea to layers. It sits
   beside the catalogue and never replaces it (SR-2).
3. **Esri's own tools split the job and use the wrong clock.** Monitor watches health in a deployment the
   customer runs. Organisation reports list one organisation's items with the *item* modified date, and
   Esri's own KB separates that date from "Data Last Updated". Data Pipelines schedules refreshes rather than
   auditing them. So the registry reads the layer's data-edit date and names the field, and shows the item
   date only as a labelled second column.
4. **Duplicates are a crawler concern (GeoSeer), not a governance one.** Nobody hands the owner a
   *suggested* duplicate group with its method. This app does, and marks the group as inferred.
5. **Reach is either a monitoring metric or a silent failure.** Koordinates skips an update if it cannot
   reach the source. Monitor alerts on it. No inventory keeps an unreachable layer as a row with its
   last-good read, and that is SR-1 here.

### 1.3 The standards it answers — read 2026-11-16

| Standard / instrument | What it says (as read) | What it means for this app |
|---|---|---|
| **DCAT-US 1.1** (Project Open Data metadata schema; resources.data.gov, re-read by hand) | `accrualPeriodicity` is optional: "The frequency with which dataset is published." It "Must be an ISO 8601 repeating duration unless … completely irregular", in which case the value is `irregular`, and it has no start or end date (e.g. `R/P1M`). `modified` is required in every record: "Most recent date on which the dataset was changed, updated or modified"; continual updates may be written `R/P1D` | The **stated cadence** has a published shape: the customer's cadence table takes ISO 8601 repeating durations or `irregular`, and the registry exports them that way. The probe found `accrualPeriodicity` in **none** of the three California DCAT feeds (Geoportal 4,020 · SCE 47 · data.ca.gov), so the demo has no stated cadence. It says so and applies the named fallback threshold (SR-5) |
| **DCAT-US 3.0** and **W3C DCAT 3** | DCAT 3: the frequency "gives the rate at which the dataset-as-a-whole is updated". DCAT-US 3.0: `accrualPeriodicity` is still optional and also accepts ISO 19115 maintenance codes or Dublin Core frequency terms. `modified` drops to *Recommended* and is redefined as "Most recent date when the dataset's actual data changed, not just metadata" | The newer standard draws the same line this app draws: **data change, not metadata change**. The cadence parser accepts all three vocabularies |
| **ISO 19115-1 `MD_MaintenanceFrequencyCode`** (ISO/TC 211 codelist XML) | Fifteen values: continual, daily, weekly, fortnightly, semimonthly, monthly, quarterly, biannually, annually, biennially, periodic, asNeeded, irregular, notPlanned, unknown | `notPlanned`, `asNeeded`, `irregular` and `unknown` **cannot be stale**. A layer with one of these codes is shown as "no cadence to judge", never as within cadence or stale |
| **ArcGIS REST — layer `editingInfo`** (Esri's REST help shipped with ArcGIS Server, read from a public server's `?f=help`; the developer site blocked the reader) | "lastEditDate indicates the last time a layer was edited. This value gets updated every time the layer data is edited **or when any of the layer properties change**." ArcGIS Online hosted layers carry `editingInfo`; on Enterprise only certain data-store configurations do. `dataLastEditDate` / `schemaLastEditDate` are present in live JSON, but **no Esri definition was found** | `lastEditDate` also moves on a property change, so the registry prefers `dataLastEditDate` and falls back to `lastEditDate`. It names the field used, and the definition of `dataLastEditDate` is recorded as *inferred from the field name and Esri KB 000026831*. The help's "only on hosted / some Enterprise" matches the probe (on 1,318 of 1,332 hosted layers vs 5 of 1,336 on-premises layers) |
| **ArcGIS REST — services directory and errors** (the wire itself) | `services?f=json` lists folders and services. A secured folder answers HTTP 200 with `error.code 499 Token Required` | Reach is decided from the body as well as the status code: a 200 carrying an error or an HTML page is not "reachable" (SR-1) |
| **The buyer's corporate data-governance policy** | Not public; the customer supplies it | This is the policy that sets cadences and owners. It enters only as the customer's local cadence table and owner file (SR-7) |

Named for §8, not quoted here: ISO 19115-1 `MD_MaintenanceInformation` beyond the frequency element, ISO
19157-1 (context only: this app makes no quality claim), and the Esri `dataLastEditDate` definition (to be
re-sought at GD.06).

### 1.4 Honest scope — and the write rule

- **Read-only, never the system of record (constraint 7; the sector's "all read-only" note is stricter and
  wins).** The app reads `f=json` on each service and layer, the portal item JSON for hosted layers, and
  any DCAT feed the estate publishes. It never edits a layer, an item, an owner, a sharing level or a
  schedule, and it has **no write-back path, not even an optional one**. The customer's service list,
  cadence table, consumer file, steward notes and saved views live in the browser, labelled "local — not
  shared", and leave only as exports the owner applies in their own register or enterprise catalogue.
  **The question is fully answerable read-only** — nothing in it needs a shared write — so the write rule
  reshapes nothing here.
- **Not of record (SR-2):** not the catalogue of record (the organisation's ArcGIS Enterprise portal or
  ArcGIS Online organisation, or its enterprise data catalogue), not an access-control or permission system,
  not a records-retention schedule, not a monitoring system of record for uptime. The persistent line is
  **"Read-only inventory — not the catalogue of record"**, on every screen state, CSV line 1, JSON
  `metadata` and PDF footer.
- **Reach is a state, last-good is kept (SR-1).** Every row carries the crawl time and its own fetch time.
  A failed re-read keeps the last-good record with "unreachable as of hh:mm" and the reason; "unreachable"
  needs a retried failure; "gone" needs two missing listings.
- **Freshness is the app's own, and it is honest about the clock (SR-3, SR-4, SR-5).** The edit date is
  **read** (`editingInfo.dataLastEditDate`, else `lastEditDate`, named which); the cadence is **authored**
  (the customer's table) or the **named fallback threshold** (24 months in the demo, shown as config);
  an observed cadence measured from two reads is **inferred** and labelled so. Where a layer publishes no
  edit date — 1,331 of the 1,336 on-premises layers read at GD.03 — the row says "no edit date published"
  and leaves the stale denominator; it never falls back silently to the portal item's `modified` (an
  item-record date, not a data-edit date — shown as a separate, labelled column where read).
- **Near-duplicates are inferred and say how (SR-3).** A duplicate group is a **suggestion** from a named
  method — normalised service name, overlapping extent, field-schema match — with the method printed beside
  the group. The app never declares which copy is authoritative.
- **Owner and consumer are never invented.** Owner: read from the item, or authored in the customer file,
  or "not stated". Consumers: customer file only; empty in the demo with the citation "not available from
  public metadata — load your usage export".
- **The inventory stays inside (SR-7).** A customer service list loads locally and no row is sent to a
  third party — no geocoder, no analytics, no tile host receives a service address or owner name. Secured
  services are read only with the user's own short-lived token, never stored or printed.
- **What it does not answer (named, by product name only):** how complete each layer's metadata is against
  a profile (the sector's **Metadata & Alias Governance** app); a public page per dataset, previews on hover
  or downloads (the sector's **Open-Data Hub Portal**); whether a feature or geometry is correct (no
  ISO 19157 quality claim of any kind).

### 1.5 The new number — the demo story's "aha"

What the benchmarks cannot say, because none of them reads the ArcGIS REST edit clock across hosts nor
treats an unreachable host as a row: **one estate-wide line, every count with its denominator and the rest
counted separately.** On the California stand-in estate as probed on 2026-11-16 (GD.03 13:26–13:55, re-read
GD.04 14:07–14:35):

> **"2,745 services on 10 hosts. Of the 1,323 layers that publish an edit date, 653 have not been edited in
> more than two years (fallback threshold — no cadence stated). 1,345 layers publish no edit date and are
> not judged. 263 near-duplicate groups (583 services) inside hosts, 6 across hosts by name. 9 services failed the
> first read and 2 still fail after retries (one token-gated, one 404); 913 of July's 2,339 catalogued
> layers gone or gated since."**

> **The figure under this recipe's own rule** (§2.6 applied to a crawl of the §3 roots, 2026-11-16 15:14–15:17
> UTC, hosted re-read 15:42Z): **"2,745 services on 10 hosts (9 with rows — CAL FIRE on-premises' listing
> failed). 703 of 1,377 judged stale against the 24-month fallback; 1,367 publish no edit date — not judged; 69
> duplicate groups inside hosts + 6 across (251 services), 210 FS + MS twins not counted; 1 service not readable
> (token-gated)."** The probe line above uses a rougher rule: the recipe's rule excludes FS + MS twins, includes
> the observed re-read and keeps last-good, so the two are not a contradiction.

Two facts from the re-read make the number defensible rather than naive, and are themselves part of the
aha: (1) a cadence is **observable** without anyone stating it — 20 hosted layers moved their data-edit
date within 46 minutes, most on an hourly step — so the registry can show "observed ≈ hourly (inferred)"
beside "stated: none"; (2) the same layer JSON returned an **earlier** edit date on a later read for 106 of
1,299 layers (8 on the data-edit date, one by six years), so a single read is not a freshness fact — the
registry keeps the maximum seen and flags "inconsistent read". A spreadsheet or a catalogue that stores one
`modified` value per item cannot show either.

The demo's three moments: **orient** (the table of every layer by host, reach chips, crawl-date chip,
footprints on the map) → **aha** (the saved views "stale beyond cadence", "duplicate groups",
"unreachable today", each with *n of N judged*) → **export** (registry CSV + stale / duplicate /
unreachable list, opening with the not-of-record line and "stand-in").

### 1.6 Salvage

No old recipe and no old app exist for this pick (the old project's folder is empty, so no archive is made).
Reused as input only: the website line above; the sector's GD.03/GD.04 crawl (the per-host counts, the
reach fixtures, the near-duplicate normalisation); and the pattern — not the silhouette — of the read-only
`triage-console` table from other sectors.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**Metadata & Alias Governance** (this sector's second new app) is the producer's pre-release check: for a
chosen set of tens of layers, it reads each layer's metadata record element by element against a named
profile and drafts the fixes. It owns completeness — descriptions, aliases, licence, attribution, extent —
and the five-state element legend. That forbids this app any completeness or readiness score, any
per-element legend and any pager through records. Freshness runs the other way: only this app judges
"stale"; the governance app lists an edit date only as an element that is present or absent. A layer passes
from one to the other only by an exported list, never a live link.

**Open-Data Hub Portal** (this sector's rebuilt app) is outward discovery: a visitor finds, previews and
uses a published dataset. It owns the floating catalogue rail, hover previews, the pinned-layer tray,
shelves, the per-dataset dossier, downloads and the API playground. That forbids all of them here. This
app's unit is a *service in an estate*, not a *dataset for a visitor*; its map shows extents coloured by
state and at most one live preview of the selected row, and it has no public page and no download.

**Disaster Data Exchange** (emergency management) shares datasets between named parties for one event,
with access tiers. This app shares nothing and models no access: it never shows or changes who may see a
layer.

**Nature Interface Screening** (environment) uses the same table-first template for locations against
nature criteria. Same silhouette family in another sector is allowed; this app's columns are reach, last
edit, cadence and duplicate group — no criteria matrix and no graded levels.

**Every other sector consumes this one** at the data layer — the same California services appear in their
catalogues. That is overlap by design, not a collision: they read layers to answer their own question; this
app reads the estate to govern it.

**Verdict:** the pick stands, and two study findings reshape the design within the allocation without
invalidating it. (1) **Freshness runs on the layer's data-edit clock, keeps the maximum seen and has an
"inconsistent read" state.** `lastEditDate` also moves on property changes, and a later read can return an
earlier date. (2) **Cadence takes ISO 8601 repeating durations and ISO 19115 codes, and `notPlanned` /
`asNeeded` / `irregular` / `unknown` are never stale.** Because no stated cadence exists in the California
estate, the demo shows "stated: none" with the named 24-month fallback and an *inferred* observed cadence
beside it. No shared write is needed. No drop, merge or fallback is proposed.

## 2. UI design spec

`Template: triage-console`, read-only **"registry desk"**. Family: **table-first**. The map fills the upper
part (about 55 % of the height) with a detail panel docked on its right; the **big table** fills the width
below. The table is the product: the governance meeting acts on rows, and the export is a list. There is no
status queue and no record write; every cell is **read from the wire or computed from what was read**, never
edited. The only marks a user makes — a steward note and a "for the meeting" tick — are local and exported.
Light theme by default (a working table read for long stretches); §6 screenshots check it against dark.

**The signature loop.** One row per **service** in the estate (the unit an administrator retires, re-owns or
refreshes), carrying the facts of its **first layer** (layer 0: geometry, extent, OID, edit clock) and the
service's layer and table counts — the detail panel lists every layer by name. Columns: **host · service ·
type · layers · geometry · reach · last data edit · cadence (+ origin) · freshness · duplicate group ·
owner (+ origin) · licence · consumers · fetched**. Quick filters (host ▾ · reach ▾ · freshness ▾ ·
duplicates ▾ · text) narrow the table and the map together. **Saved views** — *Unreachable today* · *Stale
beyond cadence* · *Duplicate groups* · *No edit date published* · *All* — each print their count against
the number of services that could be judged, with the rest counted separately. Click a row → the map frames
the service's **extent footprint** and flashes it (`rowSelect` → `zoomTo` + `flash`); click a footprint →
its row is selected (`featureSelect` → row). The detail panel shows the full read of the selected service:
every value with its origin glyph (read · authored · inferred) and its fetch time, the edit clocks (data ·
schema · `lastEditDate`) with the field named, the max-seen history, the duplicate group with its method,
and **Re-read now** (a live `f=json` from the browser; a failure keeps last-good). **Export** writes the
registry and the current view's list.

**The three demo moments this must make possible.**
1. *Orient.* The app opens on the table and the map: **2,745 services on 10 hosts** (the count is whatever the
   newest crawl read — §4.1 is the reference), the stand-in badge *"stand-in: public California ArcGIS
   servers play your estate — load your own service list to replace it"*, the crawl chip *"crawl
   2026-11-16 15:xx–15:yy · 10 hosts · 2 listings retried"*, reach chips per row, footprints by state on
   the map. The header line reads *"2,745 services · 10 hosts · read 2,741 · not reachable 4 · crawl
   <date>"* (as measured).
2. *The aha.* The presenter clicks the saved views in turn. **Stale beyond cadence:** *"703 of 1,377 judged
   not edited within cadence (fallback 24 months where none is stated) · 1,367 publish no edit date — not
   judged · 0 judged on a stated cadence"*. **Duplicate groups:** *"69 groups inside hosts · 6 across hosts ·
   251 of 2,745 services — inferred (normalised name; extent and schema checked where read) · 210 same
   service published twice (FS + MS), not counted"*. **Unreachable today:** *"1 of 2,745 services not
   readable at their last read · secured 1"* — then **Re-read these** retries it live and the line updates
   (*"re-read 1 — 0 recovered, 1 still fail"*: the one row is token-gated). *(Expected figures: the §2.6 rule on a crawl of
   2026-11-16 15:14–15:17 UTC + re-read 15:42Z. The GD.03 probe's 653 / 1,323 · 263 groups (583) · 9 → 2 used a
   rougher rule: no FS + MS pairing, no last-good re-read; §1.5 keeps those as the probe figures.)* One click on a Cal OES hourly layer shows *"observed
   ≈ hourly — inferred from 2 reads (no cadence stated)"*; one on a layer with a backward read shows
   *"inconsistent read — kept the maximum seen (2026-11-09 16:04), a later read returned 2020-10-31"*.
   (Numbers move with each crawl; the build re-measures them. The §1.5 comparison
   with an earlier July catalogue is **not reproduced** by this app — *gone* needs two of this app's own crawls.)
3. *The export.* **Export ▾** → *Registry CSV · Registry JSON · This view (CSV) · Meeting one-pager
   (PDF)*. Every file opens with *"Read-only inventory — not the catalogue of record"* and *"stand-in:
   public California ArcGIS servers"*, the crawl window, and the rule in force (fallback 24 months).

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. It reads what servers, portals and catalogues
> publish about their layers and shows where each value was read from and when; it never edits a layer, a
> metadata record, an alias, a licence, a sharing level or a feed, and it never publishes. Everything the
> user builds in it — a service list, a cadence table, notes, draft fixes, a shelf of pinned layers — lives
> in the browser, is labelled "local — not shared", and leaves only as an export the owner applies in their
> own system. An organisation's internal layer list, service addresses and owner names are never sent to any
> third-party service. Every metadata value says whether it was read, authored or inferred; a value that is
> missing, empty, unreadable or not checked is shown as exactly that, and only what is present is scored.
> Every score names its profile and rule. Every catalogue shows its crawl date and every live read its fetch
> time; an unreachable server is a state, never an empty row. Licences are shown as the publisher states
> them, or "not stated", and downloads point at the publisher. Demo estates are real public California
> servers labelled "stand-in"; any generated annotation is labelled "SYNTHETIC-DEMO" and never counted.
> Every map carries the standard map controls — the fixed top-right cluster and the full keyless basemap
> gallery — untouched. California data, English only.

**General rules restated.** **No shared write path and no write-back at all** — not even optional (this
sector's apps are all read-only; the export is how a decision leaves). **Never the authority** — the line
below on every screen and export. **Seeded state** — none: the stand-in estate is real public servers, read
live; consumers are empty with a citation; nothing is generated. **Vintage on every figure** — the crawl
window on every count, the fetch time on every row, the edit date's own field named. **"No data here" is a
designed state** (§2.6). **Distance** — none is computed; footprints are the services' own published
extents. **Never truncate silently** — every count prints its denominator and its excluded classes; the
table virtualises, never caps. **Keyless only** — a secured service is *forbidden (token required)*, never
substituted and never fetched with a demo key. **English only.**

**The sector rules, as this app binds them (SR-1…SR-8).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Crawl time, fetch time, last-good, unreachable is a state** (core) | Every row carries `crawledAt` (the crawl it came from), `fetchedAt` (its own last read) and `reach` ∈ {`ok` · `unreachable` · `challenge` · `forbidden` · `gone`}. `unreachable` needs a **retried** failure (timeout, reset, 5xx, non-JSON non-HTML body). `challenge` = **HTTP 200 with an HTML body**. `forbidden` = 401/403, or ArcGIS `error.code` 498/499/403 inside a 200. `gone` = ArcGIS `error.code` 400/404 inside a 200 (or HTTP 404 with an HTML or JSON body) **and** absent from two consecutive listings. A failed re-read keeps the last-good record and adds *"unreachable as of hh:mm — <reason>"* | Crawl chip in the header; reach chip per row (glyph + word + colour); *"as of hh:mm"* on every non-ok chip; the saved-view line | `crawled_at`, `fetched_at`, `reach`, `reach_reason`, `last_good_at` columns |
| **SR-2 Not of record** | *"Read-only inventory — not the catalogue of record, not an access-control system, not a records-retention schedule."* | Persistent footer, never dismissible; About | CSV line 1 · JSON `metadata.notOfRecord` · PDF footer |
| **SR-3 Provenance — read · authored · inferred** (core) | **Owner**: `read` from the portal item (`owner`), `authored` from the customer's annotation file, else *"not stated"*. **Cadence**: `read` from a DCAT `accrualPeriodicity` (none exists in the stand-in — §4.6), `authored` from the customer's file, `inferred` = *observed* from two or more distinct data-edit dates, else *"none stated"*. **Duplicate group**: always `inferred`, with its method. **Last data edit**: `read`, with the field named (`dataLastEditDate`, else `lastEditDate`). **OID**: read per layer (`objectIdField`, else the `esriFieldTypeOID` field) — never assumed | Origin glyph beside every value (● read · ✎ authored · ◇ inferred); the detail panel lists the field each value came from | An `<x>_origin` column beside owner, cadence, last edit, duplicate group, licence |
| **SR-4 Absent ≠ empty ≠ unread** (binds for owner / cadence / last edit) | Each of the three is one of: *present* · *present but empty* (`""`) · *absent from the record* · *not readable* (service not ok) · *not checked* (outside the crawl, or the item not fetched). Only *present* values judge freshness; the rest leave the denominator and are counted | The saved-view line always prints *"n of N judged · m not judged (by reason)"* | The same line in the CSV header block and the PDF; per row the state word, never a blank |
| **SR-5 The rule is named config** (binds for "stale") | Stale = last data edit older than the **stated cadence** × 1 (authored or read), else the **fallback threshold** (default **24 months**, editable in the Rule panel, kept in the URL). ISO 19115 `asNeeded` · `irregular` · `notPlanned` · `unknown` and DCAT `irregular` → *no cadence to judge* (never stale). The rule object `{fallbackMonths, graceFactor:1, clock:"dataLastEditDate>lastEditDate", version}` is hashed | Rule chip *"stale = older than stated cadence, else 24 months · rule 3f2a"*; Rule panel lists every term | `rule` + `rule_hash` in the header block; JSON `metadata.rule` |
| **SR-6 Licence travels** | Licence = the item's `licenseInfo` (stripped to text, first 120 chars + "…" with the full text in the detail) where the item was read, else the service `copyrightText` **as attribution only**, else *"licence not stated"*. Never inferred, never "public domain" by default | Licence column + detail | `licence`, `licence_origin`, `attribution` columns |
| **SR-7 The inventory stays inside** (core) | A loaded **service list** (CSV `url` per line, optional `owner,cadence,consumers`) and an **annotation file** are parsed in the browser; the app then reads only the hosts named in the list (inside the customer's perimeter) — **no request carrying a row goes to any other host**; the basemap and the app's own server are the only other origins. No geocoder, no analytics, no external fonts. A token typed for the customer's own secured services stays in memory, is sent only to the host it was typed for, and is never written to the URL, storage, logs or exports. **In the stand-in**, an owner value that is a personal account (contains `@`) is shown as *"named user (withheld in the stand-in)"* — public, but not ours to broadcast in a demo | *"Local — not shared · your list stays on this machine"*; stand-in badge | Exports of a loaded list are titled *"…-your-estate-…"*; the token never appears |
| **SR-8 Standards spoken** | ArcGIS REST (`f=json`, `editingInfo`, services directory, `error.code` semantics) · portal item JSON · DCAT-US 1.1 `accrualPeriodicity` / `modified` · DCAT-US 3.0 / DCAT 3 (`modified` = the data's change) · ISO 19115-1 `MD_MaintenanceFrequencyCode` · ISO 8601 repeating durations · the buyer's corporate data-governance policy (as the cadence file) | About panel lists them with the date read | JSON `metadata.standards`; PDF footer |

**Sibling devices this app must not carry.** The sector's governance app reads one layer's metadata record
at a time against a named profile, with a five-state legend per element, a pager through the set and a
draft fix beside each gap: **none of these appears here** — no completeness or readiness score, no profile
picker, no per-element legend, no pager, no draft text. The sector's open-data portal is a visitor's
catalogue: a floating rail of cards, hover-to-preview, a pinned-layer tray, shelves, a per-dataset dossier,
downloads and an API playground: **none of these appears here** — one live preview of the selected row at
most, no dataset page, no download. An emergency-management exchange app models access tiers between
parties: this app shows no access model and changes none.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** A one-row header. Below it the **map** (left, ~55 % of the height) and the **detail
panel** (right of the map; opens at 420 px, 340–640 px, resizable). The standard cluster sits top-right
**inside the map**, left of the detail panel, so the panel never covers it; the Layers / Basemap drawer opens
over the map on the cluster's side. Below both, the **table** fills the width (a horizontal grip sets the
split: the table opens at 45 %, 30–70 %, drag or arrow keys). The saved-view line and the footer sit under
the table.

```
┌ HEADER: Enterprise Layer Registry · estate ▾ (stand-in: 10 CA hosts · load your service list) · annotations ▸ ·
│         Rule ▸ (stale = cadence, else 24 mo) · [Export ▾] · ◐ · About                                                  ┐
│ "local — not shared" · [stand-in] · crawl 2026-11-16 15:02–15:09 · 10 hosts · 2 listings retried · read 2,741 of 2,745 │
├ MAP (~55 %) ──────────────────────────────────── ┌ map-controls ──┐ ┬ DETAIL (420 px, resizable) ───────────────────┤
│  extent footprints by state (outline + 30/255 fill): └ + − ⌂ │ ☰ ▦ ◧ ⛶ ┘ │ CA_Counties · FeatureServer · caloes-hosted   │
│   ok·within / ok·stale / ok·no edit date / ok·no cadence  │ ● reachable · fetched 15:04 · crawl 15:02        │
│   unreachable · challenge · forbidden · gone (no extent → listed, not drawn) │ 1 layer · 0 tables · polygon · OID OBJECTID ● │
│  selected = 3 px accent outline + flash                   │ last data edit 2020-07-01 ● dataLastEditDate      │
│                                                           │   lastEditDate 2020-07-01 · schema 2020-07-01     │
│                                                           │   max seen 2020-07-01 (2 reads)                   │
│                                                           │ cadence: none stated → fallback 24 mo → STALE     │
│                                                           │ duplicate group ◇ "ca_counties" ×2 across hosts   │
│                                                           │   method: name · extent IoU 0.99 · schema ≠       │
│                                                           │ owner: named user (withheld in the stand-in) ●    │
│                                                           │ licence: not stated · attribution: —              │
│                                                           │ consumers: not available from public metadata —   │
│                                                           │   load your usage export                          │
│                                                           │ note (local — not shared) [……]  ☐ for the meeting │
│                                                           │ [Re-read now] [Preview on map] [Open service ↗]   │
├═════════════════════════════════ grip ═══════════════════┴──────────────────────────────────────────────────┤
│ VIEWS: [All] [Unreachable today] [Stale beyond cadence] [Duplicate groups] [No edit date published]          │
│ FILTERS: host ▾ · reach ▾ · freshness ▾ · duplicates ▾ · [text…]                                              │
│ "703 of 1,377 judged not edited within cadence · 1,367 publish no edit date — not judged · 1 not readable"    │
│ TABLE host  service            type layers geom  reach      last edit   cadence  fresh  dup     owner licence │
│       caloes CA_Counties        FS   1     poly  ● ok 15:04  2020-07-01 ● none     STALE  ◇ g12×2 ● user  not st.│
│       …                                                                    virtualised · "2,745 rows" always │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ For the meeting: 14 (local — not shared) · FOOTER: Read-only inventory — not the catalogue of record, …      │
└ STATUS (transient: "re-read 9 — 7 recovered, 2 still fail" · "live re-read failed — showing the crawl") ─────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (estate ▾ and Export stay on row 1); the local/crawl lines
and footer wrap and are never hidden. Map 45 vh with the cluster top-right. The table becomes a **card
list** (service, host, reach chip, freshness word, dup badge, for-the-meeting toggle ≥ 44 px). The detail
opens as a full-screen sheet with a back button. Filters collapse into "Filters (n)".

**Columns (fixed order).** `host` · `service` (folder/name) · `type` (FS/MS) · `layers` (layers+tables) ·
`geometry` (layer 0) · `reach` · `last data edit` · `cadence` · `freshness` · `duplicate group` · `owner` ·
`licence` · `consumers` · `fetched` · `☐ meeting`. Default sort: host, then service. Any column sorts.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "registry", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Enterprise Layer Registry" } } },
      { "kind": "widget", "widget": { "id": "estate", "type": "upload", "props": { "title": "Your service list (replaces the stand-in)" } } },
      { "kind": "widget", "widget": { "id": "annotations", "type": "upload", "props": { "title": "Owner · cadence · consumers (CSV)" } } },
      { "kind": "widget", "widget": { "id": "rule", "type": "button", "props": { "label": "Rule ▸" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "55" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray", "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
        { "kind": "panel", "dock": "right", "width": 420, "minWidth": 340, "maxWidth": 640, "title": "Service read", "children": [
          { "kind": "widget", "widget": { "id": "detail", "type": "feature-info", "props": { "emptyText": "Select a service in the table or on the map" } } } ] } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "45" }, "children": [
        { "kind": "widget", "widget": { "id": "views", "type": "filter", "props": { "label": "Saved views", "multiple": false } } },
        { "kind": "widget", "widget": { "id": "quick", "type": "filter", "props": { "label": "host · reach · freshness · duplicates", "multiple": true } } },
        { "kind": "widget", "widget": { "id": "registry", "type": "table", "props": { "oidField": "rowId", "columns": "§2.1 fixed order", "virtualize": true } } } ] },
      { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Reach · freshness" } } } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Read-only inventory — not the catalogue of record, not an access-control system, not a records-retention schedule." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

The `table` widget renders plain values; the reach / freshness / origin glyph cells, the duplicate badge and
the meeting tick are a new-widget block with a fallback (§2.8). `feature-info` tracks `rowSelect` /
`featureSelect`, but the per-value origin layout is app-local.

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A registrar's ledger: cool paper, a deep ink-blue accent, tabular numerals, compact rows. The
reach and freshness states are the only saturated marks and every state is **glyph + word + colour**, never
colour alone: reach ● ok · ✕ unreachable · ⛨ challenge · 🔒︎ forbidden (rendered as the text glyph `⊘` where
the font lacks it) · — gone; freshness ✓ within · ! stale · ≠ inconsistent read · ∅ no edit date · ~ no
cadence to judge · ? not checked; origin ● read · ✎ authored · ◇ inferred.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#24477a", "secondary": "#545b66", "success": "#2e6b3c", "info": "#24477a",
              "warning": "#8a4f00", "danger": "#a12a1c", "light": "#f4f5f7", "dark": "#121418" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "140ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-16T14:58:22Z (WCAG 2.x relative
luminance; Node; text on the panel, the app background, the zebra row and the selected row — literal):

```
# measured 2026-11-16T14:58:22.897Z (WCAG 2.x relative luminance, node)
light fg           #1a1d23 panel 16.88 · bg 15.48 · zebra 14.80 · selected 13.41
light muted        #545b66 panel 6.85 · bg 6.28 · zebra 6.00 · selected 5.44
light accent       #24477a panel 9.30 · bg 8.53 · zebra 8.15 · selected 7.39
light ok           #2e6b3c panel 6.39 · bg 5.86 · zebra 5.60 · selected 5.08
light unreach      #a12a1c panel 7.33 · bg 6.72 · zebra 6.43 · selected 5.83
light challenge    #7a3e9a panel 7.04 · bg 6.45 · zebra 6.17 · selected 5.59
light forbidden    #8a4f00 panel 6.56 · bg 6.02 · zebra 5.75 · selected 5.22
light gone         #5a5f66 panel 6.43 · bg 5.90 · zebra 5.64 · selected 5.11
light stale        #a12a1c panel 7.33 · bg 6.72 · zebra 6.43 · selected 5.83
light inconsistent #7a3e9a panel 7.04 · bg 6.45 · zebra 6.17 · selected 5.59
light nocadence    #3f5873 panel 7.36 · bg 6.74 · zebra 6.45 · selected 5.85
light inferred     #7a3e9a panel 7.04 · bg 6.45 · zebra 6.17 · selected 5.59
light standin      #6b3d8c panel 7.86 · bg 7.21 · zebra 6.89 · selected 6.25
light local        #24477a panel 9.30 · bg 8.53 · zebra 8.15 · selected 7.39
dark  fg           #e7e9ee panel 13.90 · bg 15.18 · zebra 12.82 · selected 10.34
dark  muted        #a7aebb panel 7.57 · bg 8.27 · zebra 6.98 · selected 5.63
dark  accent       #8db4ee panel 7.96 · bg 8.69 · zebra 7.34 · selected 5.92
dark  ok           #86cf95 panel 9.14 · bg 9.99 · zebra 8.43 · selected 6.80
dark  unreach      #ff9c8a panel 8.34 · bg 9.11 · zebra 7.69 · selected 6.20
dark  challenge    #d4a6f2 panel 8.47 · bg 9.25 · zebra 7.81 · selected 6.30
dark  forbidden    #f2b65e panel 9.35 · bg 10.21 · zebra 8.62 · selected 6.95
dark  gone         #b3b8c0 panel 8.47 · bg 9.25 · zebra 7.81 · selected 6.30
dark  stale        #ff9c8a panel 8.34 · bg 9.11 · zebra 7.69 · selected 6.20
dark  inconsistent #d4a6f2 panel 8.47 · bg 9.25 · zebra 7.81 · selected 6.30
dark  nocadence    #a9c0dc panel 9.05 · bg 9.89 · zebra 8.35 · selected 6.73
dark  inferred     #d4a6f2 panel 8.47 · bg 9.25 · zebra 7.81 · selected 6.30
dark  standin      #d2a8f0 panel 8.52 · bg 9.31 · zebra 7.86 · selected 6.34
dark  local        #8db4ee panel 7.96 · bg 8.69 · zebra 7.34 · selected 5.92
worst 5.08 light ok on selected
```

Backgrounds: light panel `#ffffff`, bg `#f4f5f7`, zebra `#eef0f4`, selected `#dde6f3`; dark panel `#1a1d23`,
bg `#121418`, zebra `#20242b`, selected `#22344f`. **Worst case 5.08:1** (light `ok` on the selected row);
every pair clears 4.5:1 in both modes. The build re-measures in the browser (each pair painted into a 1×1
canvas; fail below 4.5:1).

**Map colours (identical in both themes; halos change).** Footprints are **outline-first**: 1.5 px outline in
the state colour, fill alpha 30/255 (the polygon-fill rule — thousands of extents overlap over California;
statewide extents are drawn **under** local ones by area, largest first, and extents over 10 deg² are drawn
outline-only at 14 % line opacity, 1 px, so stacked outlines never form a solid block at state zoom). Classes, in this order: ok·within
`#2e6b3c` · ok·stale `#a12a1c` · ok·inconsistent `#7a3e9a` · ok·no edit date `#545b66` dashed · ok·no
cadence `#3f5873` · unreachable / challenge / forbidden **are drawn from their last-good extent** with a
dotted outline in their colour, or listed as *"no extent — not drawn"*. Selected: 3 px accent outline +
`flash`. Never `esriSMSPath`.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**, and it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    // no "initial": the theme pair's light half renders on load; passing it as initialBasemap makes it an
    // explicit pick and stops the light↔dark swap
    "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The detail panel sits **beside** the map (it shrinks the map, never overlays it), so it cannot cover the cluster — asserted in §6 |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (3) | `osm`: street names to place a city or district service; `usgs-topo`: agency geography (rivers, forests, county lines) for state services; `usgs-imagery`: public-domain imagery instead of the non-commercial Esri imagery |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: thousands of low-alpha outlines overlap; a colourful ground drowns them. Checked against `osm` by screenshot in §6 (switch only on that evidence, recorded there) |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** Search: the table's text filter is the finder (SR-7 forbids sending a service name to a geocoder). Locate: nobody is located. Measure: no distance is claimed. Draw: an AOI is the portal sibling's device. Print: the PDF one-pager is the print product |
| Scale bar | **Off**: footprints are published extents, not distances |
| Drawer | The controls' Layers/Basemap drawer: resizable, arrow-key operable. The app's own grips: detail 340–640 px, map/table split 30–70 % — drag- and arrow-key operable, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps in order: close the About → close the Rule panel → close the Export menu → close an open filter menu → turn off the live preview → release the selected row (row + map + detail) → restore a hidden legend entry. Esc never clears the notes, ticks, filters, the saved view or a loaded list |
| Layers | `LayerDescriptor`s, top first: `flash`, `selected`, `preview` (the one live preview, off by default), `footprints` (one GeoJSON source, filtered by state), `ca-outline` (the state boundary, context — from the crawl's own Geoportal `CA_Counties` read is **not** used: the outline is the app's bundled state polygon, §5.4). Each has `about`, legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 4, scale: false } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `registry` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "footprints", key: "rowId" }` | The map frames the extent and flashes it; a row with no extent says *"no extent published — not drawn"*; a second click releases | `table` emits `rowSelect`; `zoomTo`/`flash` ship |
| 2 | `map` | `featureSelect` | `registry` | select row (app-local) | `{ layerId: "footprints", key: "rowId" }` | Row selected and scrolled into view; several footprints under the click → a chooser listing them (smallest first); a filtered-out row says so | map is a bus sink; row adopt app-local |
| 3 | `registry` / `map` | `rowSelect` / `featureSelect` | `detail` | show the read (app-local) | — | Every value with origin glyph, field name and fetch time; layer list; history; dup group + method | `feature-info` tracks both; layout app-local |
| 4 | `views` | `filterChange` | `registry`, `map`, view line | `filter` | `{ view: "all" \| "unreachable" \| "stale" \| "duplicates" \| "noedit" }` | Table and map narrow; the line prints *n of N judged · m not judged (by reason)* | `filter` ships |
| 5 | `quick` | `filterChange` | `registry`, `map` | `filter` | `{ host?, reach?, freshness?, dup?, text? }` | Narrow together; the count line keeps its denominator | `filter` ships |
| 6 | `rule` | `filterChange` | every freshness cell, view line | reclassify (app-local) | `{ fallbackMonths }` | Freshness recomputes; rule chip and hash change; URL `?fallback=` | app-local |
| 7 | `estate` | `recordsChange` | crawler, `registry`, `map` | replace stand-in, crawl the listed hosts in the browser (app-local) | rows `url[,owner,cadence,consumers]` | Stand-in badge gone; *"your estate (local) · 212 services · reading 38 / 212…"*; only listed hosts are contacted | `upload` publishes an output |
| 8 | `annotations` | `recordsChange` | owner/cadence/consumer cells | merge as `authored` (app-local) | rows `url,owner,cadence,consumers` | Owner/cadence turn ✎ authored; unmatched rows counted *"4 rows match no service — listed"* | `upload` |
| 9 | `detail` / view | Re-read now / Re-read these (app-local) | rows, status | live `f=json` + classify + keep last-good | one row, or every non-ok row in the view | *"re-read 9 — 7 recovered, 2 still fail"*; per-row fetched time updates | app-local |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "registry-csv" \| "registry-json" \| "view-csv" \| "pdf" }` | Files download, each opening with the SR-2 line | `export` has no dispatcher; app-local |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in |

**Keyboard.** `↑`/`↓` row cursor · `Enter` select / release · `Space` toggles *for the meeting* · `V` cycles
saved views · `R` re-reads the selected row · `/` focuses the text filter · `L` `B` `G` `F` the map keys ·
`Esc` unwinds one step per press (§2.4). **Deep link:** `?view=&host=&reach=&fresh=&dup=&q=&fallback=&row=`
round-trips. Notes and ticks are **not** in the URL (local state, exported, never shared by link).

### 2.6 The classifiers and the designed states

**Reach (`classifyReach(response, attempt)`) — order matters (trap T-1).**
1. No response (timeout, reset, DNS) → `unreachable` *(retry once after 2 s; only a second failure stands)*.
2. HTTP ≥ 500 → `unreachable`.
3. HTTP 401 / 403 → `forbidden`.
4. HTTP 404 (any body) → `gone-candidate`.
5. HTTP 200 and the body is HTML (`content-type` text/html or the body starts with `<`) → `challenge`.
6. HTTP 200 JSON with `error.code` ∈ {498, 499, 403} → `forbidden`; ∈ {400, 404} → `gone-candidate`; any
   other code → `unreachable` with the code.
7. HTTP 200 JSON without `error` → `ok`.
8. Anything else (200 non-JSON non-HTML) → `unreachable` *(non-JSON body)*.

A `gone-candidate` becomes `gone` only when the service was **also absent from the previous crawl's
listing** (two-miss rule); otherwise it shows as *"not found once — kept (needs a second miss)"* under
`unreachable`. A **listing** that fails (folder error 499, root 404) is retried once in the same crawl; a
folder still failing is recorded as *"folder not listed: Utilities (token required)"*, and its services from
the previous crawl are **kept** (last-good), never dropped.

**Freshness (`classifyFreshness(row, rule, now)`)** — only when `reach = ok` (else *not checked —
unreachable*, counted apart):
- `clock` = max seen `dataLastEditDate`, else max seen `lastEditDate` (field named). None → **no edit date
  published** (∅).
- `cadence` = authored, else read, else none. Codes `asNeeded` · `irregular` · `notPlanned` · `unknown` →
  **no cadence to judge** (~). ISO 8601 `R/P…` and the other ISO 19115 / Dublin Core codes → a duration
  (continual = 1 day, daily, weekly, fortnightly 14 d, semimonthly 15 d, monthly, quarterly, biannually 6 mo,
  annually, biennially 24 mo; `periodic` → no cadence to judge).
- **stale** (!) if `now − clock > cadence` (or `> fallbackMonths` when no cadence is stated, the chip saying
  *fallback*), else **within** (✓).
- **inconsistent read** (≠) is a flag *beside* stale/within when any read returned an earlier value than the
  max seen for that field; the detail shows both reads with their fetch times. It never changes the clock.
- **observed cadence** (◇ inferred): with ≥ 2 distinct data-edit values in the history, the median gap
  between them, rounded to *≈ 15 min · ≈ hourly · ≈ daily · ≈ weekly · ≈ monthly · ≈ n months*; shown
  beside "stated: none"; **never used to judge stale** unless the user turns on *"judge by observed cadence"*
  in the Rule panel (then labelled inferred everywhere).

**Duplicate groups (`groupDuplicates(rows)`) — inferred, method printed.** Key = the service name, lower-
cased, with `_view`, `_public`, `_publicview`, `_vN`, a trailing `_N` and any `(…)` removed and repeated `_`
collapsed. Rows sharing a key form a group (*inside a host* or *across hosts*). Each pair inside a group is
then checked where both were read: **extent IoU** (footprint intersection ÷ union, Web Mercator) and
**schema hash** (sorted `name:type` of layer 0's fields). The group's strength reads *"name only"* ·
*"name + extent"* · *"name + extent + schema"*. The app never says which copy is authoritative.

**Owner, licence, consumers.** As SR-3 / SR-6. Consumers: authored only; empty →
*"not available from public metadata — load your usage export"*.

**Designed states.**
- *Crawl file missing.* *"No crawl found — run the crawl (README)."* Table empty with that sentence; map
  shows the state outline only; counts read *"0 of 0"*, never a fake estate.
- *Crawl older than 7 days.* The crawl chip turns warning: *"crawl 9 days old — re-run"*.
- *A host's listing failed.* Host row in the About's host table: *"listing failed at 15:03 (404) — 0 new
  services; 0 previous kept"* (CAL FIRE on-premises today).
- *Row unreachable.* Last-good values greyed, *"unreachable as of 15:04 — timeout (retried)"*.
- *Row forbidden.* *"secured — token required (error 499)"*; no values beyond the listing.
- *Row with no extent / unknown spatial reference.* Listed; *"no extent — not drawn"* or *"extent in wkid
  2229 — not converted, not drawn"*.
- *View returns none.* *"0 of 1,377 judged stale"* — a result, never "all fresh".
- *Live re-read failed.* Status line says so; last-good kept.
- *Fewer hosts with rows than hosts crawled.* The header counts hosts with rows (9); the crawl chip counts
  hosts crawled (10) and prints the *listings failed* count that explains the gap.
- *Freshness and host lines never repeat themselves.* The state or HTTP reason prints once (never *"HTTP 404
  HTTP 404"*, never *"not checked not checked"*).
- *Token typed for a host that does not need one.* The host may answer 498: the row reads *secured* until it is
  re-read without the token.
- *Loaded list, rows that are not ArcGIS REST URLs.* Counted and listed, never fetched.
- *More rows than fit.* The table virtualises; the count line always shows the total.

**Forbidden strings** (asserted absent in the DOM and the exports): "score", "compliant", "certified",
"healthy", "quality", "authoritative copy", "approved".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `table` (the registry) | **The signature**: one row per service, glyph cells, virtualised |
| `filter` | Saved views, quick filters, the Rule's fallback months |
| `feature-info` (detail) | The full read of the selected service with origins |
| `map` + `mapControls` | One map; §2.4 |
| `legend` | Reach · freshness classes with `n of N`; click hides, shift-click isolates, Esc restores |
| `upload` | Service list and annotation file (browser-only) |
| `button` + `menu` | Export ▾, Rule ▸, Re-read now / Re-read these, Preview on map |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable) | Detail 340–640 px; map/table split 30–70 % |
| `text` | Local/crawl lines, view line, footer, designed states, About |
| Processing | Reach, freshness, cadence parsing, duplicate grouping, extent reprojection — pure functions in the domain module |
| Export / report | CSV + JSON + PDF (§5.7) |
| `setUrlParam` / deep link | §2.5 |
| Live preview | One service at a time: a FeatureServer layer 0 via `f=geojson` query capped at 2,000 features (*"preview: first 2,000 of N"*), a MapServer via its `export` image; off by default |
| `kpi` / stat strip / `chart` / gauge | **Not used**: the view line is a sentence with its denominator; a KPI strip is another sector's device and a gauge implies a score |
| Score / ranking / completeness | **Never** (the governance sibling owns completeness; this app has no score) |
| `bookmarks` / `page-nav` / pager / slides | Not used (the pager is the governance sibling's) |
| Catalogue rail / hover preview / tray / shelves / dossier / downloads | **Never** (the portal sibling's) |
| `swipe` / `compare` / insets | Not used: one map |
| `data-actions` / `share` | Not used: Export is the action; the deep link carries no notes |
| `date-filter` / time slider | Not used: the edit clock is a column, not a time filter |
| Live polling / `StreamDataSource` | Not used: re-reads are on demand; a crawl is a snapshot with its window |
| search · locate · measure · draw · print · scale bar | Off (§2.4) |
| `updateRecord` / status writes / `edit` · `@strata/auth-arcgis` write-back | **Never** — no write path of any kind (sector rule) |
| Token entry for secured customer services | Session memory only, sent only to the host it was typed for (SR-7) |
| Arcade | Not used |
| Ask (AI) | Off in this release; no generated descriptions |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`registry-grid`** (the table's renderer): virtualised rows (2,745+ at 60 fps), glyph + word cells for
   reach / freshness, origin glyph beside owner / cadence / last edit / licence, the duplicate badge
   (`◇ g12 ×2 across hosts`) and the meeting tick. **Fallback:** the registry `table` with text values and a
   separate meeting list.
2. **`service-read`** (detail): grouped values with origin, field name and fetch time; edit-clock history;
   duplicate group with method and pair checks; note box; Re-read now. **Fallback:** `feature-info` with a
   flat attribute list.
3. **`view-line`**: *n of N judged · m not judged (by reason)* for the current view and filters.
   **Fallback:** `text` updated by the filter handler.

---

## 3. Data sources

Ten public California ArcGIS roots play the customer's estate (**stand-in**). They are **read, not
bundled**: the crawl script reads them into a local crawl file at build time, and the browser re-reads
single services live. All answered keylessly with CORS for `Origin: http://localhost:8180` (hosted orgs
`*`, on-premises roots echo the Origin) — §4. The OID is never assumed.

| # | Role | Authority | Root URL | What is read | Vintage | Cadence | Empty / failure state | Trap |
|---|---|---|---|---|---|---|---|---|
| R1 | Stand-in host | California State Geoportal (CDT) | `https://services.gis.ca.gov/arcgis/rest/services` | services directory (folders depth ≤ 3), service `f=json`, layer 0 `f=json` | the crawl's window | none stated | listing can return **0 services** once (T-4) | T-4 |
| R2 | Stand-in host | Caltrans | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services` | same | crawl | none | folders `Test`, `Utilities` → 200 + error 499 (T-3); one listing dropped 54 services once (T-4) | T-3, T-4 |
| R3 | Stand-in host | California DWR | `https://gis.water.ca.gov/arcgis/rest/services` | same | crawl | none | — | — |
| R4 | Stand-in host | CAL FIRE on-premises | `https://egis.fire.ca.gov/arcgis/rest/services` | listing | crawl | none | root **HTTP 404 with an HTML page** while `rest/info` answers 200 and catalogued services still serve (T-1, T-5) | T-1, T-5 |
| R5 | Stand-in host | CAL FIRE hosted org | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services` | listing, service, layer 0 (`editingInfo`), portal item `https://www.arcgis.com/sharing/rest/content/items/{serviceItemId}?f=json` (`owner`, `modified`, `licenseInfo`, `accessInformation`) | crawl | none | — | T-6, T-7 |
| R6 | Stand-in host | Cal OES hosted org | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services` | same as R5 | crawl | none (≈ hourly observed on some layers) | 499 Token Required in a 200 (`CA_Oil_Pipeline_2018`) | T-3, T-6, T-7 |
| R7 | Stand-in host | California Dept. of Conservation | `https://gis.conservation.ca.gov/server/rest/services` | listing, service, layer 0; item on its own portal (`owningSystemUrl` + `/sharing/rest/content/items/…`) | crawl | none | folders `DMR`, `DO`, `Test` → 499; an item can 403 while its service is public | T-3, T-8 |
| R8 | Stand-in host | CPUC | `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC` | listing (35 MapServers), layer 0 | crawl | none | no `serviceItemId` → owner "not stated" | — |
| R9 | Stand-in host | City of Los Angeles | `https://maps.lacity.org/lahub/rest/services` | listing, layer 0 | crawl | none | folder `Internal` → 404 | T-5 |
| R10 | Stand-in host | State Water Resources Control Board | `https://gispublic.waterboards.ca.gov/portalserver/rest/services` | listing, layer 0; item on its own portal | crawl | none | 16 folders → 499; the sibling `/arcgis/` path sits behind an intermittent WAF (T-2) | T-2, T-3 |

**Fields read (all shown in §4 responses).** Directory: `folders[]`, `services[].name`, `services[].type`.
Service: `serviceItemId`, `copyrightText`, `layers[]`, `tables[]`, `currentVersion`. Layer 0: `name`,
`geometryType`, `objectIdField`, `fields[].type` (`esriFieldTypeOID`), `fields[].name`,
`editingInfo.{dataLastEditDate, lastEditDate, schemaLastEditDate}`, `extent` + `spatialReference.{wkid,
latestWkid}`. Item: `owner`, `modified`, `access`, `licenseInfo`, `accessInformation`, `error`. Portal:
`owningSystemUrl` (service JSON on on-premises servers that federate).

**Spatial references seen (T-9).** Extents arrive in wkid 3857 / 102100 (1,544 of the GD.03 crawl), 4326
(508), **3310 California Albers (255)**, 4269 NAD83 (133, treated as 4326 at footprint scale), **6340 /
102058 NAD83(2011) UTM 11N (35)**, none (54). The domain module converts 3857, 4326, 4269, 3310 and UTM
zones 10/11 (wkids 26910, 26911, 6339, 6340, 102057, 102058); anything else is *"extent in wkid N — not
converted, not drawn"*.

**DCAT cadence (lane, empty in the stand-in).** `https://gis.data.ca.gov/api/feed/dcat-us/1.1.json` (4,020
records) and `https://data.ca.gov/data.json` (4,696) carry **no `accrualPeriodicity`** on any record (§4.6). The cadence lane is therefore *authored* (the customer's
annotation file) or *inferred* (observed). The app reads no DCAT feed at runtime in this release; a
customer whose catalogue publishes `accrualPeriodicity` maps it into the annotation file (`cadence` column).

**Customer lanes (local files, empty in the demo).** *Service list* `url[,owner,cadence,consumers]` · *Annotation
file* `url,owner,cadence,consumers` · cadence values: ISO 8601 `R/P1D`-style, ISO 19115 codes, or Dublin Core
frequency words. Consumers have **no keyless public source** anywhere in the estate.

**Licences.** The services' own terms; the app re-hosts nothing (the crawl file holds metadata only — no
features). Basemaps per the catalog's licence tags.

---

## 4. Verify — commands and literal responses

Every block is literal. Origin header `http://localhost:8180`, UA `Mozilla/5.0 (Windows NT 10.0; Win64;
x64) strata-probe/1.0`, GET only, no keys. The full estate crawl is §4.1 (2026-11-16 13:26–13:43, layer 0 of
every listed FeatureServer/MapServer); the second read is §4.3–§4.4 (14:07–14:35); this recipe's own
re-probe is §4.5 (14:56–14:57 UTC). **Personal account names in item `owner` values are redacted in this
recipe** (`[personal account]`) — the app shows them only on a customer's own estate (SR-7).

### 4.1 The estate — root recount and layer-0 read (2026-11-16, local time)

```
# 2026-11-16 13:26  services?f=json, folder recursion depth 3
geoportal       FS=    1 MS=  18 other=  5 folders= 11 root_http=200 acao=http://localhost:8180 bad_listings=0
caltrans        FS=  111 MS= 115 other=  0 folders= 20 root_http=200 acao=http://localhost:8180 bad_listings=2
dwr             FS=   55 MS=  82 other=  7 folders= 16 root_http=200 acao=http://localhost:8180 bad_listings=0
calfire-onprem  FS=    0 MS=   0 other=  0 folders=  0 root_http=404 acao=None bad_listings=1
calfire-hosted  FS=  419 MS=   0 other=  0 folders=  0 root_http=200 acao=* bad_listings=0
caloes-hosted   FS=  967 MS=   0 other=  0 folders=  0 root_http=200 acao=* bad_listings=0
doc             FS=   63 MS=  86 other= 32 folders= 12 root_http=200 acao=http://localhost:8180 bad_listings=3
cpuc            FS=    0 MS=  35 other=  0 folders=  0 root_http=200 acao=http://localhost:8180 bad_listings=0
lacity          FS=    3 MS=  36 other=  1 folders=  3 root_http=200 acao=http://localhost:8180 bad_listings=1
swrcb           FS=  568 MS= 186 other=  3 folders= 28 root_http=200 acao=http://localhost:8180 bad_listings=16
# folder listings that did not answer ok:
caltrans        200 + error 499 Token Required: Test, Utilities
calfire-onprem  404 https://egis.fire.ca.gov/arcgis/rest/services  (rest/info 200; a catalogued service still serves: listing hidden, host alive)
doc             200 + error 499: DMR, DO, Test
lacity          404: Internal
swrcb           200 + error 499 (16 folders): CIWQS_401 Drought Elevation eWRIMS GeoWQA GP_Tools ILRP Land_Cover LayoutTemplates Parcels PriorityCases R5_901 Reference S4L Sandbox Testing
```

```
crawl 2026-11-16 13:26-13:43 (+re-probe 13:45 of 192 rows that failed on unencoded spaces); records 2745
root            svcs ok   notok  lyr_ok lastEdit  >2y oid_json_null(of which OID by type) decoyOID copyright_empty_svc desc_empty_lyr alias==name% serviceItemId ACAO
calfire-hosted   419  419    0    399    397   116      0 (0)                  9      353/419          284/399      53.3    419   *
caloes-hosted    967  966    1    933    921   534      0 (0)                 81      881/966          710/933      51.3    966   *
caltrans         226  226    0    226      0     0    115 (115)                  4      163/226           40/226      75.1    226   http://localhost:8180
cpuc              35   35    0     35      0     0     35 (35)                  0       35/35           32/35      30.0      0   http://localhost:8180
doc              149  149    0    149      5     3     86 (79)                  3       37/149          107/149      88.9    149   http://localhost:8180
dwr              137  137    0    137      0     0     82 (81)                  3       20/137           24/137      54.1      0   http://localhost:8180
geoportal         19   19    0     19      0     0     18 (18)                  0        8/19           13/19      96.3      0   http://localhost:8180
lacity            39   39    0     39      0     0     36 (35)                  0       39/39           38/39      84.1      0   http://localhost:8180
swrcb            754  751    3    731      0     0    185 (176)                  2      654/751          507/731      33.1    751   http://localhost:8180
TOTAL {'svcs': 2745, 'ok': 2741, 'lyr_ok': 2668, 'lastEdit': 1323, 'old': 653, 'oidnull': 557, 'decoy': 102, 'copy_empty': 2190, 'desc_empty': 1755, 'nf': 66728, 'na': 33791, 'item': 2511} alias==name 50.6%
lastEdit years: [(2015, 3), (2017, 9), (2018, 25), (2019, 29), (2020, 134), (2021, 133), (2022, 136), (2023, 94), (2024, 103), (2025, 225), (2026, 432)]
still not ok: [('caloes-hosted', 'ok', 'unreachable', 'Debris_Removal_'), ('caloes-hosted', 'ok', 'unreachable', 'Eaton___FHSZ__Damage_Class__Parcel_Count__used_for_summary_tables_'), ('caloes-hosted', 'unreachable', None, 'DINS_SFHA_STRUCTUREs'), ('caloes-hosted', 'ok', 'unreachable', 'Enriched_Census_Populated_Areas'), ('swrcb', 'error499', None, 'NO3TwoResults_Features'), ('swrcb', 'unreachable', None, 'Parcel_Boundaries_Lower_Merced_River_(VIEW)'), ('swrcb', 'ok', 'unreachable', 'Permitted_USTs'), ('swrcb', 'ok', 'unreachable', 'Occurrence_of_Hydrocarbons_in_Aquifers_Used_for_Public_Supply'), ('swrcb', 'unreachable', None, 'prec_year_1976_scaled')]
decoy examples: [('caltrans', 'Agricultural_Inspection_Stations', 'OID=', 'OBJECTID_1'), ('caltrans', 'D12_Park_and_Ride', 'OID=', 'OBJECTID_1'), ('caltrans', 'ePPR_Project_Ref_Layer', 'OID=', 'OBJECTID_1'), ('caltrans', 'Test_ePPR_Project_Ref_Layer', 'OID=', 'OBJECTID_1'), ('dwr', 'i03_SPFCPlanningArea_20100301', 'OID=', 'OBJECTID_1')]
wkid: [(3857, 1544), (4326, 508), (3310, 255), (4269, 133), (None, 54), (6340, 35)]
```

Reading: `editingInfo` exists on 397/399 CAL FIRE hosted and 921/933 Cal OES hosted layers and on **5 of
1,336 on-premises layers** (DOC only) → **1,345 layers publish no edit date** (the ∅ class). `objectIdField`
is `null` on 557 layer JSONs; an `esriFieldTypeOID` field exists in 543 of them (T-10). The crawler's first
pass did not URL-encode names with spaces (192 false failures, 183 recovered on the encoded re-read — T-11).

### 4.2 Near-duplicates (normalised name)

```
near-duplicate normalised names across >1 root: 6
[('ca_counties', ['caloes-hosted', 'geoportal']), ('park_and_ride', ['caloes-hosted', 'caltrans']), ('hub_events_public', ['calfire-hosted', 'caloes-hosted']), ('plss', ['calfire-hosted', 'doc']), ('california_drinking_water_system_area_boundaries', ['caloes-hosted', 'swrcb']), ('counties', ['caloes-hosted', 'swrcb'])]
within-root normalised-name collisions: 263 services involved: 583 [(('doc', 'californiaimportantfarmland'), 40), (('doc', 'californiawilliamsonactenrollment'), 10), (('dwr', 'i08_b118_ca_groundwaterbasins'), 6), (('caloes-hosted', 'ca_buttecounty_parcelnorth_complex_phase'), 5), (('caloes-hosted', 'debris_removal'), 4), (('caloes-hosted', 'sonoma_county_elevated_structures_all_attributes'), 3), (('swrcb', 'precip_mar'), 3), (('geoportal', 'ca_counties'), 2), (('caltrans', 'california_road_sharing_initiative_partnerships'), 2), (('caltrans', 'ceps'), 2)]
```

Normalisation = lower-case, strip `_view/_public/_vN/_N/(…)`. Note: `geoportal ca_counties ×2` is the same
service published as FeatureServer **and** MapServer — the grid shows type, and the group reads *"same
service, two types"* when the folder/name are identical (T-12).

### 4.3 Second listing — listings drop transiently (14:07–14:23)

```
# recount 2026-11-16 14:07:41
geoportal       FS=    0 MS=   0 other=  0 total=    0 (GD.03    24) added=0 removed=24 bad_listings=1 
caltrans        FS=   84 MS=  88 other=  0 total=  172 (GD.03   226) added=0 removed=54 bad_listings=3 
dwr             FS=   55 MS=  82 other=  7 total=  144 (GD.03   144) added=0 removed=0 bad_listings=1 
calfire-onprem  FS=    0 MS=   0 other=  0 total=    0 (GD.03     0) added=0 removed=0 bad_listings=1 [('<root>', 404, None)]
calfire-hosted  FS=  419 MS=   0 other=  0 total=  419 (GD.03   419) added=0 removed=0 bad_listings=0 
caloes-hosted   FS=  967 MS=   0 other=  0 total=  967 (GD.03   967) added=0 removed=0 bad_listings=0 
doc             FS=   63 MS=  86 other= 32 total=  181 (GD.03   181) added=0 removed=0 bad_listings=3 
cpuc            FS=    0 MS=  35 other=  0 total=   35 (GD.03    35) added=0 removed=0 bad_listings=0 
lacity          FS=    3 MS=  36 other=  1 total=   40 (GD.03    40) added=0 removed=0 bad_listings=1 [('Internal', 404, None)]
swrcb           FS=  568 MS= 186 other=  3 total=  757 (GD.03   757) added=0 removed=0 bad_listings=16 
# re-tried 3× each, 20 s apart (verify.txt):
   14:19:44 geoportal  root http=200 9.6s ctype=application/json;charset= folders=11 services(root+1 level)=24 bad=[]
   14:20:17 geoportal  root http=200 1.2s ctype=application/json;charset= folders=11 services(root+1 level)=24 bad=[]
   14:20:53 geoportal  root http=200 1.4s ctype=application/json;charset= folders=11 services(root+1 level)=24 bad=[]
   14:21:39 caltrans   root http=200 1.5s ctype=application/json; charset folders=20 services(root+1 level)=226 bad=[('Test', 200, 499), ('Utilities', 200, 499)]
   14:22:24 caltrans   root http=200 1.3s ctype=application/json; charset folders=20 services(root+1 level)=226 bad=[('Test', 200, 499), ('Utilities', 200, 499)]
   14:23:08 caltrans   root http=200 1.4s ctype=application/json; charset folders=20 services(root+1 level)=226 bad=[('Test', 200, 499), ('Utilities', 200, 499)]
```

### 4.4 Second read of the hosted edit clocks — observed cadence and backward reads (14:12–14:35)

```
# hosted layer-0 re-read 2026-11-16 14:12:35 jobs=1332
# done 2026-11-16 14:15:51
  ('calfire-hosted', 'changed') 40
  ('calfire-hosted', 'no lastEditDate') 2
  ('calfire-hosted', 'unchanged') 346
  ('calfire-hosted', 'unreadable', None, None) 11
  ('caloes-hosted', 'changed') 85
  ('caloes-hosted', 'no lastEditDate') 12
  ('caloes-hosted', 'unchanged') 814
  ('caloes-hosted', 'unreadable', None, None) 22
# direction, 1,299 readable rows (14:12 vs GD.03):
dataLastEditDate: same 1,257 · forward 20 · backward 8 · none 14
lastEditDate:     same 1,160 · forward 19 · backward 106 · none 14
# dataLastEditDate forward (literal, UTC):
caloes CalOES_California_Webcams                         2026-11-16T11:00 -> 12:00
caloes FirePrepositioningIndex_HexBins_PublicView         2026-11-16T11:02 -> 12:02
caloes Fire_Related_Weather_Station_Data_Public_View      2026-11-16T10:35 -> 11:35
caloes Counties_Potentially_Impacted_by_PSPS_Events       2026-11-16T11:17 -> 12:03
caloes Power_Outages_(View)                               2026-11-16T11:28 -> 12:13
caloes Precipitation_Gauges_Last_15_Minutes_Public_View   2026-11-16T11:28 -> 12:13
caloes WFTIIC_Initial_Attack_Incident_Locations           2026-11-16T09:55 -> 12:05
caloes NIFC_SevenDaySignificantFirePotential_Consolidated 2026-11-15T16:45 -> 2026-11-16T12:00
caloes CA_Epicenter_Impacts_FME_View                      11:18 -> 11:58 (read 14:14) -> 12:18 (read 14:27)
# backward — re-read at 14:24–14:34 (literal):
AEU_VMP_2025_Public_View  GD.03 last 2026-11-15T00:01 | 14:12 2026-09-01T18:25 | 14:24–14:30 ×11 reads 2026-11-15T00:01 (ETag -1333044696, TCP_MISS and TCP_HIT alike, with/without Accept, with/without cache-buster)
14:32:48 Caldor2021_DINS_Public_View/FeatureServer          GD.03 data 2021-10-20T19:58 | 14:12 data 2021-10-07T18:22 | now last 2021-10-07T18:22 data 2021-10-07T18:22
14:33:27 LNU_Complex2020_DINS_Public/FeatureServer          GD.03 data 2021-08-13T13:49 | 14:12 data 2021-08-06T23:46 | now last 2021-08-13T13:49 data 2021-08-13T13:49
14:33:51 CA_ButteCounty_ParcelNorth_Complex_Phase_5/Feature GD.03 data 2026-11-09T16:04 | 14:12 data 2020-10-31T15:45 | now last 2026-11-09T16:04 data 2026-11-09T16:04
14:34:10 CA_ButteCounty_ParcelNorth_Complex_Phase_3/Feature GD.03 data 2026-11-09T16:04 | 14:12 data 2020-10-31T15:45 | now last 2026-11-09T16:04 data 2026-11-09T16:04
# next request at 14:34: ConnectionResetError WinError 10054 (TLS handshake reset by the host) — a further SR-1 fixture
# 33 rows unreadable at 14:12 under concurrency 16 → sequential retry 14:33: 30 ok; the 3 left were ok at 14:35 → 33/33 transient
```

Reading: a cadence is **observable** (≈ hourly on the Cal OES operational layers) though none is stated; the
same layer JSON can return an **earlier** edit date on a later read (T-6) — keep the maximum seen; a failure
under load is not a fact until retried (T-13).

### 4.5 This recipe's re-probe — roots, reach fixtures, registry fields (2026-11-16 14:56–14:57 UTC)

```
# GD.06 re-probe 2026-11-16 14:56:10Z Origin http://localhost:8180
## roots — services?f=json (top level)
geoportal       http=200  4341ms acao=http://localhost:8180 reach=ok folders=11 rootServices=0 currentVersion=10.71
caltrans        http=200  1484ms acao=http://localhost:8180 reach=ok folders=20 rootServices=1 currentVersion=11.1
dwr             http=200  4975ms acao=http://localhost:8180 reach=ok folders=16 rootServices=0 currentVersion=11.3
calfire-onprem  http=404  6923ms acao=null reach=challenge(200 html) 
calfire-hosted  http=200  4672ms acao=* reach=ok folders=0 rootServices=419 currentVersion=12
caloes-hosted   http=200  4406ms acao=* reach=ok folders=0 rootServices=967 currentVersion=12
doc             http=200  3244ms acao=http://localhost:8180 reach=ok folders=12 rootServices=0 currentVersion=11.5
cpuc            http=200  3238ms acao=http://localhost:8180 reach=ok folders=0 rootServices=35 currentVersion=12
lacity          http=200  2241ms acao=http://localhost:8180 reach=ok folders=3 rootServices=35 currentVersion=10.71
swrcb           http=200  2119ms acao=http://localhost:8180 reach=ok folders=28 rootServices=88 currentVersion=11.5
## reach fixtures — f=json, classified as the app will
14:56:48Z ok hosted (editingInfo)        http=200 acao=* ct=application/json; charse reach=ok name=CA Counties oid=OBJECTID editingInfo={"lastEditDate":1593645616723,"schemaLastEditDate":1593645616723,"dataLastEditDate":1593645616723} extent.wkid=3857
14:56:50Z ok on-prem (no editingInfo)    http=200 acao=http://localhost:8180 ct=application/json;charset reach=ok name=CA_Counties oid=OBJECTID editingInfo=null extent.wkid=3857
14:56:50Z forbidden 499-in-200           http=200 acao=* ct=application/json; charse reach=forbidden(error 499) {"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}
14:56:52Z forbidden folder               http=200 acao=http://localhost:8180 ct=application/json; charse reach=forbidden(error 499) {"code":499,"message":"Token Required","details":[]}
14:57:01Z gone (July-listed)             http=200 acao=http://localhost:8180 ct=application/json;charset reach=gone?(error 404 Service FRAP/California_Vegetation_WHR_T) {"code":404,"message":"Service FRAP/California_Vegetation_WHR_TYPE/MapServer not found ","details":[]}
14:57:04Z calfire on-prem listing        http=404 acao=null ct=text/html reach=challenge(200 html) body="<!DOCTYPE html PUBLIC \"-//W3C//DTD XHTML 1.0 Strict//EN\" \"http://www.w3.org/TR/xhtml1/DTD/"
14:57:07Z calfire on-prem rest/info      http=200 acao=http://localhost:8180 ct=application/json;charset reach=ok name=undefined folders oid=- editingInfo=null extent.wkid=-
14:57:08Z swrcb /arcgis/ (WAF path) #1   http=200 acao=http://localhost:8180 ct=application/json; charse reach=ok name=Points of Diversion oid=OBJECTID editingInfo=null extent.wkid=3857
14:57:09Z swrcb /arcgis/ (WAF path) #2   http=200 acao=http://localhost:8180 ct=application/json; charse reach=ok name=Points of Diversion oid=OBJECTID editingInfo=null extent.wkid=3857
14:57:11Z swrcb /arcgis/ (WAF path) #3   http=200 acao=http://localhost:8180 ct=application/json; charse reach=ok name=Points of Diversion oid=OBJECTID editingInfo=null extent.wkid=3857
## registry fields — layer + service + item
2020_California_Fire_Perimeters_View/FeatureServer
  service: serviceItemId=2bbf2e58e4d94277b58d7f77fd060d3a copyrightText="" layers=1 tables=0 svc.editingInfo=null
  layer0: name=California Fire Perimeters (all) geometryType=esriGeometryPolygon objectIdField=OBJECTID OID-by-type=OBJECTID fields=18 editingInfo={"lastEditDate":1785197508856,"schemaLastEditDate":1785197508856,"dataLastEditDate":1779384987029} extent={"xmin":-13848334,"ymin":3833204,"xmax":-12705606,"ymax":5255380,"wkid":102100,"latestWkid":3857}
  item: http=200 acao=http://localhost:8180 owner=egis.CALFIRE modified=2026-05-22T19:57:24.000Z access=public licenseInfo.len=654 accessInformation=null error=null
CaRS-Partnerships/California_Road_Sharing_Initiative_Partnerships/MapServer
  service: serviceItemId=f6f89a9c25c94aac8f4493370e4e417e copyrightText="" layers=1 tables=0 svc.editingInfo=null
  layer0: name=CaRS Partnerships geometryType=esriGeometryPolygon objectIdField=null OID-by-type=OBJECTID fields=15 editingInfo=null extent={"xmin":-414804,"ymin":-608596,"xmax":551930,"ymax":458555,"wkid":3310,"latestWkid":3310}
  item: http=200 acao=http://localhost:8180 owner=undefined modified=null access=undefined licenseInfo.len=0 accessInformation=null error={"code":400,"messageCode":"CONT_0001","message":"Item does not exist or is inacc
AOI___Drawn_by_ISD/FeatureServer
  service: serviceItemId=58b3c4a5e27140d0a00c3bade51d7bd0 copyrightText="" layers=1 tables=0 svc.editingInfo=null
  layer0: name=AOI - Drawn by ISD geometryType=esriGeometryPolygon objectIdField=OBJECTID OID-by-type=OBJECTID fields=3 editingInfo={"lastEditDate":1753994267229,"schemaLastEditDate":1753994267229,"dataLastEditDate":1753994267229} extent={"xmin":392790,"ymin":3775147,"xmax":437678,"ymax":3786676,"wkid":102058,"latestWkid":6340}
  item: http=200 acao=http://localhost:8180 owner=[personal account] modified=2025-08-01T19:06:00.000Z access=public licenseInfo.len=0 accessInformation="" error=null
```

Reading: the roots answer as at GD.03 (CAL FIRE hosted 419, Cal OES 967, CPUC 35, Geoportal 11 folders).
**The probe's own classifier was wrong on one line and the error is the trap T-1:** it labelled the CAL FIRE
on-premises root (HTTP **404**, HTML body) *challenge*, because it tested "HTML body" before the status. The
app's order (§2.6) tests the status first → `gone-candidate` for the listing → *"listing failed (404) — host
alive (rest/info 200)"*. The SWRCB `/arcgis/` path answered JSON 3/3 this time (the WAF is intermittent, T-2).
The Fire Perimeters layer shows the two clocks diverging: `lastEditDate` 2026-07-27 vs `dataLastEditDate`
2026-05-21 — the registry uses the data clock (T-7). A Caltrans `serviceItemId` does not resolve on
arcgis.com (`CONT_0001`) — it lives on Caltrans's own portal (`owningSystemUrl`, T-8). An extent in wkid 3310
and one in 102058/6340 confirm the reprojection list (T-9).

### 4.5b Portal items — keyless, and where they live (2026-11-16 13:47)

```
# 2026-11-16 13:47  {portal}/sharing/rest/content/items/{serviceItemId}?f=json, random 60 per root (seed 16)
records with serviceItemId by root: {'caltrans': 226, 'calfire-hosted': 419, 'caloes-hosted': 966, 'doc': 149, 'swrcb': 751} of Counter({'caloes-hosted': 967, 'swrcb': 754, 'calfire-hosted': 419, 'caltrans': 226, 'doc': 149, 'dwr': 137, 'lacity': 39, 'cpuc': 35, 'geoportal': 19})
caltrans        sampled=60 ok=0 http=Counter({200: 60}) acao=[('http://localhost:8180', 60)] | desc_empty=0 snippet_empty=0 no_tags=0 licence_empty=0 credits_empty=0 owner_shown=0
calfire-hosted  sampled=60 ok=60 http=Counter({200: 60}) acao=[('http://localhost:8180', 60)] | desc_empty=16 snippet_empty=8 no_tags=10 licence_empty=22 credits_empty=35 owner_shown=60
caloes-hosted   sampled=60 ok=60 http=Counter({200: 60}) acao=[('http://localhost:8180', 60)] | desc_empty=47 snippet_empty=17 no_tags=11 licence_empty=50 credits_empty=51 owner_shown=60
doc             sampled=60 ok=2 http=Counter({200: 47, None: 13}) acao=[('http://localhost:8180', 47)] | desc_empty=0 snippet_empty=0 no_tags=0 licence_empty=0 credits_empty=0 owner_shown=2
swrcb           sampled=60 ok=2 http=Counter({200: 31, None: 29}) acao=[('http://localhost:8180', 31)] | desc_empty=0 snippet_empty=0 no_tags=0 licence_empty=0 credits_empty=1 owner_shown=2
# caltrans/doc/swrcb show ok=0..2 above because their serviceItemIds live on their own portals:
caltrans owningSystemUrl https://caltrans-gis.dot.ca.gov/portal → item f6f89a9c… 200 ACAO echo {title 'California Road Sharing Initiative Partnerships', access public, description 0, tags 64 chars, licenseInfo 0, accessInformation 0, snippet 601}
doc      owningSystemUrl https://gis.conservation.ca.gov/portal → item 3eeb11c7… 200 {description 206, tags 434, licenseInfo 1944, accessInformation 75}
swrcb    owningSystemUrl https://gispublic.waterboards.ca.gov/portal → item bf1cc6b2… 200 {description 0, tags 34, licenseInfo 0, accessInformation 0, snippet 0}
dwr      no owningSystemUrl → service metadata only
doc Quaternary Faults: service public, its item → {"code":403,"messageCode":"GWM_0003","message":"You do not have permissions to access this resource or perform this operation."}
```

### 4.6 DCAT cadence — none published (2026-11-16 13:27–13:34, recount 14:14)

```
# 2026-11-16 13:27–13:28
gis.data.ca.gov http=200 size=21677278 t=88.917295s ctype=application/json; charset=utf-8   Access-Control-Allow-Origin: *
[1 line omitted — a utility publisher's DCAT feed, not used by this app]
==dcat-gis.data.ca.gov.json conformsTo https://project-open-data.cio.gov/v1.1/schema datasets 4020
 empty/absent: {'title': 0, 'description': 3, 'keyword': 17, 'modified': 0, 'publisher': 0, 'contactPoint': 0, 'identifier': 0, 'accessLevel': 0, 'license': 195, 'spatial': 392, 'temporal': 4020, 'distribution': 0, 'accrualPeriodicity': 4020, 'issued': 0, 'theme': 392, 'landingPage': 0}
 licence top: [('https://creativecommons.org/licenses/by/4.0', 1915), ('HTML-text', 1319), ('The Predicted Habitat Suitability model results are limited ', 205), ('<none>', 195), ('https://www.energy.ca.gov/conditions-of-use', 135), ('Disclaimer: The State makes no claims, promises, or guarante', 35)]
 accrual top: [('<none>', 4020)]
 modified ISO: 4016 min/max ['2014-10-13'] ['2026-11-16']  non-ISO: 4 [('{{modified:toISO}}', 4)]
 publishers: 133 [('California Department of Fish and Wildlife', 1867), ('California State Board of Equalization', 465), ('California Water Boards', 389), ('California Energy Commission', 195), ('California Department of Forestry and Fire Protect', 122), ('California Department of Conservation', 103), ('California Wildlife Habitat Relationships (CWHR) P', 99), ('{{source}}', 77)]
 datasets with a FeatureServer distribution: 2338
 service hosts: [('services2.arcgis.com/Uq9r85Potqm3MfRV/', 1383), ('services7.arcgis.com/iwxhJVOFEKDxO7gk/', 462), ('gispublic.waterboards.ca.gov/portalserver/', 326), ('services3.arcgis.com/bWPjFyq029ChCGur/', 74), ('gis.conservation.ca.gov/server/', 72), ('services7.arcgis.com/7MUwsS9z05YumJRZ/', 66), ('caltrans-gis.dot.ca.gov/arcgis/', 66), ('services1.arcgis.com/jUJYIo9tSA7EHvfZ/', 38), ('services6.arcgis.com/snwvZ3EmaoXJiugR/', 24), ('services3.arcgis.com/uknczv4rpevve42E/', 20)]
 sample: {"title": "Snags - Spears and Didion Ranches [ds317]", "identifier": "https://www.arcgis.com/home/item.html?id=23579d36554b4536a7c99eba693babbb", "modified": "2023-10-11T17:07:37.000Z", "license": "https://creativecommons.org/licenses/by/4.0", "accrualPeriodicity": null, "keyword": ["Auth_CDFW", "California Department of Fish And Wildlife", "California Natural Resources Agency", "CAOpenData", "sample", "inventory", "plant", "habitat attributes", "mangement", "planning", "snags", "dead trees", "a
[8 lines omitted — the same utility publisher's feed: 47 records, accrualPeriodicity absent on 47]
==datacagov-data.json conformsTo https://project-open-data.cio.gov/v1.1/schema datasets 4696
 empty/absent: {'title': 0, 'description': 0, 'keyword': 0, 'modified': 0, 'publisher': 0, 'contactPoint': 0, 'identifier': 0, 'accessLevel': 0, 'license': 510, 'spatial': 4696, 'temporal': 4696, 'distribution': 5, 'accrualPeriodicity': 4696, 'issued': 0, 'theme': 3178, 'landingPage': 4696}
 licence top: [('http://www.opendefinition.org/licenses/cc-by', 4080), ('<none>', 510), ('Other (Public Domain)', 78), ('http://www.opendefinition.org/licenses/cc-zero', 11), ('http://www.opendefinition.org/licenses/odc-by', 8), ('http://www.opendefinition.org/licenses/gfdl', 4)]
 accrual top: [('<none>', 4696)]
 modified ISO: 4696 min/max ['2014-10-13'] ['2026-11-16']  non-ISO: 0 []
 publishers: 60 [('California Department of Fish and Wildlife', 2432), ('California Department of Water Resources', 486), ('California Energy Commission', 212), ('California Department of Health Care Services', 200), ("California State Controller's Office", 179), ('California Franchise Tax Board', 147), ('Department of Health Care Access and Information', 131), ('CAL FIRE', 119)]
 datasets with a FeatureServer distribution: 1874
 service hosts: [('services2.arcgis.com/Uq9r85Potqm3MfRV/', 1468), ('utility.arcgis.com/usrsvcs/', 146), ('services3.arcgis.com/bWPjFyq029ChCGur/', 74), ('caltrans-gis.dot.ca.gov/arcgis/', 65), ('gis.conservation.ca.gov/server/', 65), ('services7.arcgis.com/7MUwsS9z05YumJRZ/', 64), ('services1.arcgis.com/jUJYIo9tSA7EHvfZ/', 29), ('services6.arcgis.com/snwvZ3EmaoXJiugR/', 22), ('services3.arcgis.com/uknczv4rpevve42E/', 16), ('services2.arcgis.com/zr3KAIbsRSUyARHG/', 14)]
 sample: {"title": "California Grants Portal Grant Awards 2024-2025", "identifier": "14aca9b5-d384-43eb-ba8e-81fc94aea432", "modified": "2026-11-16T08:35:02.188114", "license": null, "accrualPeriodicity": null, "keyword": ["2024-2025", "California Grants Portal", "Grant Award", "Grants", "business", "individual", "loans", "nonprofit", "public agency", "tribal government"], "landingPage": null}
```

```
14:14:36 geoportal  http=200 size=21677278 t=153.0s acao=* datasets=4020 accrualPeriodicity_present=0
```

Reading: `accrualPeriodicity` is absent on **4,020 of 4,020** Geoportal records, on every record of the utility
feed and on **4,696 of 4,696** `data.ca.gov` records — no stated cadence exists anywhere in the stand-in estate.

### 4.7 Traps

| # | Trap | What the app does |
|---|---|---|
| **T-1** | A 404 with an HTML page is not a WAF challenge; testing "HTML body" before the status misfiles it (this recipe's own probe did) | `classifyReach` tests status first (§2.6); a fixture asserts 404-HTML → `gone-candidate` and 200-HTML → `challenge` |
| **T-2** | The SWRCB `/arcgis/` path is behind an **intermittent** Imperva WAF that can answer **HTTP 200 with an HTML challenge** (recorded in the California inventory); `/portalserver/` is always open | The crawl uses `/portalserver/`; a 200-HTML read is `challenge`, retried once, never parsed as empty |
| **T-3** | A secured folder or service answers **HTTP 200** with `error.code 499` | `forbidden`, with the code; the folder's previous services are kept |
| **T-4** | A listing can drop a whole folder (or return 0 services) once | Retry the listing in the same crawl; `gone` needs two consecutive misses; never delete on one |
| **T-5** | A root listing can 404 while the host and its services are alive (`rest/info` 200) | Listing failure is recorded per host, separate from service reach |
| **T-6** | Later reads of the same layer JSON can return **earlier** `editingInfo` values (CDN/replica) | Keep the max seen per field with fetch times; flag *inconsistent read*; never an edit |
| **T-7** | `lastEditDate` also moves on a property change; `dataLastEditDate` is the data clock (no Esri definition found — inferred from its name and the KB's "Data Last Updated") | Clock = `dataLastEditDate`, else `lastEditDate`, the field named on screen and in exports |
| **T-8** | An on-premises service's `serviceItemId` lives on its own portal, not arcgis.com; an item can 403 while its service is public | Item URL from `owningSystemUrl`; item failure → owner *not readable*, the service stays `ok` |
| **T-9** | Extents arrive in 3857 / 102100 / 4326 / 4269 / 3310 / 6340-102058 / none | Convert the listed wkids; others *not converted, not drawn* |
| **T-10** | `objectIdField` is null on 557 layers, and 102 carry a non-OID `OBJECTID` column or an `OBJECTID_1` OID | OID read by `esriFieldTypeOID`; shown with origin; never assumed |
| **T-11** | Service names with spaces must be URL-encoded (192 false failures in the first crawl) | `encodeURIComponent` per path segment; a test with a spaced name |
| **T-12** | The same service is listed as FeatureServer **and** MapServer | Grouped as *"same service, two types"*, not as a near-duplicate pair |
| **T-13** | 2.5 % of reads failed transiently at concurrency 16; all recovered | Crawl concurrency ≤ 8 per host; one retry after 2 s before `unreachable` |
| **T-14** | Item `owner` values are often personal account names | Shown on the customer's estate; withheld in the stand-in (SR-7) |

---

## 5. Build steps — the house vanilla pattern

The house pattern (`strata/docs/guide/building-apps.md` §1): `index.html` + a domain module + `layers.mjs` +
`server.mjs` + `test-registry.mjs` (live) + `test-render.mjs` (offline) + `drive.mjs` (real headless Chrome
over CDP) + `README.md` + `shots/`. Vanilla JS, no framework (a table, a map and a panel need none).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default (stand-in) |
|---|---|
| Whose estate? | **Stand-in**: the ten public California roots of §3 |
| Fallback threshold when no cadence is stated | **24 months** |
| Judge by observed cadence? | **No** (shown, labelled inferred) |
| Port | **8180** (sector range 8180–8189; CDP 9180) |

### 5.1 Prerequisites and vendoring

`strata/packages/map-controls/dist/` must exist (the library is built once, before the wave — do not rebuild
it here). Then:

```bash
cd strata
node packages/map-controls/scripts/vendor.mjs <app dir>
node packages/map-controls/scripts/check-drift.mjs <app dir>    # must print OK
```

MapLibre GL JS from the app's `vendor/` (copied from `strata/node_modules/maplibre-gl/dist/`), never a CDN at
runtime.

### 5.2 The crawl (`crawl.mjs`) — the product's own crawler

`node crawl.mjs [--roots roots.json] [--out data/]` reads every root in `roots.json` (§3 R1–R10, as written
there — id, label, URL, kind `server|hosted`):
1. **List**: `GET {root}?f=json`, recurse `folders` to depth 3; a failed listing is retried once after 20 s;
   still failing → recorded under `hosts[id].listingFailures` (`{folder, http, code, at}`).
2. **Read**: for each `FeatureServer`/`MapServer`, `GET {svc}?f=json` and `GET {svc}/0?f=json`
   (concurrency ≤ 8 per host; each path segment `encodeURIComponent`d; one retry after 2 s); classify with
   the shared `classifyReach` (the domain module is imported by the crawler — one classifier).
3. **Items**: where `serviceItemId` exists, `GET {portal}/sharing/rest/content/items/{id}?f=json` —
   `portal` = `owningSystemUrl` from the service JSON, else `https://www.arcgis.com` for hosted roots.
4. **Write** `data/crawl-<UTC yyyymmdd-hhmm>.json`:
   `{ crawl:{startedAt, finishedAt, roots, version}, hosts:{…}, rows:[{rowId, host, folder, name, type,
   url, reach, reachReason, http, fetchedAt, layers, tables, layer0:{name, geometryType, oid, oidOrigin,
   fieldsHash, nFields, editingInfo, extent:{xmin,ymin,xmax,ymax,wkid}}, copyrightText, serviceItemId,
   item:{state, owner, modified, licenseInfo, accessInformation}}] }` — **metadata only, never features**.
5. **History**: append each row's edit clocks to `data/history.json` (`rowId → [{fetchedAt,
   dataLastEditDate, lastEditDate, schemaLastEditDate}]`, last 20 reads) and update `data/crawls.json`
   (index of crawls, newest first). `--reread hosted` re-reads only layer 0 of the hosted roots (≈ 3 min) and
   appends to the history — the second read that makes *observed cadence* and *inconsistent read* possible.

Run it **twice** before a demo (a full crawl, then `--reread hosted` ≥ 30 minutes later). The crawl takes
≈ 15–20 min at concurrency 8. Its log prints the §4.1-shaped table so a run can be compared with §4.

### 5.3 Files

```
app/
  index.html          header · map + detail · grip · views + filters + grid · footer (all inline CSS)
  registry.mjs        domain (pure, imported by crawl, page and tests): classifyReach, classifyFreshness,
                      parseCadence, observedCadence, groupDuplicates, normaliseName, extentToLonLat (3857/4326/
                      4269/3310/UTM 10-11), viewCounts, toCsv/toJson, ruleHash, csv parsing for the two files
  crawl.mjs           §5.2
  roots.json          §3 R1–R10
  layers.mjs          LayerDescriptors (§2.4), footprint GeoJSON from rows, legend HTML
  grid.mjs            virtualised registry grid (registry-grid, §2.8)
  pdf.mjs             minimal one-page PDF writer (text only; no map image)
  server.mjs          static server, port from argv/env (default 8180), serves app/ and data/
  data/               crawl-*.json · crawls.json · history.json · ca-outline.geojson (generalised state outline)
  map-controls/       vendored (never edited)
  vendor/             maplibre-gl.js/.css
  test-registry.mjs   live suite
  test-render.mjs     offline suite
  drive.mjs           browser suite
  README.md · package.json · shots/
```

### 5.4 `registry.mjs` — the domain

Pure functions only (no DOM, no fetch). **Reprojection**: 3857/102100 inverse Web Mercator; 4326/4269
identity; **3310** California Albers inverse (GRS80; lat0 0°, lon0 −120°, φ1 34°, φ2 40.5°, false easting 0,
false northing −4,000,000); **UTM** zones 10/11 (wkids 26910, 26911, 6339, 6340, 102057, 102058) inverse
Transverse Mercator on GRS80. Each converted extent → a 5-point polygon (the four corners densified to 8
points per side so Albers and UTM curves stay honest). An extent wider than 30° or outside −180…180 /
−90…90 after conversion → *"extent not plausible — not drawn"* (a world extent from a mis-set service is
listed, not drawn over California). `ca-outline.geojson`: the state's outline generalised to ≤ 400 vertices,
built once from the crawl's own `CA_Counties` layer by `crawl.mjs --outline` (a `returnGeometry` query with
`maxAllowableOffset`, dissolved in the script) — public, CA DOF attribution in the Layers drawer.

### 5.5 `layers.mjs` — the map spec

One GeoJSON source `footprints` built from the rows (state class in a property), layers per §2.3 (fill
30/255, outline 1.5 px; largest-area first so local extents sit on top; extents over 10 deg² outline-only at
14 % opacity, 1 px), `selected`, `flash`, `preview`
(added on demand), `ca-outline`. `about` per layer: what · source (the crawl, its window) · licence. The
legend lists each class with `n of N`.

### 5.6 The grid, the detail and Re-read

`grid.mjs` virtualises (row height 28 px; only visible rows in the DOM; header sticky). The detail renders
from the row + history; **Re-read now** calls `fetch(url + '?f=json')` and `…/0?f=json` from the browser,
classifies with the same `classifyReach`, and on failure keeps last-good with *"unreachable as of hh:mm"*.
**Re-read these** runs the same over the current view's non-ok rows (concurrency 4) with a progress line.
Preview: FeatureServer → `…/0/query?where=1%3D1&outFields=&returnGeometry=true&f=geojson&resultRecordCount=2000`
with *"first 2,000 of N"* from a `returnCountOnly` call; MapServer → `…/export?bbox=…&f=image`; never for a
loaded customer estate unless the user turns it on (it sends the map view to the customer's own host only).

### 5.7 The export

- **Registry CSV**: line 1 `# Read-only inventory — not the catalogue of record, not an access-control
  system, not a records-retention schedule.`; line 2 `# stand-in: public California ArcGIS servers` (or
  `# your estate (local)`); line 3 `# crawl <start>–<end> UTC · hosts 10 · rule <text> · rule_hash <h> ·
  exported <ts>`; then the header `host,folder,service,type,url,layers,tables,geometry,oid,oid_origin,reach,
  reach_reason,fetched_at,crawled_at,last_good_at,last_edit,last_edit_field,last_edit_origin,
  max_seen_note,cadence,cadence_origin,observed_cadence,freshness,dup_group,dup_scope,dup_method,owner,
  owner_origin,licence,licence_origin,attribution,consumers,consumers_origin,note,for_meeting`.
- **Registry JSON**: `{ metadata:{ notOfRecord, standIn, crawl, rule, ruleHash, standards, exportedAt },
  rows:[…] }`.
- **This view (CSV)**: the same columns for the visible rows, plus the view line as line 4.
- **Meeting one-pager (PDF)**: title *"Layer registry — for the governance meeting"*, the SR-2 line, the
  stand-in line, the crawl window, the four view lines with denominators, the rows ticked *for the meeting*
  (≤ 40; *"+N more in the CSV"*), the rule, footer with the SR-2 line and page 1/1.
- Filenames: `layer-registry-<stand-in|your-estate>-<yyyymmdd-hhmm>.<ext>`. Never a token, never a URL
  parameter carrying a token.

### 5.8 Local state

Notes, meeting ticks, the loaded list's parse, the annotation merge and the Rule live in `localStorage`
under `elr:` keys (try/catch; the app works without storage), each surface labelled **"local — not
shared"**. A *Clear local state* item in About removes them. Tokens are memory-only.

### 5.9 Run

```bash
cd app
node crawl.mjs && node crawl.mjs --outline          # once; then later: node crawl.mjs --reread hosted
node server.mjs 8180
# open http://localhost:8180/
node test-registry.mjs   # live
node test-render.mjs     # offline
CDP_PORT=9180 node drive.mjs 8180                     # browser
```

### 5.10 Write-back

**None.** The registry is applied by its owner: the CSV/JSON is imported into the portal administrator's own
register or the enterprise data catalogue, by their own process. The app has no write path, optional or
otherwise.

---

## 6. Verify the app

**Live suite (`test-registry.mjs`)** — against the real hosts, today:
- Each root in `roots.json` answers its listing (or its recorded listing failure: CAL FIRE on-premises 404)
  and the counts are within ±5 % of §4.1 or printed as a difference (never a silent pass).
- Reach fixtures classify as §4.5: Cal OES `CA_Oil_Pipeline_2018` → `forbidden (499)`; Caltrans `Utilities`
  folder → `forbidden`; CAL FIRE `FRAP/California_Vegetation_WHR_TYPE` → `gone-candidate (404)`; CAL FIRE
  on-premises root → listing failure 404 (**not** `challenge`); `CA_Counties` hosted → `ok` with
  `dataLastEditDate`; Geoportal `CA_Counties` → `ok`, no edit date.
- Item lane: a hosted item answers with `owner`; a Caltrans item resolves only through `owningSystemUrl`.
- A spaced service name is encoded and reads `ok`.
- Extent conversion on live extents (3857, 3310, 6340) lands inside California's bounding box.
- The crawl file of the newest crawl has every row with `crawledAt`, `fetchedAt`, `reach` in the five states.

**Offline suite (`test-render.mjs`)** — `node --check` every `.mjs` first, then pure functions and the page
model with fixtures: one fixture per reach state including **404-HTML vs 200-HTML (T-1)** and a 200 + 499;
freshness per class (within · stale · inconsistent · no edit date · no cadence to judge · not checked); the
cadence parser on `R/P1M`, `R/P1D`, `monthly`, `asNeeded`, `notPlanned`, `irregular`, `bogus`; observed
cadence from a 3-read history; the fallback change (24 → 12 months) changes the stale count deterministically
and the rule hash; duplicate grouping (name only · name + extent · same-service-two-types); reprojection
(3310, UTM 11, 4269) against known points; the SR-2 line on every screen state and in CSV line 1 / JSON
`metadata` / PDF; every owner/cadence/last-edit/licence cell has an origin; the stand-in owner mask; the
forbidden strings absent; designed states (no crawl · old crawl · listing failure · no extent).

**Browser suite (`drive.mjs`, real headless Chrome over CDP, `CDP_PORT=9180`)**:
- First paint: table with the newest crawl's count, map footprints, crawl chip, stand-in badge, SR-2 footer;
  screenshot light and dark.
- `runMapControlsConformance({ tools: {}, expect: { minLayers: 4, scale: false } })` — counts into the total;
  the open basemap gallery screenshotted (Follow the theme · Recommended · More basemaps, 33 entries).
- Theme swap `vt-gray` ↔ `vt-gray-dark`; **no OpenFreeMap request** in the network log.
- Esc order (§2.4) step by step; detail panel and split grips by drag and by arrow keys.
- Row → map (`zoomTo` + flash) and map → row; the detail lists origins and fetch times.
- **SR-1:** block one host with `Network.setBlockedURLs`, Re-read now on its row → last-good kept and
  *"unreachable as of hh:mm"*; unblock, re-read → `ok`.
- **SR-7:** load a two-host service-list fixture; assert the request log holds **no request** to any host
  other than `localhost`, the basemap hosts and the two listed hosts, and that no request carries a row
  value to a third party; the token typed for one host is never sent to the other and never appears in
  `location.href`, storage or any export.
- Exports: each file opens and begins with the SR-2 line; the PDF has one page.
- Contrast re-measured in the page (≥ 4.5:1 both modes).
- **Demo path:** the three moments of §2 (orient → *Stale beyond cadence* / *Duplicate groups* /
  *Unreachable today* + Re-read these → Export), each screenshotted to `shots/demo-1…3-*.png`.

**General checks, every app**: every local state says *"local — not shared"* and its export opens · no
seeded record exists (none is generated) · the not-of-record line on screen and in every export · vintage
(crawl window + fetch time) on every figure · no distance claimed · no silent truncation · the standard
cluster in order, full gallery, `check-drift` OK · the demo path screenshots.

**Limits to state in the README and the About.**
- *Unreachable today* may hold only a token-gated row, which "Re-read these" cannot recover; the SR-1 recovery
  is proven by blocking a host in `drive.mjs`, not by a live outage.
- *Gone* cannot show until two of the app's own crawls both miss the service.
- *Observed cadence* rests on two reads (crawl + one re-read) — labelled inferred.
- The forbidden-word check on exports covers the header block and app-written columns only (publisher names are
  quoted as published).

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

New entries for the troubleshooting catalogue (they go in through the sector's shared harvest, not edited
here):
1. **Classify reach by status before body** (T-1) — an HTML 404 page is not a WAF challenge.
2. **Layer `editingInfo` is not monotonic across reads** (T-6) — keep the maximum seen, flag the backward read.
3. **`lastEditDate` ≠ data edit** (T-7) — prefer `dataLastEditDate`, name the field.
4. **An on-premises `serviceItemId` resolves on `owningSystemUrl`** (T-8).
5. **A services listing is not a deletion record** (T-4, T-5) — two misses, and listing failures kept apart
   from service reach.
6. **Extents in California Albers (3310) and UTM (6340/102058)** (T-9) — convert or decline, never draw raw.

Library gap (report, do not fix): `@strata/core-map` has no helper to reproject an ESRI `extent` from a
projected wkid; the app carries its own inverse Albers / UTM.

---

## 8. Sources

**Data (read 2026-11-16).** The ten ArcGIS REST roots of §3 (State Geoportal; Caltrans; DWR; CAL FIRE
on-premises and hosted; Cal OES hosted; Department of Conservation; CPUC; City of Los Angeles; State Water
Board). ArcGIS Online item JSON (`/sharing/rest/content/items/{id}`). Each on-premises portal's item JSON via
`owningSystemUrl`. DCAT-US feeds: `gis.data.ca.gov/api/feed/dcat-us/1.1.json`, `data.ca.gov/data.json`. After the sector's shared-harvest merge these
roots are listed in `.private/data_sources/data_sources_ca.md` under *ArcGIS servers (roots)*, and the
traps above under the SWRCB WAF note and a new *Estate crawl* subsection.

**Standards.** DCAT-US 1.1 (Project Open Data metadata schema, resources.data.gov) — `accrualPeriodicity`,
`modified`. DCAT-US 3.0 and W3C DCAT 3 — `dcat:accrualPeriodicity`, `dct:modified` ("actual data changed").
ISO 19115-1:2014 `MD_MaintenanceFrequencyCode` (ISO/TC 211 codelist). ISO 8601 repeating durations. ArcGIS
REST API — layer `editingInfo` (Esri REST help shipped with ArcGIS Server, `?f=help`); services directory;
error codes 498/499. Esri KB 000026831 (item "Updated" vs "Data Last Updated"). ISO 19157-1 (context only —
no quality claim). The buyer's corporate data-governance policy (supplied by the buyer).

**Library.** `strata/docs/guide/building-apps.md` §1 · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` · `recipes/COMPONENT-MANIFEST.md`
§3b / §6c · `recipes/README.md` "Recipe anatomy" · `@strata/map-controls` README.
