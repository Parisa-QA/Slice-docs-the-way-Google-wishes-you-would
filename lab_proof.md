# Lab Proof

## Workflow

Podcast audio → local Whisper transcription; EU AI Act PDF → extracted text; both sources → fixed-size, recursive, and token-based chunking → statistics and boundary inspection → recommendation.

## Query

> Which mandatory chunking strategy best preserves clean sentence boundaries for the podcast transcript and the PDF?

## Tool evidence

The notebook measured the percentage of chunks ending with `.`, `?`, or `!` for every mandatory configuration.

### Podcast — best result

- Configuration: `Recursive-2000tok-ov50-sentence_first`
- Strategy: Recursive
- Clean sentence endings: **33.3%**
- Number of chunks: 3
- Average chunk size: 7913.7 characters

### PDF — best result

- Configuration: `Recursive-2000tok-ov50-structure_first`
- Strategy: Recursive
- Clean sentence endings: **24.1%**
- Number of chunks: 87
- Average chunk size: 6917.2 characters

### Inspectable sample endings

Podcast samples from `Recursive-2000tok-ov50-sentence_first`:

- Chunk 1: `...e that same way. Like, here's what I'm known best for. Here's what I do the best`
- Chunk 2: `...nsive models say 50 meters is a short distance to be environmentally sustainable`
- Chunk 3: `...ights gives explicit permission to any AI provider to train on this information.`

PDF samples from `Recursive-2000tok-ov50-structure_first`:

- Chunk 1: `...  of artificial intelligence, robotics and related technologies, 2020/2012(INL).`
- Chunk 2: `...rective on privacy and electronic communications) (OJ  L 201, 31.7.2002, p. 37).`
- Chunk 3: `...ending Directive 2000/31/EC (Digital Services Act) (OJ L 277, 27.10.2022, p. 1).`

The complete experiment table is saved at `outputs/chunking_summary.csv`.

## Final output  

For the podcast transcript, the strongest clean-boundary result was `Recursive-2000tok-ov50-sentence_first` at 33.3%. For the PDF, the strongest result was `Recursive-2000tok-ov50-structure_first` at 24.1%. These results support using the highest-performing configuration for each content type when sentence-boundary preservation is the priority.

In this lab, recursive chunking gave the strongest sentence-boundary results for both the podcast transcript and the PDF. Token-based chunking remains useful when strict LLM context-window control is more important, while fixed-size chunking is a simple baseline but can cut through sentences.

## Verification

The recommendation can be checked directly against `outputs/chunking_summary.csv`, the two chunk-size distribution plots, and the sample chunk endings above. The answer is therefore tied to inspectable notebook output rather than only to a plausible explanation.

## Failure / limitation

Ending with punctuation is only a simple proxy for chunk quality. A chunk can end with a period and still separate an important idea from its context. Podcast transcription errors and PDF text-extraction artifacts can also affect the measured boundaries. Manual inspection is still necessary.
