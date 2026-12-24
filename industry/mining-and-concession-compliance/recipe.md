# Recipe — Mining & Concession Compliance: **"The Rule Cascade"** (Industry)

> **v2 recipe — §1 (2026-11-15, Step 3a) and §2–§8 (2026-11-15, Step 3b), sources re-probed 2026-11-15.**
> Market US-California · English only · read-only · house vanilla pattern · port 8142.
> **Self-contained:** builds with `strata/`, `recipes/`, `WebMaps/`, `.claude/` and
> `.private/data_sources/data_sources_*.md` only.

**Template:** `open-design` — "rule-cascade": navigation is a subtraction — the statewide register is
eliminated rung by rung, each rung a cited statute, down to the operations that filed and are still off the
List; a second page runs the same rule as a sourcing check for one public-works job.

**Published brief** (category "Industry"): "Concessions, licence conditions and environmental compliance
status" · Standard (published): Mining licence regimes. California has no concession regime: "concessions"
here means **surface mining operations under SMARA**; "licence conditions" are answered only as far as the
public register carries them — the rest is named on screen as what the record cannot show.

Whether a mine may lawfully sell to a California public agency as the List flag is published today — and
what the public record cannot show.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For the statewide mine register, which operations can lawfully sell sand, gravel or aggregate to a
> California public agency as the List flag is published today, which rule removes the rest, and which of
> the six statutory conditions the public record cannot show — so the producer's compliance manager, or the
> estimator naming a quarry in a bid, can prove they checked.**

The decision is one of two, depending on who is at the screen:

- **Producer side:** do our operations' filings need attention before the next quarterly List — is any of
  ours off it, and which rung removed it?
- **Buyer side:** does this quarry go in the bid — is it on the List as published, and which listed
  operations lie within a haul screen of the job?

### 1.1 The decision it drives, and who makes it

**Lead user — page 1, the producer's compliance manager.** The environmental, permitting or land manager
at a California aggregate, cement or industrial-mineral producer with several operations under several
lead agencies. Their question each quarter: "are we on the List, and if one of ours is off it, why?" Losing
List status bars every sale of sand, gravel or aggregate from that operation to a state or local agency.
The SMARA penalty for a missed annual report or unpaid fee is **up to $5,000 per day**, assessed from the
original date of noncompliance (PRC §2774.1(c), read 2026-11-15). The decision they make with the app:
which operation's filings go to the top of this quarter's list, and which lead agency to call.

**Second user — page 2, the estimator or sourcing lead at a contractor bidding public works.** Read this
pass, the statute puts the contractor in the frame by name. **PCC §20676**: *"A contractor or a mining
operator shall not sell any sand, gravel, or other minerals … to a local agency, unless … the contractor or
mining operator **certifies, under penalty of perjury**, that the minerals are from a mining operation
identified in the list."* **PCC §10295.5(b)** bars a state agency from contracting with a non-operator
supplying or using minerals unless the operation is on the List. Contractors are also operators: one large
California heavy-civil contractor runs **54** operations on the register (21 in the List's status set, 20
of them on the List, counted 2026-11-15). The certification is the contractor's exposure; the app's
sourcing sheet is how they show the check was made. **Ruling: page 1 leads** (the buyers with a live
permit, closure or reclamation action are producers); **page 2 is kept as the second buyer's page**, not promoted — no contractor
buying signal was found beyond the statute itself.

**What both of them do today.** Look a mine up in the regulator's viewer one at a time, pull the quarterly
List from the Regulatory Notice Register or ask the Division of Mine Reclamation for it, keep the result in a
spreadsheet, and call lead agencies. Majors also run a tenure or obligations system. Nothing records *why*
an operation is off the List or *what the public record cannot show*.

### 1.2 How the market does this today — benchmarks read 2026-11-15

| Product (read) | What it owns | What it does not do — the gap this app fills |
|---|---|---|
| **The regulator's mine viewer (Mines Online, Department of Conservation)** — reached by a probe on 2026-11-12; refuses scripted fetches today (HTTP 403) | The authoritative public face of the register: search by mine, commodity, county; status and the AB 3098 flag per mine | **Additive** — you arrive knowing which mine to look up. No subtraction from the whole register, no rule cited per removal, no statement of what the flag cannot show, no record of the check |
| **The List itself (Division of Mine Reclamation / State Mining and Geology Board pages)** — page refused the connection today (also timed out 2026-11-12); the statute read instead | The operative publication: at least quarterly in the California Regulatory Notice Register, or on request to any agency (PRC §2717(b)) | A list, not an explanation: it says who is on, never which condition put an operation off |
| **Trimble Landfolio** (landadmin.trimble.com, product and case-study pages) | Mining cadastre and tenure: application → grant → renewal → **compliance monitoring of licence obligations** across jurisdictions; e-government portals for regulators | Tracks the *licence* the operator holds; a downstream purchasing bar on the buyer is not a tenure object, and it holds the operator's private record, not the public one |
| **K2fly** (Infoscope land management, Ground Disturbance, Decipher tailings and rehabilitation) — Esri partner listing and trade-press pages | Operator-side obligations: land access, ground-disturbance permits, rehabilitation commitments, tailings, auditable workflows | Operator-only; nothing about whether a *buyer* may lawfully purchase, nothing from the public register |
| **IsoMetrix** compliance management (vendor page) | A single obligation register linked to sites and assets; renewal and inspection alerts; audit evidence. Serves mining | An internal obligations register — no public list, no statute-as-arithmetic, no eligibility view |
| **Esri mining** (industry page) | Location intelligence "from mineral exploration to mine remediation" — exploration, operations, EHS, logistics, remediation | Names no permitting, compliance or purchasing workflow today; a platform, not this answer |

**What none of them does.** Every product is **additive** (find a mine, a title, an obligation) or
**operator-internal** (our licences, our tasks). None starts from the whole public register and eliminates
it down to the barred population with the rule that removes each operation, and none says on its face
which statutory conditions the public record cannot show. That subtraction, with its evidence horizon, is
the product. Coexistence: the regulator's viewer stays the register's authoritative view, the Division keeps
the List, tenure and obligations systems keep the operator's own record.

### 1.3 The standards it answers — read 2026-11-15 (leginfo, full section text)

| Rule (read) | What it decides here |
|---|---|
| **PRC §2717(b)** (amended Stats. 2019, ch. 497, AB 991, eff. 2020-01-01) — the Division *"shall, at a minimum, quarterly publish in the California Regulatory Notice Register … a list identifying all surface mining operations subject to this chapter and Section 2207 that are reporting as **newly permitted, active, or idle**, for which all of the following apply"*: (1) reclamation plan approved · (2) financial assurance ≥ the current approved estimate (§2736) · (3) FACE submitted per the lead agency's notice of completion of inspection (§2774(b)) · (4) annual report submitted (§2207) · (5) all fees, past-due fees, penalties and interest paid · (6) not out of compliance with an order to comply | Rung ② is the **three-status preamble**, not "active" alone (active-only = 749 vs 875 — the narrow reading drops 126). Conditions (1)–(6) are the evidence horizon |
| **PRC §2717(c)** — an appeal pending before the board ≤ 180 days keeps an operation on the List despite (1) and (2) | Why the List is not a pure conjunction, and why the app renders the published flag rather than recomputing it |
| **PCC §10295.5** (amended Stats. 2013, ch. 417, SB 447) — a state agency shall not acquire or use minerals from a SMARA operation not on the List; (b) nor contract with a non-operator supplying them; (c) "minerals" excludes geothermal resources, natural gas and petroleum; (d) federal and Indian lands under an MOU | The state purchasing bar; (c) puts geothermal-brine lithium outside it |
| **PCC §20676** (Stats. 2006, ch. 869) — contractor or operator certifies under penalty of perjury that local-agency minerals come from a listed operation | The local bar, and the contractor's exposure (§1.1) |
| **PRC §2774.1(c)** (amended Stats. 2018, ch. 349, AB 3257) — administrative penalty ≤ $5,000 per day for violating an order to comply or failing to report or pay fees under §2207 | The producer's cost of a missed filing |
| **AB 982 (Stats. 2026, ch. 873, approved 2026-09-30)** — adds **"Idle Reserve Mine Status"** as a reportable status (amends §§2207, 2716, 2727.1, 2770, 2774; adds §§2725.5, 2727.2, 2733.1) and recasts "idle". **It does not amend §2717** | **A new rule version (SR-2).** From its effective date an operation may report a status §2717(b) does not name. The register carries no such value yet (10 status values on 2026-11-15, none "idle reserve"). The status set therefore lives in config as **v2020 {newly permitted, active, idle}**, with the AB 982 status listed as *not named in §2717(b) — the Division decides*: when it appears, the app counts it on its own line, never silently inside or outside rung ② |

The glossary (§2.7) also cites three definitions, **read on leginfo 2026-11-15** (full section text):
**PRC §2727.1** — "idle" = production curtailed by more than 90 % of the maximum annual production of any of
the last five years, for a year or more, with intent to resume, and no interim management plan approved
(Stats. 2011, ch. 491, SB 108) · **PRC §2773.1(a)(3)** — the FACE amount is reviewed and, if necessary,
adjusted once each calendar year · **PRC §2774.4** — where the board finds a lead agency has failed its
duties, it exercises some or all of that agency's powers, except permitting and vested-rights decisions.
(§2773.4 — the Division's review of a FACE — is *not* the annual-review section; an earlier glossary line
cited it and was corrected.)

