# strata-recipes

**Production-grade recipes for building real GIS web applications with AI.**

Each recipe in this repository is a complete, reproducible path from a business question to a working,
map-centric web application — the research behind the design, the layout, **curl-verified live data
sources**, a verification checklist, and a prompt-script an AI agent runs end to end.

Pair a recipe with **[strata-app-builder](https://github.com/tabaqatdev/strata-app-builder)** and an AI
assistant. You supply the recipe; the assistant builds the app.

```
recipe (what to build, on which verified data)
      +
strata-app-builder (how to build it — React + MapLibre + ESRI Web Map JSON)
      +
AI assistant (does the building)
      =
a finished application
```

---

## Quick start

**1. Get the builder.**

```bash
git clone https://github.com/tabaqatdev/strata-app-builder.git
cd strata-app-builder
```

**2. Get the recipes** — cloned *into* the builder as `recipes/`, so the two sit together:

```bash
git clone https://github.com/tabaqatdev/strata-recipes.git recipes
```

**3. Build.** Open the project in Claude Code and point `/recipe` at the one you want:

```
/recipe recipes/hydrology/watershed-and-water-resources-portal/recipe.md
```

Or just describe it — *"build the watershed portal"* — and the assistant will find the recipe.

The build flow is: **wizard** (a short, grouped interview with sensible defaults) → **verify the data**
(§4 is run against the live services *before* any code is written) → **build** → **test** → **run**. The
app is built into `app/` beside the recipe, so the two travel together.

> **Not using Claude Code?** A recipe is plain Markdown and self-contained. Paste it into any capable
> assistant along with the strata-app-builder README and ask it to follow §5.

---

## What a recipe contains

Every finished recipe carries the same five sections. This is the contract — a file missing §3 or §4 is a
**scaffold**, not a recipe, and must not be built.

| Section | What it holds |
|---|---|
| **§1 Study** | How the market frames this problem — page-verified competitive research, the incumbent products, and where this design goes further. Never written from memory. |
| **§2 Layout** | The silhouette and the app template assignment — the app's shape before a line of code. |
| **§3 Data sources** | Real services with **real field names**, curl-checked live. A fabricated endpoint is worse than a blank. |
| **§4 Verify** | The probe to run *before* building: identity, counts, page size, field population, value shape, extent, CORS posture. |
| **§5 Prompt-script** | The consecutive commands that create the map, add and style layers, write popups, assemble panels and widgets, and export. |
| **Guided wizard** | An Instant-App-style configuration interview run before §5. Collects properties only — it never invents data or widens scope. |

The rule that matters most: **§3 and §4 are measured, not remembered.** Every field name, count and
extent in these files came out of a real response.

---

## The catalog

**67 recipes: 66 in 15 of the 16 published categories, plus 1 for Saudi Arabia.** Every recipe here is
researched and data-verified. Most have been built into a working application at least once; the 12 marked
**†** have not been built yet.

Categories — and the order they appear in below — follow the published catalog at
**[tabaqat.net/solutions](https://tabaqat.net/solutions)**. Every category listed there has a section
here, including the ones still empty, so you can see what is landing next.

### Emergency Management and Response · 6

| Recipe | What it answers |
|---|---|
| [`common-operating-picture`](emergency-management-and-response/common-operating-picture/) | **The Picture** — pick an incident and its picture assembles itself: perimeter, damage, shelters, evacuation zones, closures, cameras. |
| [`live-dashboard`](emergency-management-and-response/live-dashboard/) | **The Watch Wall** — an unattended EOC wall that self-rotates through views, shows how fresh every feed is, and breaks rotation to escalate. |
| [`critical-infrastructure`](emergency-management-and-response/critical-infrastructure/) | **Lifelines** — the 8 FEMA community lifelines as a status ledger, coloured by live feeds and confirmed by humans. |
| [`hazard-impact-analyzer`](emergency-management-and-response/hazard-impact-analyzer/) | Draw or import a flood / fire / storm / hazmat zone and answer *"who and what is inside it?"* |
| [`avl-tracker`](emergency-management-and-response/avl-tracker/) | Where is every unit, what is its status, and which one is nearest to this incident? |
| [`disaster-data-exchange`](emergency-management-and-response/disaster-data-exchange/) | **The Compact** — agencies register data-sharing packages in blue skies, so sharing is instant when it matters. |

### Geodata Management · 3

| Recipe | What it answers |
|---|---|
| [`atlas-open-data-hub`](geodata-management/atlas-open-data-hub/) | **Geo Atlas** — one open-data atlas product serving many catalogs from a single build. |
| [`enterprise-layer-registry`](geodata-management/enterprise-layer-registry/) † | Across the whole ArcGIS estate: what layers exist, is each host reachable today, which layers are stale, and which are near-duplicates? |
| [`metadata-and-alias-governance`](geodata-management/metadata-and-alias-governance/) † | For layers about to be shared or submitted: which metadata is present, empty or absent, and what must be fixed before each one goes out? |

### Financial Services · 11

| Recipe | What it answers |
|---|---|
| [`branch-atm-dashboard`](financial-services/branch-atm-dashboard/) | Is the estate serving customers right now — and how many people does this outage put out of reach? |
| [`atm-cash-service-routing`](financial-services/atm-cash-service-routing/) | What does a cash run cost per delivered unit — and is an extra stop cheaper than the emergency run it prevents? |
| [`collateral-portfolio-risk-map`](financial-services/collateral-portfolio-risk-map/) | **The Coverage Board** — how much collateral value sits inside a published hazard zone, and how much sits where no published hazard map speaks at all? |
| [`asset-level-exposure-scoring`](financial-services/asset-level-exposure-scoring/) | At which published severity level does this asset change hazard band — and for which perils does no published level exist at all? |
| [`concentration-exposure-analyzer`](financial-services/concentration-exposure-analyzer/) | **The Limit Ledger** — which exposure bucket is closest to its own appetite limit, and how much new business fits before the line is crossed? |
| [`property-peril-report`](financial-services/property-peril-report/) | What does published hazard mapping say about **this one address** — and how close is it to a different answer? |
| [`climate-scenario-explorer`](financial-services/climate-scenario-explorer/) | At which horizon do two pathways stop agreeing for this portfolio? |
| [`climate-risk-regulatory-reporting`](financial-services/climate-risk-regulatory-reporting/) | Which framework line items are evidenced by a real source with a printable vintage four weeks before the report goes out — and which are not? |
| [`resilience-disclosure-pack`](financial-services/resilience-disclosure-pack/) | **The Tray** — what goes into the board pack, in what order, and does the argument still stand once it is composed? |
| [`fraud-aml-geo-dashboard`](financial-services/fraud-aml-geo-dashboard/) | **The Rate Queue** — which alert do I work next, and is this cluster a rate against exposure or just a population map? |
| [`financial-inclusion-coverage`](financial-services/financial-inclusion-coverage/) | How many people fall outside the coverage standard — and how much of that number is the standard's own definition? |

### Real Estate · 8

| Recipe | What it answers |
|---|---|
| [`site-selection`](real-estate/site-selection/) | **The Swing Slate** — which site leads, what its score is made of, and how far your assumptions must move before another wins. |
| [`development-pipeline-tracker`](real-estate/development-pipeline-tracker/) | How long does a project really take from entitlement to permit to completion — and how many never make it? |
| [`land-bank-and-acquisition-screening`](real-estate/land-bank-and-acquisition-screening/) | Which deal-killing constraints are present on this land, which can be cleared, and which can no public record answer? |
| [`portfolio-and-asset-register`](real-estate/portfolio-and-asset-register/) | Across everything owned **and leased**, what reaches a lease or tenure event inside the planning horizon? |
| [`property-hazard-exposure`](real-estate/property-hazard-exposure/) | Which buildings carry a retrofit duty that is already law — and what has that duty cost owners who have already met it? |
| [`tenant-mix-and-catchment`](real-estate/tenant-mix-and-catchment/) | Which retail category is present in most centres like this one and absent here — and what in the trade area supports it? |
| [`transaction-and-market-activity`](real-estate/transaction-and-market-activity/) | How much recorded transaction evidence exists to price this kind of property on — and where does it run out? |
| [`valuation-and-taxation-base-map`](real-estate/valuation-and-taxation-base-map/) | How much of an assessed value is explained by what the parcel is — and how much by when it last changed hands? |

### Utilities · 3

| Recipe | What it answers |
|---|---|
| [`network-operations`](utilities/network-operations/) | A shared, keyless network picture — grid posture, customers out, active PSPS, peak wind. |
| [`service-line-inventory-portal`](utilities/service-line-inventory-portal/) | Which water systems will lose the right to post a non-lead statement on 1 November 2027, and how many lines stand in the way? |
| [`wildfire-risk-and-psps-exposure`](utilities/wildfire-risk-and-psps-exposure/) | Which high fire-threat circuits were de-energized more than once last season, and how many customers sat on them? |

### Transportation · 3

| Recipe | What it answers |
|---|---|
| [`airports-aviation`](transportation/airports-aviation/) | **The Altimeter** — every ceiling that governs this spot, which one bites first, and by how many feet. |
| [`fleet-and-route-coverage`](transportation/fleet-and-route-coverage/) † | Which service blocks had no pass or too few, and in which city is service thinnest? |
| [`logistics-and-last-mile-coverage`](transportation/logistics-and-last-mile-coverage/) † | Which ZIPs fall inside the delivery promise when reach is measured on the road — and which only on a straight-line ring? |

### Health · 9

| Recipe | What it answers |
|---|---|
| [`access-to-care`](health/access-to-care/) | **Who's Outside** — how many people fall beyond the standard that actually applies here, and who are they? |
| [`shortage-area-explorer`](health/shortage-area-explorer/) | For the designations covering this ground: which criterion carried each one, when does it lapse, and what does it unlock? |
| [`health-equity-overlay`](health/health-equity-overlay/) | **The Residual** — which tracts come out worse than the state's own index of community conditions predicts, and where is that gap larger than the measurement error? |
| [`facility-capacity-catchment`](health/facility-capacity-catchment/) | For this facility: what is it licensed to do, how much of that is used, which places actually depend on it, and how much of its own catchment goes elsewhere? |
| [`hospital-network-planning`](health/hospital-network-planning/) | Across this group's estate, where does the next unit of capacity return the most — and how much of that return is taken from our own sites? |
| [`counted-need-funded-inventory`](health/counted-need-funded-inventory/) | Between the population this Continuum of Care counted and the beds and services it funded, where does the two-sided picture diverge? |
| [`public-health-preparedness`](health/public-health-preparedness/) | If a surge of this size arrived in this jurisdiction, where does the health system break first — and which populations are behind the break? |
| [`humanitarian-response-map`](health/humanitarian-response-map/) | Which sector × place cells carry counted people in need and no reporting operational presence — and how many people are in them? |
| [`mission-impact-map`](health/mission-impact-map/) | Where this organisation worked last year, did the published measures move differently than where it did not? |

### Environment · 3

| Recipe | What it answers |
|---|---|
| [`agriculture-land-use`](environment/agriculture-land-use/) | **The Ledger** — acre by acre, class by class, what this farmland became between two survey cycles. |
| [`esg-reporting-map`](environment/esg-reporting-map/) † | For each location-based figure in a sustainability statement: which sites make it, which layers were checked, and can the assurer re-perform it? |
| [`nature-interface-screening`](environment/nature-interface-screening/) † | Which of TNFD's five sensitive-location criteria does each site or supplier meet, and on which layer? |

### Education · 3

| Recipe | What it answers |
|---|---|
| [`campus-operations`](education/campus-operations/) | **The Standards Rack** — buildings, assets, space and safety on one campus map, measured against the lines somebody else drew. |
| [`enrolment-and-demand-forecast`](education/enrolment-and-demand-forecast/) † | Which districts are gaining or losing pupils in the grade band I serve? |
| [`school-siting-and-catchment`](education/school-siting-and-catchment/) † | How many children live around each candidate site, and how many seats do nearby schools already hold? |

### Industry · 3

| Recipe | What it answers |
|---|---|
| [`mining-and-concession-compliance`](industry/mining-and-concession-compliance/) | **The Rule Cascade** — may this mine lawfully sell to a public agency, and what can the public record *not* show? |
| [`plant-and-warehouse-siting`](industry/plant-and-warehouse-siting/) † | How much of this site can hold a truck loading bay at the distance California's law sets from sensitive receptors? |
| [`supply-chain-and-distribution-map`](industry/supply-chain-and-distribution-map/) † | If a node closes, merges or opens, how many demand points and households fall outside the service band? |

### Marketing · 3

| Recipe | What it answers |
|---|---|
| [`catchment-and-market-share-analyzer`](marketing/catchment-and-market-share-analyzer/) | How much of this share number is the market, and how much is our own choice of denominator? |
| [`competitor-and-whitespace-map`](marketing/competitor-and-whitespace-map/) | Which pockets of households lie beyond the reach of every competing outlet — and stay so in a second, independent register? |
| [`sales-territory-design`](marketing/sales-territory-design/) | How far out of balance are the current territories, and which ZIP moves fix that with the least disruption? |

### Energy · 4

| Recipe | What it answers |
|---|---|
| [`pipeline-integrity-evidence-pack`](energy/pipeline-integrity-evidence-pack/) | **The Alignment Strip** — milepost by milepost: what can be proved today, and which record only the operator holds. |
| [`interconnection-and-der-siting`](energy/interconnection-and-der-siting/) | For each shortlisted site, which nearby feeder segments publish enough hosting capacity for the project — and which sites have none? |
| [`renewables-siting-and-yield`](energy/renewables-siting-and-yield/) | How strong is the solar or wind resource at each site, how does the State's planning screen class the land, and how far is transmission? |
| [`right-of-way-and-encroachment`](energy/right-of-way-and-encroachment/) | How many published structures stand within 50 ft and 660 ft of the line, mile by mile, and where has the ground changed since? |

### Telecom · 3

| Recipe | What it answers |
|---|---|
| [`underserved-gap-and-take-rate`](telecom/underserved-gap-and-take-rate/) | Which gap is this — the one nobody *can* buy from, or the one nobody *does* buy from? |
| [`grant-application-map-pack`](telecom/grant-application-map-pack/) | Is the project area we drew fundable on the programme's own map — and which maps and tables must the application attach? |
| [`tower-and-wireless-coverage-viewer`](telecom/tower-and-wireless-coverage-viewer/) | Which cells hold unserved locations that no fixed-wireless provider claims, and how far is each from a registered structure? |

### Local Government · 1

| Recipe | What it answers |
|---|---|
| [`public-information-map`](local-government/public-information-map/) | *There's a crew outside with a saw — what is it, how long will it be there, and can I still act on it?* |

### Hydrology · 3

| Recipe | What it answers |
|---|---|
| [`watershed-and-water-resources-portal`](hydrology/watershed-and-water-resources-portal/) | The question every water figure hides: *is this measured, or is it modelled?* |
| [`coastal-hazard-and-inundation`](hydrology/coastal-hazard-and-inundation/) † | In what order do coastal assets go under, and at which published sea-level-rise step? |
| [`flood-hazard-map-portal`](hydrology/flood-hazard-map-portal/) † | Which published flood maps govern each site today, and as of which dates? |

### Saudi Arabia · 1

*A country section, in addition to the published categories.*

| Recipe | What it answers |
|---|---|
| [`saudi-market-data-explorer`](saudi-arabia/saudi-market-data-explorer/) | For any district in Saudi Arabia: who lives there, what is mapped, what property sells for — and how does it compare with another? |

### GeoAI · 0

*No recipes published yet.*

---

## Repository layout

```
recipes/
  <category>/
    <solution>/
      recipe.md
```

Categories follow the published catalog at **https://tabaqat.net/solutions** — lowercase, hyphenated.

---

## Roadmap

This catalog is growing to cover **every solution published at
[tabaqat.net/solutions](https://tabaqat.net/solutions)** — all 16 categories — and further solutions
beyond that list.

Recipes land **one at a time**, each into its category section above. A recipe is published only once §1
Study is page-verified and §3/§4 are curl-checked against live services. That bar is the point: a recipe
naming a service that does not exist, or a field that is never populated, costs more than no recipe at
all — so a category filling up slowly is the intended pace, not a gap.

---

## Related repositories

- **[tabaqatdev/strata-app-builder](https://github.com/tabaqatdev/strata-app-builder)** — the Claude Code
  template these recipes build on. React + MapLibre GL JS, ESRI Web Map JSON as the map contract. MIT.
  **You need this repository too** — recipes describe *what* to build; the builder is *how*.
- **[Strata Server](https://tabaqat.net/platform)** — serves GeoParquet as a FeatureServer.
- **ArcGIS REST** — recipes read public and secured FeatureServers directly.

---

## License

<!-- TODO: confirm before making this repository public. -->

© Tabaqat. See `LICENSE`.
