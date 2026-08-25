# LAB | Slice docs the way Google wishes you would

This repository contains the **mandatory-only** implementation of the chunking strategies lab.

The goal is to compare how different chunking methods behave on:

1. a podcast transcript produced from a real audio file, and
2. the EU AI Act PDF.

## What is implemented

The notebook covers:

- podcast audio loading and local transcription
- PDF loading
- fixed-size character chunking
- recursive character chunking
- token-based chunking
- required size/overlap experiments
- comparison tables
- chunk-size distribution plots
- clean sentence-boundary checks
- sample chunk endings
- recommendations for podcast and PDF content
- `lab_proof.md` with one query, tool evidence, final output, and one limitation

## Intentionally skipped

The following are optional and are **not** implemented:

- semantic chunking
- RAG retrieval testing
- hybrid chunking
- extra metadata experiments
- demo UI

## Files

| File | Purpose |
|---|---|
| `chunking_strategies.ipynb` | Main lab notebook |
| `lab_proof.md` | Reviewer entry point; generated with actual results after the notebook runs |
| `README.md` | Setup and project guide |
| `source_manifest.md` | Public source details |
| `requirements.txt` | Python dependencies |
| `data/eu_ai_act_2024_1689.pdf` | Official EU AI Act PDF |
| `outputs/` | Generated tables and plots |

## Environment

Python **3.11** is recommended.

Create and activate a local environment:

```bash
conda create -p ./.venv python=3.11 -y
conda activate ./.venv
```

Install dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

No OpenAI, Cohere, or other API key is needed.

## Run

Open:

```text
chunking_strategies.ipynb
```

Select the project `.venv` Python 3.11 kernel and run the notebook from top to bottom.

The first run will:

1. download one public podcast MP3,
2. download the local `tiny.en` Whisper model,
3. transcribe the podcast,
4. load the EU AI Act PDF,
5. run all mandatory chunking experiments,
6. create comparison plots/tables,
7. generate the final `lab_proof.md`.

## Main experiments

### Fixed-size chunking

Uses `CharacterTextSplitter` with:

- chunk sizes: 500, 1000, 2000 characters
- overlaps: 0, 50, 100 characters

### Recursive chunking

Uses `RecursiveCharacterTextSplitter` with token-aware length counting:

- chunk sizes: 500, 1000, 2000 tokens
- overlap: 50 tokens
- two separator priorities:
  - structure-first
  - sentence-first

### Token-based chunking

Uses `TokenTextSplitter` with:

- 500 tokens
- 1000 tokens
- 50-token overlap

## Evidence and recommendations

The notebook calculates for every configuration:

- average chunk size in characters
- minimum chunk size
- maximum chunk size
- number of chunks
- percentage of chunks ending with `.`, `?`, or `!`

It also prints sample chunk endings so boundary quality can be inspected manually.

The notebook then creates `lab_proof.md` from those computed results.

## Before submitting

Check that:

1. every notebook cell runs without an error,
2. `data/podcast_transcript.txt` exists,
3. `outputs/chunking_summary.csv` exists,
4. the two plot PNGs exist,
5. `lab_proof.md` contains actual statistics rather than the starter message,
6. `.venv/` is ignored by Git,
7. no secrets or API keys are included.
