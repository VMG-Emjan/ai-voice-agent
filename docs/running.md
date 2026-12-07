# Run it

[← Back to README](../README.md)

## Run it

### Level-A — deterministic core (no keys, no network)
```bash
pip install -e ".[dev]"
pytest -q                                   # 60 tests
python -m voice_agent.cli --nlu deterministic
# reproduce the recorded evidence:
python scripts/run_text_demo.py --scenario booking --record artifacts/level-a
python scripts/verify_artifacts.py artifacts/level-a
```
PowerShell is identical (`pip`, `python`, `pytest` on PATH).

### Level-B — real local voice pipeline (synthetic audio)
```bash
pip install -e ".[voice]"
python -m piper.download_voices en_US-amy-medium --download-dir models
# bash:
PIPER_VOICE_MODEL=models/en_US-amy-medium.onnx python scripts/run_voice_demo.py --record artifacts/level-b
```
```powershell
# PowerShell:
$env:PIPER_VOICE_MODEL="models/en_US-amy-medium.onnx"; python scripts/run_voice_demo.py --record artifacts/level-b
```
PyAV 19.0 rejects the `metadata_errors` argument that faster-whisper 1.2.1 passes, so the `voice` extra
pins `av<16` (15.1 tested).
Produces `artifacts/level-b/transcript.md`, `session.jsonl`, per-turn `.wav` files,
`run-metadata.json`, and `checksums.sha256`. Re-verify with
`python scripts/verify_artifacts.py artifacts/level-b`.

### Local-LLM NLU (optional)
```bash
ollama serve && ollama pull llama3.2:1b
pip install -e ".[llm]"
python -m voice_agent.cli --nlu local-llm
```

### Live LiveKit room (opt-in) / Vapi / Retell
See `providers/livekit/`, `providers/vapi/`, `providers/retell/`. These need
provider accounts/keys and — for phone calls — paid numbers, so they are **off by
default** and labeled Unverified.
