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