Named as context only (never conformance): **S-K 1300** (a producer's resource disclosure — out of scope) and
**ISO 14001 §6.1.3** (compliance obligations — the export can feed a producer's obligations register). The
sector's **SR-1…SR-7** apply in full (§1.4).

### 1.4 Honest scope

- **Not the AB 3098 List of record.** The app renders the register's `ABLIST` flag "as flagged on <fetch
  date>"; the quarterly Regulatory Notice Register publication governs (SR-1). Persistent footer: "Screening
  only — the lead agency and the Regulatory Notice Register are the record."
- **Not a compliance determination.** Of the six conditions, the public record makes one directly readable —
  (4), the annual report (`ReportYear`). (3), (5) and (6) sit behind the Division's token-gated folder (`499
  Token Required`); (2) is an amount, not evidence of approval; (1) has no reliable field. Screen words only —
  *on / off the List as flagged*, *barred from selling to a public agency* — never *compliant, eligible,
  approved, permitted, in violation* (SR-3). The v1 app used "eligible" 26 times; it goes.
- **No permit-condition leg:** water-board orders, county use-permit conditions and CEQA
  mitigation are not in the register; they are named in the evidence horizon, not mapped.
- **Not a tenure or cadastre system.** The register publishes **points**; no permit boundary is drawn.
- **Not truck access.** The page-2 haul ring is a **straight-line screen** from a project point (SR-4), named
  as such; no road distance or haul time is claimed. Operator-reported coordinates are not survey-grade.
- **Not a materials-quality check.** List status is legal eligibility to sell, not aggregate specification
  (Caltrans' prequalification and authorised-materials lists are a different test).
- **Geothermal lithium is out of scope.** PCC §10295.5(c) excludes geothermal resources, and the one
  geothermal-brine lithium project in California's Lithium Valley is not on the register (searched
  2026-11-15). It stays out of this app's pitch.
- **Write rule.** Read-only by design. State is local and propose-only: rung, filters, the job point, the
  optional supplier-file diff, a deep link. Exports are drafts — "draft for the bid file — the Regulatory
  Notice Register is the record". No write-back.
- **Optional customer lane — ruled IN (offered, never required).** The customer's approved-supplier or
  own-operations file loads locally and is diffed against the register (on / off as flagged, which rung);
  nothing it contains leaves the machine (SR-5).
- **Market:** California statewide — the statutes are Californian and the register is keyless. English only.

### 1.5 The new number — the demo story's "aha" (counted live 2026-11-15, Origin `localhost:8142`)

```
①  1,977   the register                                   1=1
②    875   PRC §2717(b) preamble (three statuses)         MineStatus IN ('ACTIVE','IDLE','NEWLY PERMITTED')
③    161   PCC §10295.5 / §20676 — off the List as flagged … AND ABLIST LIKE 'OFF%'
④    140   filed a current annual report, still off       … AND ReportYear >= 2025

   the 140: $14,238,018.02 financial assurance on file · 44 lead agencies   (2026-11-12, two counts: 140 · $14,238,018.02 · 44 — holds)
   control: 9 operations sit ON the List with a stale report (7 of them in the status set; the other 2 are
            closed / reclaimed rows still flagged ON) → the flag is not a report-currency check
```

> **"140 operations filed a current annual report and are still off the List — $14.24 M of financial
> assurance on file, across 44 lead agencies. The public record shows one of the six conditions; it cannot
> show which of the other five removed them."**

No benchmark gives this number: the regulator's viewer answers one mine at a time, the List gives no
reason, and the obligations systems hold only the operator's own record. **Page 2's half**, measured
2026-11-15 on a real public-works project point from the Caltrans SB 1 project register (the I-10 Corridor
Freight and Managed Lane Project, Contract 2A, Fontana / Ontario, in progress, $427.7 M): **"within the
50-mi straight-line screen, 53 of 58 aggregate operations in the status set are on the List as flagged;
5 are off it"** — the server's distance query and the app's haversine agree (§4.6).

**Drift since v1 (2026-08-05 → 2026-11-15):** register 1,975 → 1,977 · status set 874 → 875 · off 160 →
161 · terminal 130 → **140** · assurance $12,950,937.46 → **$14,238,018.02** · lead agencies 43 → 44 ·
the stale-report control 44 → **9 (7 in the status set)** (2025 annual reports have posted: `ReportYear` 2025 = 995 rows, 2026 = 2).
The control still holds (non-zero) but is now small — the demo leans on rung ④, not on the control.

### 1.6 For the rebuild — what v1 got right, what it got wrong, what changes

| | |
|---|---|
| **Right — kept** | The subtraction as navigation; the statutory three-status reading of §2717(b); rendering the published flag rather than recomputing it; the evidence horizon as the most credible panel; the space-padded `ABLIST` / `ReportType` trap (trim client-side); pure statutory logic in one module imported by browser and suite, with the SQL ≡ predicate test; no invented permit geometry; the decoy layer without the flag (the regulator's second service) named and never bound; the lead-agency polygons bound read-only (no OID in the layer JSON) |
| **Wrong — fixed** | No server, no suites, no README in the working copy (old server on port 8031, outside the range) · OpenFreeMap styles in the layer module (deny-listed) · "eligible" throughout the UI and logic (SR-3) · the "not the List" line only on a splash, not a persistent footer (SR-1) · no fetch time, no last-good copy on a failed fetch (SR-6) · figures from 2026-08-05 written into the copy · recipe header citing shared files outside the folder (constraint 1) · subtitle "Industry & Manufacturing" |
| **Changes for the private buyer** | Two users named on screen (compliance manager · estimator), page 1 leads · the status set and the current-report year as versioned config with the AB 982 status handled explicitly (SR-2) · rule chips on every rung · forbidden-word guard in the suite · the haul ring labelled straight-line (SR-4) · the optional supplier / own-operations file diff, local only (SR-5) · exports titled "draft for the bid file" · house build standard: `server.mjs` on 8142, offline / live / browser suites, map-controls conformance on both maps, full keyless basemap catalog, `check-drift` OK |
| **v1 features dropped — with the reason** (old-vs-new side by side, IN.21; full map in `app/shots/OLD-VS-NEW.md`) | **Owner** in the record panel — the regulated party under SMARA is the operator; the owner columns are often private individuals and no rung, export or decision reads them, so the read stays minimal (data minimisation) · **per-rung proportion bar** — the rung block prints survivors and the removed delta exactly; a bar of 140 / 1,977 is a sliver that adds ink, not information · **zoom-scaled dot radius** — fixed 7 px / 4 px keeps solid-vs-ghost legible and the measured contrast true at every zoom · **per-class counts in the on-map legend** — counts live in the layer list ("N drawn") and the rail, the legend stays the standard cluster drawer · **typed lon, lat job centre** — hand placement and the `job=pt:lon,lat` deep link cover it · **OpenFreeMap basemaps and the app-local basemap list** — deny-listed; replaced by the full keyless catalog (§2.5). **Restored at IN.21** (v1 had them, the first v2 build did not): the 15-term glossary in place (definitions in `rules.json`, banned words rewritten) and the whole-register search by Mine ID, name or operator (local, no request) |

---

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The siting app in this category** screens one candidate building site against the logistics-use statute:
it owns the **rule-version swipe** (one map read under two named rule versions either side of a divider)
and the **dock envelope** (a footprint minus setback rings). This app never screens a parcel, never draws a
setback, and never splits its map by rule version — the AB 982 status change is shown as a counted line in
the cascade, not a swipe.

**The network app in this category** models a shipper's own plants and distribution centres: it owns the
**node insets** that grey and refill as demand is reassigned and the **band ledger** of before/after
coverage. This app's haul ring is a sourcing lookup for one public-works job — no nodes, no reassignment,
no scenario, no coverage ledger; mines are never treated as a network.

**Other sectors.** The pipeline evidence-pack and right-of-way apps in energy own the milepost strip and
the integrity-evidence ledger; this app has neither — its object is statutory list arithmetic over a public
register. Navigation by elimination is reserved to this app across sectors; no sibling uses an elimination
rail, and this app uses no ranked list, swipe, inset grid or time player as its signature.

**Verdict (Step 3a):** nothing invalidates the pick. Two reshapes, applied in §2 — the status set becomes a
versioned rule with the AB 982 "idle reserve" status counted on its own line, and the contractor's
penalty-of-perjury certification (PCC §20676) becomes page 2's framing — plus the supplier-file lane ruled
in. Page 1 still leads.

---
## 2. UI design spec

`Template: open-design` — **"rule-cascade"**. Family: **open design under the freestyle charter**
(`recipes/COMPONENT-MANIFEST.md` §10 — registry ideas and manifest vocabulary, one app-local block with a
named fallback, §2.9). Navigation is a **subtraction**: a rail of four rungs, each a cited rule that removes
operations from the statewide register, down to the ones that filed a current annual report and are still
off the List as flagged. A second page runs the same rule as a **sourcing check** for one public-works job.
**Light theme by default** (a counter document that prints), with a real dark mode; basemap pair
`vt-gray` / `vt-gray-dark`, confirmed or reversed by screenshot at the browser part.

**The signature loop (page 1).** Open → the rail already reads **1,977 → 875 → 161 → 140** with a rule chip
on every rung → click a rung → the map keeps the survivors solid and the removed rows as a faint ghost, the
ledger narrows, the agency bars and the KPI strip recompute → click the tallest agency bar → that agency's
operations flash and the ledger filters → click a row → the map pans, the operation flashes, its popup opens
→ **Export ▾** writes the register status sheet. Every step is a toggle; a second click releases it.

**The signature loop (page 2).** Pick the job — the demo job from the Caltrans SB 1 project register, a
project found by its title or ID, or a point placed by hand (labelled *placed by hand*) → pick a radius (25 ·
**50** · 100 mi, straight-line) → the ring draws, the sourcing table lists every operation in the status set
inside it, **on the List as flagged first, then nearest** → the headline reads *"K of N aggregate operations
in the status set within the 50-mi straight-line screen are on the List as flagged"* → click a row → map 2
pans and flashes it → **Export ▾** writes the sourcing check.

**The three demo moments this must make possible** (measured 2026-11-15, §4):

1. *Orient* — page 1 opens statewide on the register: **1,977 operations**, rung ① active; the header reads
   *"List flag as on the state mine register · fetched hh:mm · report cycle 2025 · rule set PRC §2717(b)
   v2020"*; the rail shows all four counts at once; the evidence horizon is open on the right.
2. *The number* — click rung ④: **140 operations · $14,238,018.02 financial assurance on file · 44 lead
   agencies · 3,538.61 disturbed acres**, the line *"89 of 140 declare an aggregate commodity · 7 declare
   none"*, and the horizon line *"The public record shows one of the six conditions; it cannot show which of
   the other five removed them."* Then page 2 on the demo job (*Interstate 10 Corridor Freight and Managed
   Lane Project: I-15 to Sierra Avenue, Contract 2A*, In Progress, $427,708,000): **"53 of 58 aggregate
   operations in the status set within the 50-mi straight-line screen are on the List as flagged; 5 are
   off it."** Nearest on-List aggregate operation 6.5 mi straight-line.
3. *The export* — "Sourcing check — draft for the bid file. The AB 3098 List published in the California
   Regulatory Notice Register is the record" (PDF + CSV), every row with flag, fetch time, report cycle,
   rule set, distance method; page 1's "Register status sheet — draft for the compliance file" likewise.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable. Optional write-back
> goes only to the customer's own authenticated ArcGIS and is never required. **Not a CEQA document, not an
> AB 98 or zoning compliance determination, not a Rule 2305 report, not a SMARA lead-agency determination
> or the AB 3098 List, not a Phase I ESA or survey, not an S-K 1300 statement, not an ERP, WMS, TMS, EAM or
> plant control system, not a route plan.** **Every threshold is config** — statute, section, value,
> effective date and source — shown as a rule chip beside the result and carried into every export; a
> change of rule is a config edit. **Screening, never determination** — inside / outside the screen, on /
> off the List as flagged on a date; never "compliant", "eligible", "entitled", "buildable", "approved",
> "permitted", "safe", "optimal"; every result carries a line naming what the public record cannot show.
> **Truck reality** — access is measured to the designated truck network; distance is straight-line unless
> a routing engine with a truck profile, and where it runs, are named; a car time is never truck access.
> **The customer's file stays on this machine** — no row is sent to a geocoder, router or tile host; any
> layer with no open source is **SYNTHETIC-DEMO**, placed only on real public geometry, labelled on the
> layer, legend, every derived figure and every export. **Every figure shows its vintage**; a runtime fetch
> shows its fetch time and keeps the last good copy on failure; a draft dataset is labelled draft and never
> preferred over the adopted one. **Never truncate silently** ("+N more"; page past the server cap).
> **Keyless only**: a gated feed is labelled, never substituted. **English only.** **Every map** carries the
> standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen, top-right,
> never reordered or hidden), the full keyless basemap catalog through the gallery (Follow the theme ·
> Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint shading — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <audience>".

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **Not of record** | Footer, always visible on both pages: *"The AB 3098 List published in the California Regulatory Notice Register is the record — this shows the register's flag as fetched. Screening only — the lead agency and the Regulatory Notice Register decide."* A first-visit note (dismissible, once, `localStorage` in try/catch) titled *"This is not the AB 3098 List"* repeats it; the footer stays whatever the note does | Titles *"Register status sheet — draft for the compliance file"* (page 1) and *"Sourcing check — draft for the bid file"* (page 2); the footer sentence on every PDF page; a `not_of_record` column in every CSV row. Never "report", "certificate" or "determination" in a title |
| **Rule as config, cited and versioned** | One rule config, `rules.json` (§2.7): the §2717(b) status set **v2020** {newly permitted, active, idle}, the current report cycle (2025), the List-flag test, the aggregate commodity allow-list, the haul radii, the AB 982 status handling — each with statute, section, effective date and source URL. A **rule chip** on every rung, on the KPI strip and on the sourcing headline: *"PRC §2717(b) · status ∈ {Active, Idle, Newly permitted} · v2020 · in force 2020-01-01"*. Rung ②'s second line is the **AB 982 line**: *"Idle reserve: 0 reporting — a status AB 982 (2026) added and §2717(b) does not name; the Division decides. Counted here, never inside or outside this rung."* When the register first carries the value, the count is non-zero and its rows are listable from that line | `rule_set`, `rule_chip`, `report_cycle` columns on every CSV row; the full rule config printed on the last PDF page |
| **Screening, never determination** | Words: *on the List as flagged · off the List as flagged · barred from selling to a public agency as flagged · removed by <rule> · within / outside the straight-line screen · filed a current annual report*. Never *compliant, eligible, entitled, approved, permitted, safe, optimal, in violation, violating* in any result, label or export (the guard exempts only the verbatim status value "Newly permitted" and the verbatim statute text in the horizon and statute panels — §4.8 T9). The **evidence horizon** (§2.7) is the signature panel; the **horizon line** sits under the KPI strip and under the sourcing headline | Horizon table printed on each sheet; banned-word guard run on the PDF text layer and the CSV |
| **Truck reality** | The ring and every row distance read *"mi straight-line"*; the radius control reads *"straight-line screen — not truck access, not haul distance or time; no truck-profile routing engine is bound"*. No road distance, no drive time, no truck-network layer is claimed | `distance_method = straight-line (haversine)` and `truck_access = not assessed` on every sourcing row |
| **The customer's file stays inside** | The optional **"Your file"** lane (own operations or approved suppliers, CSV with a `Mine_ID` column) is parsed in the browser only and diffed against the register; badge *"your file — stays on this machine"*. **Zero outbound requests carry a row** (asserted in the browser suite). No SYNTHETIC-DEMO layer exists in this app — every operation shown is a public register row | Diff rows exported only on request, with `row_source = your file`; filenames never carry the file's name |
| **Vintage, fetch time, last good** | Header chip *"register fetched hh:mm (yyyy-mm-dd)"*; report cycle chip; lead agencies / P-C regions *"fetched hh:mm"*; SB 1 register *"edited 2026-11-10 · fetched hh:mm"*. A failed register fetch shows the last good copy with *"register: last good copy, fetched <time>"* in the warning colour — **never a blank map** | `fetched_at` and `vintage` per row; a Sources block on each sheet |
| **Standards spoken** | About panel: PRC §2717(b)(c) · PCC §10295.5 · PCC §20676 · PRC §2774.1(c) · AB 982 (Stats. 2026, ch. 873) · SMARA PRC §2710 ff., §2207 · S-K 1300 *(context only)* · ISO 14001 §6.1.3 *(the sheet can feed a producer's compliance-obligations register — never conformance)* | A "Standards named" block on each sheet |

**The framing rule.** Operations are *"off the List as flagged"* or *"barred from selling to a public agency
as flagged"* — never *"in violation"*, never *"non-compliant"*. The app shows register rows (operator names
are public register fields), but **no deck, article or sales sheet names an operation, operator or owner**:
the lead is the population and the statute.

**Sibling devices this design must not use (prose).** The category's siting app owns a rule-version swipe
divider over one map and a dock envelope (a footprint minus setback rings) — here there is no divider, no
parcel, no setback, and a rule change is a counted line on a rung, never a swipe. The category's network app
owns per-node inset cards that grey and refill as demand is reassigned, and a before/after band ledger —
here there are no nodes, no reassignment, no scenario and no coverage ledger; the page-2 ring is a lookup
around one public-works job, and mines are never treated as a network. The energy sector's pipeline apps own
a milepost strip and an integrity-evidence ledger — neither appears. Navigation by elimination is this app's
alone across sectors, and it uses no ranked list, swipe, inset grid or time player as its signature.

### 2.1 The skeleton

**Page 1 `cascade` (desktop ≥ 1100 px)**

```
┌ HEADER ─────────────────────────────────────────────────────────────────────────────────────────┐
│ Mining & Concession Compliance — the rule cascade        [1 Register status][2 Sourcing check] ☀/☾│
│ For the producer's compliance manager · the estimator naming a quarry · [Your file ▸] [Export ▾] │
│ List flag as on the state mine register · fetched 14:40 (2026-11-15) · report cycle 2025 ·       │
│ rule set PRC §2717(b) v2020 · local — not shared   [lead agency ▾][commodity ▾][status ▾] chips ✕│
├───────────────┬──────────────────────────────────────────────────┬──────────────────────────────┤
│ THE CASCADE ⇔ │                                                  │⇔ EVIDENCE HORIZON            │
│ (the nav)     │                 MAP 1  (statewide)               │ PRC §2717(b) — six conditions│
│ ① 1,977       │                                    ┌ cluster ┐   │ (1) recl. plan     no field  │
│   the register│  survivors solid · removed ghost   │ + − ⌂ │ │   │ (2) assurance      amount only│
│ ② 875  −1,102 │  off-List solid red · on-List ring │ ≡ ▤ ☰ ⛶ │   │ (3) FACE/inspect.  499 gated │
│   §2717(b)    │                                    └─────────┘   │ (4) annual report  READABLE  │
│   idle reserve│                                                  │ (5) fees paid      499 gated │
│   0 — own line│                                                  │ (6) order to comply 499 gated│
│ ③ 161   −714  │                                                  │ (c) appeal ≤180 d  not public│
│   PCC §10295.5│                                                  │ ── 1 of 6 readable ──        │
│ ④ 140    −21  │                                                  ├──────────────────────────────┤
│   §2717(b)(4) │  lon, lat · z · N drawn · EPSG:4326              │ ▸ Control tests ▸ The statute│
├───────────────┴──────────────────────────────────────────────────┴──────────────────────────────┤
│ 140 off · $14,238,018.02 assurance · 3,538.61 ac · 44 agencies · 89 of 140 aggregate · 18.4 % [chip]│
│ What the record can't show: …(horizon line)                                                      │
├──────────────────────────────┬───────────────────────────────────────────────────────────────────┤
│ BY LEAD AGENCY (top 12, +N)  │ LEDGER — Mine ID · Name · Operator · Status · Flag · Report yr ·  │
│ San Bernardino ████ 16       │ Assurance · Acres · Lead agency · Commodity  (sortable, windowed) │
├──────────────────────────────┴───────────────────────────────────────────────────────────────────┤
│ FOOTER — The AB 3098 List published in the California Regulatory Notice Register is the record … │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Page 2 `sourcing`**

```
┌ HEADER (same two rows; the vintage row adds "SB 1 register edited 2026-11-10 · fetched hh:mm") ─┐
│ PCC §20676 — the contractor or operator certifies, under penalty of perjury, that minerals sold  │
│ to a local agency come from a listed operation. This sheet shows the check; the List governs.    │
├────────────────┬─────────────────────────────────────────────────┬──────────────────────────────┤
│ THE JOB      ⇔ │                 MAP 2  (the job)                │⇔ THE OPERATION               │
│ ● demo job     │      ring 50 mi straight-line    ┌ cluster ┐    │ (popup fields + six-condition│
│ ○ find SB 1    │      job ◆ · on-List ○ · off ●   │         │    │  horizon for this row)       │
│   project ____ │                                  └─────────┘    │                              │
│ ○ place by hand│                                                 │                              │
│ radius 25·50·100│  scale bar (imperial)                           │                              │
├────────────────┴─────────────────────────────────────────────────┴──────────────────────────────┤
│ 53 of 58 aggregate operations in the status set within 50 mi straight-line are on the List as    │
│ flagged · 5 off · nearest on-List 6.5 mi  [rule chip] [straight-line chip]                       │
│ SOURCING TABLE — on the List first, then nearest: Mine ID · Name · Operator · Flag · Commodity · │
│ mi straight-line · Report yr · Lead agency                                                       │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER (same sentence)                                                                            │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Layout rules.** Three resizable panels per page (rail / horizon, job / operation, plus the ledger height),
each with a grip draggable by pointer and arrow keys, clamped (rail 220–420 px, horizon 260–480 px; job
220–420 px, operation 260–480 px; the ledger height by a horizontal grip on its top edge — drag up = taller,
↑ ↓ step 16 px, Shift ×3, Home / End — 160–720 px, opens at 380 px; hidden on a phone). Sizes are session
state, never in the URL or storage. The rail
and the horizon never cover a map's cluster or its open drawer: the map frame's right edge is the horizon's
left edge. **Phone (≤ 640 px):** one column — header (rows wrap), rail as a row of four rung chips, map at
45 vh with a **240 px floor**, KPI chips, horizon (collapsed to its "1 of 6 readable" line, tap to open),
agency bars, ledger; no sideways scroll at 390 px. Page 2: job, map, headline, table, operation.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "pages": [
    { "id": "cascade", "type": "fixed",
      "header": { "kind": "column", "children": [ /* title · two users · page-nav · theme-switch(initial:"light")
                  · vintage line · filter(LAS_Name, PriProduct, MineStatus) · Your file · Export */ ] },
      "root": { "kind": "column", "children": [
        { "kind": "row", "children": [
          { "kind": "panel", "dock": "left",  "title": "The cascade", "width": 300, "minWidth": 220, "maxWidth": 420,
            "children": [ { "kind": "widget", "widget": { "id": "cascade", "type": "rule-cascade",
              "props": { "layerId": "mines", "steps": "$rules.steps", "showSql": true } } } ] },
          { "kind": "section", "mode": "fixed", "children": [
            { "kind": "widget", "widget": { "id": "map", "type": "map",
              "props": { "config": { "$ref": "layers.json" }, "mapControls": { /* §2.5 map 1 */ } } } } ] },
          { "kind": "panel", "dock": "right", "title": "Evidence horizon", "width": 340, "minWidth": 260, "maxWidth": 480,
            "children": [ { "kind": "widget", "widget": { "id": "horizon", "type": "table", "props": { "rows": "$rules.horizon" } } },
                          { "kind": "accordion", "titles": ["Control tests", "The statute"] } ] } ] },
        { "kind": "flow-row", "children": [ /* kpi ×5 + gauge — §2.7 */ ] },
        { "kind": "row", "children": [
          { "kind": "widget", "widget": { "id": "agencies", "type": "chart", "props": { "kind": "bar", "field": "LAS_Name", "limit": 12 } } },
          { "kind": "widget", "widget": { "id": "ledger", "type": "table", "props": { "virtualize": true, "oidField": "OBJECTID" } } } ] } ] },
      "footer": { "kind": "row", "children": [ /* the not-of-record sentence */ ] } },
    { "id": "sourcing", "type": "fixed",
      "root": { "kind": "column", "children": [
        { "kind": "row", "children": [
          { "kind": "panel", "dock": "left", "title": "The job", "children": [ /* job picker · radius */ ] },
          { "kind": "section", "mode": "fixed", "children": [
            { "kind": "widget", "widget": { "id": "map2", "type": "map", "props": { "mapControls": { /* §2.5 map 2 */ } } } } ] },
          { "kind": "panel", "dock": "right", "title": "The operation", "children": [ { "kind": "widget", "widget": { "id": "dossier", "type": "feature-info" } } ] } ] },
        { "kind": "widget", "widget": { "id": "within", "type": "table", "props": { "oidField": "OBJECTID" } } } ] } }
  ],
  "connections": [ /* §2.6 */ ]
}
```

### 2.3 The cascade arithmetic — the computation rules

- **One fetch, one population.** The register is read once per session (`where=1=1`, `outFields=*`,
  `outSR=4326`, one request: 1,977 rows, 1.67 MB, `maxRecordCount` 2,500 — §4.2). Every count on screen is
  computed in the browser from that array by `cascade.mjs`; nothing is re-queried per rung.
- **Each rung is a predicate and its SQL twin.** `rules.json` holds, per rung, the SQL `where` and the
  client predicate is generated from the same config. The live suite asserts the server's
  `returnCountOnly` for each cumulative SQL equals the client count (SQL ≡ predicate) — the strongest test
  this app has.
- **Trim before every comparison** (T1): `ABLIST`, `ReportType`, `LAS_CODE` are space-padded; the client
  compares `trim()`med, upper-cased values only. A strict `=== 'OFF'` is false on all 1,977 rows.
- **Rung ②** = status ∈ the rule set's `statuses` (v2020: ACTIVE, IDLE, NEWLY PERMITTED). Any row whose
  status matches the rule set's `unnamed_statuses` (AB 982: "IDLE RESERVE", matched case-insensitively
  after trim) is counted on rung ②'s own line and excluded from rungs ②–④; any status value in neither
  list and not one of the nine known non-reporting values is listed as *"unrecognised status: N"* — never
  silently dropped.
- **Rung ③** = rung ② AND trimmed `ABLIST` = `OFF`. **Rung ④** = rung ③ AND `ReportYear ≥ report_cycle`
  (2025).
- **Removed** at each rung = previous survivors − survivors. Header filters (lead agency, commodity,
  status) **stack**: rung counts recompute inside the filter, and the chip row says so.
- **Aggregate is a floor.** "Aggregate" = trimmed `PriProduct` in the allow-list (Sand and Gravel, Rock,
  Decomposed Granite, Stone, Decorative Rock, Fill Dirt); the KPI reads *"89 of 140 declare an aggregate
  commodity · 7 declare none"* — never a two-way split (T6).
- **The haul screen** (page 2) = haversine distance (earth radius 3,958.7613 mi) from the job point to each
  operation's published point, ≤ radius; the job point of a multipoint SB 1 record is its **first vertex**
  (T8). Client counts equal the server's `distance` query at 25 / 50 / 100 mi (§4.6).
- **Lead agencies** = distinct trimmed `LAS_Name` among survivors. **% of the status set off the List** =
  rung ③ / rung ② (161 / 875 = 18.4 %).
- Every result object carries `ruleSet`, `reportCycle`, `fetchedAt` and `source` (`live` | `last good`).

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A counter document: warm off-white ground, slate ink, one slate-blue accent. The only
saturated colours are the two that carry meaning — red *off the List as flagged*, green *on the List as
flagged* — and each is always paired with a word and a shape. Tabular numerals wherever a figure meets a
rule. No container animation: a legal instrument that slides is one you distrust. Dark mode is real, not an
inversion.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#3d5a6c", "secondary": "#56606b", "success": "#2e6f40", "info": "#3d5a6c",
              "warning": "#8a5a00", "danger": "#b3261e", "light": "#f6f4f0", "dark": "#11171b" },
  "fonts": { "scale": "default", "mono": "ui-monospace, Menlo, monospace" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "140ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The theme switch gets `initial: "light"` (matching `theme.mode`). **Measured** 2026-11-15 (WCAG 2.x relative
luminance, §4.7):

