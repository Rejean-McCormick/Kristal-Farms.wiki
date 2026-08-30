# Research Layers and Map Data

Kristal Farms preserves raw and intermediate geospatial research for provenance, but the application does not treat every research file as a permanent map layer.

## Data roles

- **raw/source** — faithful acquisition or transcription of source material;
- **research** — evidence, observations, questions and incomplete objects;
- **core** — validated canonical entities and relationships;
- **scenario** — explicit assumptions and modeled alternatives;
- **publish** — controlled views and release artifacts for the application.

Analysis request windows, ingestion jobs and readiness gates are system/research objects, not natural features or project boundaries.

## Geometry discipline

- station point ≠ river;
- station point ≠ basin;
- approximate community centroid ≠ port or project coordinate;
- conceptual corridor ≠ mapped route;
- service relationship ≠ cable geometry.

Where authoritative geometry is unavailable or unreviewed, the correct geometry is `NULL`.
