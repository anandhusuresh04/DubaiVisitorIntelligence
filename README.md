<div align="center">
  <h1>Dubai Visitor Intelligence</h1>
  <h3>Spatial Observatory</h3>
  <p><strong>Tourism economics · Urban mobility · Geospatial analytics · Research reliability</strong></p>
  <p>An independent, offline research application exploring how the visitor economy intersects with urban geography, transport infrastructure and information availability.</p>
  <p>
    <img alt="Portfolio documentation" src="https://img.shields.io/badge/Edition-Portfolio%20Documentation-102535?style=flat-square&labelColor=07121D" />
    <img alt="Eight modules" src="https://img.shields.io/badge/Research%20Modules-8-D9BD87?style=flat-square&labelColor=07121D" />
    <img alt="Native WebGL2 and Canvas" src="https://img.shields.io/badge/Rendering-WebGL2%20%2F%20Canvas-147E8B?style=flat-square&labelColor=07121D" />
  </p>
  <p><a href="#research-motivation">Research</a> · <a href="#application-design">Application</a> · <a href="#engineering-approach">Engineering</a> · <a href="#validation-and-limitations">Validation</a> · <a href="#author">Contact</a></p>
</div>

---

> [!NOTE]
> This repository is a documentation-only portfolio case study. The working application is maintained locally as a private research edition. Runtime files, research datasets, source-derived geographic assets, dashboard captures and numerical findings are not distributed here. No public demo or download of the application is currently available.

## Research motivation

A city’s visitor economy is more than a record of arrivals and hotel occupancy. A useful research environment should also allow someone to investigate the geography of visitor facilities, their nominal proximity to transport, the limitations of distance-based connectivity models, and the information visitors can obtain before travelling.

Dubai Visitor Intelligence was developed to explore these questions together, without collapsing fundamentally different measures into a single visitor-experience score. The project evolved from business intelligence reporting into a browser-native spatial observatory with a dedicated geographic workspace, interactive research modules and an evidence registry.

The emphasis is on exposing assumptions rather than concealing them: comparing alternative distance definitions, separating missing information from observed negative classifications, and examining the sensitivity of results to changes in analytical scope.

## Application design

The private implementation contains eight interconnected modules. Each serves a distinct research purpose.

| Module | Research purpose | Interaction design |
| :--- | :--- | :--- |
| **00 · Overview** | Executive exploration and geographic context | Spatial search, layer management, map modes and feature inspection |
| **01 · Visitor Economy** | Tourism, hospitality and historical aviation | Year and airport selection, indicator comparisons and data views |
| **02 · Transport Reach** | Nominal proximity to transport infrastructure | Mode, category and distance filters; sensitivity matrix |
| **03 · Last-Mile Connectivity** | Straight-line and modelled network-distance comparison | Matched denominators, attachment thresholds and local profiles |
| **04 · Inclusive Information** | Completeness of recorded wheelchair information | Four-state classification, category selection and geographic inspection |
| **05 · Amenity Ecosystems** | Spatial concentration, category richness and diversity | Grid configuration, screening thresholds and 3D context transfer |
| **06 · Digital Readiness** | Uncertainty in observed digital channels | Independent assumption controls, scenario matrix and denominator selection |
| **07 · Evidence & Reliability** | Research provenance and limitations | Claim inspection, evidence classification, chronology and release controls |

### One geographic workspace, three representations

| Scientific Atlas | Architecture | Analytical 3D |
| :--- | :--- | :--- |
| Two-dimensional thematic exploration | Source-derived urban context with explicit height provenance | Extruded analytical cells representing research measurements |
| Emphasizes geographic patterns and inspection | Distinguishes recorded heights, eligible estimates and unknown heights | Supports alternate display scales without changing analytical definitions |

The Overview is designed as a fixed-screen exploration workspace. The detailed modules use progressive vertical layouts to retain readable charts, tables and methodological notes. A consistent midnight-navy, deep-teal and champagne-gold visual language connects the interfaces.

