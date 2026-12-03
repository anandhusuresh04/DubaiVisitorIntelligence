<div align="center">
  <img src="assets/banner.png" alt="Dubai Visitor Intelligence — Spatial Observatory, illustrative Dubai-inspired project artwork" width="100%" />
  <h1>Dubai Visitor Intelligence</h1>
  <h3>Spatial Observatory</h3>
  <p><strong>Tourism economics · Urban mobility · Geospatial intelligence · Research reliability</strong></p>
  <p>An independent research application examining the relationship between the visitor economy, urban infrastructure and the geography of visitor services through an offline, interactive spatial workspace.</p>
  <p>
    <img alt="Portfolio case study" src="https://img.shields.io/badge/Edition-Portfolio%20Case%20Study-102535?style=flat-square&labelColor=07121D" />
    <img alt="Eight research modules" src="https://img.shields.io/badge/Research%20Modules-8-D9BD87?style=flat-square&labelColor=07121D" />
    <img alt="Three geographic modes" src="https://img.shields.io/badge/Geographic%20Modes-3-147E8B?style=flat-square&labelColor=07121D" />
    <img alt="Offline runtime" src="https://img.shields.io/badge/Runtime-Offline-1D3546?style=flat-square&labelColor=07121D" />
    <img alt="Native WebGL2 and Canvas" src="https://img.shields.io/badge/Rendering-WebGL2%20%2F%20Canvas-147E8B?style=flat-square&labelColor=07121D" />
  </p>
  <p><a href="#research-motivation">Research</a> · <a href="#application-design">Application</a> · <a href="#engineering-architecture">Engineering</a> · <a href="#research-methodology">Methodology</a> · <a href="#validation-and-limitations">Validation</a> · <a href="#author">Contact</a></p>
</div>

---

> [!NOTE]
> **Public portfolio documentation.** The working application is maintained locally as a private research edition. This repository describes the implemented research design and technical architecture; it does not distribute the runtime, datasets, geographic derivatives, dashboard captures or numerical research findings. No public demo or application download is currently available. The banner is illustrative artwork, not a geographic observation or a screenshot of the application.

## Research motivation

Tourism statistics can describe how many visitors arrive, where they come from and how hotels perform. They do not, on their own, describe how a visitor encounters the city after arrival.

A mapped hotel may appear close to a transport stop while the underlying network produces a different distance. A facility with no recorded wheelchair information may be accessible in practice, but the available evidence cannot establish that. A comparison of digital readiness can depend on how unknown observations are treated. Each problem requires its own analytical population, measurement definition and interpretation boundary.

Dubai Visitor Intelligence brings these questions into a single environment without reducing them to a universal visitor-experience score. What began as business intelligence reporting evolved into a browser-native spatial observatory with geographic exploration, interactive research modules and an inspectable evidence registry.

The central design principle is **to make analytical assumptions visible and testable**, not to hide them behind a polished visualization.

## Project at a glance

<table>
  <tr>
    <td width="25%" align="center"><h2>8</h2><strong>Research modules</strong><br/><sub>Distinct analytical domains</sub></td>
    <td width="25%" align="center"><h2>3</h2><strong>Geographic modes</strong><br/><sub>Atlas, architecture and analytical 3D</sub></td>
    <td width="25%" align="center"><h2>441</h2><strong>Scenario combinations</strong><br/><sub>21 × 21 assumption levels</sub></td>
    <td width="25%" align="center"><h2>Offline</h2><strong>Local runtime</strong><br/><sub>No required backend or external map API</sub></td>
  </tr>
</table>

These are implementation and experimental-design characteristics, not published tourism or mobility findings.

## Application design

The eight modules connect economic, spatial and information-oriented research through a consistent interaction model, while maintaining their respective analytical scopes.

| Module | Research question | Implemented interaction |
| :--- | :--- | :--- |
| **00 · Overview** | How can economic indicators and urban geography be explored together? | Three geographic modes, spatial search, Layer Studio, feature inspection and camera controls |
| **01 · Visitor Economy** | What can published tourism, hospitality and historical aviation indicators describe? | Year and airport selectors, indicator comparisons, historical aviation and data views |
| **02 · Transport Reach** | How does nominal stop proximity depend on mode and distance threshold? | Facility, mode and distance filters; sensitivity matrix and geographic inspection |
| **03 · Last-Mile Connectivity** | How does the distance definition affect coverage on a matched population? | Attachment tolerance, distance threshold, paired denominators and local profiles |
| **04 · Inclusive Information** | Where is recorded wheelchair information incomplete? | Four-state classification, category selection and geographic inspection |
| **05 · Amenity Ecosystems** | How does spatial aggregation affect co-location and diversity? | Grid size/origin, screening thresholds, category richness, entropy and 3D context transfer |
| **06 · Digital Readiness** | How sensitive are channel comparisons to unobserved information? | Independent assumption sliders, scenario heatmap, denominator controls and numerical matrix |
| **07 · Evidence & Reliability** | What evidence supports each interpretation, and what remains unresolved? | Claim inspection, evidence filters, source chronology, diagnostics and release controls |

