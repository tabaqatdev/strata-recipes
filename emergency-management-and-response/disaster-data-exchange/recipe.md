# Recipe — The Compact (Disaster Data Exchange)

A reproducible path to a **data compact board** for a state or operational-area GIS office, built on
strata-app-builder from live, keyless California and federal public sources. A register of **data packages**
— each one a provider's real public endpoint, with the terms a standing agreement would carry (activation
condition, agreed cadence, access and use restrictions, recovery tail) — and a **grant matrix** of who may
use which package. Pick a **declaration** from the federal declarations record (or enter a state or local
proclamation by hand, labelled MANUAL): the matching grants flip from dormant to in force, a **coverage map**
draws the declared counties and each package's footprint, and the **data grid** measures every core data
need against what its provider agreed, under one number — **COVERED UNDER AGREEMENT n of 10**. Gaps become
**data requests** in ICS 213RR discipline; **stand-down** lists the access each provider must now withdraw
and exports the **after-action data annex**.

> **Scope (honest).** The compact in the demo is **illustrative — no agreement exists**: real agencies'
> real public endpoints, with terms seeded and labelled. No member carries a "verified" badge. The app is
> **not the agreement of record, not an access-control system and not the declaration of record**: it grants,
> activates and revokes nothing — each provider does that in its own platform. It reads the federal record,
> measures the public endpoints, and drafts the request and withdrawal lists. Activation confirmations,
> drills, requests and stand-down marks are **LOCAL — NOT SHARED** and leave as a compact JSON, an
> EDXL-RM-shaped data request (the envelope borrowed and labelled so), an incident `layers.json` and the annex
> PDF. Every bound source was probed on 2026-10-21 and its literal output is in §4. Built on the house vanilla
> pattern; one map, with the standard map controls and the full keyless basemap catalog.

---

## 1. Study — what a data compact is for, and who already sells one (research 2026-10-21)

**The one business question.**

> *When the declaration lands, which agencies' data can we use under terms signed in advance, is it
> arriving within its agreed freshness, and what is still missing to request?*

**The decision it drives.** Three decisions, one per phase of the incident:
- **Activate.** Which pre-agreed packages are now in force for the declared area, so the GIS unit can stop
  phoning around and start using them.
- **Request.** Which gaps to request, from whom, and under what justification.
- **Stand down.** Which access each provider must now withdraw, and what the record of sharing says.

The app makes none of these happen. It does not move data, mint access or revoke it. Each provider grants
and withdraws access in its own system. The app tells the coordinator what the agreements say should now
be true, checks whether it is, and drafts what to send.

**The standard that governs it — and what the standards do not cover.** The published line names
*DCAT + EDXL-RM*. I read both, and the documents that sit around them (all read 2026-10-21; PDFs
text-extracted and quoted):

- **NIMS, Third Edition (FEMA, October 2017)** — the doctrine that asks for agreements made in advance:
  - The Communications and Information Management component's goals are "situational awareness" and
    "voice and data interoperability". Sharing is "the responsibility of all personnel".
  - "All parties identified in a jurisdiction's emergency operations plan should have agreements in place
    … at the time of an incident". These "typically include connection of networks, **data format
    standards**, and cybersecurity agreements."
  - Mutual aid agreements "establish the legal basis for two or more entities to share resources". Their
    listed topics include "Protocols for Voice and **Data Interoperability**".
  - Data collection protocols are to be set "before an incident". Sharing "should comply with data
    protection and privacy laws".
  - **What NIMS does not say.** It gives no form, schema or register for a data agreement. The phrase
    "common operating picture" does not appear in the 2017 text. **Doctrine asks for the agreement and
    publishes no format for one.**
- **OASIS EDXL-RM 1.0** (OASIS Standard with Approved Errata, 22 December 2009; still the only version
  published):
  - Its 16 messages run from RequestResource through ResponseToRequestExtendedDeploymentDuration. Its
    scope is "emergency equipment, supplies, people and teams".
  - **It has no message for requesting a dataset.** The nearest one, RequestInformation, is defined as a
    message "to ask resource questions or provide general description of situation and general resources
    needs".
  - **What this does to the product.** A data request exported "in EDXL-RM shape" borrows the envelope of
    a resource standard. The export says so. The app never claims EDXL-RM conformance for a data request.
- **DCAT-US 3.0** (resources.data.gov; the v1.1 page still calls itself latest, the 3.0 page says "use
  v3.0 from the start"):
  - It describes a dataset, its distributions and its restrictions. v1.1's `accessLevel` was public /
    restricted public / non-public; 3.0 replaces it with free-text `accessRights` plus structured
    `AccessRestriction` and `UseRestriction`.
  - **It has no field for an agreement, a named recipient, an activation condition or an agreed refresh
    cadence.** DCAT describes the package; the compact is everything DCAT leaves out.
- **ICS 213RR Resource Request Message (FEMA ICS Forms, v3)** — the request discipline the queue borrows:
  - It is used "to record the type and quantity of resources requested to be ordered" and to "track the
    status of the resources after they are received" (FEMA EMI IS-703.b).
  - It has three blocks: **Requestor** (order lines, delivery location, substitutes, requested by,
    priority Urgent / Routine / Low, Section Chief approval), **Logistics** (order number, supplier,
    approval signature) and **Finance**.
  - Data requests have no equivalent form. The queue borrows the Requestor block's discipline: what is
    needed, why, by when, at what priority, approved by whom. Order lines and finance sign-off do not
    apply to data.
- **EMAC** (emacweb.org) — the model for the compact, not its standard:
  - Every state, DC, Puerto Rico, Guam, the US Virgin Islands and the Northern Mariana Islands have
    enacted it.
  - "An MRP defines a specific mission or capability and captures what is needed to deploy it for a
    defined period of time." With MRPs, the offer step "takes less than a minute" (How EMAC Works,
    Phase 3).
  - The current process names the **Resource Support Agreement (RSA)**, not the REQ-A that the old recipe
    cited.
  - **What EMAC proves.** Agreeing the law and the package in advance turns activation into selection. It
    covers personnel and equipment only.
- **The federal declaration record (OpenFEMA DisasterDeclarationsSummaries v2)** — the trigger:
  - It describes "all federally declared disasters". `declarationType` is the major-disaster, emergency
    or fire-management code. The stated refresh is every 20 minutes.
  - **FMAG declarations are decided "in a matter of hours"** (FEMA). Only governors or their authorised
    representatives may request one.
  - **What the record says about California now.** Since January 2025, every California declaration has
    been fire management (FM) or emergency (EM). The last major disaster (DR-4856) was declared on
    2025-01-08. The record holds county rows only, no geometry. Its dates are date-only. Its responses are
    CDN-cached for minutes.
  - **What this does to the product.** "The declaration" cannot mean a major disaster only. In California
    the federal record most often carries FM. Local and gubernatorial proclamations come first, and this
    study found no open feed for them. So each agreement names its own activation condition: federal
    type, state or local proclamation, incident type, geography. The federal feed is the only automatic
    trigger. Any other trigger is entered by hand and labelled as manual.
- **The governing precedent: the 2007 National Academies report *Successful Response Starts with a
  Map*.** It recommends to "Develop agreements between geospatial professional teams at the municipal,
  state, and federal levels to **predetermine the data and products to be used, generated, and shared
  during a disaster**", and to establish relationships "to share data and products **prior to an event
  occurring**". That is this app's thesis, written nineteen years ago. It is still a recommendation and
  not a product.

**What the standards do to this product.** No published standard governs the thing this app is about: the
agreement itself. NIMS demands agreements. EMAC shows the pattern for resources. DCAT describes datasets.
EDXL-RM and the 213RR carry requests for resources. **The compact is the missing record**, so the app
holds it as a register with a field for each piece of doctrine:
- provider and subscriber
- the package, in DCAT terms
- the activation condition
- the agreed refresh cadence
- the access and use restrictions
- the recovery tail

The app checks real endpoints against that register. It exports what each standard can carry and says
where the standard runs out.

**Not read, and so not cited:**
- FEMA's declaration-process page (403), so DR, EM and FM are named from the OpenFEMA field description
  and live values, not a FEMA code table.
- The FEMA ICS Forms booklet, beyond the 213RR page and IS-703.b.
- The Community Lifelines toolkit (v2.1, eight lifelines). The app does not organise by lifeline (§1.1).
- FEMA's NDRF third edition, the FEMA ISAA templates, GAO-23-104956 and California SB 660. Each was seen
  in a snippet only.
- The EMAC Operations System page (404).

### What the record says about sharing in a disaster (all re-read 2026-10-21)

- **GAO-03-874T (2003), *Challenges to Effective Data Sharing*:**
  - It quotes OMB's estimate that "$4.1 billion was spent annually, at the federal level", and the
    Geospatial One-Stop estimate that "about 50 percent … is redundant". Those are OMB's figures, not
    GAO's audit.
  - It finds local GIS built "with little concern for data sharing with federal systems".
  - It is about duplication, not emergencies, and is cited only as such.
- **GAO-20-396 (NFIP):**
  - "FEMA has not clarified how communities can access NFIP claims data". The recommendation, now
    implemented, was to "clarify … its policies on sharing data".
  - **Partners not knowing what they may share is a finding on the record.**
- **GAO-22-104039:**
  - FEMA, HUD and SBA programmes "lack key information—data and analysis". The interagency data plan is
    still open, postponed "until the end of 2026".
- **The London standing agreement, *Data Sharing Agreement: People affected by an emergency* (v1.1,
  July 2022):**
  - It is pre-signed on an Information Sharing Gateway, with signatories listed in an appendix. It is
    reviewed at six months, then yearly, and after a major-incident debrief.
  - "Each protection/sharing decision is unique, but the process by which those decisions are made should
    be established in advance."
  - It covers personal data about affected people, **not geospatial or operational datasets**. It proves
    the pattern, not this product.
- **The UK ICO code on sharing in an emergency:** "You should plan ahead for urgent or emergency situations
  as far as possible". Its worked example is planners who "had a data sharing agreement … in an
  emergency" and reviewed it at scheduled intervals.
- **CalHHS Data Exchange Framework:** California's own precedent of signing once.
  - It is "a single Data Sharing Agreement (DSA) and common set of Policies and Procedures".
  - AB 133 mandated signature by 31 January 2023 and exchange by 31 January 2024.
  - It covers health data only. **California has done "one agreement, many signatories" by statute.** It
    has not done so for emergency geospatial data. This study found no statewide geospatial data-sharing
    agreement. The State Geoportal (2019) gathers data "from more than 30 state departments" by
    volunteering, with no agreement terms.
- **The California Master Mutual Aid Agreement (1950):**
  - It covers "fire, police, medical and health, communication, and transportation".
  - **It says nothing about data.** Its only "information" is the administrative circulation of plans.
- **SEMS (19 CCR §2403):**
  - The operational area "manages and/or coordinates information, resources, and priorities". **The
    operational area is California's natural compact boundary.**
- **Oregon OEM's sample 9-1-1 GIS Data Sharing Agreement:** the closest artefact to this app, and it is
  paper.
  - It licenses use "in the event of a local, regional or national emergency" and promises "periodic
    updates of the Products". On termination it requires the licensee to "discontinue use… return all
    copies… or destroy".
  - Activation, freshness and termination are all written down, and **none is checked by anything**.
- **The industry statement of the problem** (Marcman Solutions, November 2025): "The worst time to
  negotiate a data sharing agreement with your state's DMV or tax assessor's office is during an active
  recovery." Its examples are recovery-programme data, not GIS.

**Retired from the old recipe because they did not survive a re-read:**
- **GAO-19-256** is about Puerto Rico Public Assistance procedures, not data sharing.
- **The Harvey "2015 workshop" anecdote** has no source that four searches could find.
- **REQ-A** is now the RSA.
- **HDX's platform counts** could not be re-read (data.humdata.org returned 403).
- **Copernicus's "570+ activations"** could not be re-read (no activation list was returned).
- **"Common operating picture" as a NIMS 2017 term** does not appear in the 2017 text.

### The market, read from the products' own pages (all read 2026-10-21)

The test has seven parts:
- **(a)** standing agreements or grants
- **(b)** activation tied to a declaration or incident
- **(c)** a data-request workflow
- **(d)** freshness tracked **against an agreed cadence**
- **(e)** access that lapses at incident close
- **(f)** a completeness view for an area or crisis
- **(g)** an audit or usage log

"nf" = not found on the pages read.

| Product (page read) | a | b | c | d | e | f | g | What it is |
|---|---|---|---|---|---|---|---|---|
| **HDX** (docs.humdata.org; the main site returned 403) | nf | nf | ✅ HDX Connect: "Request Access" and the organisation "can then decide" | ◐ against the **publisher's own** stated frequency ("green leaf … up to date"; reminders) | nf | ✅ Data Grids: "data availability across active humanitarian crises" | nf | The closest whole product. The *State of Open Humanitarian Data 2026* measures "68 percent of crisis data … available and up-to-date across 22 humanitarian operations". The SDC gate is 3 %. HXL support ended 31 January 2026. Global and humanitarian, with no agreements and no declaration |
| **Copernicus EMS Rapid Mapping** | ◐ pre-registered "authorised users" | ✅ "Only authorised user can request the activation" | ✅ service request | nf | nf | nf | nf | Activates **products made for you**, not partners' datasets. Situational reporting "within 4 hours" |
| **FEMA Disasters GeoPlatform** (site returned 500; read the FGDC description) | nf | ◐ organised by event | nf | nf | nf | nf | nf | Federal discovery by "event name, type, date, location" |
| **California State Geoportal · Cal OES Public Data Hub** (JS-rendered; Hub API showed 214 Cal OES items) | nf | nf | nf | nf | nf | nf | nf | Open-data discovery. **The data this app's packages point at lives here** |
| **Florida FDEM GATOR** | nf | ◐ supports EOC activation | nf | nf | nf | nf | nf | State EOC GIS portal |
| **NAPSG SARCOP** | nf | nf | nf | nf | nf | ◐ areas searched | nf | Multi-agency sharing for one mission (search and rescue). No data-agreement template found |
| **GeoCollaborate** (NASA Spinoff) | nf | nf | nf | nf | ✗ "the data also doesn't disappear once the leader relinquishes" control | nf | nf | Cross-platform leader / follower sessions |
| **Juvare WebEOC + Juvare Exchange** | ◐ standing networks | ◐ share incidents | nf | nf | nf | nf | nf | Shares **boards and incidents** across networks. The EOC buyer's system of record |
| **Esri ArcGIS collaborations** (partnered / distributed) | ✅ "establishes trust between two or more ArcGIS Online organizations" | nf | nf | nf | nf | nf | nf | The plumbing most California agencies already own. Each "continues to own and manage its own content" |
| **Databricks Delta Sharing ("OpenSharing")** | ✅ shares to named recipients | nf | nf | nf | ◐ "revoked on-demand", token lifetime, by hand | nf | ✅ audit logs | The wire model for zero-copy, revocable sharing. Not emergency-aware |
| **Veoci** | nf | ✅ "Activate your EOC in one click" (the EOC, not data) | nf | nf | nf | nf | ✅ "logged" | EOC workflow |
| **Intterra** | ◐ | ◐ "share incidents" | nf | nf | nf | nf | nf | Fire-agency multi-agency SA |
| **Oregon OEM sample GIS DSA** (paper) | ✅ | ✅ "in the event of a … emergency" | nf | ◐ "periodic updates" | ✅ termination: "discontinue use… destroy" | nf | nf | **Everything this app checks, written as prose and checked by nobody** |
| **TAK Server** (tak.gov returned 421; GitHub read) | — | — | — | — | — | — | — | Certificate trust shown. **Federation not verified**, so not claimed |

Not checked: CISA, Genasys, Everbridge, Mark43, RAPTOR, and the National Information Sharing Consortium
(snippets only, 2012–13). No product called "disaster data exchange" was found.

**What the market shows.**
- **Discovery is solved:** GeoPlatform, the Geoportal, the Cal OES hub and GATOR.
- **Plumbing is solved:** Esri collaborations and Delta Sharing.
- **Completeness and freshness are solved for humanitarian crises,** in HDX.
- **The agreement is still paper.** Oregon's template writes down activation, update promises and
  termination, and no software reads it. Nothing found ties a standing agreement (a) to a declaration
  (b) and measures delivery against the cadence **the provider agreed to** (d).
- HDX comes closest on (d) and (f), but it measures freshness against what the publisher said it would
  do, for anyone, with no agreement and no declaration.

**The new number — what this app says that the benchmarks cannot.** For the declared area, **of the core
data needs the compact is meant to cover, how many are covered by a package now in force *and* arriving
within the cadence its provider agreed to** — and, for the rest, whether each is **stale against
agreement, not in force, or not covered by any agreement**. On screen it reads, for example: *"Covered
under agreement: 7 of 10 — 1 stale against agreement · 1 package not triggered by this declaration · 1 no
agreement (request drafted)"*.
- Each count traces to a package row, its agreed cadence and a measured fetch.
- HDX can say "available and up to date". It cannot say "**as agreed, for this declaration**".
- A discovery portal can say "exists". It cannot say "**we may use it now, and it is late**".

The stand-down number is the mirror image:
- *access to withdraw: n grants across m providers, each past its recovery tail on [date]*
- a checklist the providers act on, because the app revokes nothing

**Measured freshness is real, and it differs from what the records claim.** The California endpoints that
packages point at already break their own published claims, and the app shows exactly this:
- The state open-shelter layer is rebuilt daily at about 07:00 PT and lags a day. Its licence says "not
  to be aggregated", **a use restriction the package must carry**.
- The evacuation layer advertises a five-minute rebuild, but only writes when something changes.
- The federal declarations dataset's own refresh stamp is a year older than its newest row.

**Honest scope (never the system of record).**
- **Not the agreement of record.** The signed agreement is. The compact register is the customer's own
  import, or in the demo an **illustrative compact — "no agreement exists"** — built on real California
  agencies' real public endpoints.
- **No member carries a "verified" badge.** Nothing here verifies an organisation.
- **Not an access-control system.** Grants, activations and revocations happen in each provider's own
  platform: an ArcGIS collaboration or group, a Strata Serve token, a sharing protocol. The app records
  what should be true. It shows the measured state of the public endpoints, and drafts the request and
  revocation lists. It never claims "flips live in seconds", "auto-revokes" or token enforcement.
- **Not the declaration of record.** The federal feed is read, not interpreted. A proclamation entered by
  hand is labelled manual.
- **Not a resource-ordering system.** Data requests are drafted locally and exported. Resource requests
  belong elsewhere (§1.1).
- **The question survives the write rule.** Every answer comes from a register the customer holds,
  public endpoints read in place, and the federal declaration record. Activation, the request queue and
  stand-down are **local state labelled "local — not shared"**. They are exported as:
  - a compact JSON
  - a data request in 213RR discipline, with an EDXL-RM-shaped envelope labelled as borrowed
  - an incident `layers.json`
  - the after-action data annex PDF

  An optional write of grant and request records to the customer's own ArcGIS may be documented in §5.
  The loop never needs it. **No reshape is needed for the write rule**, only removal of the old claims
  that implied enforcement.

**Buyer of record.** The **state geographic information officer and the emergency-management data
officer**: the people who must answer, when the declaration lands, "what can we use, and who said we
could".
- **The way in is the paper agreement they already hold.** An operational-area GIS coordinator with a
  drawer of DSAs and an ArcGIS collaboration list can import both on day one.
- **Measured against** their spreadsheet and their portal, not against WebEOC or a data marketplace.
- **No private-half buyer is claimed.** The study found none for an inter-agency compact. A private
  operator's data agreements with a county are a possible future, not a finding.

**Market.** **California.**
- **The operational area** (SEMS) is the natural compact boundary.
- **The federal declaration record** carries California's FM and EM declarations live.
- **The endpoints** a package would point at (the Cal OES hub, CAL FIRE, Caltrans, the state shelter
  layer) are probed and their real cadences measured.
- **The state has already legislated a single sign-once DSA**, for health.

That is where the data is verifiable, not necessarily where the buyer is.

**English only.** The old app shipped English and Arabic with RTL. The research found no second-language
audience: the users are agency GIS and EM staff exchanging data. Any buyer's need for another language is
an **out-of-scope finding**, not built. The capability sweep records *"i18n / bilingual — deliberately
not used: English-only product decision."*

### For the rebuild — kept, wrong, changed

*What the old app got right, and what is kept:*
- the lifecycle as three pages (blue sky · activation · stand-down)
- package cards that type each offering: provider, layers, cadence, tier, activation condition
- the grant matrix, providers × subscribers, dormant · in force · expired
- a provenance passport on every shared layer
- the data grid, per core need: covered · stale · missing
- the 213RR-disciplined data request queue
- the after-action data annex generated from the record

The research confirms each as a gap. The Oregon template writes all of them as prose, and no product
read checks them.

*What it got wrong:*
- **It verified agencies it had no agreement with.** Green "verified" badges sat on real agency names
  over a seeded compact.
- **It claimed enforcement it did not have:** "flips live in seconds", "auto-revokes", short-lived tokens.
  The template had local state and no access control.
- **Its declaration was manual only**, a fictional "DR-4999". California's live record carries FM
  declarations, not DRs.
- **It fulfilled a request with a synthetic "DEMO" debris layer.**
- **It read the operating picture's layer catalog** instead of naming its own packages' endpoints.
- **It cited what does not survive a re-read:** GAO-19-256 as a data-sharing finding, the Harvey
  workshop, REQ-A, HDX's platform counts, Copernicus's activation count.
- **It implied EDXL-RM carries data requests.**
- It shipped Arabic and RTL, a Wall mode, an authored deny-listed basemap style and a hand-built legend.

*What changes:*
- **The anchor is the agreement, not the platform.** Each package row carries:
  - its activation condition
  - its agreed cadence
  - its access and use restrictions (DCAT-US 3.0 terms)
  - its recovery tail
- **Activation reads the federal declaration record**, by FIPS county joined to county geometry, and
  matches each agreement's own condition. A state or local proclamation is entered by hand and labelled
  manual.
- **The new number** is *covered under agreement, n of m*, with each gap classified.
- **Freshness is measured against the agreed cadence**, from real fetches, two clocks shown.
- **A coverage map with the standard controls** draws package footprints over the declared counties.
- **The compact is illustrative and says so:** "no agreement exists". No verified badge.
- **Stand-down produces a revocation checklist for providers**, plus the data annex. It never claims to
  revoke.
- **Data requests export in 213RR discipline.** The EDXL-RM envelope is labelled borrowed, because the
  standard has no data message.
- **No synthetic fulfilment.** A gap stays a gap until a real endpoint fills it.
- English only. No Wall mode. The full keyless basemap catalog.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **agreements about data**: who may use whose datasets, when a declaration puts
those agreements in force, and whether the data arrives as agreed. It ends in **a request list, a
revocation checklist and a data annex**. Every sibling below is anchored on something else. Where a
device belongs to a sibling, it is barred here.

**The mutual-aid board** is the closest sibling, and the two divide on *what is requested*. The board
requests **resources**: people, teams and equipment, NIMS-typed by kind and type, routed up California's
mutual-aid chain from local to operational area, region, state and EMAC, and exported as an EDXL-RM
RequestResource. It owns:
- resource typing
- the routing chain
- the request-line table

This app requests **data**, so it has no resource kind or type, no quantity, no reporting location and no
routing chain. Its requests go to the one provider named in an agreement. The board, in turn, carries no
grant matrix, package cards, provenance passports or declaration-driven activation.

**The operating picture** is anchored on one incident and what is around it right now. It owns:
- the incident rail and the spotlight
- the verified-update feed
- the per-role freshness of incident layers
- period replay
- the briefing draft
- the large layer-catalog drawer

This app has no incident rail and no catalog drawer. It names its packages' own endpoints. Its freshness is
judged against **an agreement's cadence**, never against an incident role. It does not brief.

**The watch wall** owns:
- unattended rotation
- the escalation interrupt
- the second clock that judges a published number against its **reporting obligation**

This app judges a package against **what its provider agreed to deliver**. It does not rotate, interrupt
or run a shift.

**The lifeline board** owns the eight Community Lifelines, each with a human-confirmed colour. This app's
core data needs are data themes (shelters, perimeters, closures, damage, boundaries), **never lifelines
and never coloured as lifeline status**.

**The unit tracker** owns unit positions, fix age and the nearest available unit. This app shows no units.

**The hazard analyzer** owns the drawn, buffered or imported zone and the count of people, buildings and
assets inside it. This app draws package footprints over declared counties and counts **packages, never
exposure**.

**The public crisis map, the evacuation lookup and the CAP console** are the public and warning surfaces:
- **The public crisis map:** official sources only, for residents.
- **The evacuation lookup:** the address-to-zone card.
- **The CAP console:** the CAP 1.2 alert timeline and draft composer.

This app is inter-agency and internal. It has no public view and no address search. It composes and
exports no alert.

**The damage viewer** owns counts by damage class and the photo pager. A damage-inspection package may be
listed here, with its cadence and terms, but this app never counts classes or shows photos.

**The after-action story** owns the narrative of a closed incident and its warning lead time, shaped to
the HSEEP AAR/IP. This app's annex is narrower: **who shared what, with whom, when, and how fresh it was**.
It is offered as an annex to the AAR/IP, never as one.

**The NG9-1-1 readiness portal** owns rule-by-rule validation of a dataset against a data model, and a
fix list per data steward. This app checks only that a package arrives on time, under its terms. It
validates no fields and writes no fix lists.

**The mitigation planner, the plan atlas, the defensible-space programme and the site-risk app** run
before the event, on project portfolios, plan evidence, inspection ground and a customer's own site
register. None of them has a declaration clock, and this app takes no project list, plan, inspection or
site register.

## 2. UI design spec

**Template: `open-design`** — "data-compact". Designed under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10). No library silhouette carries a register of agreements, a
providers × subscribers grant matrix and a three-phase lifecycle around one map, so none is adapted here; the
skeleton below is written out in full so a builder never needs to look anything up. **Build path: the house
vanilla pattern** (`strata/docs/guide/building-apps.md` §1). The `AppLayout` in §2.4 is the record of the design
for the React path; §5 builds the same design as a no-build app.

### 2.0 The boundaries this design is built inside — rules, not prose

These hold on every screen and in every export. A builder who finds one inconvenient has found a defect in the
build, not in the rule.

1. **Beside command, never the system of record.** The app reads the federal declarations record and the
   providers' public endpoints and writes to none of them. Nothing it does changes a source another user
   reads. Everything that feels like a write — confirming that a provider opened access, recording a drill,
   drafting a data request, marking a withdrawal done, entering a proclamation by hand, importing a compact —
   is **held in this browser**, labelled **"LOCAL — NOT SHARED"** wherever it is shown and in every export, and
   leaves only as an export the customer's own system can ingest: the **after-action data annex as PDF**
   (browser print), the **compact as JSON**, a **data request in EDXL-RM shape** (XML) and an **incident
   `layers.json`**. An optional write of grant and request records to the customer's **own** authenticated
   ArcGIS tables is documented in §5.9; the signature loop never needs it and the app is complete without it.