| Token | Role | Light | on panel `#ffffff` | on bg `#f6f4f0` | Dark | on panel `#182026` | on bg `#11171b` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1d2429` | 15.71 | 14.30 | `#e9edf1` | 14.02 | 15.36 |
| `--muted` | vintages, "local — not shared" | `#56606b` | 6.40 | 5.83 | `#a3adb8` | 7.25 | 7.94 |
| `--accent` | primary, rule chips, focus | `#3d5a6c` | 7.30 | 6.64 | `#8fb3c7` | 7.41 | 8.12 |
| `--on` | "on the List as flagged" | `#2e6f40` | 6.06 | 5.52 | `#6fc286` | 7.65 | 8.38 |
| `--off` | "off the List as flagged" | `#b3261e` | 6.54 | 5.95 | `#ef8a80` | 6.77 | 7.41 |
| `--removed` | removed counts, ghost legend | `#5f6b73` | 5.47 | **4.98** | `#9aa8b0` | 6.75 | 7.40 |
| `--horizon` | "what the record can't show" | `#6a4e1f` | 7.71 | 7.02 | `#d8bf8a` | 9.22 | 10.10 |
| `--draft` | Export ▾, draft tag | `#7a2e6b` | 8.64 | 7.87 | `#e59ad5` | 7.79 | 8.53 |
| `--warn` | last good copy, idle-reserve line | `#8a5a00` | 5.93 | 5.40 | `#f2b84b` | 9.21 | 10.10 |
| footer | `--fg` on `--footer-bg` | `#1d2429` on `#efe7d6` | 12.77 | | `#e9edf1` on `#2a2418` | 13.09 | |