## Engineering approach

```mermaid
flowchart TD
    A[Authorized source inputs] --> B[Scope, quality and provenance controls]
    B --> C[Analytical populations and reference fixtures]
    B --> D[Geographic processing and height screening]
    D --> E[Local spatial tile assets]
    C --> F[Analytical runtime]
    E --> G[Geographic renderer]
    F --> H[Interactive research modules]
    G --> H
    C --> I[Regression and evidence checks]
    E --> I
    H --> J[Private research application]
    I --> J
```

The diagram describes the application architecture, not a downloadable implementation in this repository.

### Technology stack

| Layer | Technologies used in the private implementation |
| :--- | :--- |
| Interface | HTML5, CSS, native JavaScript |
| Geographic rendering | WebGL2, Canvas, local spatial tiles, feature inspection |
| Data processing | Python, pandas, NumPy, Pyogrio, Shapely, PyProj |
| Analytical verification | Python and Node.js reference-fixture replay |
| Browser verification | Playwright and Chromium |
| Distribution integrity | SHA-256 manifests |
| Runtime model | Offline local HTML application, Windows launcher |

The design separates the analytical runtime from contextual geographic records, allowing spatial presentation to evolve without silently changing the underlying research population. The private application uses native browser rendering rather than an externally hosted map service.

## Research methodology

The project's methodological design emphasizes population accounting, explicit eligibility criteria, matched comparisons, missing-data treatment, sensitivity analysis and traceable evidence. The public documentation describes these methods without publishing data-derived outputs.

- **Spatial analysis:** metric projection, geographic screening, grid aggregation and sensitivity to spatial scale.
- **Mobility:** nominal stop proximity and modelled network-distance comparisons; identical eligible denominators for paired measures.
- **Information completeness:** distinct recorded states, including an explicit unknown category.
- **Spatial composition:** facility counts, category richness and normalized entropy, with explicit screening parameters.
- **Digital uncertainty:** independent hypothetical assumptions about missing channel observations, kept separate from observed statistics.
- **Hospitality and aviation:** distinction between published and calculated indicators, and explicit treatment of missing historical observations.

See [Methodological design](docs/METHODOLOGY.md) for definitions and [Engineering architecture](docs/ARCHITECTURE.md) for the system design.

## Validation and limitations

The private project includes numerical regression, browser interaction checks, manual Windows acceptance and file-integrity verification. Targeted corrections to year context, airport legend behaviour and claim narrative consistency have been manually confirmed by the author.

A rendering-performance limitation remains open in Architecture mode on the tested laptop. No sustained frame-rate guarantee is made. The application is an independent research prototype, not a live travel planner, a verified digital twin, or an official Dubai government service. Modelled distances do not establish safe or accessible walking routes. Missing accessibility information does not establish physical inaccessibility.

Scientific evidence strength, technical acceptance and permission to publish are separate decisions. The detailed internal findings and validation artifacts remain withheld. See [Release scope](docs/RELEASE_SCOPE.md).

## Repository contents

```text
DubaiVisitorIntelligence/
├── README.md
├── .gitignore
└── docs/
    ├── ARCHITECTURE.md
    ├── METHODOLOGY.md
    └── RELEASE_SCOPE.md
```

This repository documents the research design and engineering approach only. There are no installation commands because the executable application and its datasets are not included. Do not infer open-source licensing or permission to redistribute third-party materials from the public visibility of this repository.

---

<div align="center">
  <h2 id="author">Author</h2>
  <h3>Anandhu Suresh</h3>
  <p>Data Analytics · Business Intelligence · Geospatial Intelligence</p>
  <p><a href="mailto:anandhu.suresh.dev@gmail.com">anandhu.suresh.dev@gmail.com</a> · <a href="https://www.linkedin.com/in/anandhu-suresh-in/">LinkedIn</a> · <a href="https://github.com/anandhusuresh04">GitHub</a></p>
  <p><sub>Independent portfolio research · Documentation-only edition</sub></p>
</div>
