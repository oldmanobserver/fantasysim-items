# Phase 0 content contract

Inspect existing conventions before choosing a path. Propose fixtures/observer/v1/terrain.json for a single deterministic preview definition. Keep the loader and validation tests in the game repository. No automatic edits to source content during builds.

| Field | Proposed v1 rule |
|---|---|
| schema_version | integer 1 |
| id | stable string terrain.preview.valley |
| seed | unsigned 32-bit integer, example 46 |
| side_samples | integer 2 to 257 inclusive, example 33 |
| spacing_cm | integer 1 to 1000 inclusive, example 100 |

Reject unknown versions and fields, invalid types and invalid ranges before allocation. Report path and offending field. Test malformed, missing and oversized inputs using temporary copies. Validate the repository fixture explicitly in the integration run. Unit tests must run without a sibling clone. Document generator version and deterministic traversal order. Reserve persistent IDs across renames. Do not publish this trial schema as a permanent game format.

## Implemented fixture

G03 keeps the v1 envelope and accepts the old fixture. The optional valley block must supply all four values when present. The old Phase 0 loader rejects this new field, so update both repositories together.

| Setting | Range | Default |
| --- | --- | --- |
| river_width_m | 2 to 7 | 4.5 |
| tree_attempts per tile | 0 to 200 | 72 |
| hour | 6 to 18 | 15.5 |
| flow_mps | 0.1 to 4 | 1.35 |

Generation uses 32 m tiles normalized to the preview scale. Keep side_samples at 33 and spacing_cm at 100 for the reviewed one-meter mesh. spacing_cm is validated but does not rescale the normalized preview. Coarse grids can miss the river channel. Integer sample indices share boundary positions. The wrapping per-tile seed combines the world seed with signed tile coordinates. Rows advance along Z, columns along X. A wrapping LCG (1664525, 1013904223) drives grass variation, then tree placement and crown color. The river phase is global. Lighting and flow do not alter the geometry seed.

## G04 architectural finishes

The optional materials object in fixtures/observer/v1/terrain.json uses version 1, a u32 seed and three sRGB byte triplets named stone, timber and roof. Each channel is 0 to 255. An omitted block uses the shipped palette. If present, all fields are required. Earlier loaders reject the added field, so merge the game and items changes together.

Seed 804 controls surface variation independently of the world seed. Material layers use separate random streams. Color changes leave terrain, simulation, building positions and courses intact. Restart the viewer after editing the palette. Very dark or low-contrast palettes may fail the swatch checks.

## G05 cottage row

The optional cottage object in fixtures/observer/v1/terrain.json uses generator version 1. Set seed to a u32. footprints_cm holds three width and depth pairs in centimeters. Widths range from 640 to 900 and depths from 650 to 980. Each plot is 1200 by 1800. Keep root_radius_cm between 80 and 200. Depth plus 40 cm roof clearance plus the root radius must fit within 1200 cm. The mature tree stands 450 cm east and 1200 cm north of the front wall center. The west wall clears a 150 cm service lane. Widths under 720 cm use a shallow canopy.

The default sixth house uses the first footprint (800 by 900), bay two and a 120 cm porch within a 400 cm front setback. Local positive Z faces the street. The generator tries eight candidates per plot before using a shallow fallback. Changes in the preview remain in memory until saved as local revisions. Use the G05 loader for this fixture.