**Worst case 4.98:1** (light `--removed` on the light background); every pair clears 4.5:1 in both modes.
The browser suite re-measures each pair in the page (paint into a 1×1 canvas) and fails below 4.5:1.

**Map ink.** Off the List: `esriSMSCircle` 7 px **solid** `--off`, 1 px halo (`#fffefb` light / `#11171b`
dark). On the List: `esriSMSCircle` 7 px **hollow ring** 2 px `--on`. Removed by the active rung: 4 px
`--removed` at **0.85** opacity — the subtraction stays visible (IN.21: 0.16 rendered at **1.22:1** in the browser — invisible; the 4.80 below was the colour at full opacity). Measured against the basemap land tone
(`#f0f0f0` light · `#2b2b2b` dark): off 5.74 / 5.81, on 5.32 / 6.56, removed 4.80 / 5.80 at full colour; **as rendered at 0.85 on `vt-gray`: 3.49:1** median of isolated dots (≥ 3:1 non-text, asserted by `drive.mjs`).
**Red vs green is 1.08:1 (light) / 1.13:1 (dark) in luminance** — the colour-blindness failure pair — so
**fill density** (solid vs ring) separates them on the map and in the legend; the suite asserts the
non-colour channel exists. Lead agencies: 1 px `--accent` outline, fill alpha 0 (labels in popups only).
P-C regions: fill `#8a5a00` alpha 40/255, 1 px outline. Job (page 2): `esriSMSDiamond` 14 px `--accent`;
ring 1.5 px `--accent` dashed, no fill. Never `esriSMSPath`.

### 2.5 Map controls — **mandatory** (two maps, two clusters)

Each page has one map; each map carries its own standard cluster (the pages are never side by side, so
neither map is a secondary of the other).

```jsonc
// map 1 — page "cascade"
"mapControls": {
  "basemap": { "initial": "vt-gray", "recommendedExtras": ["usgs-imagery", "opentopomap"],
               "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } }
}
// map 2 — page "sourcing"
"mapControls": {
  "scale": { "units": "imperial" },
  "basemap": { "initial": "vt-gray", "recommendedExtras": ["usgs-imagery", "opentopomap"],
               "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-15), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app dir>`; `check-drift.mjs <app dir>` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside each map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. *Home* frames the terminal-set extent (map 1, §4.2) / the ring (map 2) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `usgs-imagery` — see whether a flagged point sits on a visible pit or plant (public domain, commercial-safe); `opentopomap` — terrain and haul context for the page-2 ring |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — two dot styles and a faint polygon layer need a quiet ground. **Confirmed by screenshot at IN.21** against `osm` / `osm-dark`: on `osm` the solid red dots compete with red roads and labels and the hollow green rings vanish into parks and forest; on `vt-gray` both read cleanly. The authored basemap wins on mount (`initial: "vt-gray"` is the light half of the pair, so the build passes
`initialBasemap: null` to the controls and lets the theme pick the half — a pinned initial is passed only when
it is *outside* the pair; it renders `vt-gray`, checked in the browser); light ↔ dark swaps the pair on both maps; an explicit pick outranks the theme; the swap never enters the URL or saved state |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None on either map.** No measure (measuring between operator-reported points would imply a precision the publisher disclaims; every distance the reader needs is printed with its method), no draw (no permit boundary exists to draw — T5; the hand-placed job point is an app step, not a sketch), no search (you do not geocode a register; the SB 1 lookup is a field query against the project register), no locate, no print (the sheets are the print products) |
| Scale bar | Map 1 **off** — no distance is read on the statewide cascade. Map 2 **on, imperial**, bottom-left — the radius is miles and the reader checks the ring against it |
| Interaction mode | Stays `identify`. "Place by hand" is an app step (one click sets the job point, then the mode ends by itself) |
| Drawer | Resizable (260–520 px), arrow-key operable; the side panels are separate resizable panels |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: close the *Your file* panel → leave "place by hand" → close an open accordion → clear the flashed operations → release the selected row → release the agency bar. Esc **never** changes the rung, the filters, the job or the radius |
| Layers (map 1) | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`: mines — off the List as flagged · mines — on the List as flagged · mines — removed by the active rung · SMARA lead agencies (lazy) · aggregate Production-Consumption regions (lazy). Two **cited absences**: *"Permit boundaries — the register publishes points only"* and *"Inspections, fees, orders to comply — Division of Mine Reclamation folder is token-gated (499)"*. `topLayers: ["mines-hit", "flash-ring"]` |
| Layers (map 2) | job point · ring · mines in the ring (on / off) · mines outside the ring (ghost) · SMARA lead agencies (lazy). Cited absence: *"Truck access / haul time — no truck-profile routing engine bound"* |
| Lazy context | Lead agencies and P-C regions load on first enable, **generalised server-side** (`maxAllowableOffset=0.005`, `geometryPrecision=5`: 20.41 MB → 317 KB and 31.43 MB → 83 KB, §4.4); a failure turns the toggle back off with a plain message, never a blank map |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false`; `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)`; a style swap re-adds the operation layers **to the map it was given** from `onRestyle(map)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance` on **both** maps: map 1 `{ tools: {}, expect: { minLayers: 5 } }`, map 2 `{ tools: {}, expect: { minLayers: 4, scale: { units: "imperial" } } }` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 22)