2. **Never an authoritative channel.** It is not a warning originator (IPAWS / WEA / EAS and the National
   Weather Service are), not CAD, not a resource-ordering system (resource requests go to the mutual-aid
   system of record, never here), not a damage assessment of record, not a certification — and specifically
   **not the agreement of record** (the signed agreement is), **not an access-control system** (each provider
   grants and withdraws access in its own platform) and **not the declaration of record** (FEMA's record and
   the proclaiming authority are). The notice bar says so on the face of the app and every export repeats it
   word for word.
3. **Seeded state meets all four conditions.** The demo compact is the only seeded thing, and it is:
   **seeded** (a fixed file shipped with the app, `compact-illustrative-ca.json`, §5.3) · **derived from
   published records** — every member is a real agency, every package is that agency's real public endpoint
   probed in §4, every agreed cadence is the publisher's own statement or the measured behaviour wherever one
   exists (§2.2 prints the basis of each), and every footprint is a real county polygon — **never invented
   geometry** · **filtered** (a package binds one endpoint and one where-clause; it can never attach to
   another provider's data) · **labelled generated** — the header chip, the notice bar, every package card,
   every grant cell's tooltip and every export say **"ILLUSTRATIVE — NO AGREEMENT EXISTS"**. Seeded terms
   **never enter a measured figure**: freshness is always measured from the endpoint; only the *threshold* it
   is judged against comes from the register. There is **no seeded drill, activation, request or audit
   history** — those start empty. A customer's own compact replaces the illustrative one by import (local).
4. **Every live number shows its age.** Each polled endpoint carries its **delivery stamp** (the publisher's
   own refresh stamp, where one exists), its **time of record** (the newest record time it publishes), the
   **time of fetch** and the **polling cadence**, on screen. "Live" means *polling at that cadence*. A failed
   refresh **keeps the last good reading** and degrades only that package's indicator (*"refresh failed 14:07
   — showing the reading fetched 14:02"*). The declarations record shows its `metadata.rundate`, the time of
   fetch and its CDN cache age (T4).
5. **Empty and "no feed here" are designed screens, and they are different screens.** *Empty*: the endpoint
   answered and has nothing in the declared area (*"0 open shelters in Calaveras County in California Open
   Shelters as of its 07:03 PDT rebuild"*). *No agreement*: no package in the compact covers the need, with
   the reason (*"no California feed publishes shelter capacity or occupancy"*). Neither is ever drawn as zero
   or as covered.
6. **No distances.** Nothing in this app is a proximity; "in the declared area" is a polygon intersection with
   the county boundary (§4.5), never a radius and never a bounding box. No routing engine exists here, so no
   drive-time word appears anywhere.
7. **Never silently truncated.** The declarations list says how many of how many (OpenFEMA silently caps a
   query at 1,000 rows — T1); every preview layer prints *"n of N drawn"* and *"capped at 2,000 — not
   complete"* when it is; every grant list prints its total.
8. **Keyless only.** A gated or proxy-only feed is named as such and never substituted with a look-alike. The
   conversational Ask layer is off; nothing here depends on it.
9. **English only.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels.
10. **California** is the market because every endpoint and the federal record can be verified for it today —
    not because the buyer is there.
11. **The standard map controls on the one map** — §2.6 is the binding block.

**Sibling devices this app must avoid** (the reasons are in §1.1; restated here as build rules). **No resource
typing, no quantity, no reporting location and no routing chain** — this app requests *data* from the one
provider an agreement names, never people, teams or equipment, and it never routes local → operational area →
region → state. No incident rail, no incident spotlight, no verified-update feed and no catalog drawer — the
packages name their own endpoints and nothing else is browsable. No unattended rotation, no escalation
interrupt, no wall mode. No lifeline rows and no lifeline colours — the core needs are data themes, coloured
only by agreement state. No unit positions. No drawn or buffered zone and no exposure count — the map counts
*packages*, never people, buildings or assets. No address search and no public view. No damage-by-class count
and no photo pager. No CAP timeline or alert composer. No field-by-field validation of a dataset and no fix
list — a package is checked only for arriving on time, under its terms. No narrative of a closed incident —
the annex is offered as an annex to the AAR/IP, never as one.

### 2.1 The signature loop — the thing that *is* the app

> **Pick a declaration. The grants whose agreed condition it meets flip from dormant to in force; the coverage
> map draws the declared counties and each package's footprint; and the data grid measures each of the ten
> core data needs against what its provider agreed — and heads them with one number: COVERED UNDER AGREEMENT
> n of 10, every gap classified.**

Then: **click a gap** and a data request opens pre-filled in ICS 213RR discipline (local); **confirm** that a
provider has opened access and the grant cell gains its check (local); **go to Stand-down** and the app lists
every grant past its recovery tail, provider by provider, as a withdrawal checklist; **export the annex** and
everything above — entitlement windows, measured freshness, requests, confirmations — goes with it.

**The new number — "COVERED UNDER AGREEMENT n of 10".** Each core need is in exactly one state for the
selected declaration, now. A need's state is the best state of the packages that serve it (order below,
best first).

| State | Glyph + word (colour is never the only channel) | Rule |
|---|---|---|
| **Covered** | ✓ `COVERED` | A package serving the need is **in force** for this declaration (its activation condition matches and its window is open) **and** its delivery stamp is younger than the package's `staleAfter` (§2.2). Counted in *n*. |
| **In force — cadence not verifiable** | ◌ `IN FORCE · CADENCE NOT VERIFIABLE` | In force, but the endpoint publishes no stamp that moves when nothing changes (it writes only on change), so "arrived on time" cannot be told apart from "nothing happened" from outside. The time of record is printed. **Not** counted in *n*. (T9, T16, T12) |
| **Stale against agreement** | ◷ `STALE AGAINST AGREEMENT` | In force and verifiable, and the delivery stamp is older than `staleAfter`. The agreed cadence and the measured age are printed side by side. |
| **Endpoint not answering** | ✕ `NOT ANSWERING` | In force, and the last poll failed (timeout, non-200, or a `200` whose body is `{error}`); the last good reading is kept and dated. |
| **Not triggered** | ○ `NOT TRIGGERED` | A package exists, but this declaration does not meet its condition — the reason is printed (*"activates on DR or EM declarations; this is FM"* · *"footprint: Los Angeles County; declared: Calaveras"*). A *Draft request* button offers to ask the provider to share anyway. |
| **No agreement** | ⊘ `NO AGREEMENT` | No package in the compact serves the need. The reason and the likely holder are printed; *Draft request* is offered. |

The denominator is always **10** — a gap is counted, never dropped. A declaration whose recovery tails have all
passed shows the grid with the banner *"Agreed sharing for EM-3646-CA ended — incident end 2026-05-29 +
recovery tails. See Stand-down."* and every package `○ ENDED — past recovery tail`.

**The ten core data needs** (the compact's checklist; a customer's import may change them):

| # | Need | Package(s) in the illustrative compact | Notes |
|---|---|---|---|
| N1 | Fire perimeters | PK-01 | |
| N2 | Incident locations | PK-02 | |
| N3 | Evacuation zones | PK-03 (statewide) · PK-04 (Los Angeles County) | best of the two |
| N4 | Open shelters | PK-05 | |
| N5 | Shelter capacity and occupancy | — | *"No California feed publishes shelter capacity or occupancy: California Open Shelters has no capacity fields; FEMA's national list carries it for 1 California row."* (§3.2) |
| N6 | Planned lane closures | PK-06 | |
| N7 | Emergency road closures | — | *"No keyless, browser-readable feed of CHP or incident closures exists."* (§3.2) |
| N8 | Damage inspections | PK-07 | |
| N9 | Healthcare facilities | PK-08 | |
| N10 | Power outages | PK-09 | |

**What opens first.** With no deep link, the app selects the **newest declaration in the federal record for
California** and says so (*"auto-selected: newest federal declaration — pick any"*). On 2026-10-21 that is
**FM-5662-CA, GANN FIRE, Calaveras County**, declared 2026-08-04 (§4.1). The first screen therefore reads
(from the §4 readings of 15:16Z):

> **COVERED UNDER AGREEMENT 3 of 10** — 3 in force, cadence not verifiable · 2 not triggered by this
> declaration · 2 no agreement

with ✓ N2 (WFIGS refresh stamp minutes old), ✓ N4 (California Open Shelters rebuilt 07:03 PDT today, 0 open in
Calaveras), ✓ N6 (Caltrans district 10 file minutes old, 4 closures in place now beginning in Calaveras); ◌ N1, N3, N8;
○ N9 and N10 (*"activates on DR or EM declarations; this is FM"*); ⊘ N5 and N7. 23 of 31 grants in force.

**Stand-down's reference.** The newest California declaration with a published incident end is
**EM-3646-CA, CHEMICAL RELEASE, Orange County** (incident end 2026-05-29, §4.1). Under the illustrative compact
it put 5 packages in force (PK-03, PK-05, PK-06, PK-08, PK-09), **17 grants across 4 providers**; every one is
past its recovery tail (earliest 2026-06-12, latest 2026-06-28), so Stand-down reads *"Access to withdraw: 17
grants across 4 providers, each past its recovery tail"*. FM declarations carry no end date in the federal record
(T2), so for GANN Stand-down asks for a stand-down date by hand and labels it MANUAL.

### 2.2 The illustrative compact — the seeded register, in full

Every row below is what `compact-illustrative-ca.json` (§5.3) holds. Endpoints, fields, counts and cadences
are shown in §4. **Cadence basis**: *publisher-stated* = the provider's own item text (§4.3) · *measured* = the
behaviour two reads apart showed (§4.4) · *illustrative* = no statement exists and none can be measured; the
term is a placeholder for the customer's own agreement and is labelled so on the card.

| Pkg | Provider (real agency) | Package | Endpoint (§3) | Need | Footprint | Activation condition | Agreed cadence (basis) | Delivery evidence | `staleAfter` | Access / use (DCAT-US 3.0 terms) | Recovery tail | Granted to |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PK-01 | CAL FIRE | Fire perimeters — FIRIS combined, active | FIRIS combo `/0`, `displayStatus='Active'` | N1 | statewide | incident type **Fire**; DR · EM · FM | on change, after each mapping flight (measured) | none — writes on change (T16) | — | `accessRights` public · `UseRestriction` "no representations or warranties regarding accuracy" (State of California) | 30 d | OA · REG · SOC · JFO |
| PK-02 | NIFC | Incident locations — WFIGS, California | WFIGS Incident Locations `/0`, `POOState='US-CA'` | N2 | statewide | incident type **Fire**; DR · EM · FM | every 5 min, refreshed from IRWIN (publisher-stated — corrected at build 2026-10-22; was "15 min (illustrative)", see T18) | the query's `Last-Modified` (= `editingInfo.dataLastEditDate`) — the refresh job's stamp, ticks ~10 min with no data change (15:16:17 → 15:27:15Z, record time unchanged — T8) | 30 min | public · NIFC "shall not be held liable for improper or incorrect use" | 14 d | OA · REG · SOC · JFO |
| PK-03 | Cal OES | Evacuation zones — statewide aggregation | `CA_EVACUATIONS_CalOESHosted_view/0` | N3 | statewide | **any** incident; DR · EM · FM | every 5 min (publisher-stated) | none — the stamp moves only on change (T9) | — | public · "for use by Cal OES personnel and supporting partners" | 30 d | OA · REG · SOC |
| PK-04 | Los Angeles County OA | Alert & warning areas — Genasys view | `GENASYS_Alert_Warning_Area_NEW_view/0` | N3 | **Los Angeles County** (FIPS 037) | **any** incident; DR · EM · FM | "updated regularly" (publisher-stated, no interval) | none — writes on change | — | public · "for informational purposes" | 30 d | OA · REG |
| PK-05 | CHHS | California Open Shelters | `Open_Shelters_Public/0` | N4 | statewide | **any** incident; DR · EM · FM | daily at 07:00 PT (publisher-stated) | the query's `Last-Modified` (= `editingInfo.dataLastEditDate`), written at each rebuild even with 0 rows (2026-10-21 14:03:28Z — T10) | 26 h | public · **"not to be aggregated"** — shown beside, never merged | 14 d | OA · REG · SOC · JFO |
| PK-06 | Caltrans | Planned lane closures — LCS, by district | `cwwp2.dot.ca.gov/data/d{N}/lcs/lcsStatusD{NN}.json` | N6 | statewide | **any** incident; DR · EM · FM | every 5–10 min (measured `Last-Modified`: d10 15:15:32 → 15:25:37Z) | HTTP `Last-Modified` of each district file the declared counties touch (T11) | 30 min | public · "Copyright © State of California" | 14 d | OA · REG · SOC · JFO |
| PK-07 | CAL FIRE | Damage inspections — DINS master | `POSTFIRE_MASTER_DATA_SHARE/0` | N8 | statewide | incident type **Fire**; DR · FM | after each inspection campaign (illustrative; no statement) | none — writes per campaign (T12) | — | public · no warranty (State of California) | 90 d | OA · REG · SOC · JFO |
| PK-08 | HCAI | Healthcare facility listing | `Current_Healthcare_Facility_Listing/0` | N9 | statewide | **any** incident; **DR · EM only** | 30 d (illustrative; no statement) | the query's `Last-Modified` (= `editingInfo.dataLastEditDate`, 2026-10-14 08:00:39Z) | 45 d | public · attribution to HCAI | 30 d | OA · SOC · JFO |
| PK-09 | Cal OES | Power outage incidents | `Power_Outages_(View)/0` | N10 | statewide | **any** incident; **DR · EM only** | every 15 min (publisher-stated) | the **query's** `Last-Modified` (15:11:13 → 15:26:13Z between reads); the layer's own `?f=json` `editingInfo` still said 15:11:13Z on the second read (T21) | 30 min | public · "for use by Cal OES personnel and supporting partners" | 14 d | OA · REG · SOC |

**Subscribers** (the grant matrix's columns — **roles, not organisations**, so the demo names no subscribing
agency): **OA** the declared county's operational-area GIS · **REG** the mutual-aid region's REOC GIS · **SOC**
the State Operations Center GIS · **JFO** a federal partner at the Joint Field Office. 31 grants in all across 9
packages and 7 providers.

**Matching rule** (`compact.mjs`, §5.2). A package is **in force** for a declaration when (a) its incident-type
list contains the declaration's `incidentType` or is *any*; (b) its declaration-type list contains the
declaration's `declarationType` (`DR` · `EM` · `FM`, or `STATE` · `LOCAL` for a manual proclamation); (c) its
footprint contains at least one declared county (a `fipsCountyCode` of `000` declares all 58 — T5); and (d) the
window is open: from `declarationDate` until `incidentEndDate + recoveryTail` when the record publishes an end
(T2), or until a stand-down date entered by hand. Each condition that fails is printed as the *not triggered*
reason. Nothing else is consulted — no "requester role", no score. *(Clarified at build, 2026-10-22, from the
§2.11 JSON example:)* a package whose §2.2 cell reads **DR · EM · FM** also accepts `STATE` · `LOCAL` (a MANUAL
proclamation); one restricted to **DR · FM** or **DR · EM only** does not.

### 2.3 The inlined layout skeleton — desktop

Light, header + notice bar, a resizable left panel, a centre split of the map over the phase content, a
resizable right panel. The three lifecycle phases are **tabs** that swap the centre-bottom and right-bottom
content; **the map, the members panel and the grant matrix stay put**.

```
┌ HEADER ───────────────────────────────────────────────────────────────────────────────────────────────────┐
│ ⬡ The Compact · California   [ Blue sky | •Activation | Stand-down ]   ILLUSTRATIVE — NO AGREEMENT EXISTS │
│ Declaration ▾ FM-5662-CA · GANN FIRE · Fire · Calaveras · declared 2026-08-04 · end: not published (FM)   │
│   auto-selected: newest federal declaration — pick any   [+ Proclamation (MANUAL)]   FEEDS 6 ok · 0 failed ▾│
│                                                      [⤓ Annex PDF] [⤓ Compact JSON] [⤓ layers.json] [◐]   │
├ NOTICE (persistent, never overwritten) ─────────────────────────────────────────────────────────────────┤
│ Illustrative compact — no agreement exists. Not the agreement of record, not an access-control system,    │
│ not the declaration of record (FEMA's record and the proclaiming authority are). This app grants and      │
│ revokes nothing. Confirmations, drills, requests and stand-down marks are LOCAL — NOT SHARED.             │
├──────────────────────┬────────────────────────────────────────────────────┬───────────────────────────────┤
│ MEMBERS 240 px ⇔     │ COVERAGE MAP                          ┌─────────┐  │ GRANT MATRIX 400 px ⇔         │
│ (200–360)            │                                       │+ − ⌂ │▤◫≡⛶│  │ (320–560)                     │
│ Providers 7          │  58 counties, thin grey outline       └─────────┘  │          OA  REG  SOC  JFO    │
│ ▸ CAL FIRE   2 pkg   │  Calaveras: declared, orange fill + 2 px outline   │ PK-01 ◼✓  ◼   ◼    ◼          │
│ ▸ NIFC       1 pkg   │  selected package footprint: blue wash          │ PK-02 ◼   ◼   ◼    ◼          │
│ ▸ Cal OES    2 pkg   │  preview: PK-02 incidents in Calaveras — 1 of 1 │ PK-03 ◼   ◼   ◼    —          │
│ ▸ LA County  1 pkg   │   drawn, read in place from NIFC               │ PK-04 ◻   ◻   —    —          │
│ ▸ CHHS       1 pkg   │                                                │ PK-05 ◼   ◼   ◼    ◼          │
│ ▸ Caltrans   1 pkg   │                                                │ PK-06 ◼   ◼   ◼    ◼          │
│ ▸ HCAI       1 pkg   │ ┌ LEGEND (G) ─────────┐                        │ PK-07 ◼   ◼   ◼    ◼          │
│ Subscribers (roles)  │ │ declared · footprint│         lon/lat/zoom   │ PK-08 ◻   —   ◻    ◻          │
│ ▸ OA · REG · SOC ·   │ │ · preview           │                        │ PK-09 ◻   ◻   ◻    —          │
│   JFO                │ └─────────────────────┘                        │ in force 23 of 31 · ✓ confirmed│
│ no member carries a  ├════════════ splitter (drag / arrow keys) ═══════┤ 1 (local) · dormant 8          │
│ "verified" badge     │ DATA GRID — FM-5662-CA                          ├───────────────────────────────┤
│                      │ COVERED UNDER AGREEMENT 3 of 10                 │ DATA REQUESTS  LOCAL — NOT    │
│ [Import compact…]    │ 3 in force · cadence not verifiable · 2 not     │ SHARED                        │
│  (local)             │ triggered · 2 no agreement                      │ No data requests for this     │
│                      │ ✓ N2 Incident locations  PK-02 NIFC             │ declaration — local to this   │
│                      │   agreed 15 min (illustrative) · stamp 15:16Z   │ browser.                      │
│                      │   (0 min) · record 15:13Z · 1 in Calaveras ·    │ [+ Draft data request]        │
│                      │   fetched 15:16Z · polls 5 min                  │                               │
│                      │ ✓ N4 Open shelters  PK-05 CHHS  0 open (empty)  │                               │
│                      │ ✓ N6 Planned lane closures  PK-06  20 begin     │                               │
│                      │ ◌ N1 Fire perimeters  PK-01  0 active in county │                               │
│                      │ ◌ N3 Evacuation zones  PK-03 · PK-04 ○          │                               │
│                      │ ◌ N8 Damage inspections  PK-07  newest 2025-11-23│                              │
│                      │ ○ N9 Healthcare facilities  PK-08  DR·EM only   │                               │
│                      │ ○ N10 Power outages  PK-09  DR·EM only          │                               │
│                      │ ⊘ N5 Shelter capacity  [Draft request]          │                               │
│                      │ ⊘ N7 Emergency road closures  [Draft request]   │                               │
└──────────────────────┴─────────────────────────────────────────────────┴───────────────────────────────┘
```

**Blue sky** swaps the centre-bottom for the **package cards** (one card per package: provider, package, the
terms of §2.2 with their basis, footprint, `ILLUSTRATIVE` chip, *drilled* — local, empty by default — and
*[Drill now]*), and the right-bottom for the **drill log** (local). The map shows the compact's coverage: each
county shaded by how many packages' footprints cover it (*"8 packages cover every county; Los Angeles County
has 9"*).

**Stand-down** swaps the centre-bottom for the **withdrawal checklist** (provider by provider: package ·
subscriber · in force from · withdraw by · state `past tail — withdraw` / `within tail` / `✓ withdrawal
confirmed (local)`), and the right-bottom for **open requests to close** and the **annex preview**. The map
shows the declared counties and the footprints of the packages to withdraw.

The map-controls cluster sits **top-right inside the map**, clear of the right panel; its drawer opens beside it
and never under the matrix. The app's key is the legend the cluster's **legend** button (`G`) shows.

**Phone (`small`).** The header keeps the title, the tabs and an overflow menu (declaration · proclamation ·
exports · theme); the notice wraps to three lines and is never hidden. The page becomes one column: the
COVERED headline, the map at 40 % of the viewport, then the phase content. Members and the grant matrix open as
bottom sheets from two buttons under the headline.

**Why this silhouette.** Three were considered. *A data marketplace* (listing first, subscribe) is rejected:
it sells discovery, which §1 found solved, and it drifts toward an open-data portal. *A federation graph*
(organisations as nodes, grants as edges) is rejected: geography disappears and a graph cannot carry terms or
freshness. **The compact board wins** because the question is phase-shaped — *activate · request · stand down*
— and the agreement's two axes (who provides, who receives) are exactly a matrix, with the map answering
*where* the declaration and the footprints meet.

### 2.4 The `AppLayout` sketch

Widget ids are the connection endpoints in §2.5. `config: { "$ref": "layers.json" }` is the map spec of §5.4.
Six app-local widgets (§2.10) carry the parts no registry widget can; each has a named fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.7 ThemeSpec" },
  "pages": [{
    "id": "compact", "title": "The Compact", "type": "fixed",
    "header": { "kind": "column", "gap": 0, "children": [
      { "kind": "row", "mode": "flow", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "content": "⬡ The Compact · California", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "chip-illustrative", "type": "text", "props": { "content": "ILLUSTRATIVE — NO AGREEMENT EXISTS", "as": "p" } } },
        { "kind": "widget", "widget": { "id": "btn-decl",  "type": "button", "props": { "label": "Declaration ▾", "variant": "primary" } } },
        { "kind": "widget", "widget": { "id": "btn-procl", "type": "button", "props": { "label": "+ Proclamation (MANUAL)", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "feeds", "type": "freshness-strip", "props": { "sources": ["declarations","PK-01","PK-02","PK-03","PK-04","PK-05","PK-06","PK-07","PK-08","PK-09"] } } },
        { "kind": "widget", "widget": { "id": "btn-annex",   "type": "button", "props": { "label": "⤓ Annex PDF", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "btn-compact", "type": "button", "props": { "label": "⤓ Compact JSON", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "btn-layers",  "type": "button", "props": { "label": "⤓ layers.json", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } }
      ]},
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content":
        "Illustrative compact — no agreement exists. Not the agreement of record, not an access-control system, not the declaration of record (FEMA's record and the proclaiming authority are). This app grants and revokes nothing. Confirmations, drills, requests and stand-down marks are LOCAL — NOT SHARED." } } }
    ]},
    "root": { "kind": "row", "gap": 0, "style": { "height": "100%" },
      "responsive": { "small": { "kind": "column" } },
      "children": [
        { "kind": "panel", "id": "members-panel", "dock": "left", "title": "Members",
          "width": 240, "minWidth": 200, "maxWidth": 360, "collapsible": true,
          "responsive": { "small": { "dock": "bottom", "open": false } },
          "children": [
            { "kind": "widget", "widget": { "id": "members", "type": "table",
                "props": { "columns": ["role","name","packages"], "fieldAliases": { "role": "Role", "name": "Member", "packages": "Packages" },
                           "oidField": "memberId", "viewportHeight": 420 },
                "dataSource": { "sourceId": "compact-members" } } },
            { "kind": "widget", "widget": { "id": "btn-import", "type": "button", "props": { "label": "Import compact… (local)", "variant": "ghost" } } }
          ]},
        { "kind": "splitter", "orientation": "v", "sizes": [50, 50], "minSizes": [25, 25], "style": { "flex": 1 }, "children": [
          { "kind": "section", "mode": "fixed", "style": { "position": "relative" }, "children": [
            { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.6" } } } },
            { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Coverage", "interactive": true } } }
          ]},
          { "kind": "views", "nav": "tabs", "views": [
            { "id": "bluesky", "title": "Blue sky", "content":
              { "kind": "widget", "widget": { "id": "cards", "type": "package-cards", "props": { "drill": true },
                  "dataSource": { "sourceId": "compact-packages" } } } },
            { "id": "activation", "title": "Activation", "content":
              { "kind": "widget", "widget": { "id": "grid", "type": "agreement-grid",
                  "props": { "needs": ["N1","N2","N3","N4","N5","N6","N7","N8","N9","N10"] },
                  "dataSource": { "sourceId": "compact-packages" } } } },
            { "id": "standdown", "title": "Stand-down", "content":
              { "kind": "widget", "widget": { "id": "withdraw", "type": "withdrawal-checklist",
                  "dataSource": { "sourceId": "compact-grants" } } } }
          ]}
        ]},
        { "kind": "panel", "id": "right-panel", "dock": "right", "title": "Grants",
          "width": 400, "minWidth": 320, "maxWidth": 560, "collapsible": true,
          "responsive": { "small": { "dock": "bottom", "open": false } },
          "children": [
            { "kind": "widget", "widget": { "id": "matrix", "type": "grant-matrix",
                "props": { "subscribers": ["OA","REG","SOC","JFO"] }, "dataSource": { "sourceId": "compact-grants" } } },
            { "kind": "widget", "widget": { "id": "passport", "type": "feature-info",
                "props": { "title": "Package passport", "emptyText": "Pick a package — its provider, terms and measured freshness appear here." },
                "dataSource": { "sourceId": "compact-packages" } } },
            { "kind": "widget", "widget": { "id": "requests", "type": "request-queue",
                "props": { "store": "local", "label": "LOCAL — NOT SHARED", "discipline": "ICS 213RR: what is needed, why, by when, at what priority, approved by whom." } } }
          ]}
      ]}
  },
  {
    "id": "dialogs", "type": "fixed",
    "root": { "kind": "column", "children": [
      { "kind": "window", "id": "decl-win", "title": "Declarations — California (OpenFEMA)", "modal": true, "open": false, "children": [
        { "kind": "widget", "widget": { "id": "decl-note", "type": "text", "props": { "content":
          "FEMA's DisasterDeclarationsSummaries v2, California, last 24 months — one row per declaration. Dates are dates (no time). FM declarations since 2025 carry no incident end in this record (two late-2024 FM rows in a 24-month window do — corrected at build)." } } },
        { "kind": "widget", "widget": { "id": "decl-table", "type": "table",
            "props": { "columns": ["femaDeclarationString","declarationTitle","incidentType","counties","declarationDate","incidentEndDate"],
                       "fieldAliases": { "femaDeclarationString": "Declaration", "declarationTitle": "Title", "incidentType": "Incident type",
                                         "counties": "Declared areas", "declarationDate": "Declared", "incidentEndDate": "Incident end" },
                       "oidField": "disasterNumber" },
            "dataSource": { "sourceId": "declarations" } } }
      ]},
      { "kind": "window", "id": "procl-win", "title": "Proclamation entered by hand — MANUAL", "modal": true, "open": false, "children": [
        { "kind": "widget", "widget": { "id": "procl-note", "type": "text", "props": { "content":
          "A state or local proclamation is not in the federal record. What you enter is held in this browser, labelled MANUAL and LOCAL — NOT SHARED, and printed so in every export." } } }
      ]}
    ]}
  }],
  "connections": [ "— §2.5 —" ]
}
```

`declarations` is a `RestDataSource` over the OpenFEMA query of §4.1, reshaped by `compact.mjs` to one row per
`disasterNumber`. `compact-members` / `compact-packages` / `compact-grants` are `RestDataSource`s over the shipped
`compact-illustrative-ca.json` (or the imported compact). The `window`s hang on their own page node only because
`AppPage.root` needs a node to carry them; in the house build they are overlays.

### 2.5 Connections

Floor three; this ships **twenty-four**, of seven trigger kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `btn-decl` | `buttonClick` | `decl-win` | `showHide` | `{ "to": "decl-win", "hidden": false }` | The declarations list opens (*"11 of 11 California declarations since 2025-01-01 shown"*). |
| 2 | `decl-table` | `rowSelect` | `grid` | `refresh` | `{ "widgetId": "grid" }` | **The signature loop**: the ten needs re-evaluate for that declaration under the COVERED headline. |
| 3 | `decl-table` | `rowSelect` | `matrix` | `refresh` | `{ "widgetId": "matrix" }` | Matching grant cells flip ◻ → ◼ (120 ms, none under `prefers-reduced-motion`); the matrix footer re-counts *in force n of 31*. |
| 4 | `decl-table` | `rowSelect` | `the-map` | `filter` | `{ "layerId": "declared", "where": "FIPS IN (<declared fips>)" }` | The declared counties fill orange; a statewide declaration fills all 58. |
| 5 | `decl-table` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "declared" }` | The map fits the declared counties. |
| 6 | `decl-table` | `rowSelect` | `withdraw` | `refresh` | `{ "widgetId": "withdraw" }` | Stand-down recomputes withdraw-by dates (or asks for a MANUAL stand-down date when the record has no end — T2). |
| 7 | `decl-table` | `rowSelect` | — | `setUrlParam` | `{ "param": "decl" }` | The declaration is a deep link (`?decl=FM-5662-CA`). |
| 8 | `decl-table` | `rowSelect` | — | `navigate` | `{ "viewId": "activation" }` | Picking a declaration from Blue sky lands on Activation. |
| 9 | `btn-procl` | `buttonClick` | `procl-win` | `showHide` | `{ "to": "procl-win", "hidden": false }` | The MANUAL proclamation form opens (type · incident type · counties · date · entered by). Saving it behaves as connections 2–8 with the label MANUAL. |
| 10 | `grid` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "preview", "where": "pkg = '<package of the need>'" }` | Click a need: the map previews that package's features in the declared counties, read in place (*"1 of 1 drawn"*). |
| 11 | `grid` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "footprint", "where": "pkg = '<package>'" }` | The package's footprint washes blue — statewide, or one county for PK-04. |
| 12 | `grid` | `categorySelect` | `passport` | `refresh` | `{ "widgetId": "passport" }` | The passport shows provider · terms with basis · delivery stamp · time of record · fetched · polls · restriction · ILLUSTRATIVE. |
| 13 | `grid` | `buttonClick` | `requests` | `refresh` | `{ "widgetId": "requests" }` | *Draft request* on a ⊘ or ○ need opens the request form pre-filled (need, provider or *"holder not named — enter one"*, justification from the gap reason, declaration). |
| 14 | `matrix` | `rowSelect` | `passport` | `refresh` | `{ "widgetId": "passport" }` | Click a package row: its passport. |
| 15 | `matrix` | `rowSelect` | `the-map` | `filter` | `{ "layerId": "footprint", "where": "pkg = '<package>'" }` | …and its footprint on the map. |
| 16 | `matrix` | `buttonClick` | — | `message` | `{ "text": "Recorded in this browser — local, not shared. The provider grants access in its own platform.", "level": "info" }` | *Confirm access opened* on an in-force cell (initials + time) adds ✓ to the cell. |
| 17 | `members` | `rowSelect` | `matrix` | `filter` | `{ "where": "provider = '<member>' OR subscriber = '<member>'" }` | Click a member: its rows (provider) or column (subscriber) stay lit, the rest dim. Click again to release. |
| 18 | `members` | `rowSelect` | `cards` | `filter` | `{ "where": "provider = '<member>'" }` | Blue sky shows only that provider's cards. |
| 19 | `the-map` | `featureSelect` | `passport` | `refresh` | `{ "widgetId": "passport" }` | Click a previewed feature: its package's passport (the feature's own popup opens above it). |
| 20 | `the-map` | `featureSelect` | `matrix` | `viewInTable` | `{ "layerId": "counties" }` | Click a county: the matrix lights the packages whose footprint covers it. |
| 21 | `cards` | `buttonClick` | — | `message` | `{ "text": "Drill recorded in this browser — local, not shared.", "level": "info" }` | *Drill now* reads the endpoint live (metadata, OID, count, stamp) and logs the result locally; the card shows *drilled 2026-10-21 15:40 — endpoint answered, OID ObjectId, 10,961 rows*. |
| 22 | `withdraw` | `buttonClick` | — | `message` | `{ "text": "Withdrawal confirmation recorded in this browser — local, not shared. The provider withdraws access in its own platform.", "level": "info" }` | Mark one grant's withdrawal confirmed (initials + time). |
| 23 | `btn-annex` / `btn-compact` / `btn-layers` | `buttonClick` | `the-map` | `export` | — | Annex print sheet → *Save as PDF*; compact JSON; incident `layers.json` (§2.11). |
| 24 | `timer` (per in-force package) | `timer` | each package source | `refresh` | `{ "sourceId": "<PK-nn>" }` | Each in-force endpoint re-polls at its poll cadence (§3); every age label re-ages every 30 s. |

