# Architecture

## Status

Status: `published` / `scaffolded`.

## Purpose

This architecture defines how cleanup-related public data documentation can be prepared without publishing raw data, private operation records, exact sensitive locations, or unreviewed release claims.

## Layers

| Layer | Path | Role | Boundary |
| --- | --- | --- | --- |
| Public standards | `docs/` | Define status, data, sanitation, release, and boundary rules. | Public-safe only. |
| Schema examples | `schemas/` | Describe approved public record shape. | Example schema only; no raw data. |
| Templates | `templates/` | Prepare companion cards, dictionaries, sanitation reviews, and release checklists. | Draft / review-required. |
| Synthetic examples | `examples/` | Demonstrate shape with invented data. | Synthetic / not released. |
| Validation | `scripts/` | Check required files, graph sections, JSON syntax, and boundary language. | Local quality gate only. |

## Data Flow

1. Private or field-originated cleanup material stays outside this repository.
2. Human review determines whether a public summary, schema, or synthetic example is allowed.
3. Sanitation removes personal information, private operation details, exact sensitive locations, and unsupported claims.
4. Public companion documentation may be prepared in this repository.
5. Dataset, model, or Space release remains blocked until public artifact evidence and review status exist.

## Authority

Human Foundation program, data governance, privacy, safety, and publication review authority remains upstream of this repository. Codex may draft structure and validation but is not release authority.

## Non-Claims

The architecture does not establish a live cleanup reporting system, released dataset, released model, live Space, cleanup service, deployment, operation, or outcome.