The build is the house vanilla pattern: an app-local bus with the manifest's trigger and action names, so
the wiring ports to `<StrataApp>` `connections` unchanged.

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `cascade` | `filterChange` | `map` | `filter` | `{ layerId: "mines" }` (cumulative SQL) | Survivors solid, removed rows ghost | dispatcher ships |
| 2 | `cascade` | `filterChange` | `ledger` | `filter` | | Ledger narrows to the survivors | dispatcher ships |
| 3 | `cascade` | `filterChange` | `agencies` | `filter` | | Agency bars recompute | dispatcher ships |
| 4 | `cascade` | `filterChange` | KPI strip | `showStatistics` | | Five KPIs + the share recompute; rule chip changes | dispatcher ships |
| 5 | `cascade` | `filterChange` | — | `setUrlParam` | `{ param: "rung" }` | `?rung=4` round-trips | dispatcher ships |
| 6 | `cascade` | `filterChange` | status line | `message` | `{ level: "info" }` | The applied SQL echoes under the rail | dispatcher ships |
| 7 | `cascade` (AB 982 line) | `rowSelect` | `ledger` | `filter` | `{ statuses: "unnamed" }` | Lists the idle-reserve rows (0 today → the designed empty state) | app-local |
| 8 | `agencies` | `categorySelect` | `map` | `filter` + `flash` | `{ layerId: "mines", field: "LAS_Name" }` | That agency's operations only, pulsing once | dispatcher ships |
| 9 | `agencies` | `categorySelect` | `ledger` | `filter` | | Ledger follows | dispatcher ships |
| 10 | `flt` (lead agency · commodity · status) | `filterChange` | `map`, `ledger`, `agencies`, `cascade` | `filter` | stacks with the rung | Chips appear; rung counts recompute inside the filter | dispatcher ships |
| 11 | `flt` | `filterChange` | — | `setUrlParam` | `{ param: "f" }` | Filters deep-link | dispatcher ships |
| 12 | `ledger` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "mines" }` | Map pans to the operation, it pulses, its popup opens; second click releases | dispatcher ships |
| 13 | `map` | `featureSelect` | popup | show `popupInfo` | | Popup (fields of §2.7); a map click never moves the map | identify → popup |
| 14 | popup ("Check sourcing from here →") | `buttonClick` | page `sourcing` | `navigate` + set job | `{ job: "hand", lon, lat }` | Page 2 opens with this operation's point as a hand-placed job | app-local |
| 15 | legend chip (off / on / removed) | `categorySelect` | `map` | `showHide` | | Isolates a class; second click restores | app-local |
| 16 | KPI "lead agencies" | `buttonClick` | `agencies` | scroll + focus | | The bar chart takes focus | app-local |
| 17 | *Your file* loader | `recordsChange` | `ledger`, `map` | `filter` | `{ ids: Mine_ID[] }` | "Your file only" toggle; diff table (on / off as flagged, removing rung, not in register) | app-local, file never leaves the browser |
| 18 | `job` picker | `filterChange` | `map2`, `within`, headline | recompute | `{ job, radiusMi }` | Ring draws; table and K-of-N headline recompute | app-local |
| 19 | `radius` | `filterChange` | `map2`, `within`, headline | recompute | `{ radiusMi }` | Ring resizes; counts change | app-local |
| 20 | `within` | `rowSelect` | `map2` | `zoomTo` + `flash` | `{ layerId: "mines" }` | Map 2 pans to the operation; the operation panel fills | dispatcher ships |
| 21 | `map2` | `featureSelect` | `dossier` | `viewInTable` | | Operation panel fills (fields + six-condition horizon) | dispatcher ships |
| 22 | job / radius | change | — | `setUrlParam` | `{ keys: ["job", "r"] }` | `?page=sourcing&job=sb1:39798&r=50` round-trips; a hand-placed job writes `job=pt:<lon>,<lat>` (5 decimals) | dispatcher ships |

**The flash (rows 8, 12, 20).** The flashed operations get an amber ring on top (`flash-ring`, in `topLayers`)
that **pulses once** — radius 26 → 11 px and opacity 0.15 → 1 over 900 ms, ease-out — and then holds as a
static ring until Esc clears it (or the next flash replaces it). Under `prefers-reduced-motion: reduce` there
is no pulse, only the static ring.

**Keyboard.** `1`–`4` select a rung (again = release) · `P` switches page · `[` `]` radius down / up on page 2
· `Enter` on a ledger or table row = rows 12 / 20 · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per
press (§2.5).

### 2.7 The rule config, the panels and the designed states

**`rules.json`** (the rule-as-config rule — shown as chips and carried into every export):

```json
{
  "rule_set": "prc-2717b-v2020",
  "statute": "PRC §2717(b); PCC §10295.5; PCC §20676",
  "effective": "2020-01-01",
  "source": "https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=PRC&sectionNum=2717",
  "statuses": ["ACTIVE", "IDLE", "NEWLY PERMITTED"],
  "unnamed_statuses": [{ "value": "IDLE RESERVE", "statute": "AB 982 (Stats. 2026, ch. 873)",
                         "note": "added as a reportable status; PRC §2717(b) does not name it — the Division decides" }],
  "known_non_reporting": ["RECLAIMED", "CLOSED NO INTENT TO RESUME",
    "CLOSED - RECLAMATION CERTIFIED COMPLETE BY LEAD AGENCY", "CLOSED - NEVER OPERATED", "ABANDONED",
    "CLOSED - ADMINISTRATIVELY", "NEVER OPERATED"],
  "list_flag": { "field": "ABLIST", "on": "ON", "off": "OFF", "trim": true },
  "report_cycle": 2025,
  "report_cycle_note": "the latest annual-report year posted in bulk on the register (2025 = 995 rows on 2026-11-15)",
  "aggregate": ["Sand and Gravel", "Rock", "Decomposed Granite", "Stone", "Decorative Rock", "Fill Dirt"],
  "steps": [
    { "id": "register", "label": "The register", "cite": "—", "where": "1=1" },
    { "id": "status", "label": "Reporting newly permitted, active or idle", "cite": "PRC §2717(b)",
      "where": "MineStatus IN ('ACTIVE','IDLE','NEWLY PERMITTED')" },
    { "id": "off", "label": "Off the List as flagged — barred from selling to a public agency",
      "cite": "PCC §10295.5 · §20676", "where": "… AND ABLIST LIKE 'OFF%'" },
    { "id": "filed", "label": "Filed a current annual report — and still off", "cite": "PRC §2717(b)(4) · §2207",
      "where": "… AND ReportYear >= 2025" }
  ],
  "haul": { "radii_mi": [25, 50, 100], "default_mi": 50, "method": "straight-line", "formula": "haversine",
            "earth_radius_mi": 3958.7613, "engine": null, "note": "not truck access, not haul distance or time" },
  "demo_job": { "source": "Caltrans SB 1 project register", "objectid": 39798 },
  "banned_words": ["compliant", "non-compliant", "eligible", "eligibility", "entitled", "approved", "permitted",
                   "safe", "optimal", "violation", "violating", "certified"],
  "banned_exempt": ["Newly permitted", "NEWLY PERMITTED", "CLOSED - RECLAMATION CERTIFIED COMPLETE BY LEAD AGENCY",
                    "statute text in the horizon and statute panels"],
  "penalty": { "statute": "PRC §2774.1(c)", "value": "up to $5,000 per day", "effective": "2019-01-01" }
}
```

The `…` in a step's `where` is the previous rung's SQL; the build expands it, and **no rung value (status,
year, radius) appears as a literal outside `rules.json`** (asserted by grep, §6).

**Evidence horizon** (page 1 right panel; per row on page 2) — seven rows, columns *condition · what the
statute requires · what the public record shows · readable?*:

| | Requirement (PRC §2717(b)) | Public record | Readable |
|---|---|---|---|
| (1) | Reclamation plan approved | No reliable field — `RP_Number` measures extract completeness (21.8 % of active on-List rows vs 17.1 % of active off-List rows carry one, §4.5) | no |
| (2) | Financial assurance ≥ the current approved estimate (§2736) | `FaceAmount` is an amount on file, not evidence that it meets the estimate | no |
| (3) | FACE submitted per the lead agency's inspection notice (§2774(b)) | Division of Mine Reclamation folder: *499 Token Required* | no |
| (4) | Annual report submitted (§2207) | `ReportYear` | **yes** |
| (5) | Fees, past-due fees, penalties and interest paid | *499 Token Required* | no |
| (6) | Not out of compliance with an order to comply | *499 Token Required* | no |
| (c) | An appeal pending ≤ 180 days keeps an operation on the List despite (1)–(2) | not published | no |

Footer of the panel: *"1 of 6 readable. The List is not a pure conjunction of these — the app renders the
published flag, never a recomputed one."* **Control tests** (accordion): *"9 operations sit on the List as
flagged with a report older than the current cycle — the flag is not a report-currency check"* and the
`RP_Number` comparison above. **The statute** (accordion): §2717(b)(1)–(6) and (c), PCC §10295.5(a)–(d),
§20676, §2774.1(c), verbatim, with retrieval date.

**KPI strip** (each with the rule chip; each clickable — selects the population it counts):
*Off the List as flagged* (rung count) · *Financial assurance on file* (sum `FaceAmount`) · *Disturbed acres*
(sum `Acres_Dist`) · *Lead agencies* (distinct) · *Aggregate commodity* ("89 of 140 · 7 declare none") ·
*Share of the status set off the List* (161 / 875 = 18.4 %, fixed to rung ③ — labelled so). Off rung ④ the
first label reads *"Operations at this rung"*.

**Horizon line** (under the KPI strip, always): *"What the record can't show: whether the reclamation plan is
approved, the assurance is adequate, inspections are answered, fees are paid or an order to comply is
outstanding — five of the six conditions, and any appeal. The List of record is published in the California
Regulatory Notice Register."* Under the sourcing headline: the same plus *"distance is straight-line between
operator-reported points, not truck access or haul time; List status is legal standing to sell, not material
quality."*

**Popup** (genuine ESRI `popupInfo` shape): Mine name · Mine ID · Operator · Status · List flag (*on / off the
List as flagged on <fetch date>*, trimmed) · Report year · Financial assurance on file · Disturbed acres ·
Lead agency · Primary commodity · *"1 of 6 conditions readable — see the evidence horizon"* · *Check
sourcing from here →*. **Never `OBJECTID`**; values escaped.

**Agency bars.** Top 12 by count at the active rung, then a *"+N more"* row that expands the full list
(never a silent cut). At rung ④: San Bernardino 16 · Kern 12 · State Mining and Geology Board 10 · Inyo 8 ·
Plumas 7 · Siskiyou 7 · Humboldt 7 · Butte 7 …

**Ledger.** All survivors, windowed rendering (every row reachable by scroll and keyboard), sortable by any
column; columns *Mine ID · Mine name · Operator · Status · List flag · Report year · Assurance · Acres · Lead
agency · Commodity*. The CSV holds every row.

**Sourcing table.** Every operation in the status set inside the ring (aggregate first-class, others below a
divider "other commodities"), sorted on the List as flagged first, then distance; columns *Mine ID · Mine
name · Operator · List flag · Commodity · mi straight-line · Report year · Lead agency*.

**Designed states** (each reachable through the real UI — rung clicks, filters, the file loader, the job
picker, a blocked host; the only URL flag is `?offline=1`):

| State | What shows |
|---|---|
| Register fetch failed | Last good copy (`data/lastgood-mol.json`) with *"register: last good copy, fetched <time>"* in `--warn` in the header and on every export; all counts computed from it; never a blank map |
| A rung or filter leaves 0 rows | *"No operation survives this rung inside the current filters"* in the ledger, agency bars and KPI strip; chips stay clearable |
| AB 982 idle-reserve line clicked at 0 | *"No operation reports idle reserve on the register fetched <time>. When one does, it is counted here — not inside the §2717(b) status set."* |
| Unrecognised status value appears | Rung ② adds *"unrecognised status: N"*, listable; the count is never dropped |
| Report cycle rolling over | When rows with `ReportYear` > `report_cycle` exceed 25 % of the status set, the cycle chip turns `--warn`: *"2026 reports are posting (N) — the cycle in rules.json may be due a change"* (today 2 → no warning) |
| *Your file* loaded | Badge *"your file — stays on this machine"*; diff table: on as flagged · off as flagged + removing rung · in the register but outside the status set · **not in the register** (listed, never dropped); rejected rows (no `Mine_ID`) listed with the reason |
| Lead agencies / P-C regions fetch failed | Toggle turns back off: *"Lead agencies could not be loaded (<reason>) — the map is unchanged."* |
| SB 1 lookup: no match / service down | *"No SB 1 project matches '<text>'"* / *"SB 1 register unreachable — place the job by hand"*; the hand placement always works |
| Job ring with 0 operations | *"No operation in the status set within <r> mi straight-line"* — a result, not an error |
| Job outside California | Accepted (border jobs are real); the ring counts California register rows only and says so |
| Printing in dark mode | The sheets always print light |

**The glossary and Find a mine (v1 features, restored at IN.21).** Sixteen terms live in `rules.json`
`glossary` (config — one place): AB 3098 List · SMARA · DMR · PCC §20676 · SMGB · ABLIST · lead agency ·
financial assurance · FACE · annual report · disturbed acres · RP_Number · aggregate · Newly permitted · Idle
· Production-Consumption region. Each is an ⓘ button beside the words it explains — rung labels, KPI labels,
ledger / table headers, horizon rows, the P-C legend title, the footer and (page 2) the PCC §20676
certification sentence — opening one shared popover (click / Enter; again, a click elsewhere or Esc closes it,
Esc right after the controls' own step). The button adds no text to its sentence (the glyph is CSS), so every
sentence the suites compare stays exact. Every definition passes the banned-word guard and cites the section
it paraphrases (§1.3). **Find a mine** searches the whole register in memory by Mine ID, mine name or
operator (no request, no geocoding): a hit that survives the active rung behaves as a ledger-row click; a hit
removed by a rung says which rung removed it and flashes its ghost — the rung never changes.

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Map + standard controls | Yes ×2 | §2.5 — two maps, two clusters |
| Layer list, legend, basemap gallery | Yes | through each cluster; the legend chips isolate a class (row 15) |
| Identify → popup (`popupInfo`) | Yes | mines on both maps; lead agencies and P-C regions |
| Data-action bus / connections | Yes | 22 rows (§2.6) |
| Filter / `definitionExpression` | Yes | each rung is a `where`; the client predicate is its twin |
| Charts | Yes | agency bars (`categorySelect`) |
| Attribute table | Yes | ledger + sourcing table, windowed, sortable, CSV |
| KPI / gauge | Yes | five KPIs + the share (§2.7) |
| Time slider / date filter | No | `ReportYear` is a filing year (`SmallInteger`), not an event date — animating it would show operations "appearing" as paperwork lands |
| Drawing / sketch | No | no permit boundary exists (T5); the job point is an app step |
| Measure | No | distances between operator-reported points are printed with their method; a ruler would imply survey precision |
| Search / geocoder | No | you do not geocode a register; the SB 1 lookup is a field query (`ProjectTitle` / `ProjectID LIKE`) against a public register, sent nowhere else |
| Routing / isochrones | No | no keyless truck-profile engine; the ring is labelled straight-line |
| Weighted overlay, hexbin, hotspot | No | the weights are in statute; 140 points statewide make density noise |
| Export | Yes | two sheets, PDF + CSV each (§5.7) |
| Local state | Yes | rung, filters, page, job, radius in the URL; first-visit note and theme in `localStorage` (try/catch), labelled "local — not shared" |
| Customer file (`FileDataSource`-shaped) | Yes, optional | own operations / approved suppliers diff, parsed in the browser only |
| Optional write-back | **No** | ruled out for this app: nothing here should write to a compliance register |
| Editing | No | read-only; not a system of record |
| "Ask the map" AI | No | off in this release |
| i18n / bilingual | **Deliberately not used** | English-only product decision |

### 2.9 New-widget blocks — each ships with its fallback

| Block | What it is | Fallback if it cannot be built as specified |
|---|---|---|
| `rule-cascade` | The rail: ordered rungs from `rules.json`, each showing label, rule chip, survivors, removed, the cumulative SQL (folded), the AB 982 line under rung ②; a rung is a toggle; emits `filterChange` `{ layerId, where }` with the cumulative SQL | A bar chart with one bar per rung (descending) beside a text block per rung carrying the citation and SQL, plus the header filter preloaded with the four expressions — same four numbers, same wiring, none of the subtractive framing |
| `evidence-horizon` | A static table from `rules.json` with the readable row highlighted and the control-test and statute accordions under it | A plain table with the same seven rows |

---

## 3. Data sources

All keyless, all CORS-open to the app's origin (§4). Everything EPSG:4326 on the wire (`outSR=4326`).

| # | Layer | Role | Authority | Endpoint | Fields used | OID (read, §4) | Vintage / cadence | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|---|
| D1 | **Mine register with the List flag** | the population of every rung, both pages | CA Dept. of Conservation, Division of Mine Reclamation (Mines Online) | `https://gis.conservation.ca.gov/server/rest/services/MOL/MOLMines/FeatureServer/0` | `Mine_ID, MineName, Operator, MineStatus, ABLIST, ReportYear, ReportType, FaceAmount, Acres_Dist, LAS_Name, LAS_CODE, PriProduct, RP_Number` | `OBJECTID` (layer JSON and ids agree) | no edit date in the service → **fetch time** + `ReportYear` cycle; annual reports post through the year; the List of record is quarterly | last good copy (§2.7) | T1, T2, T5, T6 |
| D2 | SMARA lead agencies | context: "whose inspection is this?" | DOC | `…/MOL/MOLLeadAgency/MapServer/0` | `LEADAGENCY, NAME_PCASE, PLACENAME` | **none in the layer JSON**; ids report `OBJECTID` → bind read-only, no OID-keyed selection | fetch time | toggle off + message | T3, T4 |
| D3 | Aggregate Production-Consumption regions | context: "is this my market?" | California Geological Survey, Mineral Resources Program | `https://gis.conservation.ca.gov/server/rest/services/CGS/IW_MineralResourcesProgram/FeatureServer/4` | `pc_region, report, year` | `OBJECTID` | report years 1983–2014 per region; fetch time | toggle off + message | T4 |
| D4 | Caltrans SB 1 project register | page-2 job points | Caltrans (Building California) | `https://services3.arcgis.com/qwAQKD2ytu16ead4/arcgis/rest/services/Infrastructure_Project_Point_Prod/FeatureServer/2` | `OBJECTID, ProjectID, ProjectTitle, ProjectStatus, TotalCost, CountyName, CityName, DateUpdated, Category` | `OBJECTID` | edited 2026-11-10; publisher: "for informational purposes only … not authoritative" (shown) | "no match" / "unreachable — place by hand" | T7, T8 |
| — | **Do not bind:** the register without the flag | — | DOC | `…/MOL/MOLMinesNoAB/FeatureServer/0` | 33 fields, **no `ABLIST`** | — | — | — | T2 |
| — | **Gated:** inspections, fees, orders to comply | the evidence horizon's proof | DOC | `…/DMR` | — | — | `499 Token Required` | named, never substituted | — |
| — | **Unreachable:** the regulator's viewer and the List page | named as the record | DOC / State Mining and Geology Board | `maps.conservation.ca.gov/mol/` · `www.conservation.ca.gov/smgb/…/AB-3098-List.aspx` | — | — | 403 / connect timeout from scripts on 2026-11-12 and 2026-11-15 | the footer names the Regulatory Notice Register as the record | T10 |

