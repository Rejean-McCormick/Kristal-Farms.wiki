# Application Data Model

Kristal Farms uses an application-native geospatial evidence model rather than treating standalone map layers as the source of truth.

## Operational source of truth

The target operational source of truth is **PostgreSQL + PostGIS**. Publication formats such as GeoJSON, MVT, PMTiles, COG and GeoPackage are derived for web, analysis or exchange.

## Core separation

The model distinguishes:

- `PLACE`, `ASSET`, `PROJECT`, `CORRIDOR`, `NATURAL_FEATURE`;
- `SOURCE`, `EVIDENCE`, `OBSERVATION`;
- `SCENARIO`, `ASSUMPTION`, `RESULT`;
- system configuration, ingestion jobs and releases.

A valid piece of evidence may have `geometry = NULL`. Missing geometry is not repaired with invented coordinates.

## Canonical identity

Stable entity IDs allow the Explorer, QGIS, APIs, evidence relations and future engineering views to refer to the same object without copying claims into geometry.

## Required semantics

The data model enforces distinctions such as:

- planning margin ≠ validated compute hosting capacity;
- external reference ≠ Kristal Farms candidate;
- observation ≠ assumption;
- terrain drop ≠ project head;
- hydrometric statistic ≠ design flow;
- evidence completeness ≠ site ranking.

See [[Explorer and Showcase]] and [[Research Layers and Map Data]].
