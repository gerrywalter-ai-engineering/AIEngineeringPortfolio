# JBWhisper (Community and Pro editions)

## Freelance engagement: a real-time interview-practice copilot for Windows

| | |
| --- | --- |
| Engagement | Freelance, Senior Applied AI Engineer (desktop app, audio pipeline, retrieval, avatar worker) |
| Period | Aug 2026 – present |
| Domain | Interview practice and training with real-time speech, retrieval and an optional live avatar |
| Stack | Rust + Tokio, Tauri 2, React + TypeScript (strict), SQLite + FTS5 + local vectors, WASAPI, Silero VAD, OpenAI Realtime / GPT-Live, OpenRouter, MuseTalk on Kaggle or cloud GPUs |
| Public code | [jbwhisper-community](https://github.com/gerrywalter-ai-engineering/jbwhisper-community) (Apache-2.0) |

## The problem

Practising for interviews works best with real questions in real time, but the answer has to be grounded in the candidate's own experience, not in generic model text, and it has to arrive fast enough to be useful while the question is still on the table. The app had to listen to system audio and the microphone, recognise when a question is complete, retrieve the right evidence from the candidate's own notes, and answer on screen or out loud.

## My contribution

- **Native audio pipeline in Rust:** WASAPI loopback and microphone capture, ring buffer, resampling and local voice-activity detection (Silero v6.2: real-time factor 0.0087 on a 1,140-second fixture, all 10 utterance spans detected, zero false-speech chunks).
- **LLM decision loop instead of keyword rules:** conversation intelligence decides whether a question is complete and what kind it is; a retrieval planner decides whether the candidate's notes are needed; an evidence judge checks relevance and contradictions; a context-fusion step builds a small, labelled, token-budgeted package for the answer model.
- **Local-first retrieval:** hybrid search (SQLite FTS5 + local vectors, rank fusion) over the candidate's Obsidian vault. Notes, transcripts and the index stay on the machine; providers only receive the question and the selected evidence.
- **Configurable model roles** (`realtime_stt`, `conversation_intelligence`, `retrieval_planner`, `evidence_judge`, `interview_answer`, `vision`, …), each with provider, model, fallback and timeout, switchable as quality profiles.
- **Spoken answers and live avatar:** a voice agent answers via GPT-Live; the optional avatar is trained from a one-minute video with MuseTalk on the user's own free Kaggle GPU (about 25–30 minutes the first time, then reused), and stops automatically after 15 idle minutes to save GPU hours.
- **Measurement before tuning:** a benchmark suite of fourteen user-facing waiting stages, reported with sample counts and nearest-rank percentiles, plus an end-to-end metrics kit that measures from the played question to the first audible answer.

## Two editions

| | Community (open source) | Pro (commercial) |
| --- | --- | --- |
| Interview practice, written or spoken answers | ✅ own OpenAI / OpenRouter key | ✅ AI included |
| Live avatar | ✅ on the user's own Kaggle GPU | ✅ plus own cloud GPU |
| Second Brain (grounding in the candidate's vault), local runtimes (Ollama, LM Studio, Lizard) | – | ✅ |
| Training, drills, live interview modes with explicit permission, phone connection | – | ✅ |

Edition limits are enforced in the Rust backend (`edition.rs`), not only hidden in the UI. Keys live in Windows Credential Manager; the Community Edition has no account and no telemetry. Releases ship with SHA-256 checksums and CI.

## Results (measured)

| Path | Time from question to first audible answer |
| --- | --- |
| Direct voice answer | 0.3 – 1.6 s |
| Answer through the live avatar | 5.7 – 8 s |

The avatar latency is reported as it is: the measurement kit also showed that the app's own "heard" timestamp understated the real delay by 1.7–3.6 s, which is why the end-to-end numbers come from the external kit and not from internal logs.

## Fair use

The Community Edition is built for practice. Live interview modes in the Pro edition exist to make the interviewer's permission explicit.

## What this engagement shows

Real-time applied AI on the desktop: native audio, latency budgets, local retrieval and model routing, with measurements taken end to end rather than trusted from inside the system.
