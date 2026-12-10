# Live Avatar Conversation Platform

A real-time, two-way spoken conversation with a photorealistic AI avatar in the
browser, similar in concept to Tavus CVI. It is built on
[OpenAvatarChat](https://github.com/HumanAIGC-Engineering/OpenAvatarChat) (Apache-2.0).

```
Browser (React)  ──HTTPS──>  Caddy  ──>  App backend (FastAPI): auth, sessions, queue, signalling proxy, transcripts, metrics
      │                                          │ private HTTP (loopback)
      └──────── WebRTC audio/video + data channel ┴──> OpenAvatarChat worker(s) on the GPU
                      (via coturn when needed)          Silero VAD → Whisper/SenseVoice → LLM (MiniMax | Qwen)
                                                        → MiniMax Speech → FlashHead | MuseTalk → WebRTC
```

## What is in this repository

| Path | Contents |
|---|---|
| `backend/` | FastAPI app: accounts (JWT), conversation sessions, ownership checks, worker pool, FIFO queue, authenticated WebRTC signalling proxy, TURN credentials, transcripts, metrics, monitoring API, cleanup, rate limiting. |
| `frontend/` | React + TypeScript conversation UI: live avatar video, start/end, mute, interrupt, live transcript, speaking indicators, real session states, duration, errors, reconnection, and an admin monitoring page. |
| `oac/handlers_ext/` | OpenAvatarChat handler extensions: **LLM provider handler** (MiniMax / Qwen / OpenAI-compatible), **MiniMax Speech TTS handler**, **Whisper ASR handler**, **SenseVoice handler without audio dumps**, and the bridge back to the backend. |
| `oac/config/` | OpenAvatarChat config templates: FlashHead (default) and MuseTalk, both in duplex (interruptible) mode. |
| `oac/docker/` | Worker image (official OpenAvatarChat image + extensions) and a config renderer. |
| `deploy/` | Docker Compose (backend, web/Caddy, 1–2 GPU workers, coturn) and Caddyfile. |
| `scripts/` | GPU host setup, build, start/stop, local dev stack. |
| `tests/e2e/` | End-to-end client for real deployments (connect, context, interruption, speech, N parallel users) and a fastrtc **test double** used for local signalling tests. |
| `docs/` | [Architecture](docs/ARCHITECTURE.md) · [Deployment & GPU](docs/DEPLOYMENT.md) · [Testing](docs/TESTING.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Performance](docs/PERFORMANCE.md) · [Engine evaluation](docs/ENGINE_EVALUATION.md) · [Known limitations](docs/LIMITATIONS.md) |

## Status

| Area | Verified | How |
|---|---|---|
| Backend (auth, sessions, isolation, queue, signalling proxy, internal API, cleanup, TURN credentials) | Yes | 18 automated tests |
| OpenAvatarChat extensions (LLM provider, memory, MiniMax TTS client and handler, Whisper filter, config rendering) | Yes | 49 automated tests, incl. handler tests on real OpenAvatarChat data types |
| Real WebRTC signalling through the backend to fastrtc (the stack OpenAvatarChat uses), with 2 parallel users and queueing | Yes | `tests/e2e` client against fastrtc test-double workers |
| Frontend build, state machine, protocol, transcript | Yes | type check, lint, 7 unit tests |
| **Live avatar on a GPU (FlashHead/MuseTalk), real MiniMax LLM/TTS, ASR, lip sync, latency, GPU memory, 2 users on one GPU** | **No: needs the GPU server and API keys** | Run [docs/TESTING.md](docs/TESTING.md) Stage 2 onwards |
| Frontend in a real browser | No | Run `scripts/dev_local.sh` and open http://localhost:5173 |

## Quick start (GPU server)

```bash
git clone <this repo> && cd <repo>
scripts/gpu_host_setup.sh                 # Docker + NVIDIA Container Toolkit + firewall
cp .env.example .env && nano .env         # domain, secrets, MiniMax key, TURN, avatar engine
cp /path/to/approved-portrait.png oac/resource/avatar/avatar.png
scripts/build.sh                          # pinned OpenAvatarChat, models, images
scripts/start.sh                          # or: scripts/start.sh --two-workers
python tests/e2e/e2e_client.py --base-url https://$APP_DOMAIN --checks connect,context,interrupt
scripts/stop.sh
```

Full instructions: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Local development (no GPU)

```bash
python -m venv .venv && .venv/Scripts/pip install -r backend/requirements.txt fastrtc==0.0.34 aiortc
(cd frontend && npm install)
scripts/dev_local.sh      # backend :8000, UI :5173, two fastrtc test-double workers
```

The test-double workers send a synthetic test pattern and scripted replies so the
UI, sessions, queueing and signalling can be developed without a GPU. They are
not the avatar and are never deployed.
