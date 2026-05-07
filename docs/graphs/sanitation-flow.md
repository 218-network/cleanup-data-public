# Sanitation Flow

## Purpose

This graph describes the required cleanup data sanitation workflow before public documentation or release references are created.

## Mermaid Diagram

```mermaid
flowchart TB
  candidate["Candidate cleanup material"]:::private
  source["Source and approval check"]:::authority
  pii["Personal and protected data exclusion"]:::workflow
  location["Coarse-location review"]:::workflow
  ops["Private operations exclusion"]:::workflow
  claims["Status and claim review"]:::workflow
  publicRecord["Public-safe record or synthetic example"]:::public
  releaseGate["Dataset release-readiness gate"]:::release
  blocked["Blocked: private, sealed, or unsupported"]:::sealed

  candidate --> source
  source --> pii
  source -. no approval .-> blocked
  pii --> location
  pii -. protected data remains .-> blocked
  location --> ops
  location -. exact sensitive location remains .-> blocked
  ops --> claims
  ops -. private operations remain .-> blocked
  claims --> publicRecord
  claims -. unsupported release claim .-> blocked
  publicRecord --> releaseGate

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#f0f2f5,stroke:#5d6673,color:#20242a;
  classDef sealed fill:#fdecec,stroke:#b42318,stroke-width:2px,color:#5f1711;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef authority fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef workflow fill:#fff7ed,stroke:#c2410c,color:#431407;
```

## Interpretation Notes

- Each review stage can block publication.
- Public-safe output is not automatically a released dataset.
- Release readiness requires additional source, license, maintenance, and governance evidence.

## Boundary Notes

- Exact locations, raw reports, donor data, student data, volunteer private data, customer data, private training corpora, and sealed YOSO-YAi LLC IP are blockers.
- Synthetic examples must not be derived from private cleanup records.

## Follow-Up Actions

- Add a private review record template outside this public repository if governance approves.
- Add release evidence fields only when a real public dataset is reviewed.
