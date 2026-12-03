# AI-Powered YouTube Shorts Pipeline

An end-to-end Python pipeline that turns a topic, a trending news item or a long-form video into a finished, captioned YouTube Short — and publishes it — with a single command.

Built as a personal project to practise applied ML engineering: combining LLMs, speech models and computer vision into a tested, modular production system, and closing the loop with real performance data.

## What it does

```
topic / trending news / YouTube URL
        │
        ├─ ingest ............ yt-dlp download, RSS trend detection
        ├─ transcribe ........ faster-whisper (PyTorch), word-level timestamps
        ├─ script & score .... LLMs (Llama 3.3 70B via Groq, Anthropic Claude)
        │                       – generate scripts for news-style Shorts
        │                       – score candidate clips on curiosity, emotional relevance,
        │                         educational value and narrative completeness
        ├─ edit .............. OpenCV reframing to 9:16, FFmpeg montage,
        │                       word-level karaoke captions, TTS voice-over (edge-tts), audio mix
        ├─ risk check ........ rule-based demonetization / copyright risk report
        ├─ publish ........... YouTube Data API v3 (OAuth), scheduled to peak time slots
        └─ learn ............. YouTube Analytics API → per-video diagnosis (CTR, retention,
                                traffic sources) → feeds back into clip-scoring weights
```

## Results

Channel analytics were used to diagnose and fix underperformance: the first content direction averaged ~0% click-through rate, and after a data-driven pivot new videos reached **3.9–5.3% CTR and 2–3× higher retention**.

## Tech stack

- **Language & testing:** Python 3, pytest (20+ test modules)
- **ML / AI:** faster-whisper (PyTorch), Llama 3.3 70B (Groq API), Anthropic Claude API
- **Computer vision & media:** OpenCV, FFmpeg, edge-tts
- **APIs & data:** YouTube Data API v3, YouTube Analytics API, OAuth 2.0, RSS parsing
- **Engineering:** modular architecture (`ingest/`, `analysis/`, `editing/`, `upload/`, `core/`), state tracking, config validation

## Project structure

```
main.py            CLI entry point
core/              pipeline orchestration, config, state, learning loop
ingest/            video download
analysis/          transcription, LLM scripting & clip scoring, trend detection,
                   reframing, TTS, analytics, demonetization risk
editing/           FFmpeg command builder, captions, overlays, audio, montage
upload/            YouTube upload
tests/             unit and integration tests
```

## Usage

```bash
pip install -r requirements.txt
cp .env.template .env        # add API keys (Groq, Anthropic, Pixabay, YouTube OAuth)

python main.py --news "<topic>"            # LLM-written script → finished Short
python main.py --news-trend                # pick a trending topic automatically
python main.py --news "<topic>" --upload   # render and publish
```

## Author

Ibrahim Halil Kırmızı — MSc Applied Data Science & AI, HSLU (Lucerne)
