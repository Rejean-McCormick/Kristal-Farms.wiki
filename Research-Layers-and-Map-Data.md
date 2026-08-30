# Research Layers and Map Data

The earlier passes used one GeoJSON research layer per topic. Those layers remain useful provenance and reproducible ingest artifacts, but the final operating model is app-native.

## Historical research-layer era

Passes 1–10 built structured layers for communities, rivers, ports, energy, telecom, environment, hydrology, topography, corridors and economics. Those files helped enforce evidence discipline and recover legacy 2026 material.

## Current model

From Pass 11 onward:

- canonical entity IDs are stable;
- facts/evidence/observations are stored independently of geometry;
- system ingestion jobs replace “fake placeholder geography”;
- publish views generate map/application data;
- catalog configuration controls how each dataset appears in the Explorer.

## Geometry semantics

Every geometry must state what it represents. Examples:

- official hydrometric station point;
- approximate community centroid;
- actual facility geometry;
- research request window;
- conceptual corridor with no geometry.

Map convenience must never silently change evidence meaning.