The demo region is **California, statewide** (page 1) and the **I-10 Contract 2A job in Fontana / Ontario,
San Bernardino County** (page 2). No other state: the purchasing bar is Californian, and a second region would
need its own statute, not just its own data.

---

## 4. Verify — commands and literal responses

Probed 2026-11-15 12:40–12:43 UTC, Node 20 `fetch`, headers `Origin: http://localhost:8142`,
`User-Agent: strata-in18-probe/1.0`. Responses are pasted as printed.

```bash
B=https://gis.conservation.ca.gov/server/rest/services
M=$B/MOL/MOLMines/FeatureServer/0
E="MineStatus IN ('ACTIVE','IDLE','NEWLY PERMITTED')"
AGG="PriProduct IN ('Sand and Gravel','Rock','Decomposed Granite','Stone','Decorative Rock','Fill Dirt')"
```

### 4.1 The register — layer, OID, page size, CORS

```
GET $M?f=json
MOLMines/0 layer JSON 200 1067ms ACAO http://localhost:8142 | name MOL.DOC.allminesWGS84 | oidField OBJECTID | maxRecordCount 2500 | fields 34 | sr 3857
GET $M/query?where=1=1&returnIdsOnly=true&f=json
returnIdsOnly objectIdFieldName OBJECTID ids 1977
GET $M/query?where=1=1&outFields=*&outSR=4326&f=json
full register one request 200 1128ms 1.67 MB features 1977 exceededTransferLimit false
# fields (12:48 UTC)
D1 MOLMines/0 fields: Latitude:Double Longitude:Double Acres_Dist:Double Mech_Total:Double FaceAmount:Double OBJECTID:OID Mine_ID:String(10) MineName:String(100) ABLIST:String(6) Address:String(100) LAS_CODE:String(6) LAS_Name:String(50) ReportYear:SmallInteger ReportType:String(2) MineStatus:String(60) Rec_Status:String(50) Operator:String(100) Opt_Street:String(100) Opt_City:String(50) Opt_State:String(2) Opt_Zip:String(10) OptCountry:String(20) Owner:String(100) Owr_Street:String(100) Owr_City:String(50) Owr_State:String(2) Owr_Zip:String(10) OwrCountry:String(20) RP_Number:String(40) PriProduct:String(50) Other_Prod:String(200) Opt_Type:String(200) Permit_Num:String(200) PermitAcre:String(200)
```

### 4.2 The cascade (each rung's cumulative `where`, `returnCountOnly=true`)

```
① 1=1                                            -> 1977
② E                                              -> 875
   active only                                   -> 749
③ E AND off                                      -> 161
④ E AND off AND ReportYear>=2025                 -> 140
   … ReportYear>=2026                            -> 1
E AND on                                         -> 714
terminal stats [{"assurance":14238018.02,"acres":3538.61,"n":140}]
terminal distinct LAS_Name 44
terminal by LAS_Name top 8 County of San Bernardino 16 · County of Kern 12 · State Mining & Geology Board 10 · County of Inyo 8 · County of Plumas 7 · County of Siskiyou 7 · County of Humboldt 7 · County of Butte 7
terminal AND aggregate                           -> 89
terminal AND PriProduct IS NULL                  -> 7
terminal extent 4326 -124.16196, 32.77639, -114.63140, 41.88334
```

Rung ② is the statute's three statuses, not "active" alone (749 would drop 126 operations). The terminal
extent is map 1's *home*.

### 4.3 The padding trap and the status set (T1, AB 982)

```
ABLIST LIKE ON%                                  -> 716
ABLIST LIKE OFF%                                 -> 1261
ABLIST='OFF'                                     -> 1261
ABLIST='OFF   '                                  -> 1261
raw padded rows [{"ABLIST":"OFF   ","ReportType":"2 "},{"ABLIST":"OFF   ","ReportType":"2 "}]
JS strict ABLIST==='OFF' rows: 0 | trimmed: 1261
MineStatus group ACTIVE 749 · RECLAIMED 732 · CLOSED NO INTENT TO RESUME 158 · CLOSED - RECLAMATION CERTIFIED COMPLETE BY LEAD AGENCY 117 · IDLE 100 · CLOSED - NEVER OPERATED 48 · ABANDONED 31 · NEWLY PERMITTED 26 · CLOSED - ADMINISTRATIVELY 15 · NEVER OPERATED 1
MineStatus LIKE '%RESERVE%'  -> 0
ReportYear>=2024 group 2026=2 · 2025=995 · 2024=17
```

SQL ignores the padding; JavaScript does not. Ten status values, none "idle reserve" — the AB 982 line reads 0.

### 4.4 The decoy, the lead agencies, the regions, the gates

```
MOLMinesNoAB fields 33 has ABLIST false count 1977
MOLLeadAgency 200 ACAO http://localhost:8142 geom esriGeometryPolygon objectIdField (absent) fields Shape_Leng,Shape.area,Shape.len,OBJECTID,NAME_PCASE,NUM,PLACENAME,LEADAGENCY,Shape
MOLLeadAgency returnIdsOnly OBJECTID 140
MOLLeadAgency raw geometry 20.41 MB
MOLLeadAgency offset 0.005 317 KB features 140
CGS P-C regions count 42 ACAO http://localhost:8142
D3 P-C regions/4 fields: OBJECTID:OID id:String(25) report:String(255) part:String(10) title:String(255) author:String(255) pc_region:String(50) year:String(4) location:String(255) county:String(100) type:String(30) updated:String(3) updated_report:String(50) rel_reports:String(255) link:String(255) comments:String(255) displayrank:Integer Shape__Area:Double Shape__Length:Double
P-C regions raw 31.43 MB
P-C regions offset 0.005 83 KB features 42
DMR 200 224ms {"error":{"code":499,"message":"Token Required","details":[]}}
MOL viewer 403 1917ms
SMGB AB 3098 List page ERR 10511ms UND_ERR_CONNECT_TIMEOUT
```

The List page also timed out from scripts on 2026-11-12 (three attempts, 07:55–08:25 UTC, the whole host);
2026-11-15 is the second day. The recipe names the Regulatory Notice Register as the record and never links a
page the build cannot reach.

### 4.5 The control tests

```
control: on-list AND (ReportYear<2025 OR NULL)   -> 9
control: on-list AND ReportYear<2025             -> 9
control: … AND MineStatus in the status set      -> 7   (2 more are CLOSED - RECLAMATION CERTIFIED … / RECLAIMED)
ACTIVE on                    -> 632
ACTIVE on with RP            -> 138
ACTIVE off                   -> 117
ACTIVE off with RP           -> 20
```

Nine operations are on the List as flagged with a report older than the cycle (seven inside the status set —
the app prints "9 … (7 of them in the status set)") → the flag is not a report-currency check. `RP_Number` is carried by 138 / 632 = 21.8 % of active on-List rows and 20 / 117 =
17.1 % of active off-List rows → it measures extract completeness, not plan approval; rejected as a rung.

### 4.6 Page 2 — the demo job and the ring (server and client agree)