### One geographic workspace, three representations

| Scientific Atlas | Architecture | Analytical 3D |
| :--- | :--- | :--- |
| Two-dimensional thematic exploration | Source-derived urban geometry and explicit height provenance | Extruded grid cells representing analytical measurements |
| Focuses on geographic patterns, overlays and inspection | Distinguishes recorded heights, eligible level-derived estimates and unknown heights | Supports linear or square-root display scaling and adjustable column geometry |
| Analytical geography remains tied to the selected scope | Contextual geometry does not enlarge the research population | Display transformations do not change the underlying measurement |

The application uses a shared **Dubai Nocturne** design language: midnight navy, deep teal, champagne gold and restrained spatial accents. The Overview is designed as a fixed-screen workspace; detailed modules use progressive vertical layouts to preserve readable charts, tables and methodological notes.

## Engineering architecture

<p align="center">
  <img src="assets/architecture.svg" alt="Engineering architecture: governed source inputs feed separate analytical and geographic processing paths; the local analytical runtime and geographic renderer feed eight interactive modules, with separate numerical, spatial, browser and release checks." width="100%" />
</p>
<p align="center"><sub>System schematic of the private implementation · data flow and verification are distinct · not an executable release diagram</sub></p>

The architecture deliberately separates **analytical populations, contextual geography, rendering and evidence verification**. Analytical definitions can remain stable while spatial presentation evolves. Local runtime data drives the research modules; separately prepared spatial tiles provide geographic context. Frozen reference fixtures support regression tests rather than serving as substitutes for observed data.

### Technology stack

| Layer | Implementation in the private application |
| :--- | :--- |
| User interface | HTML5, CSS, native JavaScript, local SVG/WebP artwork |
| Geographic rendering | Native WebGL2, Canvas fallback, camera controls, tile cache and feature inspection |
| Data engineering | Python, pandas, NumPy, Pyogrio, Shapely and PyProj |
| Spatial processing | Source-derived geometry, projected metric coordinates, height screening and compressed spatial tiles |
| Analytical computation | JavaScript calculation logic, local research records, scoped filters and scenario controls |
| Verification | Python and Node.js numerical replay, Playwright/Chromium browser tests and manual Windows checks |
| Integrity | SHA-256 file manifests and provenance records |
| Deployment | Local HTML entry point and Windows launcher; no required server or external map token |

The shipped private browser runtime does not require a Power BI installation or a third-party JavaScript mapping framework. Development and data-processing dependencies are separate from ordinary runtime requirements.

### Engineering decisions

| Decision | Rationale |
| :--- | :--- |
| Separate contextual geometry from analytical facilities | Adding geographic context must not change eligible analytical populations or denominators. |
| Explicit building-height provenance | Source-reported heights and level-derived estimates require different labels; unsupported heights remain flat. |
| Local spatial tiles and caching | Support offline exploration without requiring externally hosted basemap requests. |
| Independent module state | Unrelated filters should not silently alter other research domains. |
| Matched eligibility and frozen reference fixtures | Keep comparisons interpretable and protect numerical definitions during interface revisions. |
| Separate verification from release approval | Passing technical tests cannot establish source redistribution permission. |

Read the [engineering architecture documentation](docs/ARCHITECTURE.md) for subsystem responsibilities, rendering decisions and interaction state.

## Research methodology

The research design emphasizes explicit eligibility criteria, comparable denominators, missing-data treatment and sensitivity analysis. The methods below are documented without disclosing research outputs.

### Transport proximity and network comparisons

Nominal stop proximity measures distance to eligible archived transport stops under a selected mode and threshold. It is not a measure of actual journeys or service quality.

For a matched eligible population of size `N` and threshold `d`:

```text
Coverage (%) = 100 × count(distance ≤ d) / N
Coverage gap (pp) = straight-line coverage − modelled network coverage
```

The two measures use the same paired population. Attachment failures and disconnected records are accounted for separately, not treated as observed inaccessible facilities.

### Information completeness and spatial composition

Wheelchair information retains four distinct recorded states: `yes`, `limited`, `no` and `unknown`. Unknown represents a documentation gap, not a physical accessibility classification.

