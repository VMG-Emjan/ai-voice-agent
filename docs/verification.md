# What is actually verified

[← Back to README](../README.md)

## What is actually verified

| Capability | Status | Evidence |
|---|---|---|
| Deterministic NLU + dialog + tools (60 tests) | ✅ Verified | `pytest -q`, `tests/` |
| Booking writes to `appointments.json`, double-booking guarded | ✅ Verified | `tests/test_tools_storage.py`, `artifacts/level-a/booking/` |
| Call routing decision (labeled as simulation) | ✅ Verified | `artifacts/level-a/routing/` |
| **Local voice pipeline**: real STT → dialog → tool → real TTS → booked | ✅ Verified (synthetic audio) | `artifacts/level-b/` (transcript + 10 wavs + hashes), re-recorded 2026-12-07 with faster-whisper 1.2.1, piper-tts 1.9.0, PyAV 15.1. A previous recording stopped before the booking because Whisper wrote "3 p.m." and the time parser did not read it; that case is now a regression test in `tests/test_dialog.py`. |
| Local-LLM NLU (Ollama, OpenAI-compatible) | ⚠️ Unverified | code in `providers/openai_compatible.py`; needs `ollama serve` |
| Live microphone + VAD barge-in + LiveKit room | ⚠️ Unverified | opt-in code in `providers/livekit/agent.py` |
| Vapi / Retell config | 🧩 Schema-validated only | `tests/test_provider_configs.py`; not deployed |

> **Honesty note.** Level-B input audio is **synthetic** (Piper), not a human
> microphone, so it proves the STT→…→TTS chain runs end to end but not live-mic
> barge-in. The router returns a routing **decision** (simulation), not a real
> telephony transfer. Unverified items are labeled, never dressed up.


## How the evidence is produced
Transcripts and logs are **never hand-written**. `scripts/run_*_demo.py` drive the
real agent, capture the structured event log, and write `run-metadata.json` (git SHA,
command, component versions) plus `checksums.sha256`. `scripts/verify_artifacts.py`
recomputes the hashes so anyone can confirm the committed evidence was not edited
after the run. CI green means code/test health — it is **not** a substitute for the
voice evidence.


## Privacy & demo data
No secrets or real customer data in the repo. `.env` and model weights are
gitignored. All demo names (John Smith, Çağrı, …) are synthetic test data.
