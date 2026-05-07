# Data Standard

## Status

Status: `published` / `scaffolded`.

## Purpose

This standard defines the public-safe shape for future cleanup report records. It is a planning standard, not a released dataset.

## Allowed Public Fields

| Field | Requirement | Notes |
| --- | --- | --- |
| `report_id` | Required for public records. | Use non-identifying IDs. |
| `record_status` | Required. | Use `Synthetic`, ``planned``, ``released``, ``paused``, ``deprecated``, or ``private/not-public``. |
| `report_type` | Required. | Public category only. |
| `public_area_label` | Optional. | Coarse label only; no exact address or coordinate. |
| `location_precision` | Required when location is present. | Must state coarse public area only. |
| `observed_materials` | Optional. | Public categories only. |
| `quantity_band` | Optional. | Use broad bands such as `small`, `medium`, or `large`. |
| `hazard_flags_public` | Optional. | Broad non-operational labels only. |
| `source_note` | Required for released records. | Must identify public source and review status. |
| `review_status` | Required. | Must identify human review state. |

## Forbidden Fields

- personal names, phone numbers, emails, device IDs, precise timestamps tied to individuals, or personal reports;
- exact coordinates, street addresses, private pickup locations, private routes, or private staging locations;
- private volunteer schedules, private partner notes, donor data, student data, volunteer private data, customer data, or private Foundation operations;
- private training corpora, security-sensitive operations, secrets, tokens, or sealed YOSO-YAi LLC IP.

## Release Requirement

Every released data record must have source, license, sanitation, privacy, maintenance, correction, and takedown review documented before publication.
