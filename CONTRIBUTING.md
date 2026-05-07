# Contributing

## Status

Status: `scaffolded` / public-safe contribution rules.

## Contribution Scope

Accepted contributions are limited to public-safe documentation, templates, schemas, synthetic examples, validation checks, and Mermaid graphs.

Do not contribute real cleanup data, raw reports, personal information, exact sensitive locations, private operation data, donor data, student data, volunteer private data, customer data, private training corpora, secrets, tokens, or sealed YOSO-YAi LLC IP.

## Review Gate

Before publication or merge, a change must confirm:

- all new examples are synthetic or already public and approved;
- no exact cleanup site coordinates, exact addresses, private routes, or private schedules are included;
- every planned dataset, model, Space, or report is status-labeled;
- no live release, service, deployment, cleanup operation, or outcome is implied without reviewed evidence;
- validation passes.

## Local Validation

```bash
scripts/validate-cleanup-data-public.sh
```
