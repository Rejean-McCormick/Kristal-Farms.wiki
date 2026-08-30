# Application Data Model

The research transitioned in Pass 11 from standalone “map layers as truth” toward an app-native/PostGIS model.

## Canonical objects

A shared `core.entity` identity underpins:

- places;
- assets;
- projects;
- corridors;
- natural features such as rivers/watersheds/reaches.

## Evidence model

Research is separated into:

- `research.source` — where information came from;
- `research.evidence` — claim/evidence object;
- `research.observation` — measured or derived value;
- versioned observation series/derivations;
- screening-dimension state;
- relations between entities/evidence.

## System / publication

- ingestion jobs track external retrieval and blocked/retryable states;
- dataset/algorithm registries preserve contracts and lineage;
- `publish.*` views produce app-facing data;
- release snapshots are immutable;
- GeoJSON/tiles/PMTiles/COGs are derived outputs, not the primary domain model.

This makes missing geometry a valid state instead of an invitation to fabricate map objects.
