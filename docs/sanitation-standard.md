# Sanitation Standard

## Status

Status: `scaffolded` / review-required.

## Purpose

Sanitation converts a candidate public cleanup record into a public-safe record or blocks publication.

## Required Exclusions

| Risk | Required Action |
| --- | --- |
| Personal data | Remove names, contacts, identifiers, faces, device IDs, and personal narratives. |
| Location sensitivity | Remove exact coordinates, exact addresses, private staging areas, private routes, and exact sensitive infrastructure locations. |
| Operations | Remove private cleanup plans, private schedules, private partner notes, private volunteer assignments, and private incident details. |
| Protected groups | Remove donor data, student data, volunteer private data, and customer data. |
| Sealed material | Remove private training corpora, secrets, tokens, credentials, security-sensitive operations, and sealed YOSO-YAi LLC IP. |
| Unsupported claims | Remove live dataset, model, Space, service, deployment, operation, or outcome claims without public review evidence. |

## Minimum Review Questions

- Is the source already public or approved for public release?
- Is the example synthetic, or has every private field been excluded?
- Is location precision coarse enough to avoid safety or privacy exposure?
- Is every artifact status-labeled?
- Is a correction and takedown path defined?

## Outcome Labels

| Label | Meaning |
| --- | --- |
| `Pass - public-safe` | Candidate can proceed to release readiness review. |
| `Revise` | Candidate requires sanitation edits before review. |
| `Block - private` | Candidate must remain private and must not be summarized publicly. |
| `Block - sealed` | Candidate contains sealed or security-sensitive material and requires explicit human authorization. |
