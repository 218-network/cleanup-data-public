# Status Language

## Status

Status: `published` / `scaffolded`.

## Required Labels

| Status | Use For | Do Not Use To Claim |
| --- | --- | --- |
| `planned` | Future cleanup dataset, model, Space, report, or release path. | Existence, availability, deployment, or outcome. |
| `scaffolded` | Public structure, template, graph, or validator exists. | A working service or released artifact. |
| Synthetic | Example is invented and not derived from cleanup operations. | Real report content, real cleanup results, or approved public data. |
| `released` | Reviewed public artifact exists and is linked. | Any artifact without public URL and review status. |
| `paused` | Publication path is blocked or waiting. | Failure, cancellation, or final rejection. |
| `deprecated` | Public artifact is replaced or archived. | Active support or current release status. |
| `private/not-public` | Material exists or may exist outside public scope. | Public evidence or portfolio proof. |

## Required Non-Claim Language

Use: "`planned` / Not released" for future cleanup datasets, models, and Spaces.

Use: "Synthetic / Not released" for invented examples.

Avoid: "available dataset", "live cleanup service", "deployed classifier", "active Space", "operational feed", or "verified impact" unless public evidence and review status exist.


## Approved Status Labels

All public-facing status language in this repository must use these labels exactly when status is being recorded:

| Status | Meaning |
| --- | --- |
| `planned` | Future work or future public artifact; no release or live operation is claimed. |
| `scaffolded` | Public structure, templates, synthetic examples, and review gates exist. |
| `published` | Public repository or document is reachable and intended for review. |
| `released` | Reviewed public artifact exists with evidence and approval. |
| `paused` | Work remains visible but is not currently advancing. |
| `deprecated` | Public material remains visible only for historical or replacement context. |
| `private/not-public` | Material is excluded from public GitHub and must not be referenced as public proof. |
