# Recipe — Metadata & Alias Governance (Geodata Management)

> State: RECIPE COMPLETE (study and recipe 2026-11-16).
>
> §1 written at GD.11 (2026-11-16); §2–§8 written at GD.12 (2026-11-16, own re-probe 18:04–18:08 UTC). Binding inputs: the sector's positioning
> (boundaries, sector rules SR-1…SR-8, buyer brief), the allocation (purpose, sector-rule rulings, template,
> inline pack) and the GD.03/GD.04 probe of the California estate. No old recipe or app exists for this pick;
> the published website line is the only prior copy. Template `media-pager` — "record pager"; ports 8183–8185.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a named set of layers about to be shared, sold or submitted: element by element against a named
> profile, which metadata is present, present but empty, absent, not readable or not checked — and what
> exactly must be fixed on each layer before it goes out?**

Every element of every layer's record sits in exactly one **state**. The five states are the app's
classifier; only *present* scores:

| State | What the wire said | Example from the California probe (GD.03/.04) |
|---|---|---|
| **Present** | the element has a value that is not a placeholder | CAL FIRE `FHSZSRA25_3` item: description 1,038 chars, licence 516 chars, credits stated |
| **Present but empty** | the key exists but holds `""`, a field alias equal to its field name, or a description equal to the title | `copyrightText: ""` on 2,190 of 2,741 readable services; alias == field name on 50.6 % of 66,728 fields |
| **Absent** | the key is not in the record at all (or the service has no portal item) | DWR and CPUC services publish no `serviceItemId` — no item-level description, licence or credits exist to read |
| **Not readable** | the host or the item answered 401/403/499, a challenge page, or not at all | DOC *Quaternary Faults*: service public, its portal item 403 `GWM_0003` |
| **Not checked** | outside what the profile can test from the wire, or capped | Energy Safety §3.4 asks the Description to define coded values and name source files by filename — content a metadata read cannot judge |

*Not readable* and *not checked* leave the denominator and are counted separately (SR-4). A score is never
printed without its profile, version and rule (SR-5).

The published line — *"Bilingual descriptions, field aliases, publish workflow, freshness tracking"* — is
answered as **descriptions + aliases + credits + licence, scored against a named profile, with a draft fix
per gap**. *Publish workflow* becomes **readiness + exported drafts** (no write path — the sector is
read-only); *bilingual* becomes English only; *freshness tracking* belongs to the sector's registry app (§1.1
below).

### 1.1 The decision it drives, and who makes it

- **Decision:** for each layer in the set — **ready to go out**, or **back to its owner** with a list of
  draft fixes (a description draft, an alias table, a credits line, a licence statement). The go / back
  decision is taken per layer; then the set goes out or waits.
- **Who decides:** the **regulatory-data lead or GIS standards lead** who signs off the release — at a small
  California electric utility, the person who assembles the quarterly GIS data submission to the state's
  Office of Energy Infrastructure Safety; at a data vendor, the data-product lead whose metadata *is* the
  product page. The **user** is their GIS analyst, who today opens each layer's item page and service page by
  hand, or exports metadata to XML and reads it.
- **Cadence:** quarterly for the utility (Energy Safety's GIS data is due **1 May, 1 Aug, 1 Nov and 1 Feb**,
  Data Guidelines v4.1 Table 1) and the week before any data release for a vendor.
