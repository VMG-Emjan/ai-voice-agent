<div align="center">

<img src="docs/assets/logo.svg" alt="Voice agent POC logo" width="120">

# Voice / Conversational-AI POC — appointment booking + call routing

**The model proposes, the state machine decides, the tool confirms.**

A **$0, verifiable** voice-agent proof: a provider-agnostic **NLU → dialog → tool → confirmation** core for booking appointments and routing calls,<br />
wrapped in a real local speech pipeline (faster-whisper STT + Piper TTS) and adapters for LiveKit, Vapi and Retell.

[![ci](https://img.shields.io/github/actions/workflow/status/VMG-Emjan/ai-voice-agent/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/VMG-Emjan/ai-voice-agent/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-60%20passed-2ea44f?style=flat-square)](#quality)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/verification.md"><img alt="What is verified" src="https://img.shields.io/badge/What%20is%20verified-24292f?style=for-the-badge" height="40"></a> <a href="docs/architecture.md"><img alt="Architecture" src="https://img.shields.io/badge/Architecture-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="Speech or text goes in through local faster-whisper STT, the dialog core turns intent and slots into a state machine decision with tools and explicit confirmation, and the reply comes back as text or Piper TTS, writing to appointments.json." width="1000" />

<sub>The LLM only proposes structured intent/slots; the state machine validates them and decides which tool to call.</sub>

<img src="docs/assets/readme/screen-pytest.jpg" alt="Terminal: pytest -q gives 60 passed." width="800" />

<sub>Real output of `pytest -q` (Windows, Python venv). The suite has grown from the 46 tests named in older text to 60.</sub>

</div>

This is a **POC**, not a production system. Every claim is backed by a command you can re-run; nothing is a mockup.

## What it does

| Capability | Status |
|---|---|
| Deterministic NLU + dialog + tools | Verified by the test suite |
| Booking to `appointments.json` with a double-booking guard | Verified |
| Call routing decision (simulation, not a real transfer) | Verified |
| Local voice pipeline (synthetic audio) | Recorded evidence in `artifacts/level-b/` |
| Local-LLM NLU, live LiveKit room, Vapi / Retell | Unverified or schema-validated only |

The full table with evidence paths and the honesty note: [what is actually verified](docs/verification.md).

## Get started

```bash
pip install -e ".[dev]"
pytest -q
python -m voice_agent.cli --nlu deterministic
```

Level-A, Level-B voice pipeline, local LLM and provider adapters: [run it](docs/running.md).

## Showcases

### Book an appointment, with a clash

<img src="docs/assets/readme/booking.svg" alt="A text dialog: the caller asks for 14:00 on 2026-07-12, the agent says it is taken and offers 13:30, 14:30 and 13:00, the caller picks 15:00, confirms, and the booking is made." width="800" />

<img src="docs/assets/readme/screen-booking.jpg" alt="Terminal: the transcript just recorded by run_text_demo.py for the booking scenario, ending with the booking confirmed for 15:00 and final state booked." width="800" />

<sub>Real transcript written by `python scripts/run_text_demo.py --scenario booking` for this README (recorded to a temporary folder). John Smith is synthetic demo data.</sub>

### Evidence nobody hand-wrote

<img src="docs/assets/readme/evidence.svg" alt="artifacts/level-b holds the transcript, event log, run metadata, ten wav files and checksums; verify_artifacts.py recomputes the hashes." width="800" />

<img src="docs/assets/readme/screen-verify.jpg" alt="Terminal: verify_artifacts.py on artifacts/level-b prints OK for the transcript, session log, metadata and every audio file." width="800" />

<sub>Real output of `python scripts/verify_artifacts.py artifacts/level-b`: the committed evidence matches its checksums.</sub>

## How it works

Pipeline diagram and limitations: [architecture](docs/architecture.md). How transcripts, logs and
checksums are produced: [verification](docs/verification.md#how-the-evidence-is-produced).

## Quality

- `pytest -q`: 60 passed, run for this README.
- GitHub Actions workflow [`ci.yml`](.github/workflows/ci.yml); latest run on `main` green.

<img src="docs/assets/readme/screen-ci.jpg" alt="GitHub Actions run page of this repo with the job green." width="800" />

<sub>Real GitHub Actions run page of this repo.</sub>

## Known limitations

- Live microphone, VAD barge-in and a live LiveKit room were not run.
- Level-B input audio is synthetic (Piper), not a human microphone. The committed Level-B transcript was
  recorded **before** a parser fix and does not reach a booking: speech-to-text wrote "at 3 PM" as "at 3 p.m."
  and the time parser did not read the dotted form, so the agent kept asking for the time. The parser now reads
  "p.m." / "a.m."; `tests/test_dialog.py::test_booking_with_stt_transcript_reaches_booked` replays the exact STT
  lines of that transcript and reaches `booked`. The Level-B audio run itself has not been re-recorded yet.
- Vapi / Retell configs are schema-valid but undeployed; not production-hardened.

## Documentation

| Page | What is in it |
|---|---|
| [What is actually verified](docs/verification.md) | Capability table, evidence production, privacy |
| [Run it](docs/running.md) | Level-A, Level-B, local LLM, providers |
| [Architecture](docs/architecture.md) | Pipeline diagram and limitations |