**One gap, stated rather than faked.** Exporting a single data request as EDXL-RM-shaped XML is a button inside
the request queue's detail, not a connection — `export` targets a map or table, and a request is neither. §7
harvests it.

### 2.6 `mapControls` — the one map (mandatory block)

This app has **one map** (`the-map`), shown on all three phases. It carries the standard `@strata/map-controls`
cluster, vendored, never hand-built.

```jsonc
"mapControls": {
  "tools": {},                                         // none — reasons below
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["vt-muted", "usgs-topo", "vt-colorful"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": false,
  "title": "The Compact — California"
}
```

| Requirement | This app |
|---|---|
| **Cluster** | Top-right, inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**. Never reordered, hidden or moved. *Home* fits the declared counties, or California (`-124.5, 32.4, -114.0, 42.1`) with no declaration; shift-click always goes to California. |
| **Basemap gallery** | The **full keyless catalog — 33 basemaps** in four groups (OpenStreetMap · Esri · USGS · CARTO), through *Follow the theme*, *Recommended* (the universal 8: `osm`, `osm-dark`, `esri-light-gray`, `esri-dark-gray`, `vt-gray`, `esri-streets`, `esri-imagery-hybrid`, `esri-topo` — plus both halves of the theme pair and the 3 extras) and *More basemaps*. **Never trimmed, never replaced.** |
| **Extras (3 of 3)** | `vt-muted`, `usgs-topo`, `vt-colorful` — a quieter ground for the county wash, the federal topographic reference for county context, and a full-colour OSM for orientation; all three are tagged `commercial-ok` in the catalog. Esri and CARTO entries stay in the gallery with their `non-commercial` tags visible; none is a default. |
| **Theme pair** | `vt-gray` / `vt-gray-dark` (VersaTiles OSM Gray, keyless, `commercial-ok`), because the map is a low-alpha county wash and outlines that a colourful ground drowns. The authored basemap wins on mount; a theme flip swaps the pair; an explicit pick outranks the theme. **Chosen by screenshot at build** (§6.3 captures the same view on `osm` and `vt-gray`); if the screenshot overturns it, the recipe's pair changes, not the catalog. |
| **Deny-list** | No basemap from `BASEMAP_DENY` and no authored style URL on mount — the map's style is `controls.initialStyle()`. The browser suite asserts `styleDelegateUrls(map.getStyle())` ⊂ `BASEMAP_HOSTS`. |
| **Tools — all off** | **search** off: nothing here is found by place name; the declaration picks the place. **locate** off: the coordinator's position is irrelevant to an agreement. **measure** off: the app states no distance (§2.0 rule 6), and a ruler invites one. **draw** off: a drawn zone is the hazard analyzer's device; the area is the declared counties. **print** off: the generic PNG carries no not-of-record line; the annex is the app's print product. |
| **Scale bar — off** | Nothing in this app is read as a distance; the county outlines are the only geometry, and their extent is not the reading. |
| **Legend** | The cluster's legend button (`G`) toggles the app's key (`onToggleLegend` + `legendOpen`): *Declared counties* · *Package footprint* · *Preview — <package>* · on Blue sky *Packages covering the county (8 · 9)*. It **filters, never fades** (click hides a class, shift-click isolates, `Esc` clears) and keeps every denominator. |
| **Layers drawer** | One descriptor per layer, top first: preview · footprint · declared · coverage · counties. Each with `about` text from §3 and `services` URLs so *Layer information → Technical details* reads the service's own `?f=json` (and so shows the OID the service declares — T17). The preview's `about` carries the package passport. |
| **`topLayers`** | `["declared-line"]` — the declared counties' outline stays above every listed layer after any reorder or basemap change. |
| **Esc** | The app's modals (the request form, the proclamation form, the declarations window, the import dialog) are **app modals** (z-index ≥ 50) and are checked **before** `controls.escape()`; then `controls.escape()` (popup → drawer); then the app: release the selected need → release the selected member. |
| **Drawer** | Resizable, 260–520 px (default limits). Popups stack above it. |
| **Vendored** | `strata/packages/map-controls/scripts/vendor.mjs` into `app/map-controls/` at the version current at build (1.0.4 on 2026-10-21); `check-drift.mjs` must print `OK`. Never edit the vendored files. |
| **Proved** | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers: 1 } })`; its counts join the browser suite's total. |

### 2.6b Symbology — data colours are identical in both themes

| Layer | Renderer (genuine ESRI `drawingInfo`, §5.4) | Colours |
|---|---|---|
| Counties (reference) | simple fill | no fill; outline `#8a94a6` 0.6 px |
| Coverage (Blue sky only) | `classBreaks` on the app-derived `dde_pkgcount` | ≤ 8 `#9ecae1` alpha 40 · 9 or more `#4292c6` alpha 56; outline none |
| Declared counties | simple fill | fill `#e8590c` alpha 46 (~18 %), outline `#e8590c` 2 px (`declared-line`) |
| Package footprint (selected) | simple fill | fill `#2a5db0` alpha 26 (~10 %), outline `#2a5db0` 1 px dashed |
| Preview — points | simple marker | `#1b9e77` `esriSMSCircle` 7 px, white 1 px outline |
| Preview — polygons | simple fill | fill `#1b9e77` alpha 40, outline `#1b9e77` 1.5 px |
| Withdraw (Stand-down) | simple fill on footprints of packages past tail | fill `#8a5a00` alpha 30, outline `#8a5a00` 1 px |

### 2.7 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A light, institutional register — slate type on white, the calm of a
treaty table — where colour is spent only on agreement state and on the one place the declaration lands. Every
state carries its own glyph and word, so the board reads in grey-scale and in print exactly as it does on screen.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#2a5db0",
    "secondary": "#556270",
    "success":   "#1d7a46",
    "info":      "#1d5fa8",
    "warning":   "#8a5a00",
    "danger":    "#b42318",
    "light":     "#f4f5f7",
    "dark":      "#0f141b"
  },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "8px", "--strata-motion-base": "120ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (vanilla build) per mode — **light** (default): `--bg #f4f5f7 · --panel #ffffff · --panel2 #eef1f5
· --border #d5dae2 · --fg #1a2230 · --muted #556270 · --accent #2a5db0`; **dark**: `--bg #0f141b · --panel
#161d27 · --panel2 #1d2633 · --border #2b3646 · --fg #e6edf5 · --muted #9aa8ba · --accent #6fb1f7`. State text
tokens differ per mode (below); **data colours (§2.6b) do not**.

**Measured, not eyeballed** — WCAG 2.x relative luminance, computed 2026-10-21 on the terminal. Every
informational state clears 4.5:1 on every surface it is drawn on, in both modes; the lowest is **4.72:1**.

| Role | Light hex | on panel | on panel2 | on bg | Dark hex | on panel | on panel2 | on bg |
|---|---|---:|---:|---:|---|---:|---:|---:|
| body text | `#1a2230` | 15.96 | 14.09 | 14.63 | `#e6edf5` | 14.36 | 12.92 | 15.66 |
| muted caption | `#556270` | 6.24 | 5.50 | 5.72 | `#9aa8ba` | 7.01 | 6.31 | 7.64 |
| accent / link / focus | `#2a5db0` | 6.38 | 5.63 | 5.85 | `#6fb1f7` | 7.51 | 6.76 | 8.19 |
| COVERED (on time) | `#1d7a46` | 5.35 | 4.72 | 4.91 | `#4cd38a` | 8.87 | 7.98 | 9.67 |
| IN FORCE · cadence not verifiable | `#1d5fa8` | 6.45 | 5.70 | 5.91 | `#8fc7ff` | 9.51 | 8.55 | 10.37 |
| STALE AGAINST AGREEMENT | `#8a5a00` | 5.93 | 5.23 | 5.43 | `#f0b44c` | 9.15 | 8.23 | 9.98 |
| ENDPOINT NOT ANSWERING | `#b42318` | 6.57 | 5.80 | 6.03 | `#ff7b72` | 6.72 | 6.05 | 7.33 |
| NOT TRIGGERED | `#556270` | 6.24 | 5.50 | 5.72 | `#9aa8ba` | 7.01 | 6.31 | 7.64 |
| NO AGREEMENT | `#6b3fa0` | 7.38 | 6.52 | 6.77 | `#c9b3ff` | 9.18 | 8.26 | 10.01 |
| LOCAL — NOT SHARED label | `#8a5a00` | 5.93 | 5.23 | 5.43 | `#f0b44c` | 9.15 | 8.23 | 9.98 |
| ILLUSTRATIVE — NO AGREEMENT EXISTS label | `#9c2a6b` | 7.10 | 6.27 | 6.51 | `#ff9ad5` | 8.74 | 7.87 | 9.54 |
| MANUAL trigger label | `#8a5a00` | 5.93 | 5.23 | 5.43 | `#f0b44c` | 9.15 | 8.23 | 9.98 |

Primary button text: `#ffffff` on `#2a5db0` **6.38:1** (light) · `#0f141b` on `#6fb1f7` **8.19:1** (dark). The
hairline border (`#d5dae2` on white 1.40:1; `#2b3646` on panel 1.39:1) carries no information — it separates, it
does not state. **A hue that serves as both fill and text is two tokens**: the map fills of §2.6b are data
colours; chip text uses the per-mode tokens above. **Colour is never the only channel** — every state carries its
glyph and its word, on screen, in the annex and in the JSON. Grant cells: `◻` dormant · `◼` in force · `◼✓`
access confirmed (local) · `◩` past tail — withdraw · `▨✓` withdrawal confirmed (local) · `—` not granted; each
cell's `aria-label` spells the state out.

Scrollers drawn over the map (the legend, popups) paint a one-colour `linear-gradient(C, C)` fill, not a plain
colour, so Chrome's software compositor cannot punch a blank box through the map.

### 2.8 Keyboard

`L` layers · `B` basemap · `G` legend · `F` home (the map controls) · `1` / `2` / `3` Blue sky · Activation ·
Stand-down · `D` opens the declarations list · `↑`/`↓` step rows in the focused list and `Enter` adopts ·
`Esc` unwinds one thing at a time (§2.6). A focused resize grip takes `←`/`→` (`Shift` for a bigger step); the
splitter takes `↑`/`↓`.

### 2.9 Capability sweep

Every major capability, with where this design uses it **or the reason it does not**.

