# Architecture

[← Back to README](../README.md)

## Architecture

```mermaid
flowchart LR
    A[audio / text in] --> S[STT<br/>faster-whisper]
    S --> N[NLU<br/>intent + slots]
    N --> D[dialog state machine]
    D --> T[tools:<br/>check_availability<br/>book_slot / route_call]
    T --> C[explicit confirmation]
    C --> R[text reply]
    R --> V[TTS<br/>Piper]
```

The LLM only **proposes** structured intent/slots; the state machine validates them
and decides which tool to call. The LLM never writes files or invents availability.


## Limitations
- Live microphone capture + VAD barge-in + a live LiveKit room: **not run here**.
- Level-B input is synthetic TTS audio; spoken numerics can transcribe oddly
  (e.g. "15:00" → "$1500"), so demo phrasing uses forms that round-trip cleanly.
- Vapi/Retell configs are schema-valid but undeployed.
- Not production-hardened (no auth, rate limiting, or real calendar backend).

## Original introduction

A **$0, verifiable** voice-agent proof: a provider-agnostic **NLU → dialog → tool →
confirmation** core for two receptionist tasks — **booking appointments** and
**routing calls** to a department — wrapped in a **real local speech pipeline**
(faster-whisper STT + Piper TTS) and adapters for **LiveKit** (primary),
**Vapi**, and **Retell**.

This is a **POC**, not a production system. Every claim below is backed by a command
you can re-run; nothing is a mockup.
