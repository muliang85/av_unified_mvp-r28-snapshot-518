# AGENTS.md

## Cursor Cloud specific instructions

### Services overview

| Service | Port | Purpose | Start command |
|---------|------|---------|---------------|
| Mosquitto MQTT | 1883 | Central message bus (required) | `mosquitto -d -c /etc/mosquitto/mosquitto.conf` |
| Flask Web/SSE | 5050 | Dashboard + real-time events (auto-started by main.py) | — |
| MJPEG Server | 5051 | Video frame serving (auto-started by main.py) | — |

### Running the application

```bash
# Start MQTT broker (required before main.py)
mosquitto -d -c /etc/mosquitto/mosquitto.conf

# Run with light profile (no Docker/cameras/microphone needed)
AV_PROFILE_OVERRIDE=light python3 main.py
```

The supervisor (`main.py`) auto-starts 7 sub-modules + web server. Sub-modules that fail (e.g. audio without mic) get restarted with exponential backoff — this is by design, not an error.

### Configuration

- Config file: `config/system_config.yaml` (gitignored, create from `config/system_config.example.yaml`)
- Set `system.performance_profile: light` or use env var `AV_PROFILE_OVERRIDE=light` to skip Docker/FunASR dependency
- Disable video sources (`enabled: false`) if no cameras are available

### Gotchas

- `sounddevice` requires system library `libportaudio2` (`sudo apt-get install -y libportaudio2`)
- Mosquitto default Ubuntu config does not allow anonymous access; a dev config at `/etc/mosquitto/conf.d/dev.conf` with `allow_anonymous true` and `listener 1883` is needed
- The `requirements.txt` header says Python 3.14 but all packages install and run correctly on Python 3.12
- Modules communicate exclusively via MQTT pub/sub; never import one module's internals from another
- The LLM engine (`modules.llm_engine`) gracefully handles missing Ollama — it logs a warning and continues

### Lint / syntax checks

No formal test suite exists. Use:
```bash
# Critical errors only
flake8 --max-line-length=120 --select=E9,F63,F7,F82 .

# Full style check
flake8 --max-line-length=120 .

# Compile check all Python files
find . -name "*.py" | xargs python3 -m py_compile
```

### Testing MQTT event flow manually

```bash
# Publish a control event (appears in dashboard control panel)
mosquitto_pub -h 127.0.0.1 -t 'av/control' -m '{"target":"灯光-test","action":"on","params":{}}'

# Subscribe to all av/ topics for debugging
mosquitto_sub -h 127.0.0.1 -t 'av/#' -v
```