```
SB1 layer esriGeometryMultipoint oid OBJECTID max 2000 lastEdit 2026-11-10T23:17:32.732Z
SB1 count 32020
D4 SB1/2 fields: OBJECTID:OID BCAProjectID:String(255) ProjectID:String(255) ProjectTitle:String(255) ProjectDescription:String(4000) ProjectStatus:String(255) ProgramCode:String(255) Program:String(255) SB1Funds:Integer IIJAFunds:Integer TotalCost:Double TotalCostText:String(255) DateUpdated:String(10) IsSB1:String(255) IsIIJA:String(255) IsOnSHS:String(255) Category:String(255) FiscalYear:String(255) EstStartDate:Date EstEndDate:Date AssemblyDistrict:String(350) SenateDistrict:String(255) CongressionalDistrict:String(255) CountyName:String(4000) CityName:String(4000) CT_District:String(255) Agency:String(255) AgencyID:String(255) ProjectType:String(254) MapSymbol:String(254) FundingType:String(254) ReleventLink:String(254) StoryTitle:String(254) MediaLink:String(254) MediaAltText:String(254) Spotlight:String(1000) MultipleFundingSources:String(255) created_user:String(255) created_date:Date last_edited_user:String(255) last_edited_date:Date GlobalID:GlobalID
D4 ProjectTitle LIKE '%Contract 2A%' -> [{"OBJECTID":39798,"ProjectID":"0824000092","ProjectTitle":"Interstate 10 Corridor Freight and Managed Lane Project: I-15 to Sierra Avenue, Contract 2A"},{"OBJECTID":40425,"ProjectID":"0824000092","ProjectTitle":"Interstate 10 Corridor Freight and Managed Lane Project: I-15 to Sierra Avenue, Contract 2A"},{"OBJECTID":44847,"ProjectID":"0824000092","ProjectTitle":"Interstate 10 Corridor Freight and Managed Lane Project: I-15 to Sierra Avenue, Contract 2A"}]
SB1 39798 200 ACAO * {"OBJECTID":39798,"ProjectTitle":"Interstate 10 Corridor Freight and Managed Lane Project: I-15 to Sierra Avenue, Contract 2A","ProjectStatus":"In Progress","TotalCost":427708000,"CountyName":"San Bernardino","CityName":"Fontana, Ontario","DateUpdated":"2026-08-27","Category":"Transportation"} vertices 1 first [-117.486542312591,34.065993998226]
SB1 In Progress AND Category='Highway' 0
# server: $M/query geometry=<first vertex> distance=50 units=esriSRUnit_StatuteMile returnCountOnly=true
ring 50 mi E                          -> 75
ring 50 mi E AND on                   -> 68
ring 50 mi E AND off                  -> 7
ring 50 mi E AND aggregate            -> 58
ring 50 mi E AND aggregate AND on     -> 53
ring 50 mi E AND aggregate AND off    -> 5
ring 50 mi terminal                   -> 7
ring 25 mi E AND aggregate AND on / E AND aggregate 20 / 23
ring 100 mi E AND aggregate AND on / E AND aggregate 117 / 133
# client: haversine from the first vertex over the one-request register (trimmed fields)
haversine 25 mi: status set 25 (on 22) · aggregate 23 (on 20, off 3) · rows within ±0.5 mi of the edge 2
haversine 50 mi: status set 75 (on 68) · aggregate 58 (on 53, off 5) · rows within ±0.5 mi of the edge 2
haversine 100 mi: status set 178 (on 153) · aggregate 133 (on 117, off 16) · rows within ±0.5 mi of the edge 2
nearest on-List aggregate op mi: 6.5, 8.0, 8.5
```

**The page-2 aha:** *"53 of 58 aggregate operations in the status set within the 50-mi straight-line screen
of the I-10 Contract 2A job are on the List as flagged; 5 are off it."* The category value is
`Transportation` (a guessed `Highway` returns 0, T7). The title lookup returns the project **three times**
(OBJECTID 39798, 40425, 44847 — one `ProjectID` 0824000092, T13).

### 4.7 Theme contrast (measured, §2.4)

```
fg       #1d2429 panel 15.71 bg 14.30 | #e9edf1 panel 14.02 bg 15.36
muted    #56606b panel 6.40 bg 5.83 | #a3adb8 panel 7.25 bg 7.94
accent   #3d5a6c panel 7.30 bg 6.64 | #8fb3c7 panel 7.41 bg 8.12
on       #2e6f40 panel 6.06 bg 5.52 | #6fc286 panel 7.65 bg 8.38
barred   #b3261e panel 6.54 bg 5.95 | #ef8a80 panel 6.77 bg 7.41
removed  #5f6b73 panel 5.47 bg 4.98 | #9aa8b0 panel 6.75 bg 7.40
horizon  #6a4e1f panel 7.71 bg 7.02 | #d8bf8a panel 9.22 bg 10.10
draft    #7a2e6b panel 8.64 bg 7.87 | #e59ad5 panel 7.79 bg 8.53
warn     #8a5a00 panel 5.93 bg 5.40 | #f2b84b panel 9.21 bg 10.10
footer fg light 12.77 dark 13.09
worst 4.98
ink on vs #f0f0f0 5.32 | vs #2b2b2b 6.56
ink barred vs #f0f0f0 5.74 | vs #2b2b2b 5.81
ink removed vs #f0f0f0 4.80 | vs #2b2b2b 5.80
barred vs on luminance (light) 1.08 (dark) 1.13
```

### 4.8 Traps (numbered; §5 and §6 refer to them)

| # | Trap | What to do |
|---|---|---|
| T1 | `ABLIST` (`CHAR(6)`, `'OFF   '`), `ReportType` (`'2 '`) and `LAS_CODE` are **space-padded**. SQL ignores it; a JavaScript `=== 'OFF'` is false on every row, so the off set reads empty | `trim()` before every client comparison; the offline suite asserts a non-empty off set and a strict-equality guard |
| T2 | A second service carries the **same 1,977 rows without `ABLIST`** | Bind only `MOLMines`; the live suite asserts `ABLIST` is in the bound layer's fields |
| T3 | The lead-agency MapServer has **no `objectIdField`** in its layer JSON (ids still report `OBJECTID`) | Bind read-only; no OID-keyed selection or highlight; popups by click position only |
| T4 | Context polygons are **20.41 MB and 31.43 MB** raw | `maxAllowableOffset=0.005&geometryPrecision=5` (317 KB, 83 KB); lazy on first enable; asserted |
| T5 | The register publishes **points**; `PermitAcre` is a `String`. There is no permit boundary anywhere | Never buffer a point by a parsed acreage; no polygon per operation; the cited absence says so |
| T6 | `PriProduct` is null on 7 of the 140 | "Aggregate" is a floor: *"89 of 140 … 7 declare none"* |
| T7 | SB 1 `Category` values are not what they look like (`Transportation`, not `Highway`); the layer is index **2** (index 0 does not exist) | Read values before filtering; never filter the job lookup by category |
| T8 | SB 1 geometry is **`esriGeometryMultipoint`** | The job point is the first vertex; say so in the job panel |
| T13 | The SB 1 register repeats one project as several records (same `ProjectID`, different `OBJECTID` — 3 for the demo job) | The lookup groups matches by `ProjectID` and shows *"N records"*; the job key stays the chosen `OBJECTID` (`job=sb1:39798`); records whose first vertices differ are listed separately with their place |
| T9 | The banned-word guard collides with statute text: the status value *"Newly permitted"*, the status *"CLOSED - RECLAMATION CERTIFIED COMPLETE BY LEAD AGENCY"* and §2717(b)(1) *"approved"* | The guard runs on result strings, labels and exports with the explicit `banned_exempt` list; the statute and horizon panels are exempt by element, not by word |
| T10 | The regulator's viewer (403) and the List page (connect timeout, whole host) refuse scripted clients | Never link them as live sources; name the Regulatory Notice Register as the record |
| T11 | The register has **no edit date** in its service metadata | Vintage = the fetch time + the report cycle; never invent a "data as of" |
| T12 | `ReportYear` 2026 rows have begun posting (2) | The cycle is config; the rollover warning of §2.7 tells the maintainer when to move it |

---

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8142**
(browser suite CDP port 9142). The old app on the range's fourth port (8143) is used only for the
side-by-side comparison at the browser part.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Title | "Mining & Concession Compliance — the rule cascade" |
| Status set | PRC §2717(b) v2020: newly permitted, active, idle (875) — active-only (749) offered as a labelled comparison in the statute panel, never as the rung |
| Report cycle | 2025 |
| Commodity focus | all commodities, aggregate flagged (header filter empty) |
| Lead agency | statewide |
| Page 2 | on; demo job SB 1 OBJECTID 39798; radius 50 mi (25 · 50 · 100) |
| Context layers | lead agencies + P-C regions in the Layers drawer, off until enabled |
| Your file | offered, not loaded |
| Theme | light; pair `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`; vendor `@strata/map-controls` with
`node packages/map-controls/scripts/vendor.mjs <path-to>/app` (the script takes the **app directory** and
writes `app/map-controls/`); prove it with `check-drift.mjs <path-to>/app`. MapLibre GL JS **4.7.1** from a
pinned CDN build (unpkg). No Turf (the haversine is ten lines and is cross-checked against the server's
`distance` query in the live suite). No PDF library — the sheets are written by a small dependency-free
PDF writer (text + one embedded JPEG of the map snapshot).

### 5.2 Last-good snapshot (`tools/snapshot.mjs`, run at build and whenever the cycle moves)

1. Read D1 once (`where=1=1&outFields=<the §3 fields>&outSR=4326`), assert `exceededTransferLimit` is
   false and the count equals `returnCountOnly`; write `data/lastgood-mol.json` with `fetched_at`.
2. Read D2 and D3 generalised (T4); write `data/lastgood-agencies.json`, `data/lastgood-pcregions.json`.
3. Read the demo job (D4 OBJECTID 39798) → `data/demo-job.json`.
4. Print the cascade counts; **fail** if `ABLIST` is missing (T2) or the trimmed off set is empty (T1).

### 5.3 Files

Everything — server, suites and tools — lives **inside `app/`**:

```
app/
  index.html        shell: header (two rows + chips), page 1 (rail | map | horizon, KPI strip, bars | ledger),
                    page 2 (job | map 2 | operation, headline, table), footer; one inline module → globalThis.__app
  styles.css        tokens (§2.4), skeleton (§2.1), phone layout
  rules.json        §2.7 rule config — the only home of statuses, cycle, radii, banned words, glossary
  cascade.mjs       pure: rules + rows → rungs (survivors, removed, SQL), KPIs, agency counts, AB 982 line,
                    unrecognised statuses; predicate generated from the same config as the SQL (§2.3)
  sourcing.mjs      pure: job point + radius + rows → ring members, K of N, nearest, sort (§2.3)
  diff.mjs          pure: the customer's Mine_ID list → on / off / removing rung / outside status set / not found
                    (also parses the customer's CSV — in the browser only)
  fetch-mol.mjs     runtime reads of D1–D4 with fetch time, error ≠ empty, last good copy on failure
  layers.mjs        LayerDescriptors for both maps + cited absences, MAP_CONTROLS_SPEC ×2 (§2.5), popupInfo
  rail.mjs          the rule-cascade block (§2.9) · horizon.mjs — evidence horizon, control tests, statute summaries
  ledger.mjs        windowed sortable table (ledger and sourcing table)
  glossary.mjs      the in-place ⓘ glossary (16 terms in rules.json `glossary`; where each is placed)
  find.mjs          Find a mine — the whole register in memory by Mine ID, name or operator; no request
  sheet.mjs · pdf.mjs   the two sheets: PDF + CSV (§5.7)
  server.mjs        static server on 8142 only (no upstream proxy)
  test-render.mjs   offline suite (imports tests-page.mjs — the shipped page on a DOM + MapLibre stub)
  test-sheet.mjs    sheet suite (both sheets' PDF + CSV, banned words, columns)
  test-cascade.mjs  live suite · drive.mjs browser suite (CDP 9142)
  tools/snapshot.mjs   §5.2 · tools/serve-v1.mjs — the archived v1 on 8143 for the side-by-side (read-only; drive.mjs B13 is skipped with a note when no archive exists — a build from this recipe alone has none)
  map-controls/     vendored 1.0.4, never edited
  data/             lastgood-mol.json · lastgood-agencies.json · lastgood-pcregions.json · demo-job.json
  shots/            screenshots + the demo PDFs
  README.md         building-apps.md §5
```

