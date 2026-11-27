# Storybook

![Storybook banner](docs/banner.png)

As of: 2026-11-03

A written record of Suphanut Meeyindee's projects, in Thai. Portfolio site: https://suphanut.pages.dev

## What it is

Each project has its own folder in `projects/`, and each folder holds the same six files:

| File | Contents |
|---|---|
| `README.md` | Summary, status and the owner's part |
| `story.md` | The problem and what was done, in order |
| `architecture.md` | How the system fits together |
| `decisions.md` | Choices made, the options against them and the result |
| `results.md` | What was measured, with each number graded |
| `lessons.md` | What went wrong and what to do differently |

`demo/` holds drawn screens and flow diagrams for each project except Garment ERP.

## Why

A CV line cannot show what was measured, what was only reported or what the team did. These files keep that apart:

- Every number carries a grade:
  - ✅ counted from real data with a command that can be run again
  - ⚠️ read from a document, estimated, inferred or reported by a tool
- Team work is written apart from the part the owner can be shown to have done.
- Each project says what AI agents carried out.
- A commit count is never used as proof of a result.

## How to read it

1. Pick a project from the index below.
2. Open its `README.md`, then `story.md` and `results.md`.
3. Open [demo/README.md](demo/README.md) to see the drawn screens.

No build or install is needed; GitHub renders the Markdown.

## Example

A results line reads like this (example wording, not a real result):

```text
ลดเวลาลง 40% ✅ [E-3]
```

It means "cut the time by 40%". `40%` is the claim, ✅ says it was counted from real data, and `[E-3]` is the evidence entry behind it.

## Limits

- The project write-ups and demo captions are in Thai; this README is in English.
- The evidence entries (`[E-n]`) are kept on the owner's machine and are not in this repository, so a reader cannot check them here.
- The demo images are drawings with made-up values. They are not screenshots of the real systems, and their numbers are not results.
- `ไม่พบหลักฐาน` means no evidence was found. It does not mean the thing did not happen.
- The index is as of 2026-11-03. Projects added after that date are not here.

## Licence

No licence file has been added yet, so normal copyright applies.

## Index

Each project folder holds the same set of files. Start with the project's `README.md`. The status column summarizes the status section of that project.

### Work at the company

| Project | What it is | Status |
|---|---|---|
| [ECM](projects/ecm/README.md) | The company's in-house document management platform, built by the team | In production per GitOps; retirement of the old system not yet confirmed |
| [OCR](projects/ocr/README.md) | Reads scanned forms, extracts values with an LLM, and has a person review them before export | Pilot |
| [Call Scoring](projects/call-scoring/README.md) | Call-quality scoring with speech-to-text and an LLM | In production |
| [GPU Platform](projects/gpu-platform/README.md) | Running and using a GPU server shared by several teams | Ongoing |
| [Model Gateway](projects/model-gateway/README.md) | An LLM gateway prototype, and upkeep of the LiteLLM layer in production | Prototype and upkeep |
| [Number Extraction](projects/number-extraction/README.md) | Pulls phone numbers from collection notes for QC staff to approve | Ran on the internal platform |
| [Auto Assign](projects/auto-assign/README.md) | Prototype that assigns enforcement work with optimization | No production use found |
| [Data Chatbot](projects/data-chatbot/README.md) | Prototype chatbot that answers from the data warehouse | Prototype |
| [Propensity to Pay](projects/propensity-to-pay/README.md) | Prototype model that ranks debt-collection follow-ups | No production use found |
| [Speech ASR](projects/speech-asr/README.md) | Thai speech recognition work; little evidence on this computer, mostly from a work summary | Cannot be confirmed from this computer |
| [Garment ERP](projects/garment-erp/README.md) | A team-built web ERP for a garment factory; the owner joined during a 2024 internship | No production use found |

### Tools and other work

| Project | What it is | Status |
|---|---|---|
| [Property Search](projects/property-search/README.md) | Finds asking prices on public property listing sites | No production use found |
| [Agent Dispatch](projects/agent-dispatch/README.md) | Personal tool that starts AI agents from Lark chat | Bot stopped; next version not merged |
| [MLOps Skeleton](projects/mlops-skeleton/README.md) | Personal proof of concept of an MLOps lifecycle | Proof of concept |
| [Restaurant Stock](projects/restaurant-stock/README.md) | Prototype web app for stock across restaurant branches | MVP prototype |
| [Avatar APIs](projects/avatar-apis/README.md) | Prototype API that makes talking-head video from a photo and audio | Prototype |
| [Early RAG](projects/early-rag/README.md) | Early retrieval-augmented generation experiments | Experiment |

### Demo screens

Drawn screens and system flows with made-up data for every project except Garment ERP are in [demo/README.md](demo/README.md).
