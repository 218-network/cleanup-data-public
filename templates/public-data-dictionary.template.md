# Public Data Dictionary Template

## Status

Status: `planned` / review-required.

| Field | Type | Required | Public Description | Allowed Values | Boundary Notes |
| --- | --- | --- | --- | --- | --- |
| `report_id` | string | yes | Non-identifying public record ID. | Lowercase ID. | Must not identify a person or private source. |
| `record_status` | string | yes | Status label. | `planned`, `scaffolded`, Synthetic, `released`, `paused`, `deprecated`, `private/not-public`. | Required for every row. |
| `report_type` | string | yes | Public report category. | cleanup_observation, material_category_summary, public_report_companion, synthetic_example. | Public category only. |
| `public_area_label` | string | no | Coarse public area label. | Reviewed label. | No exact address or sensitive location. |
| `location_precision` | string | yes if location exists | Precision statement. | coarse_public_area_only, synthetic_public_area_only. | Exact location is excluded. |
| `observed_materials` | list | no | Public material categories. | Reviewed categories. | No private incident detail. |
| `quantity_band` | string | no | Broad estimate. | not_applicable, small, medium, large, unknown. | No private operational measurement. |
| `review_status` | string | yes | Human review state. | Draft, Reviewed, `released`, Blocked. | Required before release. |

## Boundary Statement

This dictionary must not introduce fields for donor data, student data, volunteer private data, customer data, private operations, private training corpora, exact sensitive infrastructure locations, secrets, tokens, or sealed YOSO-YAi LLC IP.
