# Methodological design

[Return to project overview](../README.md)

This document describes calculation principles only. No observed values, geographic records, frozen fixtures or research findings are provided.

## Population and distance comparisons

Spatial scope and quality rules define the eligible analytical population. Contextual map records are separate. A nominal transport proximity measure describes distance to eligible archived stops under a specified mode and distance threshold, not actual journeys or service quality.

For a matched population of size N and distance threshold d, straight-line and modelled network coverage are computed separately:

```text
coverage (%) = 100 × count(distance ≤ d) / N
coverage gap (pp) = straight-line coverage − network coverage
```

Both measures use the same paired eligibility basis. Attachment failures and disconnected records remain separately accounted for. A modelled network distance is not a verified pedestrian journey.

## Information completeness

Recorded wheelchair information is separated into yes, limited, no and unknown. The unknown state reflects the absence of usable recorded information, not physical inaccessibility. Information completeness describes documentation, not a facility certification.

## Spatial composition

Grid size and origin affect aggregation. Facility count measures recorded observations per cell, category richness counts distinct categories, and normalized entropy describes the balance of category shares relative to a defined category universe. Minimum-population and other screening rules define the cells eligible for specific comparisons. Screening is not proof of statistical hotspots or service deficiencies.

## Digital uncertainty

For a category with N eligible listings, O observed direct-channel records and U unknown channel records, a hypothetical reassignment fraction a gives:

```text
scenario share = (O + a × U) / N
```

Independent assumptions for different categories produce alternative comparisons. This is sensitivity analysis, not a prediction or replacement of original observations. Observed-denominator controls remain conceptually distinct from hypothetical scenarios.

## Economic indicators

Hotel occupancy, average daily rate and published RevPAR represent different measurements. Implied RevPAR is calculated as occupancy (fraction) multiplied by average daily rate. Historical aviation comparisons retain missing observations as missing and use defined reference periods. Passenger movements are not equivalent to tourist arrivals.

## Evidence and interpretation

Claims are classified by evidence strength, with relevant population, method and limitations recorded. Scientific classification does not confer permission to publish. No causal policy effect, live service status or verified physical accessibility is inferred from these methods alone.
