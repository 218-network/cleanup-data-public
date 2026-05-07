# Dataset Release Flow

## Purpose

This graph shows how cleanup data documentation may support a future public dataset release without making Hugging Face or GitHub a private development home.

## Mermaid Diagram

```mermaid
flowchart LR
  scaffold["cleanup-data-public<br/>scaffolded docs"]:::public
  sanitation["Sanitation checklist"]:::workflow
  dictionary["Public data dictionary"]:::public
  card["Dataset-card companion"]:::public
  safety["Civic AI safety notes"]:::public
  review["Foundation release review"]:::authority
  github["GitHub companion link"]:::public
  hfDataset["`planned` HF dataset<br/>not released"]:::release
  blocked["Blocked release"]:::sealed

  scaffold --> sanitation
  sanitation --> dictionary
  dictionary --> card
  card --> safety
  safety --> review
  review --> github
  review -. insufficient evidence .-> blocked
  github -. after approval only .-> hfDataset

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef sealed fill:#fdecec,stroke:#b42318,stroke-width:2px,color:#5f1711;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef authority fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef workflow fill:#fff7ed,stroke:#c2410c,color:#431407;
```

## Interpretation Notes

- GitHub holds companion documentation and standards.
- Hugging Face is a release surface only.
- A dataset remains planned until a reviewed public dataset URL, card, and release notes exist.

## Boundary Notes

- No raw private data, private operation data, exact sensitive infrastructure locations, private corpora, or sealed IP can move through this flow.
- Release review is a human authority gate, not an automated Codex decision.

## Follow-Up Actions

- Add public Hugging Face links only after artifacts exist and review status is recorded.
- Re-run sanitation and release checks for every dataset update.
