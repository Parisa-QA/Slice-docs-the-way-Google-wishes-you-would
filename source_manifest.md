# Source Manifest

This lab uses two public source types.

## 1. Podcast audio

**In-Ear Insights: Setting up Agentic AI For Success Part 1, Job Descriptions**

- Publisher: Trust Insights
- Source type: podcast audio
- Episode page: https://www.trustinsights.ai/blog/2026/05/in-ear-insights-setting-up-agentic-ai-for-success-part-1-job-descriptions/
- Audio MP3: https://traffic.libsyn.com/inearinsights/tipodcast-setting-up-agentic-ai-for-success-part-1-job-descriptions.mp3
- Local audio after notebook run: `data/podcast_audio.mp3`
- Local transcription after notebook run: `data/podcast_transcript.txt`

The notebook transcribes the audio locally with `faster-whisper` using the small `tiny.en` model. No API key is required.

## 2. PDF document

**Regulation (EU) 2024/1689 — Artificial Intelligence Act**

- Publisher: EUR-Lex / Official Journal of the European Union
- Source type: PDF
- Official page: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Local file: `data/eu_ai_act_2024_1689.pdf`

The official PDF is included locally so the notebook does not depend on EUR-Lex automated PDF downloading.