| Capability | Where used, or why not |
|---|---|
| `map` + standard map controls | The coverage map, one instance across the three phases (§2.6). |
| `table` | Members, the declarations list, and the fallbacks of the five app-local widgets. |
| `feature-info` | The package passport (provider · terms with basis · stamps · restriction · ILLUSTRATIVE). |
| `legend` (interactive) | The coverage key behind the cluster's legend button; filters, isolates, keeps denominators. |
| `button` | Declaration, Proclamation, the three exports, Import compact, Drill now, Confirm, Draft request. |
| `text` | Title, the ILLUSTRATIVE chip and the notice bar — the not-of-record line lives here, never in the status line. |
| `theme-switch` | Light (default) ↔ dark; `initial: "light"` matches `theme.mode`; the basemap pair follows. |
| Layout: `views` (`nav: "tabs"`) | **The lifecycle** — Blue sky · Activation · Stand-down swap the centre-bottom content while the map stays mounted. Chosen over three `page`s + `page-nav`, which would mount three maps. |
| `page-nav` | **Not used** — see `views`. |
| Layout: `panel` | Members (left) and Grants (right), resizable with floors; `small` turns both into sheets. |
| Layout: `splitter` (`orientation: "v"`) | Map over phase content, draggable and arrow-key operable. |
| Layout: `window` | The declarations list, the MANUAL proclamation form, the request form, the import dialog. |
| Layout: `grid` / `accordion` / `card` | Package cards are the `package-cards` widget (one card per register row); `grid` is its fallback layout. |
| `kpi` / `gauge` / `sparkline` | **Not used.** The one number (COVERED n of 10) is meaningless without the ten rows and their classes beside it, so it lives in the grid's head; a gauge would hide the gap classes the number exists to show. No time series exists to spark. |
| `chart` / `stacked-bar` / `carto` | **Not used.** The breakdown is five named classes printed in words next to the number; a bar would restate it without the reasons. |
| `filter` / `query` / `date-filter` | **Not used.** The declaration is the only slice that means anything, and it is picked from the record. |
| `data-actions` | **Not used.** The grid row's own click (preview + footprint + passport) and its *Draft request* button are the actions. |
| `bookmarks` / `share` | **Not used.** The declaration is the bookmark and it is a deep link (`?decl=…&tab=…`) written by `setUrlParam`. |
| `search` / `near-me` / `directions` / routing plugin / isochrones | **Not used.** No place search, and **no distance exists in this app** (§2.0 rule 6). |
| `measure` / `draw` / `analysis` / `weighted-overlay` / processing (buffer, hexbin, hotspot, overlay) | **Not used.** The area is the declared counties, intersected server-side by the provider's own endpoint (§4.5); nothing is buffered, drawn or aggregated, and no exposure is counted. |
| `status-bar` | The lon/lat/zoom readout bottom-right (house pattern). |
| `upload` | **Not used.** It ingests CSV/GeoJSON *features*; the compact import is a JSON register validated against §5.3's schema, read by an app-local file input, never sent anywhere. |
| `edit` / `attachment` / `elevation` | **Not used.** No edit path to any provider (HCAI's public service even advertises `Create,Delete,Update` — T13 — and is treated read-only); §5.9's optional write-back is a plain `addFeatures` to the customer's own tables, off by default. |
| `swipe` / `time-slider` plugin / animation `autoPlay` | **Not used.** Nothing is compared side by side; the windows are dates, not a scrubbed time series; self-advancing views are the watch wall's device. |
| `embed` / `video` / `image` | **Not used.** |
| App shell: `header` / `footer` | Header (title, tabs' context, declaration, exports, theme) and the notice bar. No footer. |
| App shell: `splash` | **Not used.** The ILLUSTRATIVE line is persistent, not a dismissible splash. |
| Animation (`animate`) | The ◻ → ◼ cell flip only (120 ms), off under `prefers-reduced-motion`. |
| DataSource linking (`sourceId` / `fromWidget`) | `members`, `cards`, `grid`, `matrix`, `passport` share the `compact-*` sources; the grid publishes its ten rows as an output the annex and the fallback table read. |
| `RestDataSource` | `declarations` (OpenFEMA) and `compact-*` (the register file or the import). |
| `StreamDataSource` | **Not used.** "Live" means polling at a stated cadence, never push. |
| `refreshIntervalSeconds` / `timer → refresh` | Per in-force package at its poll cadence (§3). |
| Triggers used | `rowSelect`, `buttonClick`, `categorySelect`, `featureSelect`, `timer`. (`viewChange` from the tabs drives only the URL and the map's mode, inside the house build.) |
| Triggers not used | `extentChange` (nothing recomputes on pan), `brush` / `rangeSelect` / `chartClick` (no charts), `sketchComplete` / `mapClick` (no sketch), `search`, `hover` (popups on click only), `pageChange` (one page), `countChange`. |
| Actions used | `showHide`, `refresh`, `filter`, `zoomTo`, `setUrlParam`, `navigate`, `viewInTable`, `message`, `export`. |
| Actions not used | `flash` (the footprint wash and the cell highlight are the emphasis), `panTo`, `showStatistics` (no KPI tiles), `selectByGeometry` (the area is a server-side intersection), **`updateRecord` (no write path in the loop — §5.9 is outside the bus, off by default)**. |
| Arcade `valueExpression` | **Not used.** `dde_state`, `dde_pkgcount` and `pkg` are materialised by `compact.mjs`, so the map, the grid, the passport and every export read the same value. |
| Export | **Annex PDF** (print sheet), **compact JSON**, **data request XML in EDXL-RM shape**, **incident `layers.json`** — the four formats this solution's write ruling names. |
| Theme: structured `ThemeSpec` | §2.7, measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels; LTR throughout. |
| Backend portability | Reads only — the endpoints are wherever their providers publish them. The optional write-back (§5.9) is ArcGIS-only and asserts it. |

### 2.10 New widgets — §10.3 blocks, each with a fallback that ships

All six are app-local (`<StrataApp registry={…}>` on the React path; plain modules in the house build), emit
only existing trigger types with their own `id`, read data through their `dataSource`, and are styled with
`--strata-*` tokens only.

**1 · `grant-matrix`** — packages × subscriber roles, one glyph per cell.
- *Props:* `subscribers` (role ids, column order).
- *Reads:* `compact-grants` plus the selected declaration's evaluation (from `compact.mjs`).
- *Emits:* `rowSelect` `{ layerId: "compact-packages", oids: [pkgId] }` (empty = release); `buttonClick`
  `{ action: "confirm", pkg, subscriber }`.
- *Honours:* `refresh` (re-evaluate, animate flips), `filter` (dim rows/columns not matching).
- *Fallback:* a `table` with one row per package and one text column per role holding the glyph + word
  (`◼ in force`), plus a footer `text` with the counts; confirmation through a `window` form.

**2 · `package-cards`** — the register as cards (Blue sky).
- *Props:* `drill` (boolean).
- *Emits:* `rowSelect` for a card; `buttonClick` `{ action: "drill", pkg }`.
- *Honours:* `filter`, `refresh`.
- *Fallback:* a `table` of the §2.2 columns with a *Drill now* `button` beside it acting on the adopted row.

**3 · `agreement-grid`** — the ten needs, their states and the COVERED headline (Activation).
- *Props:* `needs` (ids).
- *Emits:* `categorySelect` `{ layerId: "preview", field: "need", value: "N4" }`; `buttonClick` `{ action:
  "draftRequest", need }`. Publishes its ten evaluated rows as an output.
- *Honours:* `refresh` (re-evaluate on a new declaration or a new poll).
- *Fallback:* a `text` headline over a `table` bound `fromWidget` to the evaluator's output (need · state ·
  package · agreed cadence · basis · delivery stamp · time of record · in area · fetched · polls · reason), with a
  *Draft request* `button` acting on the adopted row.

**4 · `request-queue`** — data requests in ICS 213RR discipline (local).
- *Props:* `store: "local"`, `label`, `discipline`.
- *Emits:* `rowSelect`, `buttonClick` (save, mark sent, record answer, export XML, close).
- *Honours:* `refresh` (pre-fill from a grid row), `filter` (per declaration).
- *Fallback:* a `table` over the local requests plus a `window` form; the label, the empty state and the XML
  export are unchanged.

**5 · `withdrawal-checklist`** — grants to withdraw, provider by provider (Stand-down).
- *Emits:* `buttonClick` `{ action: "confirmWithdrawal", pkg, subscriber }`.
- *Honours:* `refresh`.
- *Fallback:* a `table` grouped by provider with a *Confirm withdrawal* `button` acting on the adopted row.

**6 · `freshness-strip`** — the header's feed summary and its drop-down.
- *Props:* `sources`. *Emits:* nothing. *Fallback:* a `text` widget re-rendered by `timer → refresh`.

### 2.11 Designed states and exports — the exact copy

**Declarations.**
- Loading: *"Reading California declarations from FEMA's record…"*
- The list footer: *"11 of 11 California declarations since 2025-01-01 · FEMA record run 2026-10-21 15:15Z ·
  fetched 15:15Z · may be up to 12 min behind (CDN cache)"*. If the query's `metadata.count` exceeds the rows
  returned: *"capped at 1,000 of 1,691 — not complete"* (T1).
- Empty: *"No federal declarations for California since 2025-01-01 in FEMA's record (fetched 15:15Z). A state
  or local proclamation can be entered by hand (MANUAL)."*
- Failed with last-good: the list stays; the strip reads *"declarations: refresh failed 15:20 — showing 15:15"*.
- Failed with nothing ever loaded: *"FEMA's declarations record did not answer at 15:20. Retrying every 60 s.
  A proclamation can be entered by hand (MANUAL)."*
- An FM row's end column: *"not published in FEMA's record (FM)"* (corrected at build: two late-2024 FM rows do carry an end, so the column never generalises).
- A MANUAL row: *"MANUAL · State proclamation · Fire · Calaveras · 2026-10-21 · entered by JM in this browser —
  not in the federal record · LOCAL — NOT SHARED"*.

**Grid rows** — each prints `glyph + STATE · need · package · provider · "agreed" cadence (basis) · "stamp"
delivery stamp (age) · "record" time of record · "in area" count · "fetched" time · "polls" cadence`, and its
reason when not covered. Exact copy:
- N2 covered: *"✓ COVERED — Incident locations · PK-02 NIFC · agreed 15 min (illustrative) · refresh stamp
  15:16Z (0 min) · record 15:13Z · 1 in Calaveras County · fetched 15:16Z · polls 5 min"*.
- N6 covered: *"✓ COVERED — Planned lane closures · PK-06 Caltrans · agreed every 5–10 min (measured) · district 10 file 15:25:37Z (2 min) · 4 in place now beginning in Calaveras County (20 records) · planned work only — emergency closures: no agreement (N7)"*.
- N4 covered, empty: *"✓ COVERED — Open shelters · PK-05 CHHS · agreed daily 07:00 PT (publisher-stated) ·
  rebuilt 2026-10-21 07:03 PDT · 0 open in Calaveras County — empty, not a gap · use: not to be aggregated"*.
- N3 not verifiable: *"◌ IN FORCE · CADENCE NOT VERIFIABLE — Evacuation zones · PK-03 Cal OES · the publisher
  states a 5-minute rebuild, but the layer's stamp moves only when a zone changes (last 2026-10-19 14:51Z) · 0
  zones in Calaveras County · PK-04 Los Angeles County: not triggered — footprint Los Angeles County"*.
- N8 not verifiable: *"◌ IN FORCE · CADENCE NOT VERIFIABLE — Damage inspections · PK-07 CAL FIRE · newest
  inspected incident 2025-11-23 · 0 inspections in Calaveras County since this declaration's incident began
  (2026-08-04); 1,282 older ones not counted"*.
- N9 not triggered: *"○ NOT TRIGGERED — Healthcare facilities · PK-08 HCAI · activates on DR or EM declarations;
  FM-5662-CA is FM · [Draft request]"*.
- N5 no agreement: *"⊘ NO AGREEMENT — Shelter capacity and occupancy · no California feed publishes it
  (California Open Shelters has no capacity fields) · [Draft request]"*.
- Stale: *"◷ STALE AGAINST AGREEMENT — Open shelters · agreed daily 07:00 PT · last rebuild 2026-10-19 07:03 PDT
  (2 d 8 h) · stale after 26 h"*.
- Not answering: *"✕ NOT ANSWERING — Power outages · refresh failed 15:31 (HTTP 503) · showing the reading
  fetched 15:16 · agreed 15 min"*.

**Grant matrix footer.** *"FM-5662-CA · in force 23 of 31 · access confirmed 0 (local) · dormant 8 ·
ILLUSTRATIVE — NO AGREEMENT EXISTS"*. A cell tooltip: *"PK-05 → SOC · in force since 2026-08-04 (FM-5662-CA) ·
open until stand-down + 14 d · not confirmed · illustrative grant"*.

**Package card / passport.** Provider · package · endpoint host · need · footprint · activation condition ·
agreed cadence **with its basis** · delivery evidence · access and use restrictions (verbatim from the item) ·
recovery tail · granted to · *"drilled: never — local to this browser"* or *"drilled 2026-10-21 15:40 by JM —
endpoint answered · OID ObjectId · 10,961 rows · stamp 2026-10-14 08:00Z"* · the chip **ILLUSTRATIVE — NO
AGREEMENT EXISTS**.

**Data requests (local).**
- Empty: *"No data requests for this declaration — local to this browser."*
- Form (ICS 213RR Requestor block, adapted): *Need* (N-id, pre-filled) · *Dataset asked for* · *From* (provider
  from the compact, or *"holder not named — enter one"*) · *Justification* (pre-filled with the gap reason) ·
  *Needed by* (date-time) · *Priority* Urgent / Routine / Low · *Requested by* (initials, role — typed; no login
  exists) · *Approved by* (Section Chief, typed). No quantity, no order lines, no reporting location, no route.
- States: `draft` → `exported` (the XML was downloaded — the app sent nothing) → `answered: fulfilled` (with an
  endpoint URL the app then probes once: it must answer `?f=json` with an `objectIdField`, and only then does the
  need show a ✓ from that endpoint, labelled *"fulfilled by request #3 — not under the compact"*) or `answered:
  declined` → `closed` (at stand-down). **A gap stays a gap until a real endpoint fills it.**
- Every row: *"#3 · N5 Shelter capacity → CHHS · Urgent · needed by 2026-10-22 12:00 · draft · JM, GIS Unit ·
  LOCAL — NOT SHARED"*.

**Data request XML** (`dde-request-<decl>-<n>.xml`) — the EDXL-RM 1.0 `RequestInformation` envelope, **borrowed**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- LOCAL — NOT SHARED. Drafted in The Compact; nothing was sent. EDXL-RM 1.0 has no message for requesting a
     dataset: this uses the RequestInformation envelope as a carrier and does NOT claim EDXL-RM conformance for a
     data request. Not the agreement of record; not a resource order. -->
<RequestInformation xmlns="urn:oasis:names:tc:emergency:EDXL:RM:1.0:msg" xmlns:rm="urn:oasis:names:tc:emergency:EDXL:RM:1.0">
  <MessageID>dde-FM-5662-CA-3</MessageID>
  <SentDateTime>2026-10-21T15:42:00-07:00</SentDateTime>
  <MessageContentType>RequestInformation</MessageContentType>
  <MessageDescription>Data request (ICS 213RR discipline) under declaration FM-5662-CA: N5 Shelter capacity and occupancy</MessageDescription>
  <OriginatingMessageID>dde-FM-5662-CA-3</OriginatingMessageID>
  <IncidentInformation><rm:IncidentDescription>FM-5662-CA GANN FIRE — Calaveras County</rm:IncidentDescription></IncidentInformation>
  <ContactInformation><rm:ContactDescription>JM, GIS Unit (typed in the browser)</rm:ContactDescription><rm:ContactRole>Sender</rm:ContactRole></ContactInformation>
  <!-- need · dataset · from · justification · needed-by · priority · requested-by · approved-by as ResourceInformation/Resource/Description text -->
</RequestInformation>
```

The element names above are the EDXL-RM 1.0 message elements; the builder checks each against the OASIS
specification text before shipping (§6.2) and drops any it cannot find rather than inventing one.
*Corrected at build (2026-10-22):* the first draft of this block used `SenderID` and `DateTimeSent`, which are EDXL-DE
envelope names and do not occur in the EDXL-RM 1.0 (errata) text; RM's are `SentDateTime` and `ContactInformation`
(`rm:ContactRole` *Sender*), and §3.8.3 makes `OriginatingMessageID` and `ContactInformation` mandatory.

**Stand-down.**
- Ended, past tails: *"Access to withdraw: 17 grants across 4 providers, each past its recovery tail (earliest
  2026-06-12, latest 2026-06-28). The app revokes nothing — each provider withdraws access in its own platform."*
- No end in the record: *"FEMA's record publishes no incident end for FM-5662-CA (no FM declaration since 2025
  carries one). Enter a stand-down date by hand — it will be labelled MANUAL."* + date input.
- Within tail: *"Within recovery tail — <n> grants, withdraw by <date>"*.
- Each checklist row: *"Caltrans · PK-06 Planned lane closures → REG · in force 2026-05-25 – 2026-06-12 · past
  tail — withdraw · [Confirm withdrawal]"*; once confirmed *"▨✓ withdrawal confirmed 2026-10-21 15:50 by JM —
  LOCAL — NOT SHARED"*.

**After-action data annex (print sheet → PDF).**
- Banner, top and bottom of every page: **"ANNEX — NOT THE AGREEMENT OF RECORD · ILLUSTRATIVE COMPACT, NO
  AGREEMENT EXISTS · prepared in The Compact · LOCAL — NOT SHARED"**.
- 1 Declaration: string, title, type, incident type, declared areas, dates; source line *"FEMA
  DisasterDeclarationsSummaries v2, run <rundate>"* or *"MANUAL — entered by <initials>, not in the federal
  record"*.
- 2 Who shared what with whom, when: every grant in force — provider · package · subscriber · from · to (end +
  tail, or stand-down, or *"open"*) · access confirmed (local, by whom, when) · withdrawal confirmed (local).
- 3 How fresh: per package, what **this browser** observed while open — first and last poll, number of polls,
  delivery-stamp age min / median / max against `staleAfter`, failed polls; *"not observed by this browser"* for
  any period it was closed. Never interpolated.
- 4 Gaps and requests: the ten needs' final states; every request with its states and answers.
- 5 Drills: local drill records, or *"no drills recorded in this browser"*.
- Footer: the notice-bar text verbatim; data attributions; *"No distances are stated in this annex. It is offered
  as an annex to the AAR/IP, not as one."*

**Compact JSON** (`dde-compact-<yyyymmddThhmm>.json`):

```jsonc
{
  "format": "dde-compact/1",
  "notice": "LOCAL — NOT SHARED. ILLUSTRATIVE COMPACT — NO AGREEMENT EXISTS. Not the agreement of record, not an access-control system, not the declaration of record. Prepared in a browser; nothing was sent anywhere.",
  "exportedAt": "2026-10-21T15:55:00-07:00",
  "compact": { "source": "illustrative" , "members": [ "…" ], "subscribers": ["OA","REG","SOC","JFO"],
               "needs": [ "N1…N10" ], "packages": [ { "id": "PK-05", "provider": "CHHS", "endpoint": "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0",
                 "need": "N4", "footprint": "statewide", "activation": { "incidentTypes": "any", "declarationTypes": ["DR","EM","FM","STATE","LOCAL"] },
                 "cadence": { "text": "daily at 07:00 PT", "basis": "publisher-stated" }, "evidence": "dataLastEditDate", "staleAfterMinutes": 1560,
                 "accessRights": "public", "useRestriction": "This data is provided AS-IS This data is not to be aggregated", "recoveryTailDays": 14,
                 "grantedTo": ["OA","REG","SOC","JFO"] } ] },
  "declaration": { "source": "openfema", "femaDeclarationString": "FM-5662-CA", "declarationType": "FM", "incidentType": "Fire", "fips": ["009"], "declarationDate": "2026-08-04", "incidentEndDate": null },
  "evaluation":  [ { "need": "N4", "state": "COVERED", "pkg": "PK-05", "deliveryStamp": "2026-10-21T14:03:28Z", "timeOfRecord": null, "inArea": 0, "fetchedAt": "…" } ],
  "local": { "confirmations": [], "drills": [], "requests": [], "withdrawals": [], "manualDeclarations": [], "observations": [] }
}
```

The package and declaration values above are the ones §4 returned; the `local` arrays are empty until an
operator writes to them. **Import** accepts this format (validated field by field; a package whose endpoint does
not answer `?f=json` is imported but marked *"endpoint not verified"*).

**Incident `layers.json`** (`dde-layers-<decl>.json`): ESRI Web Map JSON, EPSG:4326, `baseMap` = the catalog's
`vt-gray`, one `operationalLayers` entry per **in-force ArcGIS package** with its `url`, a `definitionExpression`
for its where-clause, and a `description` carrying the passport and *"ILLUSTRATIVE — NO AGREEMENT EXISTS · LOCAL —
NOT SHARED"*. PK-06 (Caltrans LCS JSON) is not a web-map layer type and is listed instead: *"+1 in-force package
not exportable as a web-map layer — Caltrans LCS (JSON), listed in the annex"*. Never silently dropped.

## 3. Data sources

Every source the app binds, with the trap that governs it (numbered in §4). All are **keyless**, all answer a
browser request with CORS, all were probed on 2026-10-21. Everything is reprojected to EPSG:4326 on the way in
(`outSR=4326`). **The OID is read from each layer's own metadata at boot — never assumed** (T17: `OBJECTID` on
most, `ObjectId` on HCAI). Every polygon query is a **`POST`** (T7).

### 3.1 The trigger and the geography

| Role | Authority | URL | Fields used | Vintage / time field | Poll | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| **Declarations** (the trigger) | FEMA — OpenFEMA `DisasterDeclarationsSummaries` v2 (the federal record; read, not interpreted) | `https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries` with `$filter=state eq 'CA' and declarationDate ge '<24 months ago>'`, `$orderby=declarationDate desc`, `$top=1000`, `$count=true` | `disasterNumber`, `femaDeclarationString`, `declarationType`, `incidentType`, `declarationTitle`, `declarationDate`, `incidentBeginDate`, `incidentEndDate`, `designatedArea`, `fipsCountyCode`, `designatedIncidentTypes`; `metadata.count`, `metadata.rundate` | date-only fields (`T00:00:00.000Z`); stated refresh every 20 min; CDN `max-age` 461–738 s | 15 min | `200` with `[]` → the designed empty list | T1 T2 T3 T4 T5 |
| **County geometry** (declared area; footprints) | California State Geoportal — `Boundaries/CA_Counties` | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County`, `FIPS` (3-digit string), geometry | static (no `editingInfo`); 58 rows, one page | once per session | — | T5 T6 T19 |
| **Caltrans districts** (which LCS files a declared area needs) | Caltrans — `CHboundary/District_Tiger_Lines` | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0` | `DISTRICT` | static | once per declaration | — | T11 |

### 3.2 The package endpoints (the illustrative compact — §2.2)

| Pkg | Role | Authority | URL | Fields used | Delivery stamp · time of record | Poll (in force only) | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|
| PK-01 | N1 fire perimeters | CAL FIRE (FIRIS + intel flights + WFIGS, combined) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0` — where `displayStatus='Active'` | `incident_name`, `source`, `poly_DateCurrent`, `area_acres`, `displayStatus` | no delivery stamp (writes on change) · record = max `poly_DateCurrent` | 10 min | `count 0` in the declared area — *"no active perimeter in Calaveras County"* | T7 T16 |
| PK-02 | N2 incident locations | NIFC / WFIGS | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0` — where `POOState='US-CA'` | `IncidentName`, `POOCounty`, `IncidentTypeCategory`, `ModifiedOnDateTime_dt` | stamp = the count query's `Last-Modified` (= `dataLastEditDate`; refresh job, ~10 min, no data change) · record = max `ModifiedOnDateTime_dt` | 5 min | `count 0` in area | T7 T8 |
| PK-03 | N3 evacuation zones | Cal OES — California Evacuation Aggregation Layer | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0` | `ZONE_ID`, `STATUS`, `COUNTY`, `EDIT_DATE`, `EditDate` | no delivery stamp (writes on change, though it states 5 min) · record = max `EditDate` (aggregator write); `EDIT_DATE` printed per zone | 5 min; a drop to 0 is re-read once after 15 s | `count 0` in area — *"no zones in effect"* | T9 |
| PK-04 | N3 evacuation zones (LA County) | Los Angeles County OA EOC GIS unit — Genasys alert & warning areas (view) | `https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/GENASYS_Alert_Warning_Area_NEW_view/FeatureServer/0` | geometry; status fields read from `?f=json` at boot (layer empty on probe day) | no delivery stamp · record = `editingInfo.dataLastEditDate` | 5 min | `count 0` — a true empty state | T15 |
| PK-05 | N4 open shelters | CHHS — California Open Shelters (congregate + TEPs, open as of the previous day) | `https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0` | `name`, `address`, `city`, `county`, `site_type`, `report_date` | stamp = the count query's `Last-Modified` (daily rebuild ~07:03 PDT, written with 0 rows) · record = max `report_date` (null when empty) | 60 min | `count 0`, extent null — **a real empty state** | T10 |
| PK-06 | N6 planned lane closures | Caltrans Lane Closure System | `https://cwwp2.dot.ca.gov/data/d{N}/lcs/lcsStatusD{NN}.json` — only the districts the declared counties touch | `lcs.location.begin.beginCounty/beginLatitude/beginLongitude/beginRoute`, `lcs.closure.typeOfClosure/typeOfWork/facility/lanesClosed`, `lcs.closure.code1097.isCode1097` / `code1098.isCode1098` / `code1022.isCode1022` (strings `"true"`/`"false"`), `recordTimestamp.recordEpoch` | stamp = HTTP `Last-Modified` of each district file (oldest wins) · record = max `recordEpoch` (UTC **seconds**, strings) | 5 min | 0 in place now beginning in the declared counties | T11 |
| PK-07 | N8 damage inspections | CAL FIRE DINS master (`POSTFIRE_MASTER_DATA_SHARE`, 2013–) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0` | `INCIDENTNAME`, `INCIDENTSTARTDATE`, `DAMAGE` | no delivery stamp (per campaign) · record = max `INCIDENTSTARTDATE` | 60 min | 0 inspections in area with `INCIDENTSTARTDATE >=` the declaration's `incidentBeginDate` | T12 |
| PK-08 | N9 healthcare facilities | HCAI — Current Healthcare Facility Listing | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` — where `LATITUDE <> 0` | `FACILITY_NAME`, `FACILITY_LEVEL_DESC`, `LICENSE_CATEGORY_DESC`, `COUNTY_NAME`, `ER_SERVICE_LEVEL_DESC` | stamp = the count query's `Last-Modified` · no record time | 60 min | `count 0` in area | T13 |
| PK-09 | N10 power outages | Cal OES — Statewide Power Outages (Public View), incidents | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0` | `UtilityCompany`, `StartDate`, `ImpactedCustomers`, `County`, `OutageStatus`, `OutageType` | stamp = the count query's `Last-Modified` (15 min; the layer `?f=json` lags — T21) · record = max `StartDate` | 5 min | `count 0` in area | T14 |

**Attribution line** (map credits, annex footer): *FEMA OpenFEMA · California State Geoportal · CAL FIRE · NIFC/WFIGS ·
Cal OES · Los Angeles County OA · CHHS · Caltrans · HCAI · basemap © its provider (from the catalog's own credit).*

**Licences, as the items state them** (§4.3). FIRIS and DINS: the State of California and CAL FIRE make no
representations or warranties regarding accuracy. WFIGS: NIFC shall not be held liable for improper or incorrect
use. Cal OES evacuation and outages: *"Public Use · for use by Cal OES personnel and supporting partners to conduct
emergency management operations"*. CHHS Open Shelters: *"provided AS-IS · not to be aggregated"* — so its rows are
previewed alone and never merged into another dataset or count. LA County: *"for informational purposes"*. HCAI:
no licence text on the item; attribution to HCAI is given. These texts are the packages' `useRestriction` (§2.2).

### 3.3 Considered and not bound — each with its reason

| Feed | Why not | Shown in the app as |
|---|---|---|
| WFIGS Interagency Perimeters Current | 8 California perimeters against FIRIS's 60 active; FIRIS is the state's denser perimeter lane, and one perimeter package keeps N1 honest | not shown |
| CAL FIRE `Genasys_Evacuation_Zone_Live_Feed` (LA) | Named "Live_Feed", but a May-2025 snapshot of 3,084 zones (T15) | not shown |
| Cal OES `Combined_Statewide_Evacuation_Layer_view` | Frozen at 2025-01-08 | not shown |
| FEMA ESF-6 `NSS/OpenShelters` | National; carries capacity for one California row — a package built on it would claim N5 coverage it cannot give | N5 reason line |
| Cal OES `CalOESShelters3`, CDSS `Active_Shelter_Sites_View` | Frozen 2019 / 2023 snapshots | not shown |
| Cal OES Power Outage **Areas** (`/1`) | Polygons for PG&E only; the statewide signal is the incidents layer (`/0`) | not shown |
| CHP CAD / QuickMap emergency closures | No keyless, browser-readable feed | N7 *"no agreement"* with its reason |
| Cal OES `Hospitals` | Token-gated — not substituted; HCAI is a different, open listing | not shown |
| OpenFEMA FEMA-web declarations and other OpenFEMA sets | `DisasterDeclarationsSummaries` already carries every field the trigger needs | not shown |
| Cal OES mutual-aid regions | Would let REG resolve to a named region; the subscriber columns are roles, and routing is the mutual-aid board's device | not shown |

## 4. Verify each source first (terminal)

Every block below is **literal terminal output**, run on 2026-10-21 from a Windows workstation (Git-Bash, curl,
Python 3.12 `urllib`; `python3` below is `python` on that terminal). Blocks marked **re-probe** were run for this
recipe at 15:15–15:30Z with the script in §4.0; blocks marked **shared probe** are the category's probe of the same
day (10:55–12:47Z), pasted verbatim because they carry identity, field population and liveness this recipe relies
on. Every CORS probe sent `Origin: http://localhost:8041`. Traps are numbered **T1…T21** inline; §4.7 indexes
them.

### 4.0 The re-probe script

Save as `dde_probe.py` and run `python3 -I dde_probe.py t0`, then `python3 -I dde_probe.py t1` at least ten minutes
later (the two reads are what tell a refresh stamp from an on-change stamp), and `python3 -I dde_probe.py area` for
§4.5. The `curl` lines printed with each block reproduce the decisive calls one at a time.

```python
"""The Compact — re-probe (2026-10-21): OpenFEMA trigger, county join, delivery stamps, declared-area counts. Literal output to stdout."""
import json, sys, time, hashlib, urllib.request, urllib.parse, datetime as D
from collections import defaultdict, Counter

ORIGIN = "http://localhost:8041"
UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0 Safari/537.36"

def now(): return D.datetime.now(D.UTC).strftime("%Y-%m-%dT%H:%M:%SZ")
def iso(ms):
    if ms is None: return None
    return D.datetime.fromtimestamp(ms/1000, D.UTC).strftime("%Y-%m-%dT%H:%M:%SZ")

def get(url, params=None, method="GET", timeout=60):
    if params: url = url + ("&" if "?" in url else "?") + urllib.parse.urlencode(params)
    req = urllib.request.Request(url, method=method, headers={"User-Agent": UA, "Origin": ORIGIN})
    t = time.time()
    try:
        with urllib.request.urlopen(req, timeout=timeout) as r:
            body = r.read(); h = {k.lower(): v for k, v in r.headers.items()}
            return r.status, h, body, time.time()-t
    except urllib.error.HTTPError as e:
        return e.code, {k.lower(): v for k, v in e.headers.items()}, e.read(), time.time()-t

def j(url, params=None):
    s, h, b, dt = get(url, params)
    try: return s, h, json.loads(b), len(b)
    except Exception: return s, h, {"_raw": b[:200].decode("utf8", "replace")}, len(b)

def H(title): print(f"\n### {title}  {now()}")

FEMA = "https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries"
COUNTIES = "https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0"

def openfema():
    H("DDE-1 · OpenFEMA DisasterDeclarationsSummaries v2 — CA declarations since 2025-01-01, grouped by disasterNumber")
    sel = "disasterNumber,femaDeclarationString,declarationType,incidentType,declarationTitle,declarationDate,incidentBeginDate,incidentEndDate,disasterCloseoutDate,designatedArea,fipsStateCode,fipsCountyCode,designatedIncidentTypes,declarationRequestNumber,lastRefresh,id"
    s, h, d, n = j(FEMA, {"$filter": "state eq 'CA' and declarationDate ge '2025-01-01T00:00:00.000Z'", "$select": sel, "$orderby": "declarationDate desc", "$top": "1000"})
    rows = d.get("DisasterDeclarationsSummaries", [])
    print(f"status {s} bytes {n} rows {len(rows)} cache-control {h.get('cache-control')!r} ACAO {h.get('access-control-allow-origin')!r}")
    print("metadata", json.dumps({k: d.get('metadata', {}).get(k) for k in ('skip','top','count','filter','rundate')}))
    g = defaultdict(list)
    for r in rows: g[r["disasterNumber"]].append(r)
    for num, rs in sorted(g.items(), key=lambda kv: kv[1][0]["declarationDate"], reverse=True):
        r = rs[0]
        cs = sorted({x["fipsCountyCode"] + ":" + x["designatedArea"] for x in rs})
        print(f" {r['femaDeclarationString']:<11} {r['declarationType']} {r['incidentType']:<9} {r['declarationTitle'][:28]:<28} decl {r['declarationDate'][:10]} begin {str(r['incidentBeginDate'])[:10]} end {str(r['incidentEndDate'])[:10]} closeout {str(r['disasterCloseoutDate'])[:10]} types {r['designatedIncidentTypes']!r} areas {len(rs)} {cs[:4]}{' +'+str(len(cs)-4)+' more' if len(cs)>4 else ''}")
    ends = Counter("end set" if r["incidentEndDate"] else "end null" for r in rows)
    clos = Counter("closeout set" if r["disasterCloseoutDate"] else "closeout null" for r in rows)
    print("rows incidentEndDate:", dict(ends), "| disasterCloseoutDate:", dict(clos))
    print("lastRefresh distinct:", sorted({r['lastRefresh'] for r in rows})[:3])
    return rows

def openfema_paging():
    H("DDE-1b · OpenFEMA page size — CA, all years, no $top vs $top=10000, and $count")
    s, h, d, n = j(FEMA, {"$filter": "state eq 'CA'", "$select": "id"})
    print(f"no $top          -> status {s} returned {len(d.get('DisasterDeclarationsSummaries', []))} metadata.top {d.get('metadata',{}).get('top')!r} count {d.get('metadata',{}).get('count')!r}")
    s, h, d, n = j(FEMA, {"$filter": "state eq 'CA'", "$select": "id", "$count": "true", "$top": "1"})
    print(f"$count=true $top=1 -> status {s} returned {len(d.get('DisasterDeclarationsSummaries', []))} metadata.count {d.get('metadata',{}).get('count')!r}")
    s, h, d, n = j(FEMA, {"$filter": "state eq 'CA'", "$select": "id", "$top": "10000"})
    print(f"$top=10000       -> status {s} returned {len(d.get('DisasterDeclarationsSummaries', []))}")
    s, h, d, n = j(FEMA, {"$filter": "state eq 'CA' and declarationDate ge '2099-01-01T00:00:00.000Z'"})
    print(f"empty (2099)     -> status {s} rows {d.get('DisasterDeclarationsSummaries')!r}")
    s, h, b, dt = get(FEMA, {"$filter": "state eq 'CA'", "$top": "1"}, method="OPTIONS")
    print(f"OPTIONS          -> status {s} ACAO {h.get('access-control-allow-origin')!r} methods {h.get('access-control-allow-methods')!r}")

def counties_join(rows):
    H("DDE-2 · County join — OpenFEMA fipsCountyCode -> CA_Counties.FIPS")
    s, h, d, n = j(COUNTIES + "/query", {"where": "1=1", "outFields": "County,FIPS", "returnGeometry": "false", "f": "json"})
    feats = [f["attributes"] for f in d.get("features", [])]
    fips = {f["FIPS"]: f["County"] for f in feats}
    print(f"CA_Counties rows {len(feats)} · FIPS lengths {sorted(Counter(len(x) for x in fips))} · sample {list(fips.items())[:3]}")
    codes = Counter(r["fipsCountyCode"] for r in rows)
    matched = {c: n for c, n in codes.items() if c in fips}
    unmatched = {c: n for c, n in codes.items() if c not in fips}
    print(f"OpenFEMA CA rows since 2025: distinct county codes {len(codes)} · matched {len(matched)} ({sum(matched.values())} rows) · unmatched {unmatched}")
    bad = [(r['femaDeclarationString'], r['designatedArea'], fips.get(r['fipsCountyCode'])) for r in rows
           if r['fipsCountyCode'] in fips and fips[r['fipsCountyCode']].lower() not in r['designatedArea'].lower()]
    print("name disagreements (designatedArea vs County):", bad[:5] or "none")
    s, h, d, n = j(COUNTIES + "/query", {"where": "FIPS IN ('009','109')", "outFields": "County,FIPS", "returnGeometry": "true", "outSR": "4326", "maxAllowableOffset": "0.005", "f": "geojson"})
    for f in d.get("features", []):
        g = f["geometry"]; ring = g["coordinates"][0] if g["type"] == "Polygon" else g["coordinates"][0][0]
        xs = [p[0] for p in ring]; ys = [p[1] for p in ring]
        print(f"  {f['properties']['County']} FIPS {f['properties']['FIPS']} {g['type']} vertices {len(ring)} bbox [{min(xs):.4f}, {min(ys):.4f}, {max(xs):.4f}, {max(ys):.4f}]")
    s, h, d, n = j(COUNTIES + "/query", {"where": "FIPS='999'", "outFields": "County", "f": "json"})
    print(f"  FIPS='999' -> {json.dumps(d)[:160]}")

CAL_BBOX = None
PKGS = [
  # id, label, url, kind, time-of-record expression, where, extra
  ("P-FIRIS", "CAL FIRE · FIRIS combined perimeters", "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0", "arcgis", "poly_DateCurrent", "displayStatus='Active'"),
  ("P-WFIGS", "NIFC · WFIGS incident locations (CA)", "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0", "arcgis", "ModifiedOnDateTime_dt", "POOState='US-CA'"),
  ("P-EVAC", "Cal OES · evacuation aggregation", "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0", "arcgis", "EditDate", "1=1"),
  ("P-LAEVAC", "LA County OA · Genasys alert/warning areas", "https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/GENASYS_Alert_Warning_Area_NEW_view/FeatureServer/0", "arcgis", None, "1=1"),
  ("P-SHELT", "CHHS · California Open Shelters", "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0", "arcgis", "report_date", "1=1"),
  ("P-DINS", "CAL FIRE · DINS master", "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0", "arcgis", "INCIDENTSTARTDATE", "1=1"),
  ("P-HCAI", "HCAI · healthcare facility listing", "https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0", "arcgis", None, "1=1"),
  ("P-OUT", "Cal OES · power outage incidents", "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0", "arcgis", "StartDate", "1=1"),
  ("P-CNTY", "CA Geoportal · county boundaries", COUNTIES, "arcgis", None, "1=1"),
  ("P-LCS", "Caltrans · LCS district 10 (Calaveras)", "https://cwwp2.dot.ca.gov/data/d10/lcs/lcsStatusD10.json", "lcs", None, None),
]
CALAVERAS = "-120.995,37.832,-120.019,38.510"   # filled from DDE-2 bbox at run time if available

def item_cadence(item_id):
    s, h, d, n = j(f"https://www.arcgis.com/sharing/rest/content/items/{item_id}", {"f": "json"})
    import re, html
    txt = html.unescape(re.sub("<[^>]+>", " ", (d.get("description") or "") + " " + (d.get("snippet") or "")))
    hits = re.findall(r"[^.]{0,90}\b(?:updated?|refresh\w*|daily|hourly|every \d+ ?(?:min\w*|hours?|seconds?)|minutes?|real-?time)\b[^.]{0,90}", txt, re.I)
    lic = re.sub(r"\s+", " ", html.unescape(re.sub("<[^>]+>", " ", d.get("licenseInfo") or "")))[:140]
    return d.get("title"), d.get("owner"), [re.sub(r"\s+", " ", x).strip() for x in hits[:2]], lic

def heartbeat(tag):
    H(f"DDE-3 · package-endpoint heartbeats — read {tag}")
    out = {}
    for pid, label, url, kind, tf, where in PKGS:
        if kind == "lcs":
            s, h, b, dt = get(url)
            sha = hashlib.sha1(b).hexdigest()[:12]
            try:
                d = json.loads(b); recs = d.get("data", [])
                newest = max(int(r["lcs"]["recordTimestamp"]["recordEpoch"]) for r in recs) if recs else None
                cal = sum(1 for r in recs if (r["lcs"]["location"]["begin"].get("beginCounty") or "").lower().startswith("calaveras"))
            except Exception as e:
                recs, newest, cal = [], None, f"parse error {e}"
            print(f" {pid:<9} {status_word(s)} {s} Last-Modified {h.get('last-modified')!r} ETag {h.get('etag')!r} bytes {len(b)} rows {len(recs)} newest recordEpoch {iso(newest*1000) if newest else None} beginCounty~Calaveras {cal} ACAO {h.get('access-control-allow-origin')!r} sha1 {sha}")
            out[pid] = (h.get('last-modified'), sha); continue
        s, h, meta, n = j(url, {"f": "json"})
        if "error" in meta or s != 200:
            print(f" {pid:<9} FAILED {s} {json.dumps(meta)[:160]}"); out[pid] = None; continue
        ei = meta.get("editingInfo") or {}
        oid = meta.get("objectIdField")
        s2, h2, cnt, _ = j(url + "/query", {"where": where, "returnCountOnly": "true", "f": "json"})
        mx = None
        if tf:
            s3, h3, st, _ = j(url + "/query", {"where": where, "outStatistics": json.dumps([{"statisticType": "max", "onStatisticField": tf, "outStatisticFieldName": "mx"}]), "f": "json"})
            try: mx = iso(st["features"][0]["attributes"]["mx"])
            except Exception: mx = "stat error " + json.dumps(st)[:120]
        s4, h4, inbox, _ = j(url + "/query", {"where": where, "geometry": CALAVERAS, "geometryType": "esriGeometryEnvelope", "inSR": "4326", "spatialRel": "esriSpatialRelIntersects", "returnCountOnly": "true", "f": "json"})
        print(f" {pid:<9} live 200 oid {oid!r} lastEdit {iso(ei.get('lastEditDate'))} dataLastEdit {iso(ei.get('dataLastEditDate'))} count[{where}] {cnt.get('count', cnt)} max {tf}={mx} in-Calaveras-bbox {inbox.get('count', json.dumps(inbox)[:90])} ACAO {h.get('access-control-allow-origin')!r} Last-Modified {h2.get('last-modified')!r}")
        out[pid] = (iso(ei.get('dataLastEditDate')), mx, cnt.get('count'))
    return out

def status_word(s): return "live" if s == 200 else "FAILED"

def items():
    H("DDE-4 · what each publisher states about its own cadence (item description) and licence")
    for pid, item in [("P-FIRIS","025fb2ea05f14890b2b11573341b5b18"),("P-WFIGS","4181a117dc9e43db8598533e29972015"),("P-SHELT","bfd0e199693249509b181f53de26c28f"),("P-OUT","439afad071eb4754903906aff1946719")]:
        t, o, hits, lic = item_cadence(item)
        print(f" {pid:<9} {t!r} owner {o} · cadence text {hits or 'none stated'} · licence {lic!r}")
    for pid, url in [("P-EVAC", PKGS[2][2]), ("P-LAEVAC", PKGS[3][2]), ("P-DINS", PKGS[5][2]), ("P-HCAI", PKGS[6][2]), ("P-CNTY", COUNTIES)]:
        s, h, meta, n = j(url, {"f": "json"})
        iid = meta.get("serviceItemId")
        if not iid: print(f" {pid:<9} no serviceItemId"); continue
        t, o, hits, lic = item_cadence(iid)
        print(f" {pid:<9} {t!r} owner {o} · cadence text {hits or 'none stated'} · licence {lic!r}")

def post(url, data):
    body = urllib.parse.urlencode(data).encode()
    req = urllib.request.Request(url, data=body, method="POST", headers={"User-Agent": UA, "Origin": ORIGIN, "Content-Type": "application/x-www-form-urlencoded"})
    try:
        with urllib.request.urlopen(req, timeout=60) as r:
            return r.status, {k.lower(): v for k, v in r.headers.items()}, json.loads(r.read())
    except urllib.error.HTTPError as e:
        return e.code, {k.lower(): v for k, v in e.headers.items()}, {"_raw": e.read()[:120].decode("utf8", "replace")}

def area():
    H("DDE-5 · declared-area counts — Calaveras (FIPS 009) polygon, esriGeometryPolygon inSR 4326, spatialRel intersects")
    s, h, d, n = j(COUNTIES + "/query", {"where": "FIPS='009'", "outFields": "County,FIPS", "returnGeometry": "true", "outSR": "4326", "maxAllowableOffset": "0.005", "f": "json"})
    geom = d["features"][0]["geometry"]; geom["spatialReference"] = {"wkid": 4326}
    gj = json.dumps(geom, separators=(",", ":"))
    print(f"Calaveras rings {len(geom['rings'])} vertices {sum(len(r) for r in geom['rings'])} geometry JSON chars {len(gj)}")
    for pid, label, url, kind, tf, where in PKGS:
        if kind != "arcgis" or pid == "P-CNTY": continue
        q = {"where": where, "geometry": gj, "geometryType": "esriGeometryPolygon", "inSR": "4326", "spatialRel": "esriSpatialRelIntersects", "returnCountOnly": "true", "f": "json"}
        s, h, r = post(url + "/query", q)
        full = "?" + urllib.parse.urlencode(q)
        gs, gh, gb, _ = get(url + "/query" + full)
        print(f" {pid:<9} POST {s} {json.dumps(r)[:90]:<40} ACAO {h.get('access-control-allow-origin')!r} | GET url chars {len(url + '/query' + full)} -> {gs} {gh.get('content-type','')[:24]!r} {gb[:60]!r}")
    DIST = "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0"
    s, h, r = post(DIST + "/query", {"where": "1=1", "geometry": gj, "geometryType": "esriGeometryPolygon", "inSR": "4326", "spatialRel": "esriSpatialRelIntersects", "outFields": "DISTRICT", "returnGeometry": "false", "f": "json"})
    print(f" Caltrans districts intersecting Calaveras: POST {s} {[f['attributes'] for f in r.get('features', [])]}")
    H("DDE-5b · declared-area counts — Orange (FIPS 059), the stand-down reference declaration EM-3646-CA")
    s, h, d, n = j(COUNTIES + "/query", {"where": "FIPS='059'", "outFields": "County,FIPS", "returnGeometry": "true", "outSR": "4326", "maxAllowableOffset": "0.005", "f": "json"})
    g2 = d["features"][0]["geometry"]; g2["spatialReference"] = {"wkid": 4326}; gj2 = json.dumps(g2, separators=(",", ":"))
    print(f"Orange rings {len(g2['rings'])} vertices {sum(len(r) for r in g2['rings'])} geometry JSON chars {len(gj2)}")
    s, h, r = post(DIST + "/query", {"where": "1=1", "geometry": gj2, "geometryType": "esriGeometryPolygon", "inSR": "4326", "spatialRel": "esriSpatialRelIntersects", "outFields": "DISTRICT", "returnGeometry": "false", "f": "json"})
    print(f" Caltrans districts intersecting Orange: POST {s} {[f['attributes'] for f in r.get('features', [])]}")

    H("DDE-6 · Caltrans LCS d10 — records beginning in Calaveras County, in place now (code1097 true, code1098/code1022 false)")
    s, h, b, dt = get("https://cwwp2.dot.ca.gov/data/d10/lcs/lcsStatusD10.json")
    d = json.loads(b); recs = d["data"]
    r0 = recs[0]["lcs"]
    print("status", s, "Last-Modified", h.get("last-modified"), "rows", len(recs))
    print("record keys:", sorted(r0.keys())); print("closure keys:", sorted(r0["closure"].keys())[:30])
    def flags(c):
        cl = c["closure"]
        return {k: cl.get(k, {}).get(k + "Flag") if isinstance(cl.get(k), dict) else cl.get(k) for k in ("code1097", "code1098", "code1022")}
    cal = [r["lcs"] for r in recs if (r["lcs"]["location"]["begin"].get("beginCounty") or "").lower().startswith("calaveras")]
    print("beginCounty values (top):", sorted({(r['lcs']['location']['begin'].get('beginCounty') or '') for r in recs})[:12])
    print("Calaveras rows", len(cal), "| sample code fields:", json.dumps({k: r0["closure"].get(k) for k in ("code1097","code1098","code1022")}))
    def is_true(v):
        if isinstance(v, dict): v = next(iter(v.values()), None)
        return str(v).lower() == "true"
    inplace = [c for c in cal if is_true(c["closure"].get("code1097")) and not is_true(c["closure"].get("code1098")) and not is_true(c["closure"].get("code1022"))]
    print("Calaveras in place now:", len(inplace))
    for c in inplace[:3]:
        b_ = c["location"]["begin"]; print("  ", b_.get("beginRoute"), b_.get("beginLocationName"), c["closure"].get("typeOfClosure"), c["closure"].get("typeOfWork"))


if __name__ == "__main__":
    which = sys.argv[1] if len(sys.argv) > 1 else "t0"
    if which == "t0":
        rows = openfema(); openfema_paging(); counties_join(rows); items(); heartbeat("t0")
    elif which == "t1":
        heartbeat("t1")
    elif which == "area":
        area()
```

### 4.1 The trigger — FEMA's declarations record (re-probe + shared probe)

```bash
F="https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries"
curl -s -G "$F" --data-urlencode "\$filter=state eq 'CA' and declarationDate ge '2025-01-01T00:00:00.000Z'" \
  --data-urlencode '$orderby=declarationDate desc' --data-urlencode '$top=1000' -D - | head -20
curl -s -G "$F" --data-urlencode "\$filter=state eq 'CA'" --data-urlencode '$select=id' | python3 -I -c "import sys,json;d=json.load(sys.stdin);print(len(d['DisasterDeclarationsSummaries']),d['metadata']['top'],d['metadata']['count'])"
curl -s -G "$F" --data-urlencode "\$filter=state eq 'CA'" --data-urlencode '$select=id' --data-urlencode '$count=true' --data-urlencode '$top=1' | python3 -I -c "import sys,json;print(json.load(sys.stdin)['metadata']['count'])"
```

```
### DDE-1 · OpenFEMA DisasterDeclarationsSummaries v2 — CA declarations since 2025-01-01, grouped by disasterNumber  2026-10-21T15:15:25Z
status 200 bytes 6819 rows 11 cache-control 'public, max-age=738' ACAO '*'
metadata {"skip": 0, "top": 1000, "count": 0, "filter": "state eq 'CA' and declarationDate ge '2025-01-01T00%3A00%3A00.000Z'", "rundate": "2026-10-21T15:15:26.664Z"}
 FM-5662-CA  FM Fire      GANN FIRE                    decl 2026-08-04 begin 2026-08-04 end None closeout None types 'R' areas 1 ['009:Calaveras (County)']
 FM-5652-CA  FM Fire      DOVE FIRE                    decl 2026-07-26 begin 2026-07-26 end None closeout None types 'R' areas 1 ['109:Tuolumne (County)']
 EM-3646-CA  EM Chemical  CHEMICAL RELEASE             decl 2026-05-25 begin 2026-05-21 end 2026-05-29 closeout None types 'L' areas 1 ['059:Orange (County)']
 FM-5636-CA  FM Fire      BAIN FIRE                    decl 2026-05-20 begin 2026-05-19 end None closeout None types 'R' areas 1 ['065:Riverside (County)']
 FM-5635-CA  FM Fire      SANDY FIRE                   decl 2026-05-18 begin 2026-05-18 end None closeout None types 'R' areas 1 ['111:Ventura (County)']
 FM-5612-CA  FM Fire      2-7 FIRE                     decl 2025-09-03 begin 2025-09-02 end None closeout None types 'R' areas 1 ['009:Calaveras (County)']
 FM-5605-CA  FM Fire      CANYON FIRE                  decl 2025-08-08 begin 2025-08-07 end None closeout None types 'R' areas 1 ['037:Los Angeles (County)']
 FM-5551-CA  FM Fire      HURST FIRE                   decl 2025-01-08 begin 2025-01-07 end None closeout None types 'R' areas 1 ['037:Los Angeles (County)']
 FM-5550-CA  FM Fire      EATON FIRE                   decl 2025-01-08 begin 2025-01-07 end None closeout None types 'R' areas 1 ['037:Los Angeles (County)']
 DR-4856-CA  DR Fire      WILDFIRES AND STRAIGHT-LINE  decl 2025-01-08 begin 2025-01-07 end 2025-01-31 closeout None types '2,R' areas 1 ['037:Los Angeles (County)']
 FM-5549-CA  FM Fire      PALISADES FIRE               decl 2025-01-07 begin 2025-01-07 end None closeout None types 'R' areas 1 ['037:Los Angeles (County)']
rows incidentEndDate: {'end null': 9, 'end set': 2} | disasterCloseoutDate: {'closeout null': 11}
lastRefresh distinct: ['2026-10-05T11:26:24.661Z']
```

```
### DDE-1b · OpenFEMA page size — CA, all years, no $top vs $top=10000, and $count  2026-10-21T15:15:27Z
no $top          -> status 200 returned 1000 metadata.top 1000 count 0
$count=true $top=1 -> status 200 returned 1 metadata.count 1691
$top=10000       -> status 200 returned 1691
empty (2099)     -> status 200 rows []
OPTIONS          -> status 204 ACAO '*' methods 'GET,HEAD,OPTIONS'
```

- **T1 — OpenFEMA silently caps at 1,000.** Without `$top`, the California query returned **1,000** rows with
  `metadata.top 1000` and `metadata.count 0` — nothing says 691 rows are missing. Only `$count=true` reports the
  real total (1,691). The app always sends `$top=1000` **and** `$count=true`, and prints *capped* when they
  disagree.
- **T2 — FM declarations carry no incident end.** All 9 FM declarations since 2025 have `incidentEndDate` null; the
  two that carry one are EM-3646-CA (2026-05-29) and DR-4856-CA (2025-01-31). `disasterCloseoutDate` is null on
  all 11. Stand-down for an FM declaration is therefore entered by hand and labelled MANUAL.
- **T4 — the record lags itself.** `Cache-Control: public, max-age=738` on this read (461 in the shared probe):
  a new declaration can surface up to ~12 min late. `metadata.rundate` is printed beside the time of fetch.
- One row per designated area; every California declaration since 2025 named exactly one county. Empty state:
  `200` with `[]`. Preflight `204`, `Access-Control-Allow-Origin: *`.

The category's shared probe of the same record, earlier the same day (three stamps, date-only dates, CORS):

*Shared probe block B-6 · OpenFEMA DisasterDeclarationsSummaries v2 (CA) — `verified-live`*

- URL: `https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries?$filter=state eq 'CA'&$orderby=declarationDate desc`
- Probed 2026-10-21T11:01:11Z; again in B-LIVE.
```
status 200 application/json; charset=utf-8 count 1691
keys: ['declarationDate', 'declarationRequestDate', 'declarationRequestNumber', 'declarationTitle', 'declarationType', 'designatedArea', 'designatedIncidentTypes', 'disasterCloseoutDate', 'disasterNumber', 'femaDeclarationString', 'fipsCountyCode', 'fipsStateCode', 'fyDeclared', 'hash', 'hmProgramDeclared', 'iaProgramDeclared', 'id', 'ihProgramDeclared', 'incidentBeginDate', 'incidentEndDate', 'incidentId', 'incidentType', 'lastIAFilingDate', 'lastRefresh', 'paProgramDeclared', 'placeCode', 'region', 'state', 'tribalRequest']
  {'femaDeclarationString': 'FM-5662-CA', 'disasterNumber': 5662, 'declarationDate': '2026-08-04T00:00:00.000Z', 'declarationType': 'FM', 'incidentType': 'Fire', 'declarationTitle': 'GANN FIRE', 'designatedArea': 'Calaveras (County)', 'fipsStateCode': '06', 'fipsCountyCode': '009', 'placeCode': '99009', 'incidentBeginDate': '2026-08-04T00:00:00.000Z', 'incidentEndDate': None, 'lastRefresh': '2026-10-05T11:26:24.661Z'}
  {'femaDeclarationString': 'FM-5652-CA', ..., 'declarationDate': '2026-07-26T00:00:00.000Z', ..., 'declarationTitle': 'DOVE FIRE', 'designatedArea': 'Tuolumne (County)', ...}
  {'femaDeclarationString': 'EM-3646-CA', ..., 'declarationDate': '2026-05-25T00:00:00.000Z', 'declarationType': 'EM', 'incidentType': 'Chemical', 'declarationTitle': 'CHEMICAL RELEASE', 'designatedArea': 'Orange (County)', ...}
CA rows fetched 1691
declarationType {'FM': 319, 'DR': 1068, 'EM': 304}
incidentType top [('Fire', 483), ('Flood', 449), ('Severe Storm', 384), ('Biological', 116), ('Hurricane', 64), ('Freezing', 57), ('Drought', 47), ('Coastal Storm', 43), ('Earthquake', 32), ('Dam/Levee Break', 5)]
distinct disasterNumbers 397 countyFips '000' (statewide) 36
declarationDate range 1954-02-05T00:00:00.000Z 2026-08-04T00:00:00.000Z
lastRefresh max 2026-10-05T11:26:24.661Z min 2026-10-05T11:26:24.661Z
since 2025-01-01 distinct disasters: [(3646, 'EM', 'Chemical', '2026-05-25'), (4856, 'DR', 'Fire', '2025-01-08'), (5549, 'FM', 'Fire', '2025-01-07'), (5550, 'FM', 'Fire', '2025-01-08'), (5551, 'FM', 'Fire', '2025-01-08'), (5605, 'FM', 'Fire', '2025-08-08'), (5612, 'FM', 'Fire', '2025-09-03'), (5635, 'FM', 'Fire', '2026-05-18'), (5636, 'FM', 'Fire', '2026-05-20'), (5652, 'FM', 'Fire', '2026-07-26'), (5662, 'FM', 'Fire', '2026-08-04')]
CORS GET 200 {'Access-Control-Allow-Origin': '*'}
CORS OPTIONS 204 {'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'GET,HEAD,OPTIONS', 'Access-Control-Allow-Headers': 'content-type'}
DataSets: {'name': 'DisasterDeclarationsSummaries', 'version': 2, 'lastRefresh': '2025-09-25T13:40:12.615Z', 'lastDataSetRefresh': '2026-10-21T10:49:00.873Z', 'recordCount': 70571, ...}
national newest: [{'femaDeclarationString': 'EM-3659-GU', 'state': 'GU', 'declarationDate': '2026-10-17T00:00:00.000Z', 'incidentType': 'Other'}, {'femaDeclarationString': 'EM-3658-MP', 'state': 'MP', 'declarationDate': '2026-10-17T00:00:00.000Z', 'incidentType': 'Tropical Storm'}, ...]
empty filter: 200 {"metadata": {... "filter": "state eq 'CA' and fipsCountyCode eq '999'", ...}, "DisasterDeclarationsSummaries": []}
headers {'Cache-Control': 'public, max-age=461'}
```

- **T3 — dates are dates.** Every date is midnight UTC (`T00:00:00.000Z`): render `YYYY-MM-DD`, never convert to
  Pacific (it would print the previous day).
- Three freshness stamps disagree (dataset `lastRefresh` 2025-09-25; row `lastRefresh` 2026-10-05 on every
  California row; newest declaration 2026-10-17 nationally): the record's freshness is `max(declarationDate)` plus
  `metadata.rundate`, never a `lastRefresh`.

### 4.2 The county join and the footprints (re-probe + shared probe)

```bash
C="https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0"
curl -s -G "$C/query" -d where=1=1 -d outFields=County,FIPS -d returnGeometry=false -d f=json | head -c 400
curl -s -G "$C/query" --data-urlencode "where=FIPS IN ('009','109')" -d outFields=County,FIPS -d outSR=4326 -d maxAllowableOffset=0.005 -d f=geojson | head -c 300
```

```
### DDE-2 · County join — OpenFEMA fipsCountyCode -> CA_Counties.FIPS  2026-10-21T15:16:07Z
CA_Counties rows 58 · FIPS lengths [3] · sample [('051', 'Mono'), ('019', 'Fresno'), ('099', 'Stanislaus')]
OpenFEMA CA rows since 2025: distinct county codes 6 · matched 6 (11 rows) · unmatched {}
name disagreements (designatedArea vs County): none
  Tuolumne FIPS 109 Polygon vertices 168 bbox [-120.6530, 37.6340, -119.1950, 38.4360]
  Calaveras FIPS 009 Polygon vertices 71 bbox [-120.9960, 37.8330, -120.0180, 38.5100]
  FIPS='999' -> {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "", "geometryType": "esriGeometryPolygon", "spatialReference": {"wkid": 102100, "latestWkid": 3857}, "fea
```

*Shared probe block LD-1 · CA Geoportal `Boundaries/CA_Counties` — `verified-live` (static reference)*

URL: `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0`
```
### P1 · CA Geoportal Boundaries/CA_Counties  2026-10-21T12:44:56Z
 name 'CA_Counties' | objectIdField(published) 'OBJECTID' | OID-typed ['OBJECTID']
 geometryType esriGeometryPolygon | maxRecordCount 1000 | capabilities Query
 sr {'wkid': 102100, 'latestWkid': 3857} | editingInfo None
 fields (17): OBJECTID:OID, AREA_ID:Integer, NM_AREA_ID:Integer, POLYGON_NM:String, NM_LANGCD:String, POLY_NM_TR:String, TRANS_TYPE:String, FEAT_TYPE:String, DETAIL_CTY:String, FEAT_COD:Integer, COVERIND:String, CLAIMED_BY:String, CONTROL_BY:String, STATE_NM:String, County:String, FIPS:String, Population:Double
 counts where '1=1': {'count': 58} | ids_len 58 ids_objectIdFieldName 'OBJECTID'
 page (resultRecordCount=5000): 58 exceededTransferLimit None
 sample {"OBJECTID": 1, "AREA_ID": 21009830, "NM_AREA_ID": 1, "POLYGON_NM": "Mono", "NM_LANGCD": "ENG", "POLY_NM_TR": " ", "TRANS_TYPE": " ", "FEAT_TYPE": "County", "DETAIL_CTY": "Y", "FEAT_COD": 900170, "COVERIND": "N0", "CLAIMED_BY": " ", "CONTROL_BY": " ", "STATE_NM": "California", "County": "Mono", "FIPS": "051", "Population": 14143}
  POLYGON_NM: 58 distinct · first ['Alameda', 'Alpine', 'Amador', 'Butte'] · last ['Ventura', 'Yolo', 'Yuba']
  County: 58 distinct · first ['Alameda', 'Alpine', 'Amador', 'Butte'] · last ['Ventura', 'Yolo', 'Yuba']
 extent 4326 {"xmin": -124.40962000005564, "ymin": 32.534289999877586, "xmax": -114.13084000006587, "ymax": 42.00945999986801, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
 geojson generalised maxAllowableOffset=0.01: features 58 bytes 65160
 empty-state where 1=0 -> {"objectIdFieldName": "OBJECTID", "features": []}
 CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041'
-- 12:47:18Z
CA_Counties County == POLYGON_NM on 58 of 58
WFIGS CA POOCounty distinct 28 · not in CA_Counties.County: []
WFIGS YTD CA POOCounty distinct 58 · not in County: []
```

- **T5 — the join.** `fipsCountyCode` (3-digit string) equals `CA_Counties.FIPS` (3-digit string) for every
  California county code since 2025 (6 of 6, 11 rows), and the names agree. A `000` code means statewide → all 58.
- **T6 — the record has no geometry.** County polygons come from `CA_Counties` (native 3857 → `outSR=4326`;
  `County` = `POLYGON_NM` on 58 of 58 — bind `County`).
- **T19** — `CA_Counties` echoes the `Origin` instead of `*` and has no `editingInfo` (static); load it once.

### 4.3 What each publisher states about its own cadence, and its licence (re-probe)

```bash
curl -s "https://www.arcgis.com/sharing/rest/content/items/bfd0e199693249509b181f53de26c28f?f=json" | python3 -I -c "import sys,json;d=json.load(sys.stdin);print(d['title'],'|',d['snippet'],'|',d['licenseInfo'])"
```

```
### DDE-4 · what each publisher states about its own cadence (item description) and licence  2026-10-21T15:16:11Z
 P-FIRIS   'CA Perimeters CAL FIRE NIFC FIRIS public view' owner ITS.GIS.CALFIRE · cadence text ['The Fire Integrated Real-time Intelligence System (FIRIS) is a public-private partnership program that provides real-ti', 'cy Services (CalOES), the funding supports aircraft, a common operating picture, and near-real-time fire modeling by WIFIRE that is available at the onset of emerging incidents'] · licence ' The State of California and the Department of Forestry and Fire Protection make no representations or warranties regarding the accuracy of '
 P-WFIGS   'Current Wildland Fire Incident Locations' owner NIFC_Authoritative · cadence text ['ire size is less than 10 acres ( Size Class A or B), and fire information has not been updated in more than 3 days Fire size is between 10 and 100 acres ( Size Class C), and fire inf', "ormation hasn't been updated in more than 8 days Fire size is larger than 100 acres ( Size Class D-L), but fire info"] · licence ' The National Interagency Fire Center shall not be held liable for improper or incorrect use of the data described and/or contained herein. '
 P-SHELT   'California Open Shelters' owner AHD_ProductionDataOwner · cadence text ['a layer of open congregate shelters and Temporary Evacuation Points (TEPs) in California, updated at 7am each morning'] · licence ' This data is provided AS-IS This data is not to be aggregated '
 P-OUT     'Statewide Power Outages (Public View)' owner CA_Office_of_Emergency_Services_GIS · cadence text ['layer are pulled directly from the utility public power outage maps and is automatically updated every 15 minutes', 'Updated every 15 Minutes'] · licence ' Public Use This product is for use by Cal OES personnel and supporting partners to conduct emergency management operations. The information'
 P-EVAC    'California Evacuation Aggregation Layer' owner CalOESLaw_DM · cadence text ['This service is fully updated every 5 minutes', 'During the update, there may be a brief period (10 sec) where the service is rebuilding and not all feature'] · licence ' Public Use This product is for use by Cal OES personnel and supporting partners to conduct emergency management operations. The information'
 P-LAEVAC  'GENASYS Emergency Alert Warning Areas for Los Angeles County (View)' owner OA_EOC_GIS_Unit · cadence text ['Overview This feature service provides real-time geospatial information on active emergency alert warning areas within Los Angeles County', 'Data and Update Frequency The information is updated regularly to reflect the latest approved alert zones and details, ensuring reliable and n'] · licence ' The data herein is for informational purposes, and may not have been prepared for or be suitable for legal, engineering, or surveying inten'
 P-DINS    'CAL FIRE Damage Inspection (DINS) Data' owner dins.CALFIRE · cadence text none stated · licence ' The State of California and the Department of Forestry and Fire Protection make no representations or warranties regarding the accuracy of '
 P-HCAI    'Current_Healthcare_Facility_Listing' owner SVC-Funding-ArcGIS-Dev@hcai.ca.gov · cadence text none stated · licence ''
 P-CNTY    no serviceItemId
```

- **T18 — a cadence is text, when it exists at all.** Cal OES states 5 minutes for evacuation zones and 15 minutes
  for outages; CHHS states 07:00 daily for shelters; Los Angeles County says "regularly"; NIFC's item states *"Data are refreshed from IRWIN every
  5 minutes"* (found at build, 2026-10-22 — the probe's regex kept only its first two hits, both removal rules; PK-02's
  basis corrected to publisher-stated); CAL FIRE (FIRIS, DINS) and HCAI state none. This is why every package in §2.2 prints its
  **cadence basis**: publisher-stated · measured · illustrative.
- The licence strings above are the packages' `useRestriction` text, verbatim.

### 4.4 Delivery stamps, read twice eleven minutes apart (re-probe)

```bash
for U in "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0" \
         "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0"; do
  curl -s "$U?f=json" | python3 -I -c "import sys,json,datetime as D;e=json.load(sys.stdin)['editingInfo'];print(D.datetime.fromtimestamp(e['dataLastEditDate']/1000,D.UTC))"
  curl -s -D - -o /dev/null -G "$U/query" -d where=1=1 -d returnCountOnly=true -d f=json | grep -i last-modified; done
curl -sI "https://cwwp2.dot.ca.gov/data/d10/lcs/lcsStatusD10.json" | grep -i -E "last-modified|access-control"
```

```
### DDE-3 · package-endpoint heartbeats — read t0  2026-10-21T15:16:16Z
 P-FIRIS   live 200 oid 'OBJECTID' lastEdit 2026-10-20T22:00:17Z dataLastEdit 2026-10-20T22:00:17Z count[displayStatus='Active'] 60 max poly_DateCurrent=2026-10-20T21:56:15Z in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Tue, 20 Oct 2026 22:00:17 GMT'
 P-WFIGS   live 200 oid 'OBJECTID' lastEdit 2026-10-21T15:16:17Z dataLastEdit 2026-10-21T15:16:17Z count[POOState='US-CA'] 91 max ModifiedOnDateTime_dt=2026-10-21T15:13:16Z in-Calaveras-bbox 2 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 15:16:17 GMT'
 P-EVAC    live 200 oid 'OBJECTID' lastEdit 2026-10-19T14:51:33Z dataLastEdit 2026-10-19T14:51:33Z count[1=1] 9 max EditDate=2026-10-18T01:01:33Z in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Mon, 19 Oct 2026 14:51:33 GMT'
 P-LAEVAC  live 200 oid 'OBJECTID' lastEdit 2026-10-21T01:32:17Z dataLastEdit 2026-10-21T01:32:17Z count[1=1] 0 max None=None in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 01:32:17 GMT'
 P-SHELT   live 200 oid 'OBJECTID' lastEdit 2026-10-21T14:03:28Z dataLastEdit 2026-10-21T14:03:28Z count[1=1] 0 max report_date=None in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 14:03:28 GMT'
 P-DINS    live 200 oid 'OBJECTID' lastEdit 2026-02-04T20:29:23Z dataLastEdit 2026-01-06T21:51:41Z count[1=1] 132522 max INCIDENTSTARTDATE=2025-11-23T00:00:00Z in-Calaveras-bbox 1604 ACAO '*' Last-Modified 'Wed, 04 Feb 2026 20:29:23 GMT'
 P-HCAI    live 200 oid 'ObjectId' lastEdit 2026-10-14T08:00:39Z dataLastEdit 2026-10-14T08:00:39Z count[1=1] 10961 max None=None in-Calaveras-bbox 22 ACAO '*' Last-Modified 'Wed, 14 Oct 2026 08:00:39 GMT'
 P-OUT     live 200 oid 'OBJECTID' lastEdit 2026-10-21T15:11:13Z dataLastEdit 2026-10-21T15:11:13Z count[1=1] 88 max StartDate=2026-10-21T15:03:34Z in-Calaveras-bbox 1 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 15:11:13 GMT'
 P-CNTY    live 200 oid 'OBJECTID' lastEdit None dataLastEdit None count[1=1] 58 max None=None in-Calaveras-bbox 7 ACAO 'http://localhost:8041' Last-Modified None
 P-LCS     live 200 Last-Modified 'Wed, 21 Oct 2026 15:15:32 GMT' ETag '"6ad8d714-b56c4"' bytes 743108 rows 243 newest recordEpoch 2026-10-21T15:13:03Z beginCounty~Calaveras 20 ACAO '*' sha1 3f47b9c9a27f
```

```
### DDE-3 · package-endpoint heartbeats — read t1  2026-10-21T15:27:51Z
 P-FIRIS   live 200 oid 'OBJECTID' lastEdit 2026-10-20T22:00:17Z dataLastEdit 2026-10-20T22:00:17Z count[displayStatus='Active'] 60 max poly_DateCurrent=2026-10-20T21:56:15Z in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Tue, 20 Oct 2026 22:00:17 GMT'
 P-WFIGS   live 200 oid 'OBJECTID' lastEdit 2026-10-21T15:27:15Z dataLastEdit 2026-10-21T15:27:15Z count[POOState='US-CA'] 91 max ModifiedOnDateTime_dt=2026-10-21T15:13:16Z in-Calaveras-bbox 2 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 15:27:15 GMT'
 P-EVAC    live 200 oid 'OBJECTID' lastEdit 2026-10-19T14:51:33Z dataLastEdit 2026-10-19T14:51:33Z count[1=1] 9 max EditDate=2026-10-18T01:01:33Z in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Mon, 19 Oct 2026 14:51:33 GMT'
 P-LAEVAC  live 200 oid 'OBJECTID' lastEdit 2026-10-21T01:32:17Z dataLastEdit 2026-10-21T01:32:17Z count[1=1] 0 max None=None in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 01:32:17 GMT'
 P-SHELT   live 200 oid 'OBJECTID' lastEdit 2026-10-21T14:03:28Z dataLastEdit 2026-10-21T14:03:28Z count[1=1] 0 max report_date=None in-Calaveras-bbox 0 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 14:03:28 GMT'
 P-DINS    live 200 oid 'OBJECTID' lastEdit 2026-02-04T20:29:23Z dataLastEdit 2026-01-06T21:51:41Z count[1=1] 132522 max INCIDENTSTARTDATE=2025-11-23T00:00:00Z in-Calaveras-bbox 1604 ACAO '*' Last-Modified 'Wed, 04 Feb 2026 20:29:23 GMT'
 P-HCAI    live 200 oid 'ObjectId' lastEdit 2026-10-14T08:00:39Z dataLastEdit 2026-10-14T08:00:39Z count[1=1] 10961 max None=None in-Calaveras-bbox 22 ACAO '*' Last-Modified 'Wed, 14 Oct 2026 08:00:39 GMT'
 P-OUT     live 200 oid 'OBJECTID' lastEdit 2026-10-21T15:11:13Z dataLastEdit 2026-10-21T15:11:13Z count[1=1] 113 max StartDate=2026-10-21T15:22:00Z in-Calaveras-bbox 12 ACAO '*' Last-Modified 'Wed, 21 Oct 2026 15:26:13 GMT'
 P-CNTY    live 200 oid 'OBJECTID' lastEdit None dataLastEdit None count[1=1] 58 max None=None in-Calaveras-bbox 7 ACAO 'http://localhost:8041' Last-Modified None
 P-LCS     live 200 Last-Modified 'Wed, 21 Oct 2026 15:25:37 GMT' ETag '"6ad8d971-b4af1"' bytes 740081 rows 242 newest recordEpoch 2026-10-21T15:23:04Z beginCounty~Calaveras 20 ACAO '*' sha1 e9db6d243746
```

- **T8 — a refresh stamp is not a time of record.** WFIGS's stamp moved 15:16:17 → 15:27:15Z while the newest
  `ModifiedOnDateTime_dt` stayed 15:13:16Z: the stamp proves the refresh job ran (delivery), not that anything
  changed. PK-02 uses it as delivery evidence and prints the record time separately.
  *Re-measured at build (2026-10-22):* the stamp ticks ~10 min by day, but was observed **static 06:05 → 06:22Z
  overnight** on 2026-10-22, and on that read it equalled `editingInfo.lastEditDate`, not `dataLastEditDate`. So N2
  can legitimately read ◷ STALE overnight against its 30-min `staleAfter`, and the first-screen *n* is not fixed at 3.
- **T9 — a stated 5-minute rebuild that writes only on change.** The Cal OES aggregation's stamp sat at
  2026-10-19 14:51:33Z on both reads (and in the shared probe four hours earlier) though its item says *"fully
  updated every 5 minutes"*. From outside, "on time" cannot be told from "nothing changed": PK-03 is **in force ·
  cadence not verifiable**, never *stale*.
- **T10 — a daily layer that stamps every rebuild.** CHHS Open Shelters: stamp 2026-10-21 14:03:28Z = 07:03 PDT
  today, with **0 rows** — delivery is provable and empty is a state.
- **T11 — Caltrans LCS is a file, and its `Last-Modified` is the stamp.** District 10 moved 15:15:32 → 15:25:37Z
  (10 min); `Access-Control-Allow-Origin: *` on a plain `GET`.
- **T16** — FIRIS: no change in either read; newest active perimeter 2026-10-20 21:56:15Z; 0 active in Calaveras.
- **T21 — the layer's metadata can lag its own query.** Power outages on the second read: `?f=json` `editingInfo`
  still **15:11:13Z**, but the count query answered `Last-Modified: 15:26:13 GMT` with **113** rows (88 on the first
  read) and a newer `StartDate`. The delivery stamp is the **query response's** `Last-Modified` header (a
  CORS-safelisted header a browser can read), not the layer's `editingInfo` — consistent with ArcGIS Online
  caching `?f=json` for up to 300 s, which is also why every `staleAfter` carries at least 15 min of slack.
