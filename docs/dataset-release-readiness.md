# Dataset Release Readiness

## Status

Status: `planned` / review-required.

## Purpose

This gate defines what must exist before any cleanup dataset, dataset-card companion, model dependency, or Space dependency is described as released.

## Required Evidence

| Evidence | Requirement |
| --- | --- |
| Source status | Source material is public or explicitly approved. |
| Sanitation record | Personal data, private operation data, exact sensitive locations, donor data, student data, volunteer private data, customer data, private training corpora, secrets, tokens, and sealed YOSO-YAi LLC IP are excluded. |
| Dataset card | Public card includes purpose, source, collection process, privacy exclusions, limitations, maintenance, and review status. |
| Data dictionary | Public fields are documented with allowed values and boundary notes. |
| License posture | Public use terms are documented. |
| Maintenance plan | Correction, takedown, update cadence, and owner are defined. |
| Companion links | GitHub companion, safety notes, and public report context are linked by status. |
| Human review | Foundation data governance, privacy, safety, and publication review is recorded. |

## Release Blockers

- no public source or approval;
- exact location exposure;
- private operation detail;
- private individual, donor, student, volunteer, customer, or partner data;
- unsupported live service, model, dataset, Space, report, deployment, or outcome claim;
- missing maintenance or takedown path.