- **Market:** US-California. **The market is where the data is verifiable, not necessarily where the buyer
  is.** The sample set is real public California hosted layers relevant to an electric utility (Cal OES
  investor-owned-utility service territories, transmission lines, PSPS counties; CAL FIRE fire-hazard
  severity zones 2023 and 2025; an IOU's ICA circuit segments), labelled **stand-in** on every screen and
  export. English only.

### 1.2 How the market does this today — benchmarks read 2026-11-16

| Benchmark (page read) | What it does | What it lacks for this question |
|---|---|---|
| **ArcGIS Pro metadata editor** (Esri help, "Create ISO 19115 and ISO 19139 metadata") | Flags missing required content **per editor page** ("click each page … where required content is identified as being missing"); exported ISO 19139 XML "can be validated with versions of the ISO 19139 XML schemas"; a blank mandatory element gets "a nilReason code … added automatically" | One local item at a time; validation is page-level and XML-schema-level; Esri says the ISO 19139 *Required* tab list is "incomplete in the current version"; empty and absent collapse into one nil marker; no read of a live service's field aliases |
| **ArcGIS Online "Item information" score** (Esri help, "Configure item details") | An item-page bar with "improvement suggestions"; the checklist "tracks the sections you update" | A fixed, unpublished element list and weights (no named profile); item level only — layer description and field aliases are not scored; no export of the gaps |
| **mdEditor** (ADIwg / USGS open source; GitHub + profile-creation guide) | A "web application for writing metadata" (ISO 19115-1/-2, FGDC); a **profile** "determines which fields are displayed", a schema "which fields are required"; conditional rules; custom error messages | The closest to a user-chosen named profile — but it validates records **authored inside the tool**, not live ArcGIS services; no wire read, no unreadable state |
| **GeoNetwork** (4.4 user guide, "Validation") | Editor clicks *Validate*; results by level; status stored per record and filterable; remote INSPIRE validator | Record-level, catalogue-internal; no ArcGIS REST read; no draft fixes |
| **CKAN ckanext-spatial / ckanext-dcat** (docs) | ISO 19139 validation against XSD, Schematron, Gemini, INSPIRE profiles; DCAT schemas "with validation" | Validates harvested XML / catalogue records; not ArcGIS field aliases; no per-element five states |
| **DCAT-US validator** (harvest.data.gov/validate) | URL, pasted JSON or file; schemas *DCAT-US 1.1 federal · 1.1 non-federal · 3.0 catalog*; reports "missing required fields … invalid or unsupported values" | Checks a finished `data.json`, not the layers behind it; one fixed profile per run; no draft |
| **FME XMLValidator** (Safe Software docs) | Syntax / namespace / schema validation; errors with line and column | XML well-formedness and schema only — no completeness judgement, no ArcGIS read |
| **Atlan Metadata Completeness** (Atlan docs, added; re-read by hand) | Each component has its own score value ("the score value added when an asset contains a description"); a component that does not apply is left out ("If the asset doesn't have a description, this component isn't included"); description, owner, tags, certificate, readme length, custom metadata | The closest on mechanics — but no ArcGIS sources, no named standards profile, no empty-vs-absent-vs-unreadable split, no drafted fixes, and it **writes back** ("Updates the custom metadata attributes (score, missing metadata, and score contributors)") |
| *Not read:* USGS `mp` (pages 404/403), Microsoft Purview and Alation data-quality pages (404 / redirect) | — | Not cited as findings |

**What none of them does:** read live ArcGIS REST **layer and item** metadata across hosts, score it against a
**user-chosen named profile** whose rule is visible, keep **present-but-empty apart from absent and from
unreadable**, and draft a fix **per element** — while writing nothing back. The closest two split the job:
mdEditor has the named profile but not the wire; Atlan has configurable weights but not ArcGIS, not the five
states, and it writes. Esri's own tools work one item at a time and do not score field aliases.

### 1.3 The standards it answers — read 2026-11-16

- **DCAT-US 1.1** (Project Open Data metadata schema, resources.data.gov — re-read by hand): *Required* —
  title, description, keyword, modified, publisher, contactPoint, identifier, accessLevel (bureauCode and
  programCode for US federal agencies only — **not checked** for a state or private publisher);
  *Required-if-applicable* — license, rights (when access is restricted or non-public), spatial (when the
  dataset is spatial), temporal, distribution (when it has an access or download URL). Every layer here is
  spatial, so `spatial` is required.
- **Energy Safety Data Guidelines v4.1** (Office of Energy Infrastructure Safety; memo 22 Dec 2025, pages
  dated 21 Mar 2025) **§3.4 Metadata**, for features and tables in the Asset Point, Asset Line, PSPS Event,
  Risk Event and Initiative datasets: **Description** — "definitions for any coded field values and values not
  in domains defined by Energy Safety" and the methodology, "identifying the sources (by filename)";
  **Credits** — "the entity or entities, including the names of any contracting companies, responsible for
  collection or development of the submitted data". The utility "is not required to use the native GDB
  metadata" and may supply PDF, Word or Excel. **§3.5.2** — the quarterly Spatial Data Status Report carries
  *Metadata Included (Yes/No)* and *Metadata Absence Explanation*. Non-conforming submissions "will fail
  validation and be rejected" and must be corrected and resubmitted.
  → From the wire, Description and Credits are checkable as **present / empty / absent** only; whether the
  Description defines the coded values and names source files is **not checked**. The profile ships as
  **"Energy Safety v4.1 §3.4 — partial (2 elements, content not checked)"**.
- **ISO 19115-1:2014** — the text is paywalled and the public summaries were unreachable on 2026-11-16, so no
  mandatory-element list is cited. GD.12 names an **"ISO 19115-1 core subset (app-defined)"** profile whose
  elements are listed in its rule panel and **never presented as the ISO mandatory set** until a primary text
  is read.
- **ArcGIS REST** (Esri developer docs): item `description` ("Item description"), `snippet` ("a short summary
  description of the item"), `licenseInfo` ("any license information or restrictions"), `accessInformation`
  ("information on the source of the item and its copyright status" — shown as *Credits*), `tags`; layer
  `description`, `copyrightText` and `fields[].alias` (the layer reference shows them without a definitions
  table; its own examples carry `copyrightText: ""` and an alias that does not match its field name).
- **ISO 19157-1** — named only as what the app does **not** assess (positional, thematic, temporal accuracy).

### 1.4 Honest scope — and the write rule

- **Readiness check — not a conformance certificate, not the Energy Safety validation of record, not an
  ISO 19157 quality report** (SR-2). Energy Safety's validation of the submitted geodatabase is the record;
  this app checks **the published or hosted copy** of each layer (or a metadata file the customer loads), and
  says so on every screen and export.
- **The wire is not the submission.** A utility submits a file geodatabase; its metadata may live in the GDB
  or in a separate PDF/Word/Excel file. So the app has two input lanes: (1) the **published services and
  items** (the demo's lane), and (2) a **customer-loaded metadata file** (layer → description, credits,
  aliases), local only, never sent anywhere (SR-7).
- **No write path.** The question is answered entirely by reading. Every fix is a **draft** held locally
  ("local — not shared") and exported — an alias table, a description draft, a credits line, a DCAT-US 1.1
  record draft, and the two Status Report columns (*Metadata Included*, *Metadata Absence Explanation*) as a
  draft. The owner applies them in ArcGIS Pro, their portal or their submission, by their own process.
- **An app-suggested alias is a suggestion (inferred)**, never shown as the layer's alias (SR-3).
- **No freshness verdict** (the registry sibling owns it); the last-edit date is one element, present or absent.
- **No geometry or attribute validation** — the app never downloads features to test them.

### 1.5 The new number — the demo story's "aha"

What the benchmarks cannot say, because none reads ArcGIS layer **and** item metadata from the wire against a
named profile with five states: **per profile, how many layers would fail, with the unreadable and the
unchecked counted apart.** From the GD.03/GD.04 probe of the California estate (2,745 services, 10 hosts):

> **"Across 2,668 readable layers, 33,791 of 66,728 field aliases (50.6 %) only repeat the field name;
> `copyrightText` is empty on 2,190 of 2,741 readable services; in a sample of 60 Cal OES items the
> description is empty on 47 and the credits on 51."**

Against the **Energy Safety v4.1 §3.4 — partial** profile, Credits alone is empty on most of that hosted
sample, so most of those layers would go **back to their owner** before content is even considered. The
per-set figure — *"X of Y layers fail · scored N of M elements · K not readable · methodology content not
checked"* — is measured on the GD.03 sample set (13 layers + one IOU ICA circuit-segment layer) at GD.12 and re-measured by
the build; it is never quoted before it is read.

The demo's three moments: **orient** (the record pager on the first layer, the profile named in the header,
state and origin glyphs beside each element) → **aha** (switch the profile from DCAT-US 1.1 to Energy Safety
v4.1 §3.4 — the set line changes; *failing only* pages through the layers going back) → **export** (gap list
+ per-layer drafts + the Status Report columns draft, each opening with the not-of-record line).

### 1.6 Salvage

No old recipe or app exists for this pick (no archive is made). Reused as input only: the published website
line; the sector's GD.03/GD.04 probe (the pool numbers, the 13-layer sample set, the item-portal lane via
`owningSystemUrl`, the five-state fixtures); and, from the registry sibling's recipe, the **pattern** of the
origin glyphs (● read · ✎ authored · ◇ inferred), the in-memory token rule and the status-before-body reach
classifier — not its silhouette.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**Enterprise Layer Registry** (this sector's first app) is breadth: one row per service across a whole estate,
with reach, the last data edit against a stated cadence, and near-duplicates. It owns freshness. So this app
never says "stale", never lists a whole estate, and shows a layer's last-edit date only as one element that is
present or absent. A layer reaches this app from the registry only as an exported list the user loads — the
two apps never call each other.

**Open-Data Hub Portal** (this sector's rebuilt catalogue) is the consumer's view: a public page per dataset,
a live preview, coverage of a place, downloads at the publisher. It shows metadata as it is and never scores
it. So this app renders no public dataset page, no hover preview and no download; its unit is the record
being prepared, not the dataset being discovered. The two may share the DCAT-US field names — a shared
vocabulary, not an overlap.

**NG9-1-1 GIS Readiness Portal** (emergency management) checks feature-level pass rates against a named
addressing standard, with a KPI strip and a map of failing features. This app borrows only the idea of
readiness against a named standard with a fix list per owner; it has no KPI strip, no map of failing
features, and it never looks at features — its unit is the metadata record.

**Data Quality & Validation** (the sector's standby pick, not built) would test geometry and attribute
domains. This app reads metadata only; the two never share a check.

**Verdict:** the pick holds; nothing invalidates it. One reshape inside the allocation, for GD.12: because the
regulated buyer submits a geodatabase, not services, the app takes a **customer-loaded metadata file** as a
second lane and adds a **Status Report columns draft** (*Metadata Included* / *Metadata Absence Explanation*)
to the exports; the ISO 19115-1 profile is an **app-defined core subset**, labelled so, until a primary text is
read. No fallback, no drop.

## 2. UI design spec

`Template: media-pager`, read-only **"record pager"**. Family: **reading-pane-first, demoted map**. The
**record pane** (left, ~60 % of the width) is the product: one layer's metadata record, element by element,
under the profile chosen in the header. A **locator map** sits in the right column (≥ 360 × 420 px, so the
whole control cluster fits). A **pager** steps through the set. There is no big table, no KPI strip, no
ranking and no map of failing features. Every value on screen is **read from the wire, authored in a file
the customer loaded, or inferred by the app** — and says which. The only things a user makes — draft fixes
and "reviewed" ticks — are local and leave as exports.
Light theme by default (a document leaves the app; §6 screenshots check it against dark).

**The signature loop.** The header names the **profile** (picker: *DCAT-US 1.1 (non-federal)* · *Energy
Safety v4.1 §3.4 — partial* · *ISO 19115-1 core subset (app-defined)* · *House release check —
descriptions & aliases (editable)*), its version and a **Rule ▸** link, and prints the **set line**:
*"X of Y layers go back to their owner · N of M scored elements present · K not readable · U not checked"*.
The record pane shows the current layer: its title, host, URL, fetch time, item state, then **one row per
element of the profile** — state glyph + word, origin glyph, the field it was read from, the value read
(first 240 characters, *"more"* expands) — and **beside every gap a draft field** (local). Elements outside
the profile are listed below a divider as *"not in this profile"* (greyed, never scored). Below the elements,
the **field-alias table**: one row per non-system field (name · type · alias read · state · draft alias with
an *inferred* suggestion). The **pager** `‹ 3 / 13 ›` steps the set in its loaded order; *"Going back only"*
narrows it. The **locator map** frames the layer's extent (asked of the server in WGS 84, §4.3) with a live
preview of its first 2,000 features; clicking the map offers the set's layers whose extent covers the point
(smallest first) and jumps the pager. **Export ▾** writes the gap list, the drafts and the Status Report
columns draft.

**The three demo moments this must make possible.**
1. *Orient.* The app opens on layer 1 of the **stand-in set** — *"stand-in: 13 public California hosted and
   agency layers play your release set — load your own layer list to replace it"* — under **DCAT-US 1.1**.
   The set line reads *"8 of 13 layers go back to their owner (1 more not judged in full) · 90 of 112 scored
   elements present · 5 not readable · 39 not checked"* (§4.4 — the build re-measures it).
   The first record (CAL FIRE *FHSZSRA25_3*) shows *title ○ present but empty — repeats the service name*
   beside a draft field holding a title suggested from the service name (◇ suggestion — never the value).
2. *The aha.* The presenter switches the profile to **Energy Safety v4.1 §3.4 — partial**: the set line
   changes to *"5 of 12 layers go back to their owner · 1 not judged · 16 of 24 scored elements present ·
   2 not readable · 13 not checked"*; **Going back only** pages to Cal OES *California Electric
   Transmission Lines*: Description ○ empty, Credits ○ empty, *content ? not checked*. Then **House release
   check**: *"13 of 13 go back"* — the alias table shows *"0 of 18 fields carry an alias other than the
   field name"*; across the set **103 of 168 non-system fields (61.3 %) only repeat the field name**.
   The Department of Conservation layer shows ⊘ *not readable — item answered HTTP 200 with error 403
   GWM_0003* and leaves the denominator.
3. *The export.* **Export ▾** → *Gap list (CSV) · Drafts — this layer (metadata.toml · aliases CSV ·
   popupInfo.json · DCAT-US record JSON) · Drafts — whole set (JSON) · Status Report columns — draft (CSV) ·
   Readiness one-pager (PDF)*. Every file opens with *"Readiness check — not a conformance certificate, not
   the Energy Safety validation of record, not an ISO 19157 quality report."*, the stand-in line, the profile,
   its version and the rule hash.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. It reads what servers and portals publish about each
> layer and shows where each value was read from and when; it never edits a layer, a metadata record, an
> alias, a licence, a sharing level or a feed, and it never publishes. Everything the user builds in it —
> a layer list, a metadata file, draft fixes, "reviewed" ticks, rule edits — lives in the browser, is
> labelled "local — not shared", and leaves only as an export the owner applies in their own system. An
> organisation's internal layer list, service addresses and metadata are never sent to any third-party
> service. Every metadata value says whether it was read, authored or inferred; a value that is missing,
> empty, unreadable or not checked is shown as exactly that, and only what is present is scored. Every score
> names its profile and rule. Every live read shows its fetch time; an unreadable layer is a state, never a
> row of zeros. Licences and credits are shown as the publisher states them, or "not stated". Demo layers are
> real public California layers labelled "stand-in"; nothing is generated. Every map carries the standard
> map controls — the fixed top-right cluster and the full keyless basemap gallery — untouched. California
> data, English only.

**General rules restated.** **No shared write path and no write-back at all** — not even optional: this
sector's apps are all read-only, and the export is how a decision leaves. **Never the authority** — the SR-2
line on every screen and export. **Seeded state** — none: the stand-in set is real public layers read live;
nothing is generated; an app-suggested alias or title is a *suggestion* (◇ inferred), never shown as the
layer's value and never scored. **Vintage on every figure** — the set read's window on the set line, the
fetch time on every record, the date of each read element. **"No data here" is a designed state** (§2.6).
**Distance** — none is computed. **Never truncate silently** — every count prints its denominator and its
excluded classes; a long value is folded with *"more"*, never cut; the preview says *"first 2,000 of N"*.
**Keyless only** — a secured layer or item is *not readable (token required)*, never substituted and never
fetched with a demo key. **English only.**

**The sector rules, as this app binds them (SR-1…SR-8).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Fetch time, last-good, unreachable is a state** (binds) | Every record carries `fetchedAt` for the layer, the service and the item reads, and the set read's window `readAt`. **Re-read** fetches again from the browser; a failure keeps the last-good record and adds *"unreachable as of hh:mm — <reason>"*. Reach is classified **status before body** (§2.6): 401/403 or an ArcGIS `error.code` 498/499/403 inside a 200 → *forbidden*; 404 or `error.code` 400/404 → *not found*; 200 with an HTML body → *challenge*; timeout / reset / 5xx → *unreachable* (retried once). A layer that is not *ok* is **not readable** (SR-4) — every element ⊘, never scored | Fetch line under the record title; set-read chip in the header; *"as of hh:mm"* on every non-ok record | `fetched_at`, `reach`, `reach_reason`, `last_good_at` per layer |
| **SR-2 Not of record** | *"Readiness check — not a conformance certificate, not the Energy Safety validation of record, not an ISO 19157 quality report."* | Persistent footer, never dismissible; About | CSV line 1 · JSON `metadata.notOfRecord` · TOML first comment · PDF footer |
| **SR-3 Provenance — read · authored · inferred** (core) | Every element value: `read` (the wire, with the field named — `item.description`, `layer.copyrightText`, …), `authored` (the customer's metadata file), or `inferred` (an app suggestion: a prettified alias or title, *public* access from a keyless answer). **Inferred never scores and never fills the value column** — it lives only in the draft field, marked ◇ *suggestion*. The OID is read per layer (`objectIdField`, else the `esriFieldTypeOID` field) — never assumed | Origin glyph beside every value (● read · ✎ authored · ◇ inferred) and the field name in small type | `origin` and `field` columns beside every element; `draft_origin` (`user` · `suggestion`) beside every draft |
| **SR-4 Five states** (core — the classifier) | **present** · **present but empty** (`""`, a placeholder — `N/A`, `none`, `TBD`, `-` …, a description equal to the title, a title that repeats the service name, an alias equal to its field name) · **absent** (key not in the record, or no portal item exists) · **not readable** (layer or item not ok) · **not checked** (no wire field — publisher, contact, lineage — or content the wire cannot judge). Only **present** scores; not readable and not checked **leave the denominator** and are counted apart. When an element has two sources, *present* in either wins; else *not readable* outranks *empty* outranks *absent* (an unread item may hold the value) | Glyph + word + colour per element (● present · ○ empty · ∅ absent · ⊘ not readable · ? not checked); the set line always prints its denominators | The state word in every row, never a blank; the set line in the header block |
| **SR-5 Profile + rule are named config** (core) | Four profiles (§2.6); each = `{id, label, version, elements[], emptyRules[]}`; the **Rule panel** lists every element with its source fields, what counts as empty, and lets the user drop or add elements for the *House* profile (the three standards profiles are fixed; a change makes a copy named *"<profile> — edited"*). Weights are all 1 (no weighting: a gap is a gap). The profile object is hashed (`rule 9c1e`). **ISO 19157 elements** (positional, thematic, temporal accuracy, logical consistency) are listed as *not assessed* | Profile name + version + rule hash in the header; Rule panel | `profile`, `profile_version`, `rule_hash` in the header block; JSON `metadata.profile` |
| **SR-6 Licence and credits travel** (core) | Licence = `item.licenseInfo` stripped to text; credits = `item.accessInformation`, else `layer.copyrightText`. **Empty is "not stated"** — never filled with the agency or host name, never assumed open. No credits or licence suggestion is ever made | Licence + credits rows in every profile view (scored where the profile lists them) | `licence`, `credits` columns; the DCAT draft's `license` stays empty when not stated, with a `"_note": "not stated by the publisher"` |
| **SR-7 The set stays inside** (core) | A loaded **layer list** (one ArcGIS REST layer URL per line) and a **metadata file** (CSV `url,element,value` and `url,field,alias`) are parsed in the browser; the app then reads only the hosts named in the list — **no request carrying a row goes to any other host**; the basemap and the app's own server are the only other origins. No geocoder, no analytics, no external fonts, no AI. A token typed for the customer's own secured services stays in memory, is sent only to the host it was typed for, and is never written to the URL, storage, logs or exports. **In the stand-in**, a personal account name is never shown (the record shows *owner: present* only) | *"Local — not shared · your list stays on this machine"*; stand-in badge | Exports of a loaded list are titled *"…-your-set-…"*; the token never appears |
| **SR-8 Standards spoken** | DCAT-US 1.1 (required + required-if-applicable) · Energy Safety Data Guidelines v4.1 §3.4 and §3.5.2 (as what this is **not**: the validation of record) · ISO 19115-1 (named subset, app-defined) / ISO 19139 (named, no XML draft in this release) · FGDC CSDGM (legacy, named) · ISO 19157-1 (elements named, *not assessed*) · ArcGIS REST layer/service JSON + portal item JSON · the Strata metadata bundle shape (`metadata.toml`, `popupInfo.json`) | About panel lists them with the date read | JSON `metadata.standards`; PDF footer |

**Sibling devices this app must not carry.** The sector's registry app lists a whole estate as one big table
with reach, last data edit against a cadence, near-duplicates and a stale list: **none of these appears
here** — no estate table, no "stale" word, no cadence, no duplicate grouping; a layer's last-edit date is
only the *modified* element, present or absent. The sector's open-data portal is a visitor's catalogue: a
floating rail of cards, hover-to-preview, a pinned-layer tray, shelves, a per-dataset dossier, downloads and
an API playground: **none of these appears here** — one live preview of the current layer, no dataset page,
no download. An emergency-management readiness app has a KPI strip and a map of failing features: **none
here** — the set line is a sentence and the map shows extents, never failing features. No rank numerals:
the pager order is the order the set was loaded.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** A two-line header. Below it the **record pane** (left, opens at 60 %, 45–75 %,
resizable by a vertical grip, drag or arrow keys) and the **right column** (the locator map, min 360 px wide;
the map fills the column's height, min 420 px). The standard cluster sits top-right **inside the map**; the
Layers / Basemap drawer opens over the map. The pager bar sits under the header across the record pane. The
footer spans the width.

```
┌ HEADER: Metadata & Alias Governance · set ▾ (stand-in: 13 CA layers · load your layer list) · metadata file ▸ ·
│         Profile [DCAT-US 1.1 (non-federal) ▾] v1.1 · Rule ▸ (rule 9c1e) · [Export ▾] · ◐ · About                    ┐
│ "local — not shared" · [stand-in] · set read 2026-11-16 18:04–18:05 UTC · 13 layers · 13 read · items 10 read      │
│ SET LINE: 8 of 13 layers go back to their owner (1 more not judged in full) · 90 of 112 scored elements present ·  │
│           5 not readable · 39 not checked                                                                         │
├ PAGER ‹ 1 / 13 › [☐ Going back only] · ☐ reviewed (local) ───────────┬ LOCATOR MAP (≥ 360 × 420) ───────────────┤
│ RECORD — FHSZSRA25_3 · CAL FIRE (hosted) · FeatureServer/0            │                    ┌ + − ⌂ │ ☰ ▦ ◧ ⛶ ┐   │
│ https://services1.arcgis.com/…/FHSZSRA25_3/FeatureServer/0             │  set extents: faint outlines          │
│ fetched 18:04:33 · item read (arcgis.com) · OID OBJECTID ● · polygon    │  current: accent outline + preview    │
│ verdict: GOES BACK TO OWNER — 1 gap of 9 scored · 3 not checked         │  "preview: first 2,000 of 18,553"     │
│ ─ profile elements ────────────────────────────────────────────────── │  click → "3 layers cover this point"  │
│ title        ○ present but empty — repeats the service name ● item.title│                                       │
│              "FHSZSRA25_3"   DRAFT [FHSZ SRA 25 3       ] ◇ suggestion  │                                       │
│ description  ● present ● item.description  "This dataset …" more         │                                       │
│ keyword      ● present ● item.tags  6 tags                               │                                       │
│ modified     ● present ● item.modified 2026-10-29                        │                                       │
│ publisher    ? not checked — no wire field; load your metadata file      │                                       │
│ contactPoint ? not checked                                               │                                       │
│ identifier   ● present ● layer URL                                       │                                       │
│ accessLevel  ● present ● item.access public                              │                                       │
│ license      ● present ● item.licenseInfo "…" more                       │                                       │
│ spatial      ● present ● layer.extent (wkid 3310)                        │                                       │
│ distribution ● present ● service URL                                     │                                       │
│ temporal     ? not checked — applicability not known from the wire      │                                       │
│ ─ not in this profile (not scored) ─ summary ● · credits ● · aliases ●   │                                       │
│ ─ field aliases — 3 of 3 fields carry an alias other than the name ───── │                                       │
│ name                         type    alias read   state     draft alias │                                       │
│ xxFHSZSRA25_3_FHSZ           string  FHSZ         ● present  —          │                                       │
├───────────────────────────────────────────────────────────────────────┴───────────────────────────────────────────┤
│ FOOTER: Readiness check — not a conformance certificate, not the Energy Safety validation of record, not an …    │
└ STATUS (transient: "re-read — 1 layer, ok" · "item not readable — 403 GWM_0003, kept the layer read") ──────────┘
```

**Phone (≤ 640 px).** Header wraps (set ▾, Profile and Export stay on row 1); the set line and footer wrap
and are never hidden. The record pane is full width; the map sits **below** the record at 45 vh with the
cluster top-right; the pager is sticky at the top (`‹ ›` targets ≥ 44 px). Draft fields stack under their
element. The alias table becomes a list (name · alias read · state · draft).

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "record-pager", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Metadata & Alias Governance" } } },
      { "kind": "widget", "widget": { "id": "set", "type": "upload", "props": { "title": "Your layer list (replaces the stand-in)" } } },
      { "kind": "widget", "widget": { "id": "metafile", "type": "upload", "props": { "title": "Your metadata file (CSV)" } } },
      { "kind": "widget", "widget": { "id": "profile", "type": "filter", "props": { "label": "Profile", "multiple": false } } },
      { "kind": "widget", "widget": { "id": "rule", "type": "button", "props": { "label": "Rule ▸" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "panel", "dock": "left", "width": "60%", "minWidth": 420, "title": "Record", "children": [
        { "kind": "widget", "widget": { "id": "pager", "type": "page-nav", "props": { "label": "Layer", "showCount": true } } },
        { "kind": "widget", "widget": { "id": "record", "type": "feature-info", "props": { "emptyText": "No layer in the set — load your layer list" } } },
        { "kind": "widget", "widget": { "id": "aliases", "type": "table", "props": { "oidField": "name", "columns": ["name", "type", "alias", "state", "draft"] } } } ] },
      { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
          "config": { "$ref": "layers.json" },
          "mapControls": { "basemap": { "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
                                        "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Readiness check — not a conformance certificate, not the Energy Safety validation of record, not an ISO 19157 quality report." } } }
  }],
  "connections": [ "§2.5 — the record is the contract" ]
}
```

The element rows with state + origin glyphs and draft fields, the set line and the pager's *going back only*
narrowing are new-widget blocks with fallbacks (§2.8). `feature-info` tracks the pager's current layer, but
the per-element layout is app-local.

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A reviewer's file: warm paper, a deep green-ink accent, generous line height in the record
pane, tabular numerals in the set line. The five states are the only saturated marks and every state is
**glyph + word + colour**, never colour alone: ● present · ○ present but empty · ∅ absent · ⊘ not readable ·
? not checked; origin ● read · ✎ authored · ◇ inferred. A gap row sits on a faint warm band (`gap`).

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#2f5d46", "secondary": "#5b5750", "success": "#2e6b3c", "info": "#24477a",
              "warning": "#8a4f00", "danger": "#a12a1c", "light": "#f4f1ea", "dark": "#141311" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "140ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-16T18:07:28Z (WCAG 2.x relative
luminance; Node; text on the panel, the app background, the gap band and the selected row — literal):

```
# measured 2026-11-16T18:07:28.747Z (WCAG 2.x relative luminance, node)
light fg         #1f1d1a panel 16.54 · bg 14.91 · gap 15.26 · selected 13.83
light muted      #5b5750 panel 7.06 · bg 6.37 · gap 6.52 · selected 5.91
light accent     #2f5d46 panel 7.44 · bg 6.71 · gap 6.87 · selected 6.22
light present    #2e6b3c panel 6.29 · bg 5.67 · gap 5.80 · selected 5.26
light empty      #8a4f00 panel 6.46 · bg 5.82 · gap 5.96 · selected 5.40
light absent     #a12a1c panel 7.21 · bg 6.50 · gap 6.66 · selected 6.03
light unreadable #6b3d8c panel 7.73 · bg 6.97 · gap 7.14 · selected 6.46
light unchecked  #4a5568 panel 7.40 · bg 6.67 · gap 6.83 · selected 6.19
light authored   #24477a panel 9.15 · bg 8.25 · gap 8.45 · selected 7.65
light inferred   #7a3e9a panel 6.92 · bg 6.24 · gap 6.39 · selected 5.79
light standin    #6b3d8c panel 7.73 · bg 6.97 · gap 7.14 · selected 6.46
light local      #24477a panel 9.15 · bg 8.25 · gap 8.45 · selected 7.65
light draft      #24477a panel 9.15 · bg 8.25 · gap 8.45 · selected 7.65
dark  fg         #ece8df panel 14.08 · bg 15.19 · gap 12.57 · selected 10.90
dark  muted      #b0aa9f panel 7.46 · bg 8.04 · gap 6.66 · selected 5.78
dark  accent     #8fcfab panel 9.57 · bg 10.33 · gap 8.55 · selected 7.42
dark  present    #86cf95 panel 9.32 · bg 10.06 · gap 8.32 · selected 7.22
dark  empty      #f2b65e panel 9.53 · bg 10.28 · gap 8.51 · selected 7.38
dark  absent     #ff9c8a panel 8.50 · bg 9.17 · gap 7.59 · selected 6.59
dark  unreadable #d4a6f2 panel 8.63 · bg 9.32 · gap 7.71 · selected 6.69
dark  unchecked  #b3bccb panel 8.99 · bg 9.70 · gap 8.03 · selected 6.97
dark  authored   #8db4ee panel 8.11 · bg 8.75 · gap 7.24 · selected 6.28
dark  inferred   #d4a6f2 panel 8.63 · bg 9.32 · gap 7.71 · selected 6.69
dark  standin    #d2a8f0 panel 8.69 · bg 9.37 · gap 7.76 · selected 6.73
dark  local      #8db4ee panel 8.11 · bg 8.75 · gap 7.24 · selected 6.28
dark  draft      #8db4ee panel 8.11 · bg 8.75 · gap 7.24 · selected 6.28
worst 5.26 light present on selected
```

Backgrounds: light panel `#fffdf8`, bg `#f4f1ea`, gap band `#fbf3e6`, selected `#e3ebe4`; dark panel
`#1c1b19`, bg `#141311`, gap band `#2a241b`, selected `#22332a`. **Worst case 5.26:1** (light `present` on
the selected row); every pair clears 4.5:1 in both modes. The build re-measures in the browser (each pair
painted into a 1×1 canvas; fail below 4.5:1).

**Map colours (follow the theme).** Set extents: 1 px outline at 25 % opacity, no fill — `#5b5750` light,
`#b0aa9f` dark (the light tone is invisible on `vt-gray-dark`; every stand-in extent is near-statewide —
stacked fills would hide the map). "Accent" is the theme's `--accent` — `#2f5d46` light, `#8fcfab` dark — and
the map repaints on every theme swap. Current layer: 2.5 px accent outline, no fill. Preview: polygons fill 40/255 + 1 px outline in the accent; lines 1.5 px accent; points
circle radius 3 accent with a 1 px panel-colour halo (`esriSMSCircle`-equivalent; never `esriSMSPath`).
Flash on pager change.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**, and it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    // no "initial" — the theme pair's light half renders on load; an initialBasemap would be an explicit pick
    // and stop the light↔dark swap
    "recommendedExtras": ["osm", "usgs-topo", "usgs-imagery"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The record pane sits **beside** the map, never over it — asserted in §6. Home = the current layer's extent |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (3) | `osm`: street names to place a city layer; `usgs-topo`: agency geography for state layers; `usgs-imagery`: public-domain imagery instead of the non-commercial Esri imagery |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: the preview is drawn in one accent colour; a neutral ground keeps it legible |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** Search: no geocoder may receive a layer name (SR-7); the pager is the finder. Locate: nobody is located. Measure: no distance is claimed. Draw: an area of interest is the portal sibling's device. Print: the PDF one-pager is the print product |
| Scale bar | **Off**: the map locates a record; it measures nothing |
| Drawer | The controls' Layers/Basemap drawer: resizable, arrow-key operable. The app's own grip: record pane 45–75 % of the width, drag and arrow keys, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps in order: close the About → close the Rule panel → close the Export menu → close the set / metadata-file popover → close the map's layer chooser → collapse an expanded value (*more*) → leave a focused draft field (blur, the draft is kept). Esc never clears drafts, ticks, the profile, the pager position or a loaded list |
| Layers | `LayerDescriptor`s, top first: `flash`, `current-extent`, `preview` (the current layer's first 2,000 features, on by default, toggle in the legend), `set-extents` (one GeoJSON source of the set's WGS 84 extents). Each has `about`, legend HTML and `zoomTo()`. `topLayers: ["flash", "current-extent"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 3, scale: false } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `pager` | `recordsChange` (index) | `map` | `zoomTo` + `flash` | `{ layerId: "current-extent", key: "layerKey" }` | The map frames the layer's extent, flashes it, and loads its preview; a layer with no readable extent says *"no extent read — not drawn"* | `page-nav` emits; `zoomTo`/`flash` ship |
| 2 | `map` | `featureSelect` | `pager` | jump (app-local) | `{ layerId: "set-extents", key: "layerKey" }` | A click lists the set's layers whose extent covers the point (smallest first); choosing one jumps the pager; a layer hidden by *Going back only* says so and offers to show it | map is a bus sink; pager jump app-local |
| 3 | `pager` | `recordsChange` | `record`, `aliases` | show the record (app-local) | — | Element rows, alias table, fetch line, verdict for the current profile | `feature-info` tracks; layout app-local |
| 4 | `profile` | `filterChange` | `record`, set line, pager | rescore (app-local) | `{ profile: "dcat-us-1.1" \| "energy-safety-4.1" \| "iso-19115-core" \| "house-release" }` | Rows re-sort into *profile elements* / *not in this profile*; the verdict and the set line change; header shows version + rule hash; URL `?profile=` | `filter` ships; rescore app-local |
| 5 | `pager` | *Going back only* (`filterChange`) | `pager`, `map` | `filter` | `{ verdict: "back to owner" }` | The pager counts *‹ 1 / 8 ›* of the layers going back; the map dims the others | `filter` ships |
| 6 | `rule` | `filterChange` | `record`, set line | rescore (app-local) | `{ elements[], emptyRules[] }` | An element dropped from the House profile leaves the counts; the rule hash changes; a standards profile edit creates *"— edited"* | app-local |
| 7 | `set` | `recordsChange` | reader, `pager`, `map` | replace the stand-in; read the listed layers from the browser (app-local) | rows `url` | Stand-in badge gone; *"your set (local) · 24 layers · reading 7 / 24…"*; only listed hosts are contacted | `upload` publishes an output |
| 8 | `metafile` | `recordsChange` | element values | merge as `authored` (app-local) | rows `url,element,value` · `url,field,alias` | Matching elements turn ✎ authored and score; unmatched rows counted *"3 rows match no layer — listed"* | `upload` |
| 9 | `record` | Re-read (app-local) | the current record, set line | live read layer + service + item; keep last-good | one layer, or *Re-read the set* | *"re-read — ok · 18:31:02"* or *"unreachable as of 18:31 — timeout (retried); kept the 18:04 read"* | app-local |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "gaps-csv" \| "drafts-layer" \| "drafts-set-json" \| "status-report-csv" \| "pdf" }` | Files download, each opening with the SR-2 line | `export` has no dispatcher; app-local |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in |

**Keyboard.** `←`/`→` or `[`/`]` previous / next layer · `G` toggles *Going back only* · `P` cycles the
profile · `R` re-reads the current layer · `Space` toggles *reviewed* · `Tab` walks the draft fields · `L`
`B` `G`(map focus) `F` the map keys · `Esc` unwinds one step per press (§2.4). **Deep link:**
`?profile=&i=&back=1` round-trips (profile, pager position, going-back-only). Drafts and ticks are **not** in
the URL (local state, exported, never shared by link).

### 2.6 The classifiers, the profiles and the designed states

**Reach (`classifyReach(response)`) — status before body.** 1. No response (timeout, reset, DNS) →
`unreachable` (retry once after 2 s; only a second failure stands). 2. HTTP ≥ 500 → `unreachable`. 3. HTTP
401/403 → `forbidden`. 4. HTTP 404 (any body) → `not-found`. 5. HTTP 200 with an HTML body (`content-type`
text/html or the body starts with `<`) → `challenge`. 6. HTTP 200 JSON with `error.code` ∈ {498, 499, 403} →
`forbidden`; ∈ {400, 404} → `not-found`; other code → `unreachable` with the code. 7. HTTP 200 JSON without
`error` → `ok`. 8. Anything else → `unreachable` (*non-JSON body*). The **layer**, the **service** and the
**item** are classified separately: a layer not *ok* makes every element ⊘ not readable; an item not *ok*
makes only the item-sourced elements ⊘ (§4.2: the Department of Conservation item answers **HTTP 200 with
`error.code` 403 `GWM_0003`** while its service is public).

**The elements (`readElements(record)`) — sources in order, what counts as empty.**

| Element | Sources, in order (first *present* wins) | Present but empty when | Absent when | Not checked when |
|---|---|---|---|---|
| `title` | `item.title` → `layer.name` | blank; a placeholder; repeats the **service name** and has an `_` or no space (`FHSZSRA25_3`, `CAInvestorOwnedUtilityServiceTerritories_ExportFeatures`) | no source key | — |
| `summary` | `item.snippet` | blank; placeholder; equals the title | no portal item / no key | — |
| `description` | `item.description` (HTML stripped) → `layer.description` | blank; placeholder; equals the title | no source key | — |
| `keyword` | `item.tags[]` | `[]` | no item | — |
| `credits` | `item.accessInformation` → `layer.copyrightText` | blank; placeholder | no source key | — |
| `licence` | `item.licenseInfo` (stripped) | blank; placeholder | no portal item | — |
| `modified` | `item.modified` → `layer.editingInfo.dataLastEditDate` → `.lastEditDate` | — | none of the three | — |
| `identifier` | the layer URL | — | — | — |
| `distribution` | the service URL | — | — | — |
| `accessLevel` | `item.access` | — | no portal item (◇ suggestion *public*: the service answered without a token) | — |
| `spatial` | `layer.extent` | — | no extent | — |
| `temporal` | `layer.timeInfo` → authored | — | — | not time-aware: applicability is not known from the wire |
| `publisher`, `contactPoint`, `pointOfContact`, `lineage` | authored only | — | — | always, unless the metadata file supplies it (*"no wire field — load your metadata file"*) |
| `esContent` | — | — | — | always: *"coded-value definitions and source filenames are content — not judged from the wire"* |
| `aliases` | `layer.fields[].alias` for every **non-system** field (system = OID, geometry, GlobalID, `Shape__Area`/`Shape__Length`/`Shape_Leng`, `st_area(shape)`) | **any** non-system field whose alias is blank or equals its name — the row reads *"n of m fields carry an alias other than the field name"* | the layer has no non-system field | — |

Placeholders: `N/A`, `NA`, `none`, `null`, `TBD`, `TODO`, `description`, `summary`, `test`, runs of `-`, `.`
or `?` (case-insensitive, after stripping HTML). **A precedence rule** decides an element with two sources
when neither is present: *not readable* outranks *empty* outranks *absent* (§4.4: the Department of
Conservation's `layer.description` is `""` but its item is unreadable → description is ⊘, not ○).

**The profiles (`PROFILES`) — named config, all weights 1.**

| Profile | Version | Elements scored | Fixed? |
|---|---|---|---|
| **DCAT-US 1.1 (non-federal)** | 1.1 | title · description · keyword · modified · publisher · contactPoint · identifier · accessLevel · license · spatial · distribution · temporal (`bureauCode`, `programCode` listed as *not checked — US federal agencies only*; `rights` *not checked — applies only when access is restricted*) | yes |
| **Energy Safety v4.1 §3.4 — partial (2 elements, content not checked)** | 4.1 (adopted 2025-12-22) | description · credits · esContent (always *not checked*) | yes |
| **ISO 19115-1 core subset (app-defined)** | app-defined 2026-11-16 | title · description (abstract) · modified (date) · keyword · spatial (extent) · licence (constraints) · credits · pointOfContact · lineage. **Never presented as the ISO mandatory set** — the Rule panel says *"an app-defined subset; the ISO 19115-1 text was not read"* | yes |
| **House release check — descriptions & aliases (editable)** | house 1 | title · summary · description · keyword · credits · licence · aliases | editable |

**Verdict per layer:** *goes back to owner* (≥ 1 scored element empty or absent) · *ready on what was
checked* (none empty or absent, none unreadable) · *not judged in full* (none empty or absent, ≥ 1 not
readable) · *not judged* (nothing scorable read). **Set line:** *"X of Y layers go back to their owner (F
more not judged in full) · Z not judged · N of M scored elements present · K not readable · U not checked"*
— Y excludes *not judged*; a profile that scores aliases adds *"n of m non-system fields repeat the field name
(p %)"* across the set; every term printed even when 0, except the parenthesis and *not judged* which
appear only when non-zero.

**Drafts — a field beside every gap, never a value.** *Title*: suggestion = the service name split on `_`,
`-` and camel case, title-cased (◇). *Alias*: suggestion = the field name split the same way, with a short
expansion list (`desc` → Description, `num`/`no` → Number, `dt` → Date, `cnty` → County, `kv` → kV, `id` →
ID) (◇); never shown in the *alias read* column. *Access level*: ◇ *public* when the service answered
keylessly. *Description* (Energy Safety): an **outline** the user fills — *Purpose · Source files (by
filename) · Coded values and their definitions · Collection method* — labelled *"outline — fill in"*, never
text. *Credits* and *licence*: **no suggestion** (SR-6) — the field is empty with *"who collected or
developed this data? (the publisher states it, never the app)"*. A draft the user types is `user`; an
accepted suggestion stays `suggestion` until edited.

**Designed states.**
- *Set file missing.* *"No set read found — run the set read (README)."* Record pane empty with that
  sentence; map shows the basemap only; the set line reads *"0 of 0"*, never a fake set.
- *Set read older than 7 days.* The set-read chip turns warning: *"set read 9 days ago — re-read"*.
- *Layer not readable.* Every element ⊘ with the reason (*"forbidden — token required (error 499)"*); the
  verdict *not judged*; the alias table says *"fields not read"*.
- *Item not readable / no item.* Item-sourced elements ⊘ or ∅ with *"item answered HTTP 200 with error 403
  GWM_0003"* / *"no portal item (the service publishes no serviceItemId)"*; layer-sourced elements still read.
- *Re-read failed.* Status line says so; last-good kept; *"unreachable as of hh:mm"* on the fetch line.
- *Going back only, none.* *"0 of 13 layers go back under this profile"* — a result, never "all good".
- *Loaded list, a row that is not an ArcGIS REST layer URL* (no `/FeatureServer/n` or `/MapServer/n`).
  Counted and listed, never fetched.
- *Metadata-file rows that match no layer.* Counted and listed in the popover.
- *No extent / extent query failed.* *"no extent read — not drawn"*; the record still scores `spatial` from
  `layer.extent`.
- *Long profile label.* The header stays one row at 1,600 px: the label is ellipsised, with the full text in the
  option and `title`.
- *Narrow screen.* No sideways scroll at 390 px.
- *Export popover open.* It stops left of the map's control cluster.
- *A long value.* Folded at 240 characters with *"more"*; never cut silently.

**Forbidden strings** (asserted absent in the DOM and the app-written parts of the exports): "compliant",
"certified", "conformant", "approved", "passes validation", "quality score", "accuracy", "stale".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `feature-info` (record pane) | **The signature**: the element rows with state, origin, field, value and draft |
| `page-nav` (pager) | Steps the set in loaded order; *Going back only* |
| `table` | Only the per-layer **field-alias table** (≤ 40 rows; a long schema scrolls inside the pane) |
| `filter` | Profile picker; *Going back only* |
| `map` + `mapControls` | One locator map; §2.4 |
| `legend` | Set extents · current extent · preview, with the preview's *"first 2,000 of N"* |
| `upload` | Layer list and metadata file (browser-only) |
| `button` + `menu` | Export ▾, Rule ▸, Re-read, Re-read the set |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable) | Record pane 45–75 % |
| `text` | Set line, local/set-read lines, footer, designed states, About |
| Processing | Reach, element states, profile scoring, suggestions — pure functions in the domain module |
| Export / report | CSV + TOML + JSON + PDF (§5.7) |
| `setUrlParam` / deep link | §2.5 |
| Live preview | The current layer: `f=geojson` query, `outSR=4326`, `maxAllowableOffset=0.01`, `geometryPrecision=4`, `resultRecordCount=2000` (§4.3: 2,000 features, 279 KB, < 1 s) with *"first 2,000 of N"* from `returnCountOnly`; MapServer layers without query capability → *"no preview — the layer does not allow query"* |
| `kpi` / stat strip / `chart` / gauge | **Not used**: the set line is a sentence with its denominators; a KPI strip is another sector's device |
| Ranking / rank numerals | **Never**: the pager order is the loaded order |
| Big table / estate list / stale / duplicates | **Never** (the registry sibling's) |
| Catalogue rail / hover preview / tray / shelves / dossier / downloads | **Never** (the portal sibling's) |
| `swipe` / `compare` / insets | Not used: one map |
| `data-actions` / `share` | Not used: Export is the action; the deep link carries no drafts |
| `date-filter` / time slider / live polling | Not used: re-reads are on demand |
| search · locate · measure · draw · print · scale bar | Off (§2.4) |
| `updateRecord` / status writes / `edit` · `@strata/auth-arcgis` write-back | **Never** — no write path of any kind (sector rule) |
| Token entry for secured customer services | Session memory only, sent only to the host it was typed for (SR-7) |
| ISO 19139 XML draft | **Not in this release**: the ISO profile is an app-defined subset; writing 19139 XML for it would look like a conformant record. Named in About as not built |
| Arcade | Not used |
| Ask (AI) | Off in this release; no generated descriptions — the description draft is an outline |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`element-row`**: state glyph + word, origin glyph, field name, folded value, verdict-aware gap band and
   the draft field with its origin (`user` / ◇ suggestion). **Fallback:** `feature-info` with a flat
   *element: state — value* list and a separate drafts list.
2. **`set-line`**: the sentence of §2.6 for the current profile and filter. **Fallback:** `text` updated by
   the rescore handler.
3. **`pager-going-back`**: `page-nav` whose sequence is narrowed by the verdict. **Fallback:** `page-nav` over
   the full set with a *"goes back"* badge per position.

---

## 3. Data sources

Thirteen public California layers play the customer's release set (**stand-in**), chosen to cover the five
states and the three item lanes (ArcGIS Online items, on-premises portal items via the server's own portal,
no item at all). They are **read, not bundled**: the set-read script reads each layer, its service and its
item into a local set file at build time, and the browser re-reads any layer live. All answered keylessly
with CORS for `Origin: http://localhost:8183` (§4.1). The OID is never assumed — read per layer.

| # | Layer (as published) | Host / authority | URL | Item lane | What it shows | Trap |
|---|---|---|---|---|---|---|
| L1 | `FHSZSRA25_3` | CAL FIRE (hosted org) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/FHSZSRA25_3/FeatureServer/0` | ArcGIS Online | title repeats the service name; extent in **wkid 3310** | T-6 |
| L2 | `FHSZSRA_23_3` | CAL FIRE (hosted) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/FHSZSRA_23_3/FeatureServer/0` | ArcGIS Online | 3 of 3 aliases repeat the name | — |
| L3 | `California Fire Perimeters (1950+)` | CAL FIRE (hosted) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/California_Historic_Fire_Perimeters/FeatureServer/2` | ArcGIS Online | a near-complete record; layer index 2 | — |
| L4 | `California_Electric_Transmission_Lines` | Cal OES (hosted) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/California_Electric_Transmission_Lines/FeatureServer/0` | ArcGIS Online | item description, snippet, tags, licence, credits all empty; 18 of 18 aliases repeat; **OID `FID`** | T-1 |
| L5 | `CAInvestorOwnedUtilityServiceTerritories_ExportFeatures` | Cal OES (hosted) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | ArcGIS Online | every House element a gap | — |
| L6 | `Counties (PSPS Status)` | Cal OES (hosted) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/Counties_Potentially_Impacted_by_PSPS_Events/FeatureServer/2` | ArcGIS Online | credits and licence empty; edits move often (the *modified* value changes between reads) | T-5 |
| L7 | `CA Counties` | Cal OES (hosted) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/CA_Counties/FeatureServer/0` | ArcGIS Online | item description empty but **layer** description present; credits from `copyrightText` | T-3 |
| L8 | `CA_Counties` | California State Geoportal | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | **none** (no `serviceItemId`) | item elements absent; 16 of 16 aliases repeat | T-2 |
| L9 | `State Highway Bridges` | Caltrans | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/State_Highway_Bridges/FeatureServer/0` | **own portal** `https://caltrans-gis.dot.ca.gov/portal` | credits empty; 19 of 20 aliases repeat | T-4 |
| L10 | `Quaternary Faults from the Fault Activity Map of California` | Dept. of Conservation | `https://gis.conservation.ca.gov/server/rest/services/CGS/FAM_QFaults/FeatureServer/0` | own portal `https://gis.conservation.ca.gov/portal` — **HTTP 200 + error 403 `GWM_0003`** | the *not readable* fixture | T-2, T-4 |
| L11 | `System Area Boundary Layer` | State Water Resources Control Board | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0` | own portal `https://gispublic.waterboards.ca.gov/portal` | the most complete record; **OID `OBJECTID_1`** while a non-OID `OBJECTID` column exists | T-1 |
| L12 | `i03_Groundwater_Sustainability_Plan_Areas` | DWR | `https://gis.water.ca.gov/arcgis/rest/services/Boundaries/i03_Groundwater_Sustainability_Plan_Areas/FeatureServer/0` | **none** | good aliases and layer description, but no item: title, keyword, licence absent | T-2 |
| L13 | `ICA - Circuit Segments` | an investor-owned utility (hosted org) | `https://services5.arcgis.com/z6hI6KRjKHvhNO0r/arcgis/rest/services/ICA_Layer/FeatureServer/2` | ArcGIS Online | 20 of 20 aliases repeat; extent as **WKT** (UTM in US feet); 524,522 features (preview cap matters); **OID `objectid`** (lower case) | T-1, T-6 |

**Fields read (all shown in §4).** Layer: `name`, `geometryType`, `objectIdField`, `fields[].{name, type,
alias}`, `description`, `copyrightText`, `editingInfo.{dataLastEditDate, lastEditDate}`, `extent` +
`spatialReference`, `timeInfo`. Service: `serviceItemId`, `serviceDescription`, `owningSystemUrl`. Server:
`{root}/rest/info?f=json` → `owningSystemUrl` (where the service JSON lacks it). Item
(`{portal}/sharing/rest/content/items/{serviceItemId}?f=json`): `title`, `snippet`, `description`, `tags`,
`licenseInfo`, `accessInformation`, `access`, `modified`, `owner` (presence only), `error`. Extent query:
`{layer}/query?where=1%3D1&returnExtentOnly=true&returnCountOnly=true&outSR=4326&f=json` → `extent`, `count`.

**Vintage and cadence.** Metadata is read at the set read (the window prints on screen) and re-read on
demand; no cadence is claimed. The *modified* element is the publisher's own date, shown as read.

**Profile texts (read 2026-11-16).** DCAT-US 1.1 (Project Open Data metadata schema, resources.data.gov) —
required and required-if-applicable fields as listed in §1.3. Energy Safety Data Guidelines v4.1 (Office of
Energy Infrastructure Safety, adopted 22 Dec 2025) — §3.4 Metadata (Description, Credits), §3.5.2 Spatial
Data Status Report (*Metadata Included (Yes/No)*, *Metadata Absence Explanation*), Table 1 due dates. No
profile text is fetched at runtime.

**Customer lanes (local files, empty in the demo).** *Layer list*: one ArcGIS REST layer URL per line
(`#` comments allowed). *Metadata file*: CSV with header `url,element,value` (element ∈ the ids of §2.6) and
/ or `url,field,alias`; a utility exporting its geodatabase metadata or its supplemental PDF/Word/Excel
metadata maps it into this file. Both stay in the browser (SR-7).

**Licences.** The publishers' own terms, shown as read; the app re-hosts nothing (the set file holds
metadata only — no features; the preview is fetched live from the publisher). Basemaps per the catalog's
licence tags.

---

## 4. Verify — commands and literal responses

Every block is literal. Origin header `http://localhost:8183`, UA `Mozilla/5.0 (Windows NT 10.0; Win64;
x64) strata-probe/1.0`, GET only, no keys. Read 2026-11-16 18:04–18:08 UTC. The IOU's item credits are
three characters long and name the utility; the probe prints lengths for item text, so no value is
redacted below.

### 4.1 The set — layer, service and item, one read each (18:04:33–18:04:58 UTC)

```
# per layer: GET {layer}?f=json · GET {service}?f=json · if serviceItemId: GET {portal}/sharing/rest/content/items/{id}?f=json
#   portal = service.owningSystemUrl, else https://www.arcgis.com for *.arcgis.com hosts, else {root}/rest/info?f=json → owningSystemUrl

### calfire-fhsz25 · CAL FIRE (hosted)
# 2026-11-16T18:04:33.194Z · https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/FHSZSRA25_3/FeatureServer/0
layer: http 200 acao * · name "FHSZSRA25_3" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3310
layer.description len 267 · copyrightText "Datasets from numerous sources were used in the modeling process." · editingInfo.lastEditDate 1777927655779 dataLastEditDate 1777927655779 · timeInfo no
fields 6 · non-system 3 · alias==name or empty 0 · e.g. xxFHSZSRA25_3_FHSZ→"FHSZ", xxFHSZSRA25_3_FHSZ_Description→"FHSZ_Description", xxFHSZSRA25_3_SRA→"SRA"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 1036
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "FHSZSRA25_3" · snippet 323 · description 1036 · tags 6 · licenseInfo 499 · accessInformation 65 · access public · modified 1793298925000 · owner present

### calfire-fhsz23 · CAL FIRE (hosted)
# 2026-11-16T18:04:34.422Z · https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/FHSZSRA_23_3/FeatureServer/0
layer: http 200 acao * · name "FHSZSRA_23_3" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 136 · copyrightText "Datasets from numerous sources were used in the modeling process." · editingInfo.lastEditDate 1751056245660 dataLastEditDate 1751056245660 · timeInfo no
fields 6 · non-system 3 · alias==name or empty 3 · e.g. SRA→"SRA", FHSZ→"FHSZ", FHSZ_Description→"FHSZ_Description"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 1402
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "FHSZSRA_23_3" · snippet 62 · description 1494 · tags 9 · licenseInfo 494 · accessInformation 65 · access public · modified 1785948091000 · owner present

### calfire-perims · CAL FIRE (hosted)
# 2026-11-16T18:04:35.178Z · https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/ArcGIS/rest/services/California_Historic_Fire_Perimeters/FeatureServer/2
layer: http 200 acao * · name "California Fire Perimeters (1950+)" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 4477 · copyrightText "CAL FIRE recognizes the important partners that have contributed to this dataset, includin" · editingInfo.lastEditDate 1785197508856 dataLastEditDate 1779384987029 · timeInfo no
fields 21 · non-system 18 · alias==name or empty 4 · e.g. YEAR_→"YEAR_", STATE→"STATE", AGENCY→"AGENCY", UNIT_ID→"UNIT_ID"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 0
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "California Historical Fire Perimeters" · snippet 175 · description 4348 · tags 9 · licenseInfo 499 · accessInformation 237 · access public · modified 1790289610000 · owner present

### caloes-tx · Cal OES (hosted)
# 2026-11-16T18:04:36.526Z · https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/California_Electric_Transmission_Lines/FeatureServer/0
layer: http 200 acao * · name "California_Electric_Transmission_Lines" · esriGeometryPolyline · objectIdField "FID" · OID-by-type ["FID"] · extent.wkid 3857
layer.description len 0 · copyrightText "" · editingInfo.lastEditDate 1741820000953 dataLastEditDate 1741820000953 · timeInfo no
fields 20 · non-system 18 · alias==name or empty 18 · e.g. Name→"Name", kV→"kV", kV_Sort→"kV_Sort", Owner→"Owner"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 0
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "California Electric Transmission Lines" · snippet 0 · description 0 · tags 0 · licenseInfo 0 · accessInformation 0 · access public · modified 1741820004000 · owner present

### caloes-iou · Cal OES (hosted)
# 2026-11-16T18:04:38.236Z · https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
layer: http 200 acao * · name "CAInvestorOwnedUtilityServiceTerritories_ExportFeatures" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 0 · copyrightText "" · editingInfo.lastEditDate 1724865403281 dataLastEditDate 1724865403281 · timeInfo no
fields 5 · non-system 1 · alias==name or empty 1 · e.g. Name→"Name"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 0
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "CAInvestorOwnedUtilityServiceTerritories_ExportFeatures" · snippet 0 · description 0 · tags 1 · licenseInfo 0 · accessInformation 0 · access public · modified 1724865407000 · owner present

### caloes-psps · Cal OES (hosted)
# 2026-11-16T18:04:39.251Z · https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/Counties_Potentially_Impacted_by_PSPS_Events/FeatureServer/2
layer: http 200 acao * · name "Counties (PSPS Status)" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 20 · copyrightText "" · editingInfo.lastEditDate 1794852252647 dataLastEditDate 1794852252647 · timeInfo no
fields 9 · non-system 5 · alias==name or empty 3 · e.g. CountyName→"County", Impacted→"Impacted?", CreationDate→"CreationDate", Creator→"Creator"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 0
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "Counties Potentially Impacted by PSPS Events" · snippet 91 · description 382 · tags 1 · licenseInfo 0 · accessInformation 0 · access public · modified 1656448990000 · owner present

### caloes-counties · Cal OES (hosted)
# 2026-11-16T18:04:40.445Z · https://services.arcgis.com/BLN4oKB0N1YSgvY8/ArcGIS/rest/services/CA_Counties/FeatureServer/0
layer: http 200 acao * · name "CA Counties" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 653 · copyrightText "Esri; U.S. Census Bureau" · editingInfo.lastEditDate 1593645616723 dataLastEditDate 1593645616723 · timeInfo no
fields 10 · non-system 7 · alias==name or empty 4 · e.g. ID→"ID", NAME→"NAME", TOTPOP_CY→"2019 Total Population", TOTHH_CY→"2019 Total Households"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 19
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "CA Counties" · snippet 19 · description 0 · tags 4 · licenseInfo 0 · accessInformation 0 · access public · modified 1644958140000 · owner present

### geoportal-counties · California State Geoportal
# 2026-11-16T18:04:41.738Z · https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
layer: http 200 acao http://localhost:8183 · name "CA_Counties" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 0 · copyrightText "" · editingInfo.lastEditDate null dataLastEditDate null · timeInfo no
fields 17 · non-system 16 · alias==name or empty 16 · e.g. AREA_ID→"AREA_ID", NM_AREA_ID→"NM_AREA_ID", POLYGON_NM→"POLYGON_NM", NM_LANGCD→"NM_LANGCD"
service: http 200 · serviceItemId absent · owningSystemUrl — · service.description len 157
item: absent (no serviceItemId)

### caltrans-bridges · Caltrans
# 2026-11-16T18:04:46.066Z · https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/State_Highway_Bridges/FeatureServer/0
layer: http 200 acao http://localhost:8183 · name "State Highway Bridges" · esriGeometryPoint · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 292 · copyrightText "" · editingInfo.lastEditDate null dataLastEditDate null · timeInfo no
fields 21 · non-system 20 · alias==name or empty 19 · e.g. DIST→"DIST", CO→"CO", PM→"PM", BRIDGE→"BRIDGE"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 0
item: https://caltrans-gis.dot.ca.gov/portal/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "State Highway Bridges" · snippet 76 · description 292 · tags 1 · licenseInfo 30 · accessInformation 0 · access public · modified 1770769172510 · owner present

### doc-qfaults · Dept. of Conservation
# 2026-11-16T18:04:47.772Z · https://gis.conservation.ca.gov/server/rest/services/CGS/FAM_QFaults/FeatureServer/0
layer: http 200 acao http://localhost:8183 · name "Quaternary Faults from the Fault Activity Map of California" · esriGeometryPolyline · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 0 · copyrightText "" · editingInfo.lastEditDate null dataLastEditDate null · timeInfo no
fields 13 · non-system 11 · alias==name or empty 11 · e.g. FLT_NAME→"FLT_NAME", QFLT_ID→"QFLT_ID", ZN_NAME→"ZN_NAME", FLT_AGE→"FLT_AGE"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 533
item: https://gis.conservation.ca.gov/portal/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → not readable (403 GWM_0003)

### swrcb-sabl · State Water Board
# 2026-11-16T18:04:49.606Z · https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0
layer: http 200 acao http://localhost:8183 · name "System Area Boundary Layer" · esriGeometryPolygon · objectIdField "OBJECTID_1" · OID-by-type ["OBJECTID_1"] · extent.wkid 3857
layer.description len 1005 · copyrightText "Division of Drinking Water, California Water Resources Control Board, Tracking California," · editingInfo.lastEditDate null dataLastEditDate null · timeInfo no
fields 34 · non-system 30 · alias==name or empty 2 · e.g. SABL_PWSID→"SABL_PWSID", BOUNDARY_TYPE→"Boundary Type", WATER_SYSTEM_NUMBER→"Water System Number", WATER_SYSTEM_NAME→"Water System Name"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 934
item: https://gispublic.waterboards.ca.gov/portal/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "California Drinking Water System Area Boundaries (SABL)" · snippet 143 · description 931 · tags 8 · licenseInfo 121 · accessInformation 134 · access public · modified 1782504938484 · owner present

### dwr-gsp · DWR
# 2026-11-16T18:04:51.796Z · https://gis.water.ca.gov/arcgis/rest/services/Boundaries/i03_Groundwater_Sustainability_Plan_Areas/FeatureServer/0
layer: http 200 acao http://localhost:8183 · name "i03_Groundwater_Sustainability_Plan_Areas" · esriGeometryPolygon · objectIdField "OBJECTID" · OID-by-type ["OBJECTID"] · extent.wkid 3857
layer.description len 1644 · copyrightText "Department of Water Resources - Sustainable Groundwater Management Office" · editingInfo.lastEditDate null dataLastEditDate null · timeInfo no
fields 19 · non-system 16 · alias==name or empty 2 · e.g. GSP_ID→"GSP ID", Loc_GSP_ID→"Local GSP ID", Basin_Number→"Basin Number", Basin_Subbasin_Number→"Basin - Subbasin Number"
service: http 200 · serviceItemId absent · owningSystemUrl — · service.description len 1644
item: absent (no serviceItemId)

### iou-ica · IOU (hosted)
# 2026-11-16T18:04:57.575Z · https://services5.arcgis.com/z6hI6KRjKHvhNO0r/arcgis/rest/services/ICA_Layer/FeatureServer/2
layer: http 200 acao * · name "ICA - Circuit Segments" · esriGeometryPolyline · objectIdField "objectid" · OID-by-type ["objectid"] · extent.wkid wkt
layer.description len 0 · copyrightText "" · editingInfo.lastEditDate 1758124935348 dataLastEditDate 1758124935348 · timeInfo no
fields 22 · non-system 20 · alias==name or empty 20 · e.g. download_link_microgrid→"download_link_microgrid", changed_date→"changed_date", lgp_flag→"lgp_flag", most_limiting_factor→"most_limiting_factor"
service: http 200 · serviceItemId present · owningSystemUrl — · service.description len 18
item: https://www.arcgis.com/sharing/rest/content/items/<id> http 200 acao http://localhost:8183 → read
item.title "ICA_Layer" · snippet 24 · description 252 · tags 6 · licenseInfo 252 · accessInformation 3 · access public · modified 1782309777000 · owner present
```

Note: the on-premises portals (Caltrans, Conservation, Water Board) were found with no `owningSystemUrl` in
the service JSON — the probe resolved them through `{root}/rest/info?f=json` (T-4).

### 4.2 The unreadable item — the not-readable fixture (literal body)

```
# 2026-11-16T18:04:47Z  GET https://gis.conservation.ca.gov/portal/sharing/rest/content/items/<serviceItemId>?f=json
http 200 · access-control-allow-origin http://localhost:8183
{"error":{"code":403,"messageCode":"GWM_0003","message":"You do not have permissions to access this resource or perform this operation.","details":[]}}
# Caltrans item licenseInfo (raw, shows why HTML is stripped before judging):
"<DIV STYLE=\"text-align:Left;\"><DIV><DIV><P><SPAN>No restrictions on public use.</SPAN></P></DIV></DIV></DIV>"
```

### 4.3 Extents in WGS 84 from the server, and the preview cap (18:08 UTC)

```
# 2026-11-16T18:08:11.640Z  {layer}/query?where=1%3D1&returnExtentOnly=true&returnCountOnly=true&outSR=4326&f=json
calfire-fhsz25      http 200 acao * count 18553 extent4326 -124.503,32.522,-115.481,42.069
calfire-fhsz23      http 200 acao * count 18423 extent4326 -124.503,32.522,-115.481,42.069
calfire-perims      http 200 acao * count 18064 extent4326 -124.402,32.531,-114.136,42.627
caloes-tx           http 200 acao * count 6839 extent4326 -124.225,32.517,-113.034,42.079
caloes-iou          http 200 acao * count 6 extent4326 -124.410,32.534,-114.131,42.010
caloes-psps         http 200 acao * count 58 extent4326 -124.408,32.534,-114.131,42.010
caloes-counties     http 200 acao * count 58 extent4326 -124.410,32.534,-114.131,42.010
geoportal-counties  http 200 acao http://localhost:8183 count 58 extent4326 -124.410,32.534,-114.131,42.009
caltrans-bridges    http 200 acao http://localhost:8183 count 13261 extent4326 -124.250,32.544,-114.299,42.002
doc-qfaults         http 200 acao http://localhost:8183 count 38646 extent4326 -126.383,32.336,-114.409,42.007
swrcb-sabl          http 200 acao http://localhost:8183 count 5085 extent4326 -124.316,32.534,-114.169,41.999
dwr-gsp             http 200 acao http://localhost:8183 count 116 extent4326 -124.355,33.044,-116.700,42.004
iou-ica             http 200 acao * count 524522 extent4326 -120.637,33.390,-114.363,38.288
# preview caloes-tx f=geojson maxAllowableOffset=0.01 geometryPrecision=4 resultRecordCount=2000 → http 200 features 2000 bytes 279076 exceededTransferLimit true 925 ms
```

The layer's own `extent` arrives in wkid 3310 (L1), WKT in US feet (L13) or 3857; asking the server for
`outSR=4326` removes all client reprojection (T-6). Twelve of thirteen extents are near-statewide — the map
draws set extents as faint outlines and the click chooser lists *smallest first* (L13 first in Southern
California).

### 4.4 The rule applied to the set — every profile (prototype of the domain module, run on §4.1's reads)

```
## profile dcat-us-1.1 — DCAT-US 1.1 (non-federal)
# elements: title description keywords modified publisher contactPoint identifier accessLevel licence spatial distribution temporal
# 8 of 13 layers go back to their owner (1 more not judged in full) · 90 of 112 scored elements present · 5 not readable · 39 not checked
calfire-fhsz25      ○ ● ● ● ? ? ● ● ● ● ● ?  back to owner · gaps: title
calfire-fhsz23      ○ ● ● ● ? ? ● ● ● ● ● ?  back to owner · gaps: title
calfire-perims      ● ● ● ● ? ? ● ● ● ● ● ?  ready on what was checked
caloes-tx           ● ○ ○ ● ? ? ● ● ○ ● ● ?  back to owner · gaps: description, keywords, licence
caloes-iou          ○ ○ ○ ● ? ? ● ● ○ ● ● ?  back to owner · gaps: title, description, keywords, licence
caloes-psps         ● ● ● ● ? ? ● ● ○ ● ● ?  back to owner · gaps: licence
caloes-counties     ● ● ● ● ? ? ● ● ○ ● ● ?  back to owner · gaps: licence
geoportal-counties  ○ ○ ∅ ∅ ? ? ● ∅ ∅ ● ● ?  back to owner · gaps: title, description, keywords, modified, accessLevel, licence
caltrans-bridges    ● ● ● ● ? ? ● ● ● ● ● ?  ready on what was checked
doc-qfaults         ● ⊘ ⊘ ⊘ ? ? ● ⊘ ⊘ ● ● ?  not judged in full
swrcb-sabl          ● ● ● ● ? ? ● ● ● ● ● ?  ready on what was checked
dwr-gsp             ○ ● ∅ ∅ ? ? ● ∅ ∅ ● ● ?  back to owner · gaps: title, keywords, modified, accessLevel, licence
iou-ica             ● ● ● ● ? ? ● ● ● ● ● ?  ready on what was checked

## profile energy-safety-4.1 — Energy Safety v4.1 §3.4 — partial (2 elements, content not checked)
# elements: description credits esContent
# 5 of 12 layers go back to their owner · 1 not judged · 16 of 24 scored elements present · 2 not readable · 13 not checked
calfire-fhsz25      ● ● ?  ready on what was checked
calfire-fhsz23      ● ● ?  ready on what was checked
calfire-perims      ● ● ?  ready on what was checked
caloes-tx           ○ ○ ?  back to owner · gaps: description, credits
caloes-iou          ○ ○ ?  back to owner · gaps: description, credits
caloes-psps         ● ○ ?  back to owner · gaps: credits
caloes-counties     ● ● ?  ready on what was checked
geoportal-counties  ○ ○ ?  back to owner · gaps: description, credits
caltrans-bridges    ● ○ ?  back to owner · gaps: credits
doc-qfaults         ⊘ ⊘ ?  not judged
swrcb-sabl          ● ● ?  ready on what was checked
dwr-gsp             ● ● ?  ready on what was checked
iou-ica             ● ● ?  ready on what was checked

## profile iso-19115-core — ISO 19115-1 core subset (app-defined)
# elements: title description modified keywords spatial licence credits pointOfContact lineage
# 9 of 13 layers go back to their owner (1 more not judged in full) · 61 of 86 scored elements present · 5 not readable · 26 not checked

## profile house-release — House release check — descriptions & aliases (editable)
# elements: title summary description keywords credits licence aliases
# 13 of 13 layers go back to their owner · 47 of 86 scored elements present · 5 not readable · 0 not checked

# aliases: 103 of 168 non-system fields repeat the field name or are empty (61.3 %)
```

(Per-layer rows for the ISO and House profiles are in the same run; the two set lines above are the figures
the demo quotes. The build's domain module must reproduce all four set lines on these reads — §6.)

### 4.5 Traps

1. **T-1 Never assume the OID.** `FID` (L4), `objectid` lower case (L13), `OBJECTID_1` beside a non-OID
   `OBJECTID` column (L11). Read `objectIdField`, else the `esriFieldTypeOID` field.
2. **T-2 Absent ≠ empty ≠ unreadable.** L8 and L12 have **no portal item** (absent); L10's item answers
   **HTTP 200 with `error.code` 403** (not readable — status 200 is not success); L4's item exists with every
   text field `""` (empty). Three different states, three different fixes.
3. **T-3 Two sources for one element.** L7's item description is empty but its layer description is 653
   characters; its credits live in `layer.copyrightText`, not `item.accessInformation`. Score the element,
   name the field it came from.
4. **T-4 On-premises items live on the server's own portal**, and the service JSON may not say so: resolve
   the portal through `{root}/rest/info?f=json` → `owningSystemUrl` (L9, L10, L11). `www.arcgis.com` answers
   only for hosted items.
5. **T-5 The item's `modified` and the layer's edit clock disagree.** L6's item was modified 2022-06-28 while
   its layer was edited 2026-11-16 18:04:12 UTC — 27 s before this read (§4.1 epoch values). The *modified* element prefers the item and names
   the field; it is never a freshness verdict.
6. **T-6 Extents in 3310 and WKT.** L1 publishes its extent in California Albers (3310), L13 as a WKT UTM
   projection in US feet. Ask the server: `query?returnExtentOnly=true&outSR=4326`.
7. **T-7 Item text is HTML.** `licenseInfo` and `description` carry `<DIV><P><SPAN>…` wrappers; strip before
   judging empty, keep the raw for the export.
8. **T-8 A title that is the service name is not a title.** `FHSZSRA25_3`, `ICA_Layer`,
   `CAInvestorOwnedUtilityServiceTerritories_ExportFeatures` — counted *present but empty* by a stated rule,
   with a suggestion beside it.

---

## 5. Build steps — the house vanilla pattern

The house pattern (`strata/docs/guide/building-apps.md` §1): `index.html` + a domain module + `layers.mjs` +
`server.mjs` + `test-governance.mjs` (live) + `test-render.mjs` (offline) + `drive.mjs` (real headless
Chrome over CDP) + `README.md` + `shots/`. Vanilla JS, no framework.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default (stand-in) |
|---|---|
| Whose layers? | **Stand-in**: the thirteen public California layers of §3 |
| Opening profile | **DCAT-US 1.1 (non-federal)** |
| Going back only on open? | **No** |
| Port | **8183** (sector range 8183–8185 for this app; CDP 9183) |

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

### 5.2 The set read (`read-set.mjs`)

`node read-set.mjs [--set set.json] [--out data/]` reads every layer in `set.json` (§3 L1–L13: `key`,
`host`, `url`):
1. `GET {layer}?f=json`, `GET {service}?f=json` (service = the layer URL without its trailing `/n`); each
   path segment `encodeURIComponent`d; one retry after 2 s; classify each with the shared `classifyReach`
   (the domain module is imported — one classifier).
2. Item: where `serviceItemId` exists, `portal` = `service.owningSystemUrl`, else `https://www.arcgis.com`
   for `*.arcgis.com` hosts, else `{root}/rest/info?f=json` → `owningSystemUrl`; `GET
   {portal}/sharing/rest/content/items/{id}?f=json`; classify.
3. Extent: `GET {layer}/query?where=1%3D1&returnExtentOnly=true&returnCountOnly=true&outSR=4326&f=json`.
4. **Write** `data/set-<UTC yyyymmdd-hhmm>.json`: `{ set:{readAt:[start,end], source:"stand-in", version},
   layers:[{key, host, url, fetchedAt, reach:{layer, service, item}, layer:{…raw f=json minus nothing},
   service:{serviceItemId, serviceDescription, owningSystemUrl}, portal, item:{…raw, owner → "present"},
   extent4326, count}] }` and update `data/sets.json` (newest first). **Metadata only, never features.**
   The item `owner` value is replaced by `"present"` before writing (SR-7 in the stand-in).

### 5.3 Files

```
app/
  index.html          header · pager · record pane · grip · map column · footer (inline CSS)
  governance.mjs      domain (pure; imported by read-set, the page and the tests): classifyReach, strip,
                      textState, isSystemField, readElements, PROFILES, scoreLayer, setLine, ruleHash,
                      suggestTitle, suggestAlias, parseLayerList, parseMetadataFile, mergeAuthored,
                      toGapCsv, toStatusReportCsv, toMetadataToml, toAliasCsv, toPopupInfo, toDcatRecord
  read-set.mjs        §5.2
  set.json            §3 L1–L13
  layers.mjs          LayerDescriptors (§2.4): set-extents, current-extent, preview, flash; legend HTML
  record.mjs          renders the element rows, the alias table and the drafts (element-row, §2.8)
  pdf.mjs             minimal one-page PDF writer (text only)
  server.mjs          static server, port from argv/env (default 8183), serves app/ and data/
  data/               set-*.json · sets.json
  map-controls/       vendored (never edited)
  vendor/             maplibre-gl.js/.css
  test-governance.mjs live suite
  test-render.mjs     offline suite (fixtures: copies of the §4.1 raw reads under tests/fixtures/)
  drive.mjs           browser suite
  README.md · package.json · shots/
```

### 5.4 `governance.mjs` — the domain

Pure functions only (no DOM, no fetch), exactly the rules of §2.6. `readElements(record)` returns
`{elementId: {state, origin, field, value, why, suggestion?}}` for every id; `aliases` adds
`fields:[{name, type, alias, state, origin}]`. `scoreLayer(elements, profile)` returns `{counts, scored,
elements, verdict, gaps}`; `setLine(results)` the §2.6 sentence. `ruleHash(profile)` = the first 4 hex of a
stable FNV-1a over `JSON.stringify({id, version, elements, emptyRules})`. `mergeAuthored(records,
metadataRows)` sets `authored` values by URL (normalised: lower-case host, no trailing slash, no query) and
returns the unmatched rows. Suggestions are pure string functions; none is ever written into `value`.

### 5.5 `layers.mjs` — the map spec

`set-extents`: one GeoJSON source of the set's `extent4326` boxes (densified to 8 points per side), outline
only. `current-extent`: the current box. `preview`: added on pager change — FeatureServer/MapServer layers
with `Query` capability → `{layer}/query?where=1%3D1&outFields=&returnGeometry=true&outSR=4326&
maxAllowableOffset=0.01&geometryPrecision=4&resultRecordCount=2000&f=geojson`, styled by geometry type
(§2.3); `exceededTransferLimit` → *"preview: first 2,000 of N"*. A failed preview says *"preview failed —
<reason>"* in the legend and never blocks the record. `about` per layer: what · source · licence (*"the
publisher's terms — shown in the record"*).

### 5.6 The record, the pager and Re-read

`record.mjs` renders, for the current layer and profile: title line, URL (link opens the publisher's REST
page in a new tab), fetch line, verdict line, element rows (profile elements first in profile order, then
*not in this profile*), the alias table, and the drafts (each draft `<textarea>` keyed `mag:draft:<layerKey>
:<element>[:<field>]`). The pager keeps the loaded order; *Going back only* narrows it. **Re-read** runs
§5.2 steps 1–3 from the browser for the current layer (or *Re-read the set*, concurrency 4, with a progress
line), classifies with the same `classifyReach`, and on failure keeps last-good with *"unreachable as of
hh:mm"*. A loaded layer list runs the same reader in the browser against only the listed hosts.

### 5.7 The export

- **Gap list (CSV)**: line 1 `# Readiness check — not a conformance certificate, not the Energy Safety
  validation of record, not an ISO 19157 quality report.`; line 2 `# stand-in: 13 public California layers`
  (or `# your set (local)`); line 3 `# profile <label> · version <v> · rule_hash <h> · set read <start>–<end>
  UTC · exported <ts>`; line 4 the set line; then the header `layer,host,url,fetched_at,reach,verdict,element,
  in_profile,state,why,origin,field,value_read,draft,draft_origin,reviewed` — one row per layer × element
  (every element, `in_profile` true/false) plus one row per non-system field for `aliases`
  (`element=alias:<field>`).
- **Drafts — this layer**: four files — `<layer>-metadata.toml` (first line `# Readiness check — …`;
  `description`, `displayField` left as a comment *"choose — not inferred"*, `[fields.<name>] alias = "…"`
  for every field with a draft or a present alias), `<layer>-aliases.csv` (`field,alias_read,state,
  draft_alias,draft_origin`), `<layer>-popupInfo.json` (an ESRI `popupInfo` with `title` from the title draft
  or value and `fieldInfos[].label` from the alias drafts or values — `"_note"` carries the SR-2 line),
  `<layer>-dcat-us.json` (a DCAT-US 1.1 `Dataset` object from present values + drafts, every drafted
  property listed in `"_drafted"`, an unstated licence left out with `"_note": "license not stated by the
  publisher"`).
- **Drafts — whole set (JSON)**: `{ metadata:{ notOfRecord, standIn, profile, profileVersion, ruleHash,
  setRead, standards, exportedAt }, layers:[{ key, url, verdict, elements, drafts }] }`.
- **Status Report columns — draft (CSV)**: lines 1–3 as above plus `# draft for your Spatial Data Status
  Report (Energy Safety Data Guidelines v4.1 §3.5.2) — you complete and submit it; this is not a
  submission`; header `layer,url,metadata_included_draft,metadata_absence_explanation_draft` —
  *Yes* only when description and credits are both present; otherwise *No* with the explanation drafted
  from the gaps (*"Credits not stated on the published item; description present"*), or *not judged* for an
  unreadable layer.
- **Readiness one-pager (PDF)**: title *"Metadata readiness — <profile>"*, the SR-2 line, the stand-in line,
  the set read window, the set line, one line per layer (verdict + gaps, ≤ 40 lines; *"+N more in the
  CSV"*), the rule (elements, empty rules, hash), footer with the SR-2 line and page 1/1.
- Filenames: `metadata-readiness-<stand-in|your-set>-<profile>-<yyyymmdd-hhmm>.<ext>`. Never a token.

### 5.8 Local state

Drafts, *reviewed* ticks, the House profile's edits, the loaded list's parse and the metadata-file merge live
in `localStorage` under `mag:` keys (try/catch; the app works without storage), each surface labelled
**"local — not shared"**. A *Clear local state* item in About removes them. Tokens are memory-only.

### 5.9 Run

```bash
cd app
node read-set.mjs                # once before a demo (≈ 30 s); re-run to refresh
node server.mjs 8183
# open http://localhost:8183/
node test-governance.mjs         # live
node test-render.mjs             # offline
CDP_PORT=9183 node drive.mjs 8183  # browser
```

### 5.10 Write-back

**None.** Drafts are applied by the layer's owner — in ArcGIS Pro's metadata editor, their portal's item
page, a Strata Serve metadata bundle (an operator restart picks it up), or their regulatory submission — by
their own process. The app has no write path, optional or otherwise.

---

## 6. Verify the app

**Live suite (`test-governance.mjs`)** — against the real hosts, today:
- Each of L1–L13 answers its layer `f=json` (`ok`), with `objectIdField` as §4.1 (`FID`, `objectid`,
  `OBJECTID_1`, else `OBJECTID`) — never assumed.
- Item lanes as §4.1: L8 and L12 no `serviceItemId` → *absent*; L9/L10/L11 resolve through `rest/info` →
  `owningSystemUrl`; **L10 item → HTTP 200 + `error.code` 403 → `forbidden` → item elements *not readable***;
  the others `ok`.
- Extent queries return WGS 84 boxes inside −127…−113 / 32…43 for all 13; L1 (3310) and L13 (WKT) included.
- The domain on today's reads reproduces the §4.4 **structure** (four set lines with every term); counts
  that differ from §4.4 are printed as a difference with the element that moved — never a silent pass.
- A spaced or parenthesised layer name round-trips through the encoder.
- The preview query for L4 returns ≤ 2,000 features with `exceededTransferLimit` true.

**Offline suite (`test-render.mjs`)** — `node --check` every `.mjs` first, then pure functions and the page
model on the §4.1 raw reads saved as fixtures: one fixture per reach state (200 JSON · 200 + error 403 ·
200 + error 499 · 404 HTML · 200 HTML · timeout); every element's five states including the precedence rule
(L10 description ⊘ not ○), the title-repeats-service-name rule, placeholders, HTML stripping, system-field
exclusion; the four profiles' set lines **exactly equal to §4.4** on the fixtures; a House edit (drop
`aliases`) changes the count and the rule hash deterministically; a metadata file turns L4 credits ✎
authored + present and lists unmatched rows; suggestions never enter `value`; credits/licence never get a
suggestion; the SR-2 line on every screen state and in CSV line 1 / JSON `metadata` / TOML line 1 / PDF; the
Status Report draft's Yes/No logic; the forbidden strings absent; designed states (no set · old set · layer
not readable · item not readable · no extent · list row not a layer URL).

**Browser suite (`drive.mjs`, real headless Chrome over CDP, `CDP_PORT=9183`)**:
- First paint: record 1 of 13, set line, set-read chip, stand-in badge, SR-2 footer, map with set extents and
  the current preview; screenshot light and dark.
- `runMapControlsConformance({ tools: {}, expect: { minLayers: 3, scale: false } })` — counts into the total;
  the open basemap gallery screenshotted (Follow the theme · Recommended · More basemaps, 33 entries).
- Theme swap `vt-gray` ↔ `vt-gray-dark`; **no OpenFreeMap request** in the network log.
- Esc order (§2.4) step by step; the record/map grip by drag and by arrow keys; the cluster never covered.
- Pager → map (`zoomTo` + flash + preview) and map click → chooser → pager jump.
- Profile switch changes the set line to the §4.4 sentence for each profile (on the bundled set file).
- **SR-1:** block one host with `Network.setBlockedURLs`, Re-read the current layer → last-good kept and
  *"unreachable as of hh:mm"*; unblock, re-read → ok.
- **SR-7:** load a two-layer list on two hosts; the request log holds **no request** to any host other than
  `localhost`, the basemap hosts and the two listed hosts (plus their portals); the token typed for one host
  is never sent to the other and never appears in `location.href`, storage or any export.
- Drafts: type a draft, reload — kept (local); it appears in the gap list and the TOML; *Clear local state*
  removes it.
- Exports: each file opens and begins with the SR-2 line; the PDF has one page; the DCAT draft is valid JSON.
- Contrast re-measured in the page (≥ 4.5:1 both modes).
- **Demo path:** the three moments of §2 (orient → profile switch + Going back only + House aliases →
  Export), each screenshotted to `shots/demo-1…3-*.png`.

**General checks, every app**: every local state says *"local — not shared"* and its export opens · no
seeded record exists (none is generated) · the not-of-record line on screen and in every export · vintage
(set read window + fetch time) on every figure · no distance claimed · no silent truncation · the standard
cluster in order, full gallery, `check-drift` OK · the demo path screenshots.

**Sector checks (SR-1…SR-8):** fetch time on every record and the forced-failure test (SR-1) · the SR-2 line
everywhere · an origin on every element value, suggestions never in `value` (SR-3) · one fixture per state,
not-readable and not-checked out of the denominator (SR-4) · profile + version + rule hash on every set line
and export (SR-5) · credits/licence "not stated", never filled (SR-6) · the request-log test (SR-7) · About
lists the standards (SR-8).

**Limits to state in the README and the About.**
1. The stand-in set is 13 public layers; a customer's own set is read in the browser from their list, with a
   memory-only token. A wrong token on a public host can answer `error 498` — the app keeps the last-good read
   and says so.
2. Energy Safety §3.4 is partial: only Description and Credits are judged present/empty; their content is not
   checked against the guideline text.
3. ISO 19115-1 is an app-defined core subset — the standard's text was not read. No ISO 19139 XML draft.
4. Title suggestions split on `_` and case only (`FHSZSRA25_3` → `FHSZSRA 25 3`); there is no dictionary.
5. The forbidden-string check covers app-written text only — a publisher's licence text may contain such words.
6. The browser preview depends on each publisher answering live; when it fails, the legend says *"preview
   failed — <reason>"* and the record is unaffected.

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

New entries for the troubleshooting catalogue (they go in through the sector's shared harvest, not edited
here):
1. **A portal item can answer HTTP 200 with `error.code` 403** (T-2) — classify the body, not the status.
2. **On-premises items resolve through `rest/info` → `owningSystemUrl`** when the service JSON does not carry
   it (T-4).
3. **Item text is HTML** (T-7) — strip before judging emptiness; keep the raw.
4. **Ask the server for a WGS 84 extent** (`returnExtentOnly` + `outSR=4326`) instead of reprojecting a 3310
   or WKT extent in the client (T-6).
5. **Item `modified` ≠ layer edit clock** (T-5) — name the field.

Library gap (report, do not fix): `@strata/core-map` has no helper that reads a layer's metadata into a
five-state element record; this app carries its own `readElements`.

---

## 8. Sources

**Data (read 2026-11-16).** The thirteen layers of §3 on the CAL FIRE and Cal OES hosted orgs, the
California State Geoportal, Caltrans, the Department of Conservation, the State Water Resources Control
Board, DWR and an investor-owned utility's hosted org; ArcGIS Online item JSON; the Caltrans, Conservation and
Water Board portals' item JSON. After the sector's shared-harvest merge these hosts are listed in
`.private/data_sources/data_sources_ca.md` under *ArcGIS servers (roots)* and *Hosted ArcGIS Online orgs*,
with the traps above under a new *Metadata reads* subsection.

**Standards.** DCAT-US 1.1 (Project Open Data metadata schema, resources.data.gov) — required and
required-if-applicable fields. Energy Safety Data Guidelines v4.1 (California Office of Energy
Infrastructure Safety, adopted 22 December 2025) — §3.4 Metadata, §3.5.2 Spatial Data Status Report,
Table 1. ISO 19115-1:2014 (named; text not read — the profile is app-defined). ISO 19139 (named; no XML
draft). FGDC CSDGM (legacy, named). ISO 19157-1 (elements named, not assessed). ArcGIS REST API — layer and
service resources (`description`, `copyrightText`, `fields[].alias`, `editingInfo`, `extent`, `query` with
`returnExtentOnly` / `outSR`), `rest/info` (`owningSystemUrl`); ArcGIS portal item resource (`title`,
`snippet`, `description`, `tags`, `licenseInfo`, `accessInformation`, `access`, `modified`).

**Library.** `strata/docs/guide/building-apps.md` §1 · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` · `recipes/COMPONENT-MANIFEST.md`
§3b / §6c · `recipes/README.md` "Recipe anatomy" · `@strata/map-controls` README.