- DINS: stamp 2026-02-04, newest inspected incident 2025-11-23 — per campaign, **not verifiable**. HCAI: stamp
  2026-10-14 08:00:39Z on both reads (7 days, inside a 45-day `staleAfter`).

### 4.5 "In the declared area" — a polygon, by `POST` (re-probe)

```bash
C="https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0"
G=$(curl -s -G "$C/query" --data-urlencode "where=FIPS='009'" -d returnGeometry=true -d outSR=4326 -d maxAllowableOffset=0.005 -d f=json \
    | python3 -I -c "import sys,json;g=json.load(sys.stdin)['features'][0]['geometry'];g['spatialReference']={'wkid':4326};print(json.dumps(g,separators=(',',':')))")
H="https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0/query"
curl -s -X POST "$H" -H "Origin: http://localhost:8041" --data-urlencode "where=1=1" --data-urlencode "geometry=$G" \
  -d geometryType=esriGeometryPolygon -d inSR=4326 -d spatialRel=esriSpatialRelIntersects -d returnCountOnly=true -d f=json
```

```
### DDE-5 · declared-area counts — Calaveras (FIPS 009) polygon, esriGeometryPolygon inSR 4326, spatialRel intersects  2026-10-21T15:21:25Z
Calaveras rings 1 vertices 71 geometry JSON chars 1307
 P-FIRIS   POST 200 {"count": 0}                             ACAO '*' | GET url chars 2186 -> 404 'text/html' b'<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "ht'
 P-WFIGS   POST 200 {"count": 1}                             ACAO '*' | GET url chars 2176 -> 404 'text/html' b'<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "ht'
 P-EVAC    POST 200 {"count": 0}                             ACAO '*' | GET url chars 2158 -> 200 'application/json; charse' b'{"count":0}'
 P-LAEVAC  POST 200 {"count": 0}                             ACAO '*' | GET url chars 2161 -> 200 'application/json; charse' b'{"count":0}'
 P-SHELT   POST 200 {"count": 0}                             ACAO '*' | GET url chars 2147 -> 200 'application/json; charse' b'{"count":0}'
 P-DINS    POST 200 {"count": 1282}                          ACAO '*' | GET url chars 2153 -> 200 'application/json; charse' b'{"count":1282}'
 P-HCAI    POST 200 {"count": 5}                             ACAO '*' | GET url chars 2162 -> 200 'application/json; charse' b'{"count":5}'
 P-OUT     POST 200 {"count": 1}                             ACAO '*' | GET url chars 2150 -> 200 'application/json; charse' b'{"count":1}'
 Caltrans districts intersecting Calaveras: POST 200 [{'DISTRICT': 10}]
```