Spatial composition is explored through facility counts, distinct-category richness and normalized entropy. Grid size, grid origin and screening thresholds are explicit because spatial aggregation can change how a pattern appears. Screening is not confirmation of a service deficiency or statistical hotspot.

### Digital uncertainty laboratory

For a category with `N` eligible listings, `O` observed direct-channel records, `U` unknown records and assumption fraction `a`:

```text
Scenario share = (O + a × U) / N
```

Two independent assumptions are varied across 21 levels each, producing 441 scenario combinations. This exposes how a comparison can respond to incomplete information without replacing original observations, estimating future probabilities or claiming a causal effect. The observed-denominator control is separate from hypothetical reassignment.

### Economic indicators and historical evidence

Hotel occupancy, average daily rate and published revenue per available room (RevPAR) remain distinct measures. Implied RevPAR is derived from occupancy and ADR; it is not substituted for published RevPAR. Historical aviation comparisons preserve missing observations and defined reference periods. Passenger movements are not counts of tourists.

For additional definitions, see [methodological design](docs/METHODOLOGY.md).

## Validation and limitations

The private implementation was reviewed using multiple verification approaches, each addressing a different aspect of reliability.

| Verification layer | Purpose |
| :--- | :--- |
| Numerical regression | Check calculations against frozen reference fixtures and configurations. |
| Spatial reconciliation | Check local tile records, height provenance and population boundaries. |
| Browser interactions | Verify control behaviour, navigation and state transitions. |
| Manual Windows acceptance | Review actual rendering, controls, layout and interaction behaviour. |
| Distribution integrity | Check package files against SHA-256 manifest entries. |
| Evidence governance | Distinguish scientific classifications, methodological restrictions and release permissions. |

The 33 planned manual checks were reviewed; this does **not** mean every check passed without qualification. Targeted corrections to hotel year context, airport legend behaviour and historical claim narrative consistency were subsequently confirmed by the author on Windows. Architecture-mode camera lag remains unresolved on the tested laptop. No sustained frame-rate guarantee is made. Detailed benchmark results and private validation artifacts are not distributed in this repository.

<details>
<summary><strong>Interpretation boundaries</strong></summary>

<br/>

- The application is not a live journey planner or an official Dubai government service.
- Modelled network distances do not establish safe or verified pedestrian routes.
- Missing wheelchair information does not establish physical inaccessibility.
- Contextual geometry is not a complete census or a verified digital twin.
- Spatial screening does not establish causal effects or confirmed service shortages.
- Hypothetical digital scenarios are not forecasts or imputed observations.
- Technical validation and evidence strength do not confer publication permission.

</details>

## Repository and release scope

```text
DubaiVisitorIntelligence/
├── README.md
├── .gitignore
├── assets/
│   ├── banner.png           # Illustrative project branding
│   └── architecture.svg     # Editable technical schematic
└── docs/
    ├── ARCHITECTURE.md
    ├── METHODOLOGY.md
    └── RELEASE_SCOPE.md
```

| Documentation | Contents |
| :--- | :--- |
| [Architecture](docs/ARCHITECTURE.md) | Runtime separation, geographic rendering and state management |
| [Methodology](docs/METHODOLOGY.md) | Analytical definitions, eligibility and interpretation |
| [Release scope](docs/RELEASE_SCOPE.md) | Source-rights boundaries and conditions for future distribution |

The repository deliberately excludes private runtime files, source datasets, geographic derivatives and dependent findings. The public-facing graphics are illustrative branding and a technical schematic, not data-derived evidence. The repository is documentation-only, so there are no installation instructions or executable demo links. Public visibility does not imply a blanket open-source or third-party data redistribution licence.

The complete private research application remains separate. Any expansion of the public portfolio requires review of the intended material and applicable source-rights restrictions. See [release scope](docs/RELEASE_SCOPE.md).

---

<div align="center">
  <h2 id="author">Author</h2>
  <h3>Anandhu Suresh</h3>
  <p>Data Analytics · Business Intelligence · Geospatial Intelligence</p>
  <p>Independent portfolio project combining analytical research, spatial engineering and interactive application development.</p>
  <p>
    <a href="mailto:anandhu.suresh.dev@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-D9BD87?style=for-the-badge&amp;logo=gmail&amp;logoColor=white&amp;labelColor=102535" /></a>
    <a href="https://www.linkedin.com/in/anandhu-suresh-in/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" /></a>
    <a href="https://github.com/anandhusuresh04"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-Portfolio-102535?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
  </p>
  <p><a href="mailto:anandhu.suresh.dev@gmail.com">anandhu.suresh.dev@gmail.com</a></p>
  <p><sub>Dubai Visitor Intelligence — Spatial Observatory · Independent research portfolio</sub></p>
</div>
