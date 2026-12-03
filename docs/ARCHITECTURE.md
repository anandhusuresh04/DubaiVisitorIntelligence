# Engineering architecture

[Return to project overview](../README.md)

This document describes the private application's architecture at a high level. It does not include executable code, source records, geographic derivatives or numerical benchmarks.

## System overview

![Engineering architecture](../assets/architecture.svg)

The analytical runtime and geographic renderer contribute to the application independently. The reference fixtures, tile reconciliation, browser checks and rights register support verification rather than granting release approval.

## System boundaries

| Subsystem | Responsibility |
| --- | --- |
| Data preparation | Scope and quality checks, normalization, coordinate transformations, population accounting and provenance |
| Analytical runtime | Local calculations, eligible denominators, filter state, comparison and scenario logic |
| Geographic assets | Source-derived footprints, screened height metadata, tiled geometry and a separate contextual discovery index |
| Rendering | Native WebGL2 perspective rendering where supported, Canvas fallback, tile decoding/cache, camera state and feature inspection |
| Presentation | Shared design tokens, navigation, interactive charts, selector controls, module-specific graphics |
| Evidence and verification | Regression fixtures, browser interaction tests, manual acceptance, source rights and integrity manifests |

## Interaction and state

The Overview manages three complementary spatial representations. Detailed research modules maintain their own controls and appropriate analytical scopes. A selected geographic cell exposes a local profile without silently replacing global denominators. The Amenity Ecosystems workspace supports transfer of selected grid context into the 3D explorer and return navigation. Reset controls restore the intended view defaults.

## Geographic rendering decisions

The architecture uses projected coordinates for metric analysis and local tile organization for interactive rendering. Contextual geometry does not enlarge the analytical facility population. Building footprints without eligible height evidence remain flat; optional level-derived heights are explicitly treated as estimates. Analytical columns are visual encodings of grid measures, not representations of physical buildings.

Tile selection, caching and level-of-detail controls manage the amount of geometry drawn. Camera responsiveness still depends on hardware, browser and scene complexity; an observed performance limitation remains under review.

## Offline deployment and validation

The private runtime launches from a local HTML entry point with no required backend or external map API. Data engineering and automated test tools are separate from ordinary runtime requirements. Numerical fixture checks protect calculation definitions; browser checks and manual acceptance test interface behaviour. SHA-256 manifests establish file consistency, not the accuracy or legal status of upstream sources.

The public repository contains documentation only. It does not contain the private launcher, source code or assets.