```
### DDE-5b · declared-area counts — Orange (FIPS 059), the stand-down reference declaration EM-3646-CA  2026-10-21T15:21:35Z
Orange rings 2 vertices 43 geometry JSON chars 815
 Caltrans districts intersecting Orange: POST 200 [{'DISTRICT': 8}, {'DISTRICT': 11}, {'DISTRICT': 7}, {'DISTRICT': 12}]
```

```
### DDE-6 · Caltrans LCS d10 — records beginning in Calaveras County, in place now (code1097 true, code1098/code1022 false)  2026-10-21T15:29:52Z
status 200 Last-Modified Wed, 21 Oct 2026 15:25:37 GMT rows 242
record keys: ['closure', 'index', 'location', 'recordTimestamp']
closure keys: ['closureID', 'closureTimestamp', 'code1022', 'code1097', 'code1098', 'durationOfClosure', 'estimatedDelay', 'facility', 'isCHINReportable', 'lanesClosed', 'logNumber', 'totalExistingLanes', 'typeOfClosure', 'typeOfWork']
beginCounty values (top): ['Alpine', 'Amador', 'Calaveras', 'Mariposa', 'Merced', 'San Joaquin', 'Stanislaus', 'Tuolumne']
Calaveras rows 20 | sample code fields: {"code1097": {"isCode1097": "false", "code1097Timestamp": {"code1097Date": "", "code1097Time": "", "code1097Epoch": ""}}, "code1098": {"isCode1098": "false", "code1098Timestamp": {"code1098Date": "", "code1098Time": "", "code1098Epoch": ""}}, "code1022": {"isCode1022": "false", "code1022Timestamp": {"code1022Date": "", "code1022Time": "", "code1022Epoch": ""}}}
Calaveras in place now: 4
   SR-26 Route 49 Mokelumne Hill Full Roadway Excavation
   SR-49 Route 26, Mokelumne Hill Lane Roadway Excavation
   SR-26 Prindle Road (Right) One-Way Traffic Tree Work
```

- **T7 — a long `GET` becomes a 404 HTML page on some hosts.** The same ~2,150-character polygon query was JSON on
  `services.arcgis.com`, `services5` and `services7`, and **HTTP 404 `text/html`** on `services1` (FIRIS) and
  `services3` (WFIGS). By `POST` every host answered JSON with `Access-Control-Allow-Origin: *` (a form-encoded
  `POST` is a CORS simple request — no preflight). Every geometry query is a `POST`; an HTML body is a failure.
- **T20 — a bounding box is not the county.** Calaveras's box held 22 HCAI facilities, the county 5; DINS 1,604 vs
  1,282; WFIGS 2 vs 1; outages 12 (second read, box) vs 1 (polygon, first read). In-area counts are polygon
  intersections only.
- **T12 — a cumulative layer.** The 1,282 DINS inspections in Calaveras are past events (the master runs from 2013;
  newest 2025-11-23); PK-07 counts only `INCIDENTSTARTDATE >=` the declaration's `incidentBeginDate`. The DINS
  layer's native 6414 refuses a `distance` query (category probe) but answers a polygon `intersects`.
- **T11 (continued)** — the declared counties pick the LCS files: Calaveras → district 10; Orange → 7, 8, 11 and 12.
  LCS is planned work: 20 records begin in Calaveras, **4 are in place now** (`closure.code1097.isCode1097` is the
  string `"true"`, the other two flags not). Emergency closures are not in LCS (N7).

### 4.6 Endpoint identity, fields and liveness (shared probe, literal)

**PK-01 — CAL FIRE FIRIS combined perimeters.**

*Shared probe block A-5 · CAL FIRE FIRIS + WFIGS combined perimeters — `verified-live`*

URL: `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0`
Probed 10:58:17Z; liveness 10:57:20Z / 11:11:24Z / 11:25:26Z.
```
 "name": "FIRIS WFIGS ComboLayer", "objectIdField(published)": "OBJECTID", "OID-typed field": ["OBJECTID"],
 "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query",
 "sr": {"wkid": 4269, "latestWkid": 4269}, "copyrightText": "",
 "editingInfo": {"lastEditDate": "2026-10-20T22:00:17Z", "schemaLastEditDate": "2026-10-19T15:24:43Z", "dataLastEditDate": "2026-10-20T22:00:17Z"},
 "serviceItemId": "025fb2ea05f14890b2b11573341b5b18",
 fields: OBJECTID GlobalID type source poly_DateCurrent mission incident_name incident_number area_acres description FireDiscoveryDate CreationDate EditDate displayStatus
-- counts {"count": 493, "ids_len": 493}   -- page size (5000) {"ids_returned": 493, "features_returned": 493, "exceededTransferLimit": null}
-- field population: "incident_name": "362/493", "area_acres": "490/493", "displayStatus": "493/493", "poly_DateCurrent": "484/493",
   "source": "493/493", "type": "493/493", "mission": "493/493", "incident_number": "189/493", "FireDiscoveryDate": "61/493", "EditDate": "76/493"
-- source  [["FIRIS", 221], ["CAL FIRE INTEL FLIGHT DATA", 131], ["USFS", 62], ["WFIGS", 34], ["NIFC", 29], ["EGP", 16]]
-- type    [["Heat Perimeter", 492], ["Isolated Heat", 1]]
-- displayStatus [["Inactive", 433], ["Active", 60]]
-- mission 326 groups (e.g. "TIMBER" 27, "PLASKETT" 14, "CA-LPF-TIMBER-N874EB" 9 …)
-- min/max poly_DateCurrent  max 2026-10-20T21:56:15Z  min 2026-01-07T00:05:00Z
-- extent 4326 {"xmin": -123.867, "ymin": 32.555, "xmax": -115.34, "ymax": 41.855}
-- CORS  GET 200 Access-Control-Allow-Origin: *  |  OPTIONS 200 Access-Control-Allow-Origin: *
-- item  "CA Perimeters CAL FIRE NIFC FIRIS public view", owner ITS.GIS.CALFIRE; licence "The State of California and the Department of
   Forestry and Fire Protection make no representations or warranties regarding the accuracy of data or maps …"
-- empty-state where incident_name='zzzz_no_such_fire' → {"objectIdFieldName": "OBJECTID", …, "features": []}
-- newest rows: BLIND WFIGS Active 43 ac 1792533375684 · Willow WFIGS Active 0.03 · COOLEY "CAL FIRE INTEL FLIGHT DATA" Active 1364.9 (1792441560000)
   · COOLEY … 1155.96 (1792366200000) · COOLEY … 1036.76 · COOLEY … 731.42 · COOLEY … 557.48 · NORTE FIRIS Active 570.26 · NORTE FIRIS 465.39 …
```
Liveness: count 493, `lastEditDate` 2026-10-20T22:00:17Z, body sha1 3113e85e87ba at all three snapshots (no change in 28 min; newest edit 13 h old).

- **T16** — every mapped version is kept (newest per `incident_name` + `source`); native sr 4269 → `outSR=4326`;
  event-driven, so no delivery stamp exists.

**PK-02 — NIFC WFIGS incident locations.**

*Shared probe block A-1 · WFIGS Incident Locations Current (California filter) — `verified-live`*

URL: `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0`
Probed 2026-10-21T10:56:13Z (identity), 10:58:17Z (full), liveness 10:57:20Z / 11:11:24Z / 11:25:26Z.
```
-- identity
 "name": "Incidents",
 "objectIdField(published)": "OBJECTID",
 "OID-typed field": ["OBJECTID"],
 "geometryType": "esriGeometryPoint",
 "maxRecordCount": 2000,
 "capabilities": "Query,Extract",
 "sr": {"wkid": 4269, "latestWkid": 4269},
 "copyrightText": "",
 "editingInfo": {"lastEditDate": "2026-10-21T10:32:15Z", "schemaLastEditDate": "2026-10-21T03:17:36Z", "dataLastEditDate": "2026-10-21T10:16:19Z"},
 "serviceItemId": "4181a117dc9e43db8598533e29972015",
 "fields": "97 fields"   (… IncidentName, IncidentSize, PercentContained, FireDiscoveryDateTime, ModifiedOnDateTime_dt,
                            POOState, POOCounty, IncidentTypeCategory, TotalIncidentPersonnel, ICS209ReportDateTime,
                            ContainmentDateTime, FireOutDateTime, IrwinID, UniqueFireIdentifier, ActiveFireCandidate …)
-- counts (where=1=1)              {"count": 432, "ids_len": 432, "ids_objectIdFieldName": "OBJECTID"}
-- counts (where=POOState='US-CA') {"count": 91,  "ids_len": 91,  "ids_objectIdFieldName": "OBJECTID"}
-- page size (resultRecordCount=5000, where=1=1)
{"ids_returned": 432, "features_returned": 432, "exceededTransferLimit": null}
-- field population (where=POOState='US-CA')
 "IncidentName": "91/91", "IncidentSize": "41/91", "PercentContained": "10/91", "FireDiscoveryDateTime": "91/91",
 "ModifiedOnDateTime_dt": "91/91", "POOCounty": "91/91", "IncidentTypeCategory": "91/91", "TotalIncidentPersonnel": "10/91",
 "ICS209ReportDateTime": "10/91", "EstimatedCostToDate": "10/91", "ContainmentDateTime": "0/91", "FireOutDateTime": "0/91",
 "IncidentManagementOrganization": "10/91", "UniqueFireIdentifier": "91/91", "IrwinID": "91/91", "FireCause": "84/91",
 "POOProtectingAgency": "91/91"
-- group-by IncidentTypeCategory (CA)  [["WF", 71], ["RX", 20]]
-- group-by POOProtectingAgency (CA)   [["C&L", 37], ["USFS", 21], ["BLM", 14], ["CAL FIRE", 10], ["NPS", 6], ["INTER", 1], ["TRIBE", 1], ["USMC", 1]]
-- group-by ActiveFireCandidate (CA)   [[1, 91]]
-- POOState value form (top): ["US-CA", 91], ["US-OR", 50], ["US-WI", 43] … 31 groups
-- min/max FireDiscoveryDateTime (CA)  max 2026-10-21T09:31:20Z  min 2026-01-01T18:33:55Z
-- min/max ModifiedOnDateTime_dt (CA)  max 1792580055493 = 2026-10-21T10:54:15Z  min 2026-10-12T20:33:44Z
-- containment buckets (CA): PercentContained IS NULL 81 | <100 4 | =100 6 | FireOutDateTime NOT NULL 0 | ContainmentDateTime NOT NULL 0
-- extent outSR=4326 (1=1)  {"xmin": -148.971, "ymin": 18.311, "xmax": -64.716, "ymax": 63.72}
-- extent outSR=4326 (CA)   {"xmin": -123.902, "ymin": 32.832, "xmax": -115.594, "ymax": 41.983}
-- CORS
 GET 200      Access-Control-Allow-Origin: *   Access-Control-Allow-Credentials: true   Vary: X-Esri-Authorization
 OPTIONS 200  Access-Control-Allow-Origin: *   Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
-- item licence  owner NIFC_Authoritative, access public; licenseInfo "The National Interagency Fire Center shall not be held
   liable for improper or incorrect use of the data …"; accessInformation "US Department of Interior Office of Wildland Fire: IRWIN, USDA Forest Service, …"
-- empty-state where=POOState='US-ZZ'
{"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
```
Liveness (live_snaps.jsonl):
```
10:57:20Z CA count 91  lastEditDate 10:32:15Z dataLastEditDate 10:16:19Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 7f8709341dc7
11:11:24Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
11:25:26Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
```

