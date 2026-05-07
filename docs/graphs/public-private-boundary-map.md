# Public / Private Boundary Map

## Purpose

This graph separates public cleanup data documentation from private, sealed, and release-only materials.

## Mermaid Diagram

```mermaid
flowchart TB
  subgraph public["Public In This Repository"]
    standards["Data and sanitation standards"]:::public
    schemas["Schema examples"]:::public
    templates["Templates"]:::public
    synthetic["Synthetic example"]:::public
    graphs["Public-safe Mermaid graphs"]:::public
  end

  subgraph private["Private / Not Public"]
    raw["Raw cleanup submissions"]:::private
    operations["Private operation schedules, routes, and staging"]:::private
    people["Donor, student, volunteer, customer, or participant data"]:::private
  end

  subgraph sealed["Sealed / Security-Sensitive"]
    sealedip["Sealed YOSO-YAi LLC IP"]:::sealed
    secrets["Secrets, tokens, credentials, private endpoints"]:::sealed
    sensitive["Exact sensitive infrastructure locations"]:::sealed
  end

  subgraph release["Release Only After Review"]
    hf["Hugging Face datasets, models, and Spaces"]:::release
    reports["Public report companions"]:::release
  end

  private -. sanitation review only .-> public
  private -. block if still private .-> sealed
  sealed -. no public excerpt without authorization .-> public
  public -. companion docs after approval .-> release

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#f0f2f5,stroke:#5d6673,color:#20242a;
  classDef sealed fill:#fdecec,stroke:#b42318,stroke-width:2px,color:#5f1711;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
```

## Interpretation Notes

- Public material in this repository is limited to standards, templates, schemas, graphs, and synthetic examples.
- Private and sealed materials are not summarized publicly by default.
- Release-only artifacts require separate review and public evidence.

## Boundary Notes

- Exact sensitive infrastructure locations and sealed YOSO-YAi LLC IP are never public by inference.
- Donor data, student data, volunteer private data, customer data, and private Foundation operations stay out of this repository.

## Follow-Up Actions

- Add path-level release records when real public cleanup datasets are approved.
- Keep synthetic examples separate from any future approved public records.
