# Cleanup Data System Map

## Purpose

This graph shows the public-safe cleanup data documentation system and its relationship to private sources, review, GitHub companion docs, and planned Hugging Face release surfaces.

## Mermaid Diagram

```mermaid
flowchart LR
  privateSources["Private or field-originated cleanup material<br/>not public"]:::private
  review["Human data, privacy, safety, and publication review"]:::authority
  sanitation["Sanitation standard"]:::workflow
  schema["Public-safe schema examples"]:::public
  docs["Cleanup data public docs"]:::public
  templates["Dataset companion and release templates"]:::public
  synthetic["Synthetic examples only"]:::public
  hfplanned["`planned` HF cleanup artifacts<br/>not released"]:::release
  blocked["Blocked private or sealed material"]:::sealed

  privateSources --> review
  review --> sanitation
  sanitation --> schema
  sanitation --> docs
  sanitation --> templates
  sanitation --> synthetic
  sanitation -. if not public-safe .-> blocked
  docs -. companion status only .-> hfplanned
  templates -. release readiness only .-> hfplanned

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#f0f2f5,stroke:#5d6673,color:#20242a;
  classDef sealed fill:#fdecec,stroke:#b42318,stroke-width:2px,color:#5f1711;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef authority fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef workflow fill:#fff7ed,stroke:#c2410c,color:#431407;
```

## Interpretation Notes

- Private cleanup material remains outside this repository until human review approves a public-safe derivative.
- Sanitation feeds public schemas, templates, and synthetic examples, not raw data publication.
- `planned` Hugging Face artifacts remain planned until public release evidence exists.

## Boundary Notes

- Public docs must not include raw submissions, personal data, private operation data, exact sensitive infrastructure locations, private training corpora, secrets, tokens, or sealed YOSO-YAi LLC IP.
- A failed sanitation path blocks publication rather than creating a public summary.

## Follow-Up Actions

- Add real release evidence only after Foundation review.
- Connect released cleanup datasets to dataset cards, safety notes, release notes, and maintenance records.