**PK-03 — Cal OES evacuation aggregation.**

*Shared probe block A-14 · Cal OES `CA_EVACUATIONS_CalOESHosted_view` (+ CDT `CA_EVACUATIONS_PROD`) — `verified-live`*

URLs: `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0`;
mirror `https://services3.arcgis.com/uknczv4rpevve42E/arcgis/rest/services/CA_EVACUATIONS_PROD/FeatureServer/0`. Probed 10:58:46Z, 11:00:06Z, 11:07:26Z; liveness ×3 and ×2.
```
 "name": "CA_EVACUATIONS", "objectIdField(published)": "OBJECTID", polygon, sr 3857, "capabilities": "Query,Sync",
 "editingInfo": {"lastEditDate": "2026-10-19T14:51:33Z", "schemaLastEditDate": "2026-10-16T02:54:46Z", "dataLastEditDate": "2026-10-19T14:51:33Z"}
 fields OBJECTID COUNTY CITY ZONE_NAME ZONE_ID STATUS EVENT_TYPE CRITICAL_INFO PUBLIC_INFO EDIT_DATE STATEWIDE_LAST_UPDATED NOTES … CreationDate Creator EditDate Editor
-- counts {"count": 9, "ids_len": 9}
-- population "COUNTY": "9/9", "ZONE_NAME": "0/9", "ZONE_ID": "9/9", "STATUS": "9/9", "EVENT_TYPE": "0/9", "EDIT_DATE": "8/9", "STATEWIDE_LAST_UPDATED": "0/9"
-- COUNTY [["TULARE", 8], ["Orange", 1]]   STATUS [["Evacuation Order", 9]]   NOTES [["Flooding", 8], ["Fire Perimeter", 1]]
-- EDIT_DATE max=min 2023-09-20T22:33:08Z ; EditDate max 2026-10-18T01:01:33Z min 2026-09-02T07:55:14Z
-- rows: TULARE US-CA-XTU-PVL-E044 … "Evacuation Order" Flooding EDIT_DATE 2023-09-20T22:33:08Z EditDate 2026-09-02T07:55:14Z Editor CalOES_Scripts
         Orange US-CA-Orange3975 "Evacuation Order" "Fire Perimeter" EDIT_DATE null EditDate 2026-10-18T01:01:33Z Editor CalOES_Scripts
-- CORS GET 200 * | OPTIONS 200 *
-- item "California Evacuation Aggregation Layer", owner CalOESLaw_DM: "aggregated via FME every 5 minutes … fully updated every 5 minutes.
   During the update, there may be a brief period (10 sec) where the service is rebuilding and not all features are visible."
   licence "Public Use … for use by Cal OES personnel and supporting partners …"
CDT mirror: count 9, editingInfo lastEditDate 2026-10-19T14:51:37Z, same COUNTY/STATUS groups, CORS * (GET and OPTIONS)
liveness: count 9, lastEditDate 2026-10-19T14:51:33Z, sha1 bf937ce3defa at 10:57, 11:11, 11:25 (CDT: 33f35fd2d5cf at 11:09, 11:21)
```

- `EDIT_DATE` (the source's date, null on one row) ≠ `EditDate` (the aggregator's write); `COUNTY` casing is mixed.
  The grid prints `EDIT_DATE` per zone and uses `EditDate` only as the record time.

**PK-04 — Los Angeles County Genasys alert & warning areas.**

*Shared probe block A-16 · LA County Genasys public layers — view `verified-live` (empty) / "Live_Feed" `frozen-snapshot`*

URLs: `https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/GENASYS_Alert_Warning_Area_NEW_view/FeatureServer/0`;
```
GENASYS_Alert_Warning_Area_NEW_view: oid OBJECTID, polygon, sr 3857
  editingInfo {'lastEditDate': '2026-10-21T01:32:17Z', 'schemaLastEditDate': '2026-10-21T01:32:17Z', 'dataLastEditDate': '2026-10-21T01:32:17Z'}
  counts {'count': 0, 'ids_len': 0}  extent None  CORS GET 200 * | OPTIONS 200 *
  item "GENASYS Emergency Alert Warning Areas for Los Angeles County (View)" owner OA_EOC_GIS_Unit:
  "Real-time emergency alert zones for evacuation warnings, orders, and shelter-in-place advisories in Los Angeles County sourced from the GENASYS system."
Genasys_Evacuation_Zone_Live_Feed: count 3084, editingInfo lastEditDate 2025-10-13, dataLastEditDate 2025-05-30T20:01:49Z, last_update max 2025-05-30T19:51:54Z
liveness (view): 11:09:23Z count 0 sha1 03f8649bd19d ; 11:21:08Z identical
```

- **T15** — bind the `_NEW_view` (empty today — a true empty state); the layer named *Live_Feed* is a May-2025
  snapshot and is never bound.

**PK-05 — CHHS California Open Shelters.**

*Shared probe block A-9 · CHHS "California Open Shelters" (`Open_Shelters_Public`) — `verified-live` (empty now) — **appeared***

URL: `https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0`
(org `vA61DZby76ncaItU` = "California Health and Human Services Geospatial Data", item `bfd0e199693249509b181f53de26c28f`).
```
  layer 0 Shelter_Sites geom=esriGeometryPoint oid(pub)=OBJECTID oidtyped=['OBJECTID'] sr=3857 mrc=2000 cap=Query
    editingInfo {'lastEditDate': '2026-10-20T14:03:18Z', 'schemaLastEditDate': '2026-01-07T02:59:03Z', 'dataLastEditDate': '2026-10-20T14:03:18Z'}
    counts {'count': 0, 'ids_len': 0, 'ids_objectIdFieldName': 'OBJECTID'}
    fields OBJECTID:OID GlobalID:GlobalID address:String city:String state:String zipcode:Integer county:String site_type:String name:String report_date:Date
    extent {'extent': None}
    CORS GET 200 * | OPTIONS 200 *
  item: "California Open Shelters" owner AHD_ProductionDataOwner, access public
   snippet: A layer of open congregate shelters and Temporary Evacuation Points (TEPs) in California.
   desc: … updated at 7am each morning. It contains congregate shelters and TEPs open as of the previous day. … non-congregate shelters,
         such as hotel rooms, which are not included in this dataset …
   licence: This data is provided AS-IS  This data is not to be aggregated
liveness 11:09:23Z count 0 lastEditDate 2026-10-20T14:03:18Z sha1 03f8649bd19d ; 11:21:08Z identical
```

**PK-06 — Caltrans Lane Closure System.**

*Shared probe block A-17 · Caltrans Lane Closure System (cwwp2, 12 districts) — `verified-live`*

URLs: `https://cwwp2.dot.ca.gov/data/d{N}/lcs/lcsStatusD{NN}.json`, N = 1…12. Probed 11:01:02Z–11:02:32Z (headers), 11:03:02Z (analysis); liveness ×3.
```
GET https://cwwp2.dot.ca.gov/data/d1/lcs/lcsStatusD01.json
  status=200 bytes=1806192  Server: nginx/1.14.1  Content-Type: application/json
  Last-Modified: Wed, 21 Oct 2026 11:00:35 GMT  ETag: "6ad89b53-1b8f70"  Access-Control-Allow-Origin: *
OPTIONS https://cwwp2.dot.ca.gov/data/d3/lcs/lcsStatusD03.json  status=405 bytes=575  Content-Type: text/html
SUMMARY [(1, 200, 589), (2, 200, 184), (3, 200, 670), (4, 200, 1291), (5, 200, 466), (6, 200, 514), (7, 200, 4652), (8, 200, 1228),
         (9, 200, 57), (10, 200, 274), (11, 200, 432), (12, 200, 681)]   d7 bytes=14181301
sample (d3) {"lcs": {"index": "C5BB-0001-2026-10-23-21:01:00", "recordTimestamp": {"recordDate": "2026-10-21", "recordTime": "03:58:01", "recordEpoch": "1792580281"},
 "location": {"travelFlowDirection": "North", "begin": {"beginDistrict": "3", "beginLocationName": "25th Ave", "beginNearbyPlace": "Sacramento",
   "beginLongitude": "-121.517051", "beginLatitude": "38.533955", "beginCounty": "Sacramento", "beginRoute": "I-5", "beginPostmile": "19.954" …}, "end": {…}},
 "closure": {"closureID": "C5BB", "closureTimestamp": {"closureStartDate": "2026-10-23", "closureStartTime": "21:01:00", "closureStartEpoch": "1792814460",
   "closureEndEpoch": "1792843140", "isClosureEndIndefinite": "false"}, "facility": "Mainline", "typeOfClosure": "Lane", "typeOfWork": "Utility Work",
   "durationOfClosure": "Standard", "estimatedDelay": "Not Reported", "lanesClosed": "4, RShoulder", "totalExistingLanes": "4", "isCHINReportable": "false",
   "code1097": {"isCode1097": "false", …}, "code1098": {"isCode1098": "false", …}, "code1022": {"isCode1022": "false", …}}}}
STATEWIDE (11:03:02Z) {'rows': 11038, 'future(start>now)': 8472, 'in_window': 1742, '1097_in_place(1097 & !1098 & !1022)': 518, '1098_done': 648,
  '1022_cancelled': 1178, 'Full': 4802, 'lat_ok': 11038, 'indefinite': 40}
typeOfClosure [('Full', 4802), ('Lane', 4646), ('One-Way Traffic', 1062), ('Alternating Lanes', 390), ('Moving', 127), ('Traffic Break', 11)]
per district newest recordEpoch: d4 2026-10-21T10:38:02Z, d7 10:53:03Z, all others 10:58:01–03Z
```
Liveness (Last-Modified / rows):
```
d1  10:55:39 589 → 11:10:37 589 → 11:25:32 589      d7  10:53:41 4652 → 11:09:40 4652 → 11:25:05 4652
d4  10:50:01 1291 → 11:04:43 1291 → 11:16:17 1290   d8  10:56:50 1228 → 11:11:52 1229 → 11:26:29 1229
d6  10:56:27 514 → 11:11:31 513 → 11:26:20 513      d12 10:58:02 681 → 11:13:00 681 → 11:27:20 681
(every district's ETag and body sha1 changed at every snapshot; d1 also 11:00:35 at the 11:01 probe)
```

- `OPTIONS` is 405: the app's `GET` carries **no custom headers**, so no preflight is sent. District 7 is 14.2 MB —
  only the districts the declared counties touch are fetched.

**PK-07 — CAL FIRE DINS master.**

*Shared probe block D-14 · DINS master — `POSTFIRE_MASTER_DATA_SHARE` (all incidents 2013–) — `verified-live` (no attachments)*

URL: `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0`
Probed 2026-10-21T11:04:02Z; cadence re-reads 11:14:28Z and t1 (D-29).
```
serviceDescription: "CAL FIRE Damage Inspection Program (DINS) database of structures damaged and destroyed by wildland fire in California since 2013 … Beginning in 2018 the DINS Program collected all non-damaged structures, prior to 2018 only damaged/destroyed structures were collected. Data included: 2013-present."
{"name": "POSTFIRE", "geometryType": "esriGeometryPoint", "objectIdField": "OBJECTID", "maxRecordCount": 2000, "capabilities": "Query,Extract", "hasAttachments": false, "serviceItemId": "994d3dc4569640caadbbc3198d5a3da1"}
sr: {'wkid': 102962, 'latestWkid': 6414}  editingInfo: {'lastEditDate': 1770236963695, 'schemaLastEditDate': 1770236963695, 'dataLastEditDate': 1767736301240}   # last 2026-02-04, data 2026-01-06
fields (45): OBJECTID:OID, GLOBALID:GlobalID, DAMAGE:String, STRUCTURETYPE:String, STREETNUMBER:Integer, STREETNAME:String, STREETTYPE:String, STREETSUFFIX:String, CITY:String, STATE:String, ZIPCODE:Integer, CALFIREUNIT:String, COUNTY:String, COMMUNITY:String, BATTALION:String, INCIDENTNAME:String, INCIDENTNUM:String, INCIDENTSTARTDATE:Date, HAZARDTYPE:String, … ROOFCONSTRUCTION:String, EAVES:String, VENTSCREEN:String, EXTERIORSIDING:String, WINDOWPANE:String, … FIRENAME:String, APN:String … (5 more fields)
count: 132522
returnIdsOnly len: 132522 OBJECTID
features page (rrc=5000, no geom): 2000 exceededTransferLimit= True
populated DAMAGE / INCIDENTNAME / INCIDENTSTARTDATE IS NOT NULL: 132522 each
groupby DAMAGE: [('Destroyed (>50%)', 70390), ('No Damage', 54414), ('Affected (>0-10%)', 5057), ('Minor (10-25%)', 1356), ('Major (25-50%)', 714), ('Inaccessible', 591)]
DAMAGE domain: [["Destroyed (>50%)","Destroyed (>50%)"], ["Major (25-50%)","Major (25-50%)"], ["Minor (10-25%)","Minor (10-25%)"], ["Affected (>0-10%)","Affected (>0-10%)"], ["Inaccessible","Inaccessible"], ["No Damage","No Damage"]]
groupby INCIDENTNAME: [('Camp', 23624), ('Eaton', 18428), ('Palisades', 12137), ('Tubbs', 6023), ('LNU Lightning Cmplx', 5121), ('CZU Lightning Cmplx', 4820), ('Glass', 4767), ('Caldor', 4444), ('Dixie', 3841), ('Creek', 3467), …]
INCIDENTSTARTDATE min 2013-08-07T00:00:00+00:00 max 2025-11-23T00:00:00+00:00 (raw 1763856000000)
newest incidents: [('Montero', '2025-11-23', 6), ('Camanche', '2025-11-16', 3), ('Pack', '2025-11-13', 50), ('Amorosa', '2025-11-12', 2), ('Conner', '2025-11-11', 6), ('Hodson', '2025-11-11', 1), ('Carol', '2025-11-09', 3), ('Mart', '2025-11-09', 2)]
extent 4326: {'xmin': -123.875, 'ymin': 32.585, 'xmax': -115.952, 'ymax': 41.956}
CORS GET/OPTIONS status=200 -> 'Access-Control-Allow-Origin: *'
item licenseInfo: CAL FIRE disclaimer; "For more information … contact calfiredsisupport@…"
spatial query with inSR=4326 + distance=2 m -> {'code': 400, 'message': 'Cannot perform query. Invalid query parameters.', 'details': ['24204: The spatial reference identifier (SRID) is not valid. …']}
spatial query with a 4326 envelope (no distance) -> works (see D-15)
```
- Liveness: date field `INCIDENTSTARTDATE` (epoch ms, midnight UTC = a date, not a time); newest 2025-11-23 = **332 days old**; editingInfo 2026-02-04. Cadence = **per-incident, after inspection campaigns** (no change between t0 and t1, D-29). Retention: **cumulative, nothing drops** (2013 rows still present).

**PK-08 — HCAI healthcare facility listing.**

*Shared probe block C-8 · HCAI Current Healthcare Facility Listing — `verified-live` (the hospital spine)*

- url: `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0`
- probed: 2026-10-21T10:59:28Z and 10:59:35Z (GAC filter)
```
name: Current_Healthcare_Facility_Listing | type: Feature Layer
objectIdField (literal): 'ObjectId' | esriFieldTypeOID field(s): ['ObjectId']
geometryType: esriGeometryPoint | maxRecordCount: 1000
capabilities: Create,Delete,Query,Update,Editing
sr: 3857
editingInfo.dataLastEditDate: 1791964839749 2026-10-14T08:00:39.749000+00:00
fields: OSHPD_ID, PERM_ID, FACILITY_NAME, LICENSE_NUM, FACILITY_LEVEL_DESC, DBA_ADDRESS1, DBA_CITY, DBA_ZIP_CODE, COUNTY_CODE, COUNTY_NAME, ER_SERVICE_LEVEL_DESC, TOTAL_NUMBER_BEDS, FACILITY_STATUS_DESC, FACILITY_STATUS_DATE, LICENSE_TYPE_DESC, LICENSE_CATEGORY_DESC, LATITUDE, LONGITUDE, ObjectId
count: 10961 | ids length: 10961 | ids objectIdFieldName: ObjectId
features page (resultRecordCount=5000): 1000 exceededTransferLimit: True
extent 4326: {"xmin": -124.28838610000001, "ymin": 0, "xmax": 0, "ymax": 42.0559298}
where LATITUDE=0 OR LATITUDE IS NULL OR LONGITUDE=0 -> 8
populated TOTAL_NUMBER_BEDS: 1909 / 10961
group-by ER_SERVICE_LEVEL_DESC (5 values): [('Not Applicable', 10503), ('Emergency - Basic', 295), ('None', 123), ('Emergency - Standby', 31), ('Emergency - Comprehensive', 9)]
group-by FACILITY_STATUS_DESC (3 values): [('Open', 10946), ('Suspense', 14), ('Closed', 1)]
group-by LICENSE_CATEGORY_DESC (18 values): [('Home Health Agency', 4333), ('Hospice', 2706), ('Community Clinic', 1251), ('Skilled Nursing Facility', 1078), ('Chronic Dialysis Clinic', 642), ('General Acute Care Hospital', 458), ...]
time FACILITY_STATUS_DATE newest: '2027-05-12'   oldest: '1916-02-16'
--- where LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open'
count: 454 | ids length: 454
extent 4326: {"xmin": -124.19424689999998, "ymin": 32.61752039999999, "xmax": -114.59508200000002, "ymax": 41.7736588}
populated TOTAL_NUMBER_BEDS: 452 / 454
group-by ER_SERVICE_LEVEL_DESC (4 values): [('Emergency - Basic', 293), ('None', 122), ('Emergency - Standby', 30), ('Emergency - Comprehensive', 9)]
CORS GET status 200 | Access-Control-Allow-Origin: *     CORS OPTIONS status 200 | Access-Control-Allow-Origin: *
item: owner= SVC-Funding-ArcGIS-Dev@hcai.ca.gov access= public modified= 2026-10-14T08:00:41+00:00  licenseInfo: '' 
```

- **T13** — the OID is **`ObjectId`**; `maxRecordCount` 1000; 8 rows at (0, 0) → `LATITUDE <> 0`; the public service
  advertises `Create,Delete,Query,Update,Editing` and is treated read-only.

**PK-09 — Cal OES power outage incidents.**

*Shared probe block C-2 · Cal OES Power Outage Incidents (`/0`) and by County (`/2`) — `verified-live`*

- urls: `.../Power_Outages_%28View%29/FeatureServer/0` · `.../FeatureServer/2`
- probed: t0 10:57:24Z / 10:57:31Z · t1 11:09:25Z / 11:09:31Z · t2 11:30:53Z / 11:31:00Z
```
/0 Power Outage Incidents
objectIdField (literal): 'OBJECTID' | geometryType: esriGeometryPoint | maxRecordCount: 2000 | sr: 3857
editingInfo.dataLastEditDate: 1792580172502 2026-10-21T10:56:12.502000+00:00
fields (13): OBJECTID:OID, UtilityCompany:String, StartDate:Date, EstimatedRestoreDate:Date, Cause:String, ImpactedCustomers:Integer, County:String, OutageStatus:String, OutageType:String, GlobalID:GlobalID, OutageTypeColor:String, OutageStatusColor:String, IncidentId:String
count: 65 | ids length: 65 | ids objectIdFieldName: OBJECTID
extent 4326: {"xmin": -124.16497, "ymin": 32.7550219323, "xmax": -116.46745858182888, "ymax": 40.81963999999999}
populated County: 63 / 65 · ImpactedCustomers 65/65 · EstimatedRestoreDate 61/65 · Cause 56/65
group-by UtilityCompany (4 values): [('PGE', 29), ('SCE', 24), ('SDGE', 10), ('SMUD', 2)]
group-by OutageStatus (1 values): [('Active', 65)]
group-by OutageType (4 values): [('Planned', 33), ('Not Planned', 30), ('Planned maintenance', 1), ('Unplanned', 1)]
time StartDate newest: 1792578780000 2026-10-21T10:33:00+00:00   oldest: 1792175460000 2026-10-16T18:31:00+00:00
where EstimatedRestoreDate < CURRENT_TIMESTAMP -> 16
CORS GET status 200 | Access-Control-Allow-Origin: * | Last-Modified: Wed, 21 Oct 2026 10:56:12 GMT | ETag: 846523331
/2 Power Outages by County   (where Number_Incidents>0)
fields (11): OBJECTID:OID, NAME:String, REGION_:Double, ADMREGION:String, MUTREGION:Double, Number_Impacted_Customers:Integer, Number_Incidents:Integer, Impacted_Customers_Planned:Integer, Impacted_Cutomers_Not_Planned:Integer, Shape__Area:Double, Shape__Length:Double
count: 24 | ids length: 24
CORS GET status 200 | Access-Control-Allow-Origin: * | Last-Modified: Wed, 21 Oct 2026 10:56:12 GMT
--- t1: /0 count 65, lastEditDate 2026-10-21T10:56:12.502Z (unchanged), ETag 846523331; /2 count 24 (unchanged)
--- t2
/0 editingInfo.lastEditDate: 1792581972941 2026-10-21T11:26:12.941000+00:00
/0 count: 62 | group-by UtilityCompany (4 values): [('PGE', 32), ('SCE', 19), ('SDGE', 9), ('SMUD', 2)]
/0 group-by OutageType (4 values): [('Not Planned', 33), ('Planned', 27), ('Planned maintenance', 1), ('Unplanned', 1)]
/0 time StartDate newest: 1792581608000 2026-10-21T11:20:08+00:00   ETag: 2051940163
/2 count: 23 (Number_Incidents>0) | Last-Modified: Wed, 21 Oct 2026 11:26:12 GMT
```

- **T14** — encode the parentheses (`%28View%29`); `OutageType` has four strings for two classes; the polygon layer
  (`/1`) is PG&E-only, so the package binds the incidents (`/0`).
- **T17 — the OID name varies by layer** (`OBJECTID` on eight sources, `ObjectId` on HCAI): read `objectIdField`
  from each layer's metadata at boot.

### 4.7 Trap index

| # | Trap | Where it bites | Guard |
|---|---|---|---|
| T1 | OpenFEMA returns 1,000 rows silently without `$top`; `count` 0 without `$count=true` | declarations | `$top=1000` + `$count=true`; *capped* when they differ |
| T2 | FM declarations never carry `incidentEndDate` | stand-down | MANUAL stand-down date, labelled |
| T3 | date-only midnight-UTC dates | every date | render `YYYY-MM-DD`; never convert |
| T4 | CDN cache up to ~12 min; three stamps disagree | trigger freshness | print `rundate` + fetch time; freshness = max `declarationDate` |
| T5 | one row per area; `000` = statewide | matching | join `fipsCountyCode` = `FIPS`; expand `000` |
| T6 | no geometry in the record | declared area | `CA_Counties` polygons, `outSR=4326` |
| T7 | long `GET` → 404 HTML on services1/services3 | every polygon query | form-encoded `POST`; HTML body = failure |
| T8 | WFIGS stamp ticks with no data change | PK-02 | stamp = delivery; record time printed apart |
| T9 | Cal OES states 5 min, writes only on change | PK-03 | *in force · cadence not verifiable* |
| T10 | CHHS stamps each daily rebuild, 0 rows is real; "not to be aggregated" | PK-05 | verifiable; empty ≠ gap; never merged |
| T11 | LCS is files; `Last-Modified` is the stamp; planned work only; `OPTIONS` 405; flags are strings | PK-06 | oldest district stamp; in-place rule; plain `GET` |
| T12 | DINS is cumulative since 2013; no stamp; `distance` refused | PK-07 | count since `incidentBeginDate`; polygon `intersects` |
| T13 | HCAI `ObjectId`; (0,0) rows; advertises edits | PK-08 | read OID; `LATITUDE <> 0`; read-only |
| T14 | `%28View%29`; vocabulary 4→2; areas PG&E-only | PK-09 | encode; map classes; bind `/0` |
| T15 | LA "Live_Feed" is a 2025 snapshot; the view is empty | PK-04 | bind the view; empty is a state |
| T16 | FIRIS keeps every version; event-driven | PK-01 | newest per incident; not verifiable |
| T17 | OID name varies | every query | read it from metadata |
| T18 | cadence statements are free text, often absent | the register | print the basis per package |
| T19 | `CA_Counties` echoes Origin, static | geography | load once |
| T20 | bbox counts overstate the county | in-area counts | polygon intersects only |
| T21 | layer `editingInfo` lags the query's `Last-Modified` | PK-09, all stamps | stamp = the query response's `Last-Modified` |

## 5. Build steps

**Path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no bundler,
no npm dependencies, no keys, run with `node server.mjs`. How to write the three harnesses is the
`strata-app-build` skill. Build into this recipe's own `app/` folder, replacing whatever is there.

### 5.0 The wizard — the only choices a builder asks

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | Which compact opens | **the illustrative compact (§2.2)** · start empty and import mine | `COMPACT_SOURCE` |
| 2 | Declarations window | **last 24 months** · last 12 · since a date | the OpenFEMA `declarationDate ge` filter |
| 3 | Theme on open | **light** · dark | `theme.mode`, the authored basemap of the pair |
| 4 | Optional write-back of grant and request records to your own ArcGIS tables | **off** · on (§5.9) | `WRITEBACK` |

Echo before building: *"California · OpenFEMA trigger, last 24 months · illustrative compact (9 packages, 31
grants, labelled) · 10 core needs · light · write-back off"* → confirm.

### 5.1 Files

```
app/
  index.html                    shell (§2.3), house tokens per mode (§2.7), one inline module
  compact.mjs                   the domain — DOM-free; every network call through an injectable net.fetch
  layers.mjs                    the map spec (ESRI Web Map JSON), drawingInfo (§2.6b), Esri→GeoJSON, descriptors
  compact-illustrative-ca.json  the seeded register (§2.2) — written by hand from this recipe, validated by both suites
  server.mjs                    zero-dependency static server; opens no sockets of its own
  map-controls/                 VENDORED @strata/map-controls dist/ — never hand-edited
  test-compact.mjs              LIVE suite
  test-render.mjs               OFFLINE suite
  drive.mjs                     BROWSER suite (headless Chrome over CDP)
  README.md                     the record (building-apps.md §5)
  shots/                        screenshots from drive.mjs
```

### 5.2 `compact.mjs` — the domain

DOM-free; imported unchanged by `index.html` and both suites. It owns every number on the screen.

1. **Register.** `loadCompact(json)` validates the §2.11 `dde-compact/1` shape field by field (members, subscribers,
   needs, packages with `activation`, `cadence {text, basis}`, `evidence`, `staleAfterMinutes`, `accessRights`,
   `useRestriction`, `recoveryTailDays`, `grantedTo`) and returns `{ compact, problems[] }`. `source:
   "illustrative"` sets the ILLUSTRATIVE label everywhere; an imported compact keeps the label it carries, or
   none if `source: "customer"`.