### 5.4 `cascade.mjs` and `sourcing.mjs` — the domain (pure, no DOM)

`cascade(rows, rules, filters)` → `{ rungs: [{ id, label, cite, where, survivors, removed, ids }], unnamed:
{ count, ids }, unrecognised: { values, count }, kpis, agencies }`; `predicate(step, rules)` and
`sql(step, rules)` from the same config entry. `sourcing(rows, rules, job, radiusMi)` → `{ members (sorted),
k, n, nearestOnMi, aggregateSplit }`. Every return value carries `ruleSet`, `reportCycle`, `fetchedAt`,
`source`. No function ranks or recommends an operation; the sort is *on the List first, then distance*, and
says so.

### 5.5 `layers.mjs` — the map spec

The `LayerDescriptor`s of §2.5 for both maps, each with `about`, `services`, legend HTML and `zoomTo()`;
`MAP_CONTROLS_SPEC_1` / `_2` exactly as the §2.5 blocks; mines symbol per §2.4 (solid / ring / ghost) driven
by trimmed `ABLIST` and the active rung; the popup as ESRI `popupInfo` (§2.7). No style URL in this file
other than the catalog's.

### 5.6 The rail, the horizon, the ledger and the job panel

The rail per §2.9 (four rungs, chips, counts, folded SQL, AB 982 line); a rung click publishes
`filterChange` and everything of §2.6 rows 1–6 follows. The horizon from `rules.json`. The ledger windowed
(≈ 40 rows rendered at a time, every row reachable), sort by header click. The job panel: three radio choices
(demo job · find an SB 1 project — a `ProjectTitle LIKE` / `ProjectID =` query against D4 returning ≤ 20
matches grouped by `ProjectID` (T13), `+N more` if more · place by hand), the radius buttons, the first-vertex note (T8) and the SB 1
publisher disclaimer.

### 5.7 The exports

- **Register status sheet — draft for the compliance file.** PDF: page 1 — map snapshot, the four rungs with
  counts and chips, KPI strip, horizon line; page 2 — the active rung's rows (≤ 60 per page, continuing);
  last page — the evidence horizon, control tests, rule config, Sources, Standards; the footer sentence on
  every page. CSV (UTF-8 with BOM, CRLF): `row_type, rung, Mine_ID, MineName, Operator, MineStatus,
  list_flag, ReportYear, FaceAmount, Acres_Dist, LAS_Name, PriProduct, removed_by, rule_set, rule_chip,
  report_cycle, source, fetched_at, not_of_record`. With *Your file* loaded, `row_type = your-file` rows
  carry the diff verdict (`on as flagged` / `off as flagged` / `outside the status set` / `not in the
  register`). The *Your file only* toggle filters the screen (ledger + map) but **not** the register sheet:
  the sheet always prints the whole active rung plus the `your-file` rows, so a filtered screen never yields
  a sheet that silently omits rows. Filename `register-status_rung-<n>_<yyyy-mm-dd>.{pdf,csv}`.
- **Sourcing check — draft for the bid file.** PDF: page 1 — map 2 snapshot with the ring, the job (title,
  status, cost, SB 1 ID, *placed by hand* if so), the K-of-N headline, the PCC §20676 certification sentence
  (*"the contractor or operator certifies, under penalty of perjury … this sheet shows the check; the List
  of record governs"*), horizon line; page 2 — the sourcing table; last page — horizon, rule config,
  Sources; the footer on every page. CSV: `row_type, job_id, job_title, radius_mi, Mine_ID, MineName,
  Operator, list_flag, PriProduct, aggregate, distance_mi, distance_method, truck_access, ReportYear,
  LAS_Name, rule_set, report_cycle, fetched_at, not_of_record`. Filename
  `sourcing-check_<job-id>_<r>mi_<yyyy-mm-dd>.{pdf,csv}`.
- Sheets always print light. The banned-word guard runs on both PDFs' text and both CSVs.

### 5.8 Local state

Rung, filters, page, job and radius live in the page and the URL (`?rung=4&f=…&page=sourcing&job=sb1:39798&r=50`);
the first-visit note and theme in `localStorage` (try/catch; the page renders correctly without it); all
labelled *"local — not shared"*. *Your file* is held in memory only — never in the URL or `localStorage`.
**No write-back of any kind** (§2.8).

### 5.9 Run

`node tools/snapshot.mjs` (at build) → `node server.mjs 8142` → `http://localhost:8142/`. `?offline=1` boots
from the snapshot only (fixed demo figures of §4).

---

## 6. Verify the app

The three harnesses of building-apps.md §3, and the build gate of §7. Each check is a named assertion.

**Offline (`test-render.mjs`, deterministic, on the snapshot):** `cascade.mjs` reproduces §4.2 exactly on
the 2026-11-15 snapshot — 1,977 → 875 → 161 → 140; removed 1,102 · 714 · 21; $14,238,018.02 · 3,538.61 ac ·
44 agencies · 89 aggregate · 7 none · 18.4 %; agency top rows as §4.2; the AB 982 line reads 0, and a
constructed row with status `"IDLE RESERVE "` (padded) is counted on that line and in no rung; a constructed
unknown status is listed as unrecognised; T1 — the trimmed off set is 1,261 and a strict `=== 'OFF'` guard
fails the test if reintroduced; filters stack (a lead-agency filter recomputes every rung); every rung is a
toggle; `sourcing.mjs` reproduces §4.6 — 25 / 50 / 100 mi: 20 of 23 · 53 of 58 · 117 of 133 aggregate on the
List, nearest 6.5 mi, first-vertex job point; `diff.mjs` classifies a constructed file (on · off with rung ·
outside status set · not found · no `Mine_ID` rejected); **no rung value as a literal outside `rules.json`**
(grep for `2025`, `'ACTIVE'`, `50` radius and the status strings in `*.mjs`/`index.html`); the banned-word
guard (with `banned_exempt`) returns 0 hits on rendered strings, both CSVs and both PDF text layers; every
result object carries `ruleSet` + `reportCycle` + `fetchedAt`; an `{error}` response renders "query failed",
never "0"; the popup never contains `OBJECTID`; the lead-agency layer has no OID-keyed selection (T3); the
context requests carry `maxAllowableOffset=0.005` (T4); no `openfreemap`, `esriSMSPath` or `setInterval` in
the app; `check-drift.mjs` OK; CSV columns exactly as §5.7.

**Live (`test-cascade.mjs`, against the services):** D1–D4 answer 200 with ACAO for
`http://localhost:8142`; OIDs and `maxRecordCount` as §4 (D2 has none — asserted absent); **SQL ≡ predicate**
— for each rung the server's `returnCountOnly` equals `cascade.mjs` on the freshly fetched rows (counts
themselves may drift and are reported, not failed); `ABLIST` present on D1 and absent on the decoy (T2); the
server's 50-mi `distance` count equals the client haversine count for the demo job; DMR still answers 499
(if it ever opens, the suite prints *"evidence horizon may shrink — conditions (3)(5)(6) bindable"*); the
`ReportYear` > cycle share is printed with the rollover threshold.

**Browser (`drive.mjs`, headless Chrome over CDP 9142) — general checks:** first paint within 3 s warm (cold
printed, not asserted), then *"register fetched hh:mm"*; map-controls conformance on **both** maps (§2.5);
the rail and horizon never cover a cluster or its open drawer; Esc order popup → tool → drawer → *Your file*
→ place-by-hand → accordion → flash → row → agency bar; the drawers and all three side panels resize by drag
and arrow keys; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` on both maps and an explicit pick survives a
theme change; a basemap swap keeps the operation layers on both maps; no request to OpenFreeMap, a geocoder or
a router in the network log; no sideways scroll at 390 px and the phone map ≥ 240 px; contrast re-measured
≥ 4.5:1 in both modes; every designed state of §2.7 reached and rendered; **the register fetch blocked → the
last good copy, its label and a drawn map**; the old app on 8143 and the new on 8142 screenshotted side by
side; screenshots of first paint, rung ④, an agency selection, page 2 on the demo job, dark, light and phone
**looked at**, and the `vt-gray` vs `osm` choice made on them.

**Sector checks:** the footer sentence on both pages and every PDF page; the first-visit note titled *"This is
not the AB 3098 List"*; a rule chip on every rung, the KPI strip and the sourcing headline; the AB 982 line
under rung ②; the horizon line under the KPI strip and the sourcing headline; *"straight-line"* on the ring,
the radius control and every distance; export titles *"draft for the compliance file"* / *"draft for the bid
file"*; *Your file* never leaves the browser (**no request carries a row** — the suite loads a 20-row test file
and inspects every request URL and body); banned-word guard green on the live DOM.

**Demo path (the three moments, in the browser):** (1) open `/?offline=1` → statewide map, rail
**1,977 → 875 → 161 → 140**, header vintage line, horizon open — screenshot; (2) press `4` → **140 · $14,238,018.02
· 44 agencies · 89 of 140 aggregate · 7 none**, survivors solid, removed ghost, the horizon line — screenshot;
click *County of San Bernardino* → 16 flash, ledger filters — screenshot; click a row → pan, flash, popup;
*Check sourcing from here →* works; then page 2 with the demo job → ring 50 mi, **"53 of 58 … on the List as
flagged; 5 off" · nearest 6.5 mi** — screenshot; (3) Export ▾ on each page → PDF + CSV download with the
titles and footer; the PDF text contains the title, the footer, the horizon line, the rule chip and (page 2)
the PCC §20676 sentence (saved to `shots/` and opened by hand — headless Chrome has no PDF viewer).

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe): **T1** (space-padded
`CHAR` fields — SQL ignores the padding, JavaScript does not; trim before every client comparison); **T2**
(a sibling service with the same rows minus the decisive column — assert the column on the bound layer);
**T9** (a banned-word guard collides with statute text and official status values — exempt by element and
exact value, not by loosening the list); **T7** (a register's category values differ from their apparent
meaning — read values before filtering); **T13** (one project, several records — group by the business key); **T12** (a "current year" threshold drifts as filings post — keep it
in config and warn on rollover). Already harvested and referenced: T3 (MapServer without `objectIdField`),
T4 (generalise context polygons server-side), T5 (never invent permit geometry from a point and an acreage).
**Library gaps (still open on 2026-11-12):** no `rule-cascade` widget (navigation by elimination); no
"evidence horizon" panel widget; `chart` has no reference-line / threshold prop. Built app-locally here, with
fallbacks (§2.9); reported, not built.

## 8. Sources

**Data** — after the sector merge, every layer in §3 is in `.private/data_sources/data_sources_ca.md`: the
DOC Mines Online register, its no-flag twin and the lead agencies under *Mining, Extraction & Land Resources*
and *CA Dept. of Conservation*; the CGS Mineral Resources Program regions under the same server entry; the
Caltrans SB 1 project register under its 2026-11-12 *Recipe-verified external feeds — California-operated*
entry.

**Statute (read on leginfo, full section text, 2026-11-15):** PRC §2717(b)(c) (as amended Stats. 2019, ch.
497, AB 991); PCC §10295.5 (Stats. 2013, ch. 417, SB 447); PCC §20676 (Stats. 2006, ch. 869); PRC §2774.1(c)
(Stats. 2018, ch. 349, AB 3257); AB 982 (Stats. 2026, ch. 873); SMARA PRC §2710 ff., §2207, §2736, §2774(b).
Context only: SEC Regulation S-K subpart 1300; ISO 14001:2015 §6.1.3.

**Benchmarks read (2026-11-15):** the regulator's Mines Online viewer (reached 2026-11-12, refused scripted
fetches 2026-11-15); Trimble Landfolio; K2fly; IsoMetrix; Esri mining industry page (§1.2).

**Library:** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` §3b (map controls), §6c
(theme basemap), §10 (freestyle charter) · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/building-apps.md` · `strata/docs/troubleshooting.md` · `strata/packages/map-controls`
README (secondary maps, conformance).
