# 🌾 Fasal Bima Awaaz

**A voice-first assistant that helps small farmers prepare a crop-damage report within the PMFBY 72-hour window.**

Built for **India Runs on Voice** (Scaler × Wispr Flow), Round 2 · Theme: *Livelihoods and Small Business*
Team: **Kanyarasi Lokesh** and **Harish Mani**

`React 18` · `Vite` · `Tailwind CSS` · `Node.js` · `Sarvam AI` · `Groq Whisper` · `Web Speech API` · `Docker` · `Vitest`

> [!IMPORTANT]
> This is a preparation guide. It does not file, send or track claims, and it is not an official insurance app.

---

## Contents

[Problem](#the-problem) · [Features](#features) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Configuration](#configuration) · [API](#api) · [Testing](#testing) · [Privacy](#privacy) · [Limitations](#known-limitations)

## The problem

Under PMFBY, localised crop damage such as hail, flooding or landslide must be reported within **72 hours**, or the claim can be rejected. The farmer may be stressed, may read little, and may be standing in a damaged field with a basic phone.

Fasal Bima Awaaz lets the farmer **speak** in their own language, checks what was understood, and gets the details and evidence ready for the official reporting channel.

## Features

- **10 languages:** Telugu, Hindi, English, Marathi, Tamil, Kannada, Bengali, Gujarati, Malayalam and Punjabi.
- **Two ways to report:** tell the whole story in one go, or answer step by step.
- **Rule-based extraction:** a field is filled only when the spoken words support it. Missing details are asked for, not guessed.
- **Farmer confirmation:** extracted details can be confirmed or changed.
- **Layered fallbacks:** Sarvam AI, Groq Whisper, browser speech, then tap cards and typing.
- **Proof pack:** up to 4 photos, location and a time-stamped message to share by WhatsApp or the share sheet.
- **72-hour countdown** and a one-tap call to the **14447** helpline.
- **Poor-network support:** recordings made offline are queued in IndexedDB and transcribed when the connection returns.

## How it works

### Application flow

```mermaid
flowchart TD
    A([Start]) --> B[Choose language]
    B --> C{Reporting mode}
    C -->|Tell my story| D[Record free narration]
    C -->|Step by step| E[Ask guided questions]
    D --> F[Rule-based field extraction]
    F --> G[Farmer confirms or changes details]
    G --> H{Anything missing?}
    H -->|Yes| I[Ask only the missing fields]
    H -->|No| J{At the damaged field?}
    E --> J
    I --> J
    J -->|Yes| K[Add photos and location]
    J -->|No| L[Summary and 72-hour countdown]
    K --> L
    L --> M([Share proof or call 14447])
```

### Speech-to-text fallback chain

```mermaid
flowchart TD
    A[Farmer speaks] --> B{Cloud voice available?}
    B -->|Yes| C[Sarvam Saaras v4]
    C -->|Model refused| D[Sarvam Saaras v3]
    C -->|Success| T[Transcript]
    D -->|Success| T
    C -->|Other failure| G[Groq Whisper large v3]
    D -->|Failure| G
    G -->|Success| T
    G -->|Failure| W[Browser Web Speech API]
    B -->|No| W
    W -->|Success| T
    W -->|Failure| M[Tap cards or typing]
    M --> T
```

The provider order is configurable, and Groq is used only when its key is set. A provider that rejects its key is skipped for 5 minutes when another is configured.

### Field extraction algorithm

1. Take the narration transcript in the selected language.
2. Match marker words and parse damage type, time, crop, area, survey number, village, policy and phone.
3. Accept identifiers only next to a marker word. A valid 10-digit Indian mobile number is also accepted on its own.
4. Keep the supporting words as evidence and mark each value as *heard*, not *confirmed*.
5. Compare against the required fields in `src/config/rules.js` and queue only what is missing.

## Architecture

```mermaid
flowchart LR
    UI[React app] -->|/api/stt, /api/tts| S[Node.js voice proxy]
    S --> SA[Sarvam AI]
    S --> GR[Groq]
    UI --> WS[Web Speech API]
    UI --> DB[(localStorage and IndexedDB)]
```

API keys stay on the server and are never sent to the browser. The server uses no npm packages.

## Quick start

**Docker**

```bash
cp .env.example .env        # optional: add your keys
docker compose up --build   # http://localhost:3000
```

**Local development** (Node.js 20)

```bash
npm install
cp .env.example .env        # Windows: copy .env.example .env
npm run dev                 # app: http://localhost:5173, API: port 3001
```

The microphone works only on `localhost` or HTTPS. Chrome is recommended.

## Configuration

| Variable | Purpose | Default |
|---|---|---|
| `SARVAM_API_KEY` | Primary speech-to-text and text-to-speech | none |
| `GROQ_API_KEY` | Backup speech-to-text | none |
| `STT_PROVIDER_ORDER` | Provider priority | `sarvam,groq` |
| `SARVAM_TTS_SPEAKER` | Voice used for speech | `shubh` |
| `DISABLE_CLOUD_VOICE` | Set to `1` to turn cloud voice off | unset |

All keys are optional. Without them the app uses the browser's voice, which is weaker for some regional languages. See `.env.example` for more options.

An optional recorded voice pack can be generated with `npm run audio:sarvam`.

## API

| Endpoint | Description |
|---|---|
| `POST /api/stt` | Transcribe audio (30 seconds maximum) |
| `POST /api/tts` | Synthesize speech, with caching |
| `GET /api/health` | Health check |
| `GET /api/voice/status` | Configured providers and models |
| `GET /api/voice/selftest` | Verify provider keys |
| `GET /api/voice/stats` | Usage and failure counts |

## Project structure

```
server/            Node server, provider clients, fallback chain
src/components/    Screens and widgets
src/config/        Languages, strings, PMFBY rules
src/flow/          Question flow state machine
src/lib/           Speech, parsing, extraction, evidence, storage
tests/             Unit and contract tests
scripts/           Dev, verification and benchmarking tools
```

## Testing

```bash
npm test                    # Vitest suite
npm run test:pure           # dependency-free tests
npm run verify:sarvam:mock  # offline API wiring check
npm run benchmark:stt       # accuracy on your own recordings
```

## Privacy

Reports are stored on the device. There is no database, account or analytics. With cloud voice on, audio passes through the server to Sarvam AI or Groq, and text to be spoken goes to Sarvam AI. Browser speech services may also process audio remotely. Photos and location leave the phone only if the farmer shares them.

## Known limitations

- Regional wording is a draft and needs native-speaker review.
- Speech accuracy has not yet been validated through field testing with farmers.
- Insurance rules vary by state and change over time. Verify them on the official PMFBY website.

## Roadmap

- [ ] Field testing on low-end Android phones
- [ ] Native-speaker review of all languages
- [ ] Measured speech accuracy per language
- [ ] State-specific reporting rules

## Sources

- [PMFBY 72-hour reporting rule](https://www.goodreturns.in/news/pmfby-crop-loss-reporting-rules-hailstorm-alert-india-011-1497555.html)
- [Late-notice claim denials in Osmanabad](https://ruralindiaonline.org/bn/articles/in-osmanabad-crop-insurance-no-assurance)