2. **`fetchJson(net, url, { post })`** — `GET` with **no custom headers** (T11), or a form-encoded `POST` for any
   query carrying a geometry (T7). A `200` whose body is `{ error }` is a **failure**, never zero rows; a timeout
   is a failure; a `text/html` body is a failure (T7). On failure the source keeps its **last good** reading and
   records `{ failedAt, error }`.
3. **Declarations.** One query (`$top=1000`, `$count=true`); **assert `rows.length === metadata.count`**, else
   flag `capped` (T1). Group rows by `disasterNumber` → `{ key: femaDeclarationString, type, incidentType, title,
   declared, begin, end|null, fips: [...], statewide: fips.includes('000') }`. Dates stay `YYYY-MM-DD` strings (T3);
   `end` null on FM is printed *"not published (FM)"* (T2). Keep `metadata.rundate`, fetch time and the response's
   `Cache-Control` max-age (T4). A MANUAL proclamation has the same shape plus `{ manual: true, by, enteredAt }`.
4. **Geography.** `CA_Counties` once: `County`, `FIPS`, geometry `outSR=4326` with `maxAllowableOffset=0.005`; assert
   58 rows and `FIPS` 3-digit; join declarations on `fipsCountyCode === FIPS` and assert every code joins (T5); `000`
   expands to all 58. Declared-area geometry = the declared counties' polygons (one `POST` per endpoint per county).
5. **Matching** — `evaluate(compact, declaration, today)` per §2.2's rule → per package `{ inForce, reasons[],
   windowFrom, windowTo|null, pastTail }`; per grant `{ pkg, subscriber, state }`. Pure; unit-tested on GANN (23 of 31
   in force) and EM-3646 (17 grants, all past tail on 2026-10-21).
6. **Readings** — `readPackage(net, pkg, area)` for an in-force package:
   - ArcGIS: `?f=json` (OID from `objectIdField`, T17), a `POST` count with the package's where-clause intersected
     with each declared county polygon (T7, T20) — **its response's `Last-Modified` header is the delivery stamp**
     (a CORS-safelisted header; the layer's own `editingInfo` can lag it, T21) — and `outStatistics` max of the
     record field;
   - PK-06: `District_Tiger_Lines` `POST` intersect → districts → each `lcsStatusD{NN}.json` by plain `GET`; stamp =
     oldest `Last-Modified`; record = max `recordEpoch`×1000; in-area = rows whose `beginCounty` names a declared
     county (case-insensitive) **and** whose closure is in place now (`closure.code1097.isCode1097 === "true"`, `code1098`/`code1022` not `"true"`);
   - PK-07: in-area = intersect count **and** `INCIDENTSTARTDATE >= DATE '<declaration incidentBeginDate>'` (T12);
     the older count is printed as *"n older ones not counted"*;
   - PK-03: a drop to 0 zones is re-read once after 15 s before it is believed.
   Returns `{ deliveryStamp|null, timeOfRecord|null, inArea, fetchedAt, oidField, error|null }`.
7. **States and the number** — `needState(need, packages, readings, now)` per §2.1 (best-of); `covered(rows) → { n,
   of: 10, breakdown }`. `staleAfter` from the register; a package with `evidence: "none"` can never be *covered*.
8. **Stand-down** — `withdrawals(evaluation, today, manualStandDown?)` → per grant `{ withdrawBy, state:
   'past-tail'|'within-tail' }`, grouped by provider, with the totals of §2.11.
9. **Local store** — one interface, backed by `localStorage` in the browser and a `Map` in the suites; every read
   and write in `try/catch` (private windows throw). Keys `dde:v1:confirm:<decl>`, `dde:v1:drill`,
   `dde:v1:req:<decl>`, `dde:v1:withdraw:<decl>`, `dde:v1:manual`, `dde:v1:obs:<decl>`, `dde:v1:compact` (an import).
   Observations = one record per poll `{ pkg, at, deliveryStamp, timeOfRecord, inArea, ok }`, capped at 5,000 per
   declaration with the dropped count recorded. **There is no seed function for local state.**
10. **Exports.** `annexModel(...)`, `compactJson(...)`, `requestXml(request, declaration)`, `incidentLayersJson(...)`
    → the §2.11 structures, each carrying the notice text verbatim.

### 5.3 `compact-illustrative-ca.json` — the seeded register

Written once from §2.2 (9 packages, 4 subscriber roles, 10 needs, 31 grants), with `"source": "illustrative"` and
`"notice": "ILLUSTRATIVE COMPACT — NO AGREEMENT EXISTS"`. Endpoints and where-clauses exactly as §3.2; `useRestriction`
strings exactly as §4.3 printed them. **Both suites load it and assert**: 9 packages · 31 grants · every endpoint
answers `?f=json` live (live suite) · every package's need exists · no package claims N5 or N7 · every `cadence.basis`
is one of `publisher-stated | measured | illustrative`.

### 5.4 `layers.mjs` — the map spec

`layers.json`-shaped (genuine ESRI Web Map JSON, EPSG:4326), held in `layers.mjs` and compiled to MapLibre there.
`baseMap` is the catalog's `vt-gray`, resolved through the vendored `basemaps.js` — never a style URL written by hand.
Operational layers (top first): `preview` · `footprint` · `declared` · `coverage` · `counties`. Example renderers (the
rest follow §2.6b):

```jsonc
{ "id": "declared", "title": "Declared counties", "layerType": "GeoJSON",
  "layerDefinition": { "definitionExpression": "FIPS IN ('009')", "drawingInfo": { "renderer": {
    "type": "simple", "label": "Declared county",
    "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [232,89,12,46],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [232,89,12,255], "width": 2 } } } } },
  "popupInfo": { "title": "{County} County — declared", "fieldInfos": [
    { "fieldName": "dde_decl", "label": "Declaration", "visible": true },
    { "fieldName": "dde_pkgcount", "label": "Packages whose footprint covers it", "visible": true },
    { "fieldName": "dde_inforce", "label": "In force here", "visible": true } ] } }
```

```jsonc
{ "id": "coverage", "title": "Packages covering the county", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "classBreaks", "field": "dde_pkgcount", "minValue": 0,
    "classBreakInfos": [
      { "classMaxValue": 8,  "label": "8 or fewer packages", "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [158,202,225,40], "outline": { "type": "esriSLS", "style": "esriSLSNull", "color": [0,0,0,0], "width": 0 } } },
      { "classMaxValue": 99, "label": "9 or more packages",  "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [66,146,198,56],  "outline": { "type": "esriSLS", "style": "esriSLSNull", "color": [0,0,0,0], "width": 0 } } } ] } } } }
```

`dde_*` and `pkg` fields are materialised by `compact.mjs` (never Arcade). Polygon fills stay at low alpha (26–56 of
255). Markers are `esriSMSCircle` only. The `preview` layer's source is rebuilt per selected need from the package's
own features (`POST` query, `outSR=4326`, `resultRecordCount` 2,000, `exceededTransferLimit` → *"capped at 2,000 —
not complete"*); its popup uses the provider's own field names from §3.2 and ends with the passport line.

### 5.5 `index.html` — the shell and the loop, in order

1. **Shell** per §2.3: header, notice bar (persistent; the status line never carries a caveat), members panel, the
   map/phase splitter, the right panel. Panels and the splitter resizable by pointer **and** keyboard with the floors
   in §2.4, `map.resize()` after every change. A global error handler; a favicon; `file://` refused with a one-line
   message.
2. **Map + controls.** `mountMapControls(null, { container: <map section>, catalog, theme: { mode },
   themeBasemaps: { light: "vt-gray", dark: "vt-gray-dark" }, recommendedExtras: ["vt-muted", "usgs-topo",
   "vt-colorful"], layers: descriptors, topLayers: ["declared-line"], onRestyle, onFit, onToggleLegend, legendOpen,
   closePopup, onError })` (no `tools`, no `scale`), then `new maplibregl.Map({ style: controls.initialStyle(),
   transformRequest: basemapTransformRequest(catalog) })` and `controls.setMap(map)`. `onRestyle` re-adds the app's
   sources **only when one is missing**, then `controls.applyLayerState()`. Identify clicks return early while
   `controls.isBusy()`.
3. **Boot.** Read the deep link (`decl`, `tab`). Load in parallel: the register (or the stored import), the counties,
   the declarations. Render members, cards, matrix. Auto-select per §2.1 unless the link names a declaration.
4. **Select a declaration (the loop).** Evaluate (§5.2.5); flip the matrix cells; filter `declared`; fit the map;
   render the grid with every in-force row *"reading…"*, then read each in-force package in parallel and fill its
   row as it lands; compute COVERED; write the deep link; start the pollers.
5. **Poll** each in-force package at its §3.2 cadence (`setTimeout` chains, not `setInterval`, so a slow fetch cannot
   stack); stop polling packages that leave force; re-age every label every 30 s; the header strip summarises ok ·
   stale · failed; append an observation per poll.
6. **Need click** → preview layer + footprint + passport (connections 10–12); *Draft request* → the request form
   pre-filled.
7. **Matrix** → passport + footprint; *Confirm access opened* (initials + note) on an in-force cell; *Undo* in the same
   session.
8. **Blue sky** → cards + drill log; *Drill now* runs `readPackage` against the statewide footprint and stores the
   result locally.
9. **Stand-down** → withdrawal checklist; the MANUAL stand-down date when the record has no end; *Confirm withdrawal*;
   requests closed at stand-down are marked `closed` (local).
10. **MANUAL proclamation** form → a declaration object labelled MANUAL, stored locally, listed above the federal rows.
11. **Import compact** → `loadCompact`; problems listed; nothing applied until *Use this compact*; the previous compact
    kept for *Revert*.
12. **Exports** per §2.11. The annex renders into a print sheet (the map image from `map.getCanvas().toDataURL()` with
    `preserveDrawingBuffer: true`), then `window.print()`. JSON and XML download as Blobs.
13. **Legend** — the coverage key, bottom-left, painted with a one-colour `linear-gradient` fill; click hides a class,
    shift-click isolates, `Esc` clears.
14. **Esc chain** exactly as §2.6. **Keyboard** exactly as §2.8.

### 5.6 `server.mjs`

Static files only; imports only `fs`, `http`, `path`, `url`; steps to the next free port (bounded, and says so);
path-traversal guard tested with encoded payloads; correct `Content-Type` for `.mjs` / `.json` / `.png`. **No proxy** —
every bound source answers the browser directly (§4.6).

### 5.7 Vendor the map controls

```bash
cd strata
pnpm install && pnpm -r build                      # workspace packages resolve from dist/
pnpm --filter @strata/map-controls build
node packages/map-controls/scripts/vendor.mjs      <absolute path of this recipe's app/ folder>
node packages/map-controls/scripts/check-drift.mjs <absolute path of this recipe's app/ folder>   # must print OK
```

Import `./map-controls/map-controls.js` and `./map-controls/basemaps.js`; the thumbnails resolve without
`setThumbBase()`.

### 5.8 The prompt-script — the successive prompts

```
A. Vendor the map controls (§5.7). Write compact-illustrative-ca.json from §2.2 exactly.
B. Write compact.mjs (§5.2) and test-compact.mjs against the live sources, inverting every trap T1–T21 on purpose.
C. Write layers.mjs (§5.4) and index.html (§5.5) — shell, controls, members, matrix, the declaration loop, the grid, COVERED.
D. Add the request queue, confirmations, drills, MANUAL proclamations, stand-down — all LOCAL — NOT SHARED, no seed path.
E. Add the four exports (§2.11), the import, the legend, the Esc chain.
F. Write test-render.mjs (node --check first) and drive.mjs (§6); screenshot; write README.md.
G. Walk the gate in §6.4. Harvest §7 into strata/docs/troubleshooting.md and regenerate the help site.
```

**The builder must refuse to:** put a "verified" badge on any member; seed a drill, confirmation, request, withdrawal or
observation; count an *in force · cadence not verifiable* package as covered; judge freshness from a field that is not
the package's stated delivery evidence; count bounding-box hits as in-area; claim the app activates, grants, revokes or
enforces anything; claim EDXL-RM conformance for a data request; add resource typing, quantities or a routing chain;
fulfil a request with anything but a real endpoint that answered; hand-edit `map-controls/`; mount a style URL on the
map; state a distance.

### 5.9 Optional write-back — your own ArcGIS grant and request tables (off by default)

Coexistence only. **The signature loop never calls it, the app is complete without it, and with it off nothing leaves
the browser.**

- **Configuration** (`WRITEBACK`, entered in a settings dialog, never in the URL): the customer's two table URLs (grants,
  requests) and a **field map** from the record's fields (`decl`, `pkg`, `subscriber`, `state`, `confirmedBy`,
  `confirmedAt` · `need`, `dataset`, `from`, `justification`, `neededBy`, `priority`, `requestedBy`, `approvedBy`,
  `status`) to *their* field names. Nothing is assumed: the dialog reads each table's `?f=json` and refuses unless
  `capabilities` contains `Create`, the server answers as an ArcGIS Server (`currentVersion` present — a read-only
  Strata Serve host is refused, as `@strata/auth-arcgis`'s `assertEsriBackend` does on the React path), every mapped
  field exists with a compatible type, and `objectIdField` is read from the metadata (T17).
- **Token.** A short-lived, referer-bound token the customer's administrator issues, pasted into the dialog, **held in
  memory only** — never stored, never logged, never in an export or a screenshot. No password field exists.
- **Post.** On an explicit *Also post to my ArcGIS* on one record: `POST <table>/addFeatures` with the mapped attributes
  and no geometry. On `addResults[0].success` the record shows *"local copy — also posted to <table> at 15:58
  (objectId N)"*; on failure it stays local and says why. Posting a record to the customer's table **does not grant or
  revoke anything at a provider** and the copy says so.
- **Tests.** The live suite runs the dialog's checks against a public read-only layer and asserts **refusal**; the
  offline suite asserts no network call while `WRITEBACK` is off.

## 6. Verify the app — in its own terms

### 6.1 `test-compact.mjs` — live (target ≥ 150 assertions)

- **Service contracts** for every §3 source: identity, the OID read from metadata (`ObjectId` on HCAI), `outSR=4326`
  geometry in California, the empty-state shape (OpenFEMA `2099` filter → `[]`; `CA_Counties` `FIPS='999'` → no
  features).
- **Each trap asserted present, on purpose** (T1–T21): OpenFEMA without `$top` returns exactly 1,000 and
  `metadata.count` 0; with `$count=true` the count is > 1,000; every FM row since 2025 has `incidentEndDate` null and
  at least one EM/DR row has it set; every California `fipsCountyCode` joins `CA_Counties.FIPS`; a long polygon `GET`
  to the WFIGS host returns `text/html` 404 while the same query by `POST` returns JSON; the CHHS layer's stamp is less
  than 26 h old with 0 or more rows; the Cal OES aggregation's stamp does not move across two reads ≥ 16 min apart (writes on change) while the Caltrans LCS file's and the outage query's stamps do (WFIGS's movement is reported as an observation, not asserted — T8);
  LCS `OPTIONS` is 405 and a plain `GET` carries `Access-Control-Allow-Origin: *`; the DINS intersect count for
  Calaveras exceeds its post-`2026-08-04` count; HCAI has rows at `LATITUDE = 0`; the bbox count exceeds the polygon
  count on HCAI and DINS (T20); the outage layer's count-query `Last-Modified` is never older than its `?f=json`
  `editingInfo` (T21).
- **The register:** 9 packages · 31 grants · every endpoint answers · GANN → 23 of 31 in force, the six packages of
  §2.1 · EM-3646 → 17 grants across 4 providers, all past tail on 2026-10-21.
- **Arithmetic:** windows and tails across month ends; a `000` statewide row expands to 58; best-of need state; the
  COVERED breakdown always sums to 10.

### 6.2 `test-render.mjs` — offline (target ≥ 200 assertions)

`node --check` the shipped module first (and a negative test: a duplicate `const` must fail and name the line). Boot the
real `index.html` body against the DOM + MapLibre stub (faithful `setStyle` / `styledata` / `idle`) over synthetic
payloads, and drive: select GANN → matrix 23 of 31, grid COVERED 3 of 10 with the §2.11 copy for each class; each of
the six states with its exact copy; stale (a stamp 2 days old) and not-answering (a 503) keep the last good reading;
FM end → MANUAL stand-down prompt; EM-3646 → 17 withdrawals, the *ended* banner on Activation; MANUAL proclamation →
labelled everywhere; confirm / undo; drill stores a local record; request draft → exported → fulfilled by a URL whose
probe fails (stays a gap) and by one that answers (✓ labelled *"fulfilled by request"*); import with problems (refused)
and clean (applied, Revert works); a capped declarations response prints *capped*; the request XML parses and every
element name is in the builder's checked list; the annex model sections 1–5 and the banner on every page; the notice
text in all four exports; **no seed path for local state** (fresh store → empty requests, drills, confirmations);
write-back off → no network call; legend filter / isolate / Esc; Esc order; keyboard; splitter and panel resize by
keyboard.

### 6.3 `drive.mjs` — real headless Chrome over CDP (target ≥ 150 assertions)

Drive the signature loop on live data; screenshot the first screen (the auto-selected declaration, its counties, the
matrix flipped and COVERED n of 10 — **the app opens on its signature**), all three phases, both themes, the open
basemap gallery, a previewed need, the request form, the annex print sheet and the phone layout. Plus:
- **Map controls conformance** — `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers: 1 } })`;
  its passed/failed counts join the total.
- **Basemap** — the gallery lists all 33 catalog entries (Recommended + More); no request to a host matching
  `BASEMAP_DENY`; `styleDelegateUrls(map.getStyle())` all match `BASEMAP_HOSTS`; theme swap moves `vt-gray` ↔
  `vt-gray-dark`; an explicit pick then survives a theme swap. Screenshot the same view on `osm` and `vt-gray` and keep
  the pair the screenshot supports.
- **Liveness** — block one in-force host mid-session (`Fetch.enable` + `Fetch.failRequest`): its row turns ✕ NOT
  ANSWERING with the last good reading, the rest stay; unblock → recovers. Block `www.fema.gov`: the declarations list
  keeps last-good.
- **Empty state** — fulfil the OpenFEMA query with `[]`: the designed empty list and the MANUAL offer render, the map
  stays drawn.
- **Software compositor** — one run with `--disable-gpu`: nothing over the map paints a blank box.
- **Geometry** — the drawer clears the cluster and the right panel; dragging the splitter or a panel changes the map
  canvas box; nothing overlaps the attribution.

### 6.4 The gate — the emergency checks, every one

- [ ] **Freshness on screen** for every polled source — delivery stamp, time of record, time of fetch, cadence — and a
      forced refresh failure keeps last-good data (§6.3).
- [ ] **The empty state renders** against an empty declarations response (§6.3), and every need's empty / not
      triggered / no-agreement copy renders (§6.2).
- [ ] **Every local state says "LOCAL — NOT SHARED"** — confirmations, drills, requests, withdrawals, MANUAL
      proclamations, imports — and all four exports open.
- [ ] **Every seeded record is labelled generated** — "ILLUSTRATIVE — NO AGREEMENT EXISTS" on the header, every card,
      every passport, every grant tooltip, the annex banner, the JSON, the XML comment and each `layers.json`
      description; no "verified" badge anywhere; seeded terms never enter a measured figure.
- [ ] **No screen claims authority** — the notice bar on screen, the annex banner on every page, the notice in the JSON,
      the XML comment; no word claims the app grants, activates, revokes or enforces.
- [ ] **No distance is stated** anywhere; "in the declared area" is a polygon intersection (§4.5).
- [ ] **Never silently truncated** — the declarations count, preview caps, observation cap and the `layers.json` "+1 not
      exportable" line.
- [ ] **The standard map controls** — cluster in order, gallery with the full catalog, `check-drift` **OK**, conformance
      green, a screenshot of the open basemap gallery in the handback.
- [ ] **No deny-listed basemap request**; basemap from the catalog; theme swap works.
- [ ] **English only**; no `lang-switch`; LTR.
- [ ] **The build used no private file except `.private/data_sources/data_sources_*.md`** — and in fact needs none.
- [ ] **The first screen answers the question** — a declaration, its counties, the matrix flipped and COVERED UNDER
      AGREEMENT n of 10 with every gap classified, by screenshot.
- [ ] Three suites green; the README states **N assertions (a live + b offline + c browser)**, the date, the run command,
      the honest limits and anything unverified.

**Honest limits to print in the README.** The compact is illustrative: no agreement exists between these agencies, and
its terms are placeholders wherever no publisher statement exists. Three of the nine packages cannot be checked for
cadence from outside because their endpoints write only on change. The federal record carries no end date for FM
declarations, so their stand-down is entered by hand. Freshness history exists only for the times this browser was
open. Confirmations, drills and requests are one operator's, in one browser, until exported. The app grants, activates
and revokes nothing.

## 7. Harvest into `strata/docs/troubleshooting.md`

Add each as *symptom → cause → guard*, marked, after the build confirms it (then regenerate the help site with
`python3 strata/docs/help/build_site.py`).

**Data traps** `[data]`
1. **OpenFEMA silently returns 1,000 rows** when a query has no `$top`, and `metadata.count` reads 0 unless
   `$count=true` is asked — 1,691 California rows came back as 1,000 with nothing saying so (§4.1). Guard: always send
   `$top` and `$count=true` and compare (§2 *Counting and paging*).
2. **A record that never publishes an end** — FEMA's declarations summaries leave `incidentEndDate` null on every fire
   management (FM) declaration since 2025 while EM and DR rows carry one; an app that waits for the end to stand down
   never does. Guard: treat "no end" as a designed state and take the date by hand, labelled (§3 *Field semantics*).
3. **A long query `GET` turns into a 404 HTML page on some ArcGIS Online hosts and not others** — the same ~2,150-char
   polygon query was JSON on `services.arcgis.com`/`services5`/`services7` and a 404 `text/html` page on
   `services1`/`services3`. Guard: send any geometry by form-encoded `POST` (a simple CORS request; `*` came back) and
   treat an HTML body as a failure (§5 *Services and hosts*).
4. **"Fully updated every 5 minutes" is a schedule, not a stamp** — the Cal OES evacuation aggregation states a 5-minute
   rebuild while its edit stamp stayed on one value for two days; a daily shelter layer, by contrast, writes its stamp
   at every rebuild even with zero rows. Only the second can prove delivery. Guard: classify each layer's stamp as
   *refresh* or *on change* by two reads, and never call an on-change layer late (§3 *Field semantics*).
5. **A bounding box is not the county** — HCAI facilities 22 in Calaveras's box, 5 in the county; DINS 1,604 vs 1,282.
   Guard: intersect the polygon (§4 *Geometry and measurement*).
6. **A cumulative layer counts history as current** — the DINS master holds every inspection since 2013, so "inspections
   in the declared county" is 1,282 for a county with none this year. Guard: filter on the event's start date ≥ the
   declaration's incident begin.

**App and library gaps** `[core: open]`
7. **No export target for a single record** — `export` acts on a map or a table; exporting one drafted request as XML lives
   inside the queue widget. Candidate: `export` with `{ recordId }`.
8. **Freshness capture is per app** (again) — the delivery stamp / time of record / time of fetch / cadence / last-good
   block is re-implemented here; the third live app to do so. Candidate: a freshness block on `@strata/data-source`.
9. **Five widget candidates** shipped app-local with fallbacks — `grant-matrix`, `package-cards`, `agreement-grid`,
   `request-queue`, `withdrawal-checklist` (§2.10). Promote under `COMPONENT-MANIFEST.md` §10.2 when a second recipe
   needs one; the silhouette is a template candidate, **"data-compact"** (utility mutual aid, health-information
   exchanges, port consortia).
10. **A views-node lifecycle cannot keep one map without app code on the React path** — three phases over one mounted map
    needs the map outside the `views` node and the phase driving the map's mode; the `viewChange` → map-mode wiring is
    not expressible as a connection. Candidate: `viewChange` → `filter` with per-view `mapState` honoured for GeoJSON
    sources.

## 8. Sources

**Standards, doctrine and precedent** (read for §1)
- FEMA, *National Incident Management System*, Third Edition, October 2017.
- OASIS, *Emergency Data Exchange Language Resource Messaging (EDXL-RM) 1.0*, OASIS Standard with Approved Errata,
  22 December 2009.
- resources.data.gov, *DCAT-US Schema* v1.1 and v3.0.
- FEMA, *ICS 213RR Resource Request Message* (ICS Forms v3); FEMA EMI IS-703.b.
- EMAC — emacweb.org (*How EMAC Works*; Mission Ready Packages; Resource Support Agreement).
- National Research Council, *Successful Response Starts with a Map* (2007).
- GAO-03-874T; GAO-20-396; GAO-22-104039.
- Greater London Authority, *Data Sharing Agreement: People affected by an emergency* v1.1 (July 2022); UK ICO, data
  sharing code (emergencies); CalHHS Data Exchange Framework (AB 133); California Master Mutual Aid Agreement (1950);
  19 CCR §2403 (SEMS); Oregon OEM sample 9-1-1 GIS Data Sharing Agreement.
- Products read for the market table in §1: HDX documentation; Copernicus EMS Rapid Mapping; FEMA Disasters
  GeoPlatform (FGDC description); California State Geoportal and the Cal OES Public Data Hub; FDEM GATOR; NAPSG SARCOP;
  GeoCollaborate (NASA Spinoff); Juvare WebEOC / Exchange; Esri ArcGIS partnered and distributed collaborations;
  Databricks Delta Sharing; Veoci; Intterra; TAK Server (GitHub).

**Data** (all probed 2026-10-21; URLs in §3)
- FEMA — OpenFEMA `DisasterDeclarationsSummaries` v2.
- California State Geoportal — `Boundaries/CA_Counties`. Caltrans — `CHboundary/District_Tiger_Lines`; Lane Closure
  System (`cwwp2.dot.ca.gov`).
- CAL FIRE — CA Perimeters NIFC FIRIS public view; DINS master (`POSTFIRE_MASTER_DATA_SHARE`). NIFC — WFIGS Incident
  Locations Current.
- Cal OES — California Evacuation Aggregation Layer (`CA_EVACUATIONS_CalOESHosted_view`); Statewide Power Outages
  (Public View). Los Angeles County OA — Genasys Alert & Warning Areas (view).
- CHHS — California Open Shelters (`Open_Shelters_Public`). HCAI — Current Healthcare Facility Listing.
- The inventories — `.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`.

**Library** — `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (§3b `mapControls`, §6c
theme-following basemap, §10 freestyle charter) · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` ·
`strata/docs/how-to/find-and-verify-data.md` · `strata/packages/map-controls/README.md` · the `strata-app-build` skill.

*Esri, ArcGIS and CARTO are used nominatively to identify their services; this app is not affiliated with or endorsed
by them. It coexists with each agency's own systems of record and replaces none of them.*
