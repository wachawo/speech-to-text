## Changelog

### [Unreleased]

#### Added
- **faster-whisper on GPUs that CTranslate2's PyPI wheels do not cover.** Those wheels are
  x86_64 and CUDA 12 only, with kernels from sm_53 up. With `CTRANSLATE2=source` the GPU
  image compiles CTranslate2 itself, for the CUDA of `CTRANSLATE2_BUILD_IMAGE` and the
  architectures in `CTRANSLATE2_CUDA_ARCHES`, and refuses an image whose library lacks
  kernels for one of them. A Maxwell card such as the Tesla M40 (sm_52) builds with a small
  patch to one AWQ kernel, which no Whisper model uses. The default, `CTRANSLATE2=wheel`, is
  the build as before. On a GB10 the source build gives openai-whisper's text but no speed
  (a short phrase in 309 ms against 210 ms, the same throughput up to 16 in flight), so the
  GB10 stays on openai-whisper; `docs/DEPLOY.md` has the details.

#### Changed
- **A server started outside Docker listens on loopback by default.** `STT_HOST` now
  defaults to `127.0.0.1` instead of `0.0.0.0`: auth is off until `STT_TOKENS` is set, so a
  bare `stt-server` or `make run` was an open service on every interface. Gunicorn binds
  `STT_HOST` as well, where `gu.py` had `0.0.0.0` written in. Containers are
  unchanged: both images set `STT_HOST=0.0.0.0`, and so do both compose files. Set `STT_HOST=0.0.0.0`
  to keep the old behaviour, and `STT_TOKENS` with it.
- **The package and README describe all three backends.** The PyPI description, keywords and
  the README introduction named only Whisper; they now name faster-whisper and NVIDIA Parakeet
  as well, and the README's Models section describes faster-whisper.
- **The README translations match the English README again.** The ten translations had fallen
  behind:
  - Models had no Parakeet or diarization paragraphs and named the wrong default model;
  - Quick start had no build switches, CDI spec or GB10 notes;
  - HTTP API still counted two backends.
- **faster-whisper runs on CTranslate2 4.9.2.** The version moves in `constraints.txt`, the
  Dockerfile and compose defaults of `CTRANSLATE2_VERSION` and `.env.example` together, so a
  `CTRANSLATE2=source` build compiles the release the pin installs. Dependabot no longer
  proposes CTranslate2 alone: a bump that moved only `constraints.txt` broke every source
  build while CI stayed green.

#### Security
- **`STT_DEBUG=true` no longer starts the Werkzeug debugger.** The server's own error
  handlers answer every exception, so the debugger never had a traceback to show and added
  only its console, which runs code for anyone who reaches the port and has the PIN. Debug
  mode keeps the Flask dev server and its reloader.

### [0.1.1] - 2026-11-18

#### Added
- **Parakeet decodes concurrent requests in one batch, like faster-whisper.** Whatever is
  waiting when the GPU frees up goes into the next batch, and a lone request waits for
  nothing. `@N` on a Parakeet entry is now how many requests may share a batch, not a number
  of copies: `STT_MODELS=parakeet:nvidia/parakeet-tdt-0.6b-v3@32` holds one 2.4 GB copy per
  process. Audio longer than 30 s is decoded alone. No new settings and no new build args.
  Every phrase gets exactly the tokens it got before: checked on 246 LibriSpeech phrases at
  batches of 1, 8 and 32, and on a 172 s recording and two dialogues, which came back
  byte for byte the same. On a GB10, Parakeet in one process served 15 short phrases a
  second one at a time and 46-54 with 16 to 48 requests in flight, against 10 before at any
  concurrency; with Whisper turbo beside it under 16 + 16 concurrent requests, the process
  served 32 phrases a second against 8.
- **faster-whisper, a third backend that decodes concurrent requests in one batch.** The
  same Whisper checkpoints on CTranslate2: whatever is waiting when the GPU frees up goes
  into the next batch, with one encoder pass and one beam search for all of it, and a lone
  request waits for nothing. Load it with `STT_MODELS=faster-whisper:large-v3@32`, where `@32`
  is the largest batch and the weights load once per process, and pick it with
  `model=faster-whisper`. `language`, `prompt`, `WHISPER_BEAM_SIZE` and the `verbose_json`
  segment fields (`avg_logprob` and `no_speech_prob` included) work as with Whisper;
  `FASTER_WHISPER_COMPUTE_TYPE` sets CTranslate2's precision. It needs an image built with
  `FASTER_WHISPER=true` on x86_64 with a CUDA 12 build, and the build refuses anything else.
  At float32 every phrase gets exactly what it gets alone, and on 96 LibriSpeech phrases the
  same text as openai-whisper; with int8 a phrase can depend on the batch it shared. On a
  Tesla P40 with large-v3, a short phrase took 654 ms at int8 against 1066 ms with
  openai-whisper, and the card served 2.2 phrases per second against 0.95, at the same 2.1%
  WER.

- **An image for Pascal GPUs such as the Tesla P40.** CUDA 13 and the cu128/cu130 torch
  builds dropped sm_50-sm_61, so the main GPU image cannot run on them. The `Dockerfile`
  takes five build args - `CUDA_IMAGE`, `CUBLAS_PACKAGE`, `TORCH_VERSION`, `TORCH_CUDA` and
  `TORCH_ARCHES` - whose defaults are the main image as before. `docker-compose.yml` passes
  them from `.env`, so a Pascal host sets them there for CUDA 12.6 and `torch==2.9.0+cu126`,
  whose sm_60 kernels run on sm_61, and runs the same compose file and the same `stt_server`
  and `stt_www` containers as any other host. The build asserts the torch build and its
  kernels either way. `WHISPER_FP16` (default `true`) switches Whisper's half precision on
  CUDA; a Pascal host sets it to `false` in `.env`, since Pascal runs fp16 at 1/64 of the fp32
  rate: on a P40, `turbo` answered a short phrase in 0.92 s in fp32 against 3.65 s in fp16,
  with the same text. `.env.example` has the block and `docs/DEPLOY.md` the details.
- **An OpenAI-compatible API under `/v1`.** `POST /v1/audio/transcriptions` takes OpenAI's
  multipart request and `GET /v1/models` lists the loaded models, so any OpenAI SDK works
  with its `base_url` pointed at `/v1`. `model` and `language` are resolved exactly as on
  `/api/stt` (`whisper-1` is not one of this server's models), and the same token, size
  limit, conversion, speech gate and `STT_QUEUE_TIMEOUT` wait apply. `prompt` becomes
  Whisper's initial prompt and is never logged; Parakeet ignores it. `temperature` may only
  be 0. `response_format` is `json`, `text` or `verbose_json`, whose segments are Whisper's
  own with their confidence fields, or for Parakeet one segment with those fields `null`;
  `srt`, `vtt` and word timestamps are refused. Errors on `/v1` take OpenAI's shape and every
  `/v1` response carries `X-Request-Id`; `/api/*` errors are unchanged.
- **Faster short phrases, and settings for them.** A synchronous upload that already is a
  RIFF/WAVE file of 16 kHz mono 16-bit PCM is passed on as it is instead of being decoded
  and re-exported by pydub, which cost 70 ms per phrase; any other format, rate or width
  goes through pydub as before, and nothing new is resampled. `WHISPER_BEAM_SIZE` (default
  1, today's greedy decode) sets the beam of the one seeded Whisper decode, which stays at
  temperature 0 and deterministic. `STT_QUEUE_TIMEOUT` (default 120 s, fractions allowed)
  is how long `/api/stt` and `/api/transcript` wait for a free instance of their model
  before the 503; jobs, the live stream and the diarizer keep their own waits.
  `STT_KEEPALIVE_SECONDS` (default 5) is uvicorn's idle keep-alive and gunicorn's
  `keepalive`, which the UvicornWorker reads (gunicorn's own default was 2; sync workers
  keep no connection alive). The synchronous path keeps audio and text off the log: the speech
  gate logs a dropped segment's speech share and length instead of its words. A multipart
  upload over 500 KB is held in memory rather than spooled to a temporary file (jobs still
  write theirs to `JOBS_DIR`, by design); an upload that still needs decoding is buffered
  by ffmpeg in an unlinked file under `TMPDIR`, which a tmpfs at `/tmp` keeps in memory.
  `docs/DEPLOY.md` says how these settings, `STT_MODELS` and the pool sizes shape the
  server's answers to short phrases, with the latencies, error rates and GPU memory of each
  model measured on one GB10.
- **Per-model latency in `/metrics`.** `stt_model_inference_seconds` (`model`, `backend`)
  times every model call that transcribes, for a request, a live phrase or a job's piece
  alike; `stt_model_wait_seconds` (`model`) times every wait for a free instance of a
  transcription model and `stt_model_wait_timeouts_total` (`model`) counts the waits that
  ran out, the 503 after `STT_QUEUE_TIMEOUT` among them; the deep health check's probe is
  in neither. The buckets are fine below one second (0.05 to 0.5 s in
  eight steps) for short phrases and reach 120 s. Like the per-model pool gauges, with
  `STT_TOKENS` set these series are only in a scrape that sends a valid token. Every
  existing metric keeps its name and labels.
- **Several pre-loaded transcription models, chosen per request.** `STT_MODELS` lists
  them as `backend:model[@pool]` entries, for example
  `whisper:turbo@2,whisper:small.en@1,parakeet:nvidia/parakeet-tdt-0.6b-v3@1`, each with
  its own pool; `STT_DEFAULT_MODEL` names the one a request without `model` gets, else the
  first entry serves. Every model still loads at startup and nothing is ever loaded
  lazily. An entry without `@pool` takes `STT_POOL_SIZE`. With `STT_MODELS` empty the
  server loads exactly what `STT_BACKEND` / `WHISPER_MODEL` / `PARAKEET_MODEL` chose
  before. A malformed list, an unknown backend, the same weights listed twice (`turbo`
  and `large-v3-turbo`) or a default that is not in the list stops the server at startup.
  A file path is served under its basename without `.pt`, so the host's layout never
  reaches a client, and its languages are those of the checkpoint that name names
  (`/models/large-v3.pt` knows what `large-v3` knows). `STT_DEFAULT_MODEL` accepts a path
  entry by that name or as written in `STT_MODELS`. Two entries one name would select, or
  an entry served under a backend name, stop startup; a pool size must be plain digits, and
  an entry without `@pool` stops startup when `STT_POOL_SIZE` is below 1. A path entry's
  name is judged case-insensitively, so `/models/Tiny.EN.pt` is English-only like `tiny.en`.
- **`model` on `POST /api/stt`, `POST /api/transcript` and `POST /api/jobs`**, as a query
  parameter or a form field: an id, an alias, `backend:model` or a bare backend name. A name
  nobody knows is `400 Invalid model`; a real model this server did not load is
  `400 Model not loaded`. Both are checked before the audio is decoded or an instance is
  borrowed, and for a job before it is created.
- **`/api/stt` says which model transcribed and in which language.** The response gains
  `model` (the canonical id) and `language` (the code Whisper detected or used, always `en`
  for an English-only checkpoint, `null` for Parakeet, which does not report it).
  `/api/transcript` gains `model`.
- **`GET /api/models` has one row per loaded model**, each with `id`, `selectable`,
  `pool_size` and `available`, and the body gains `default_model`. A transcriber with
  nothing loaded keeps its single row, with `selectable: false`. `default` is still the
  default model's backend.
- **`stt_client.py --model NAME --language CODE`.** Both flags accept `--flag VALUE` and
  `--flag=VALUE` and are sent as form fields only when given; each result line shows the
  model and language the server used, and `--list` prints one line per model with its
  selectability and pool.
- **`GET /api/health` reports every pool.** `default_model` and `models` (per id: backend,
  pool size, available) join the top-level `pool_size` and `available`, which now describe
  the default model and are unchanged for a single-model deployment. With `STT_TOKENS`
  set, the model list is only included for a request carrying a valid token: it is
  configuration, like `/api/models`, and health itself stays open. `?deep=1` checks every
  loaded model, one at a time: each is reported by its id under `deep.models`, and
  `deep.transcriber` is the worst of them.
- **`GET /metrics` reports every model's pool.** `stt_model_pool_size` and
  `stt_model_pool_available`, labelled `model` and `backend`, carry each loaded model; the
  unlabelled `stt_pool_*` gauges keep describing the default model and the diarizer, so
  existing dashboards keep working. The labels name the deployment's models, so with
  `STT_TOKENS` set their series only reach a scrape that sends a valid token, like the model
  list of `/api/health`; any other scrape gets those two gauges empty.
- **A model select in the web UI.** With several models loaded, TRANSCRIBE offers the
  selectable rows of `GET /api/models` beside the mode and the language, for the FILE,
  DEVICE and STREAM sources alike: FILE sends it as the `model` form field, DEVICE and
  STREAM in the stream's start message; Turns, which transcribes nothing, sends none. The
  language list is the chosen model's own, the choice is remembered in the browser, and
  the line above a transcript names the model that produced it. The MODELS screen keys its
  rows by model id, so two Whisper models no longer collide. A server with one model shows
  no select and gets no `model`, exactly as before.
- **`model` in the `/api/stream` start message.** A live session names one of the loaded
  models the way `/api/stt` does, and every phrase borrows an instance from that model's
  pool; without it the default model serves. The language is checked against the chosen
  model, an unknown or unloaded model is one `error` message (`Invalid model` /
  `Model not loaded`) and a close, and `ready` names the model. `stt_client.py --stream`
  takes `--model`.
- **Background jobs for long recordings, `/api/jobs`.** Upload up to 1 GB, get an id at once,
  fetch the result later: plain text, who said what, or who spoke when. The file is worked through
  in pieces of about a minute cut at pauses, and the model goes back to the pool between them, so
  short requests keep being answered: a 30-minute recording took 107 s on the deployment GPU
  while phone-call-sized requests alongside it took 10 s at worst. Speakers keep one number across
  the whole file. Jobs survive a restart and are removed after `JOB_RETENTION_HOURS`.
- **`GET /metrics` for Prometheus:** requests by route and status with durations, error
  responses by category, pool sizes and free instances, live sessions, segments dropped by the
  speech gate, live audio shed by a session that fell behind.
- **`GET /api/health?deep=1`** runs one second of silence through every loaded model and answers
  503 if one fails - the plain check only says the process is up.
- **The live stream under gunicorn.** `GUNICORN_WORKER_CLASS=uvicorn_worker.UvicornWorker` with
  `stt_server:asgi_app` serves `/api/stream` from several workers; checked under load on the
  deployment GPU.
- **Docker images in CI and on GHCR.** CI builds the CPU and web UI images on every PR; a release
  tag pushes them to GHCR as `speech-to-text-cpu` and `speech-to-text-www`.
- **Who spoke when, on its own, in the web UI.** FILE gets a Turns mode that calls
  `/api/diarize` and draws the result as a timeline: a lane per speaker, a bar per turn, and the
  stretches where two people talk at once marked. Each source now keeps its last result while
  another screen is open, and a live session that falls behind shows how much it skipped.
- **Uploads up to 100 MB in the Docker setup** (`MAX_CONTENT_LENGTH_MB`, now read from `.env`).
- **`docs/DEPLOY.md`:** first deployment, what to rebuild or restart after an update, rolling
  back, going offline once the models are cached, the certificate, and what an open server
  exposes. `make tag-rollback` tags both images before a deploy.
- **A live session that falls behind catches up.** When its queued phrases hold more than two
  minutes of audio - a 24/7 source on a slower-than-realtime transcriber - it drops the oldest
  queued ones and says so in a new `skipped` message, instead of growing its memory and its lag
  without end.
- **Only spoken text is returned.** A voice detector (Silero VAD) now vets every transcript:
  a segment that lies mostly outside detected speech is dropped, and so is a whole-segment
  subtitle credit line. Before, Whisper answered a tone with a Russian "subtitles by
  DimaTorzok" credit, noise and even digital silence with "to be continued...", and music with
  both; on a
  corpus of nine such recordings every one of them came back as text on every endpoint, and
  now none does, while every phrase of the speech recordings is kept. Whisper's own
  `no_speech_prob` was 0.00 even on silence, which is why its confidence is not used. A live
  phrase with no speech in it is not sent to the model at all. `SPEECH_GATE=false` turns it off.
- **A live phrase is cut where the speaker changes.** With `diarize`, `/api/stream` no longer
  waits for a 0.6 s pause that a quick reply does not leave: it closes the phrase where the
  diarizer hears one speaker hand over to another.
- **A STREAM source in the web UI.** Beside FILE and DEVICE, STREAM takes the address of a
  stream or a remote file and has the server read it, so the UI shows every way the service
  takes audio.
- **Live transcription in the web UI, and from a URL.** TRANSCRIBE gets a FILE / DEVICE
  switch: DEVICE captures a microphone, a headset, a loopback source or a browser tab's sound
  and shows each phrase as soon as it is transcribed, as a block per phrase in Speakers mode. Browsers allow audio devices
  only on a secure page, so over the network this works through the https listener.
  `/api/stream` also takes `"source": "url"`: the server reads internet radio, HLS, RTMP, RTSP
  or SRT itself through ffmpeg, which is held to network protocols so a URL or a playlist
  cannot make it read a local file.
- **Live transcription over a websocket, `/api/stream`.** The client sends raw 16 kHz PCM and
  gets each phrase back as soon as the speaker pauses - a median of 0.9 s after the end of the
  phrase on the deployment GPU. With `diarize` the diarizer runs in its streaming mode and
  keeps a speaker cache for the whole session, so speaker numbers hold for as long as it runs.
  Every phrase borrows a model from the same pool as the uploads and gives it back, so a live
  session delays under load instead of starving the uploads. `stt_client.py --stream` plays a
  file into it in real time.
- **A web UI.** `stt_www`, an nginx container beside the server, serves a Vue 2 UI with no
  build step and passes `/api/` through, so the browser and the API share one address.
  TRANSCRIBE uploads a file and shows plain text or, with diarization on, who said what with
  overlapping speech marked, ready to copy or download as TXT or JSON; MODELS shows the
  catalogue; a token screen appears only when the server asks for one. http on `STT_WWW_PORT`
  (8080), https with a self-signed certificate on `STT_WWW_TLS_PORT` (8443). It looks and is
  laid out like the text-to-speech project's UI, and its libraries are vendored, not fetched
  from a CDN.
- **NVIDIA Parakeet as a second transcription backend.** `STT_BACKEND=parakeet` serves
  `nvidia/parakeet-tdt-0.6b-v3`: 25 European languages, self-detected, with native
  token-level timestamps. Opt-in at build time (`--build-arg PARAKEET=true`). It takes no
  `language` argument at all, and `GET /api/models` reports that rather than leaving a
  caller to discover it. The variant most write-ups name, v2, ships only as a NeMo
  checkpoint and is not installable against this project's pinned CUDA build of PyTorch;
  neither is the overlap-aware Multitalker model.
- **`POST /api/transcript`: who said what.** Diarization and transcription over the
  same audio, joined by time. Returns the attributed `segments`, the diarizer's raw
  `turns` beside them, the plain `text` and the speaker count. A phrase no turn covers
  keeps `"speaker": null` instead of being handed to the nearest speaker, and `overlap`
  marks a phrase somebody else was talking across. NVIDIA is explicit that this pairing
  is not equivalent to a model built for overlapping speech, and the README says so.
  The join is a pure function in `libs/align.py`, tested without any model.
- **`GET /api/models`: what this server actually carries.** One row per backend with its
  own language list, its model id and aliases, and a three-valued `status` -
  `loaded` when an instance waits in a pool, `installed` when the weights are on disk,
  `absent` otherwise. Language lists are per backend and never merged: Whisper knows 99
  or 100 codes depending on the checkpoint and the diarizer knows none, so a union would
  be wrong for both. `python3 stt_client.py --list` prints the same catalogue.
- **`POST /api/diarize`: who spoke when.** An optional second model,
  `nvidia/Nemotron-3-Diarization`, returns `{segments, speakers, elapsed}` where each
  segment is `{speaker, start, end}`. It produces no text; Whisper remains the only
  source of words. Turns may overlap, because each speaker channel is scored
  independently, and speaker numbers are arrival-order positions in one recording, not
  identities. Eight speakers is the ceiling.
- **Diarization is opt-in twice over.** `DIARIZE` is a compose build arg deciding
  whether the backend is installed into the image at all; `DIARIZE_ENABLED` is the
  runtime switch. Turning the second on without the first returns
  `503 Diarization unavailable` and logs why, rather than failing to start. With both
  off, no model is loaded and no diarization dependency is installed; the image itself
  differs only by an `HF_HOME` setting and the torch assertion below. The CPU image
  leaves it off: the model card names four NVIDIA GPU architectures and never mentions
  CPU.
- **A second pool.** `DIARIZER_POOL` sits beside `MODEL_POOL` as its own queue, with
  `init_diarizer_pool`, `acquire_diarizer` and `release_diarizer`. Both pools fill inside
  the single `flock` in `post_fork`, because both models download on first run.
  `GET /api/health` reports the diarization mode and, when it is on, the pool counters.
- **Build-time assertion on the CUDA wheel.** The GPU image installs `torch==2.10.0+cu130`
  and then runs further unconstrained dependency resolutions, any of which can replace it;
  the failure used to surface much later as cuBLAS and cuDNN errors that read like a driver
  problem. The build now fails instead, and a `DIARIZE=true` build additionally asserts that
  the installed transformers really carries the model.
- **The project is an installable package.** `pyproject.toml` gained a `[project]`
  table, entry points `stt-server` and `stt-client`, and a `whisper` extra that
  holds the model backend, so `pip install speech-to-text` no longer drags in
  torch for someone who only wants the client.
- **Release workflow.** Pushing a `1.2.3` tag builds the wheel and sdist and cuts
  a GitHub Release whose notes come from the matching `### [1.2.3]` section of
  this file.
- **Type checking.** `mypy` runs over `libs/`, `stt_server.py`, `stt_client.py`
  and `gu.py`, in CI and behind `make typecheck`.
- **Repository furniture.** Issue forms for bugs and feature requests, a pull
  request template with the project checklist, and a Dependabot configuration
  for pip and GitHub Actions. `torch` and `torchaudio` are excluded from it
  because their CUDA build is pinned per Docker image.
- **Per-request language for `/api/stt`.** An optional `language` (query string
  `?language=ru` or a multipart form field) overrides the server
  `WHISPER_LANGUAGE` default for a single request; `auto` autodetects. Invalid
  values return `400 {"error": "Invalid language"}`.
- **Static token auth.** `STT_TOKENS` holds a comma-separated list of valid
  tokens. When set, every `POST /api/stt` must carry `Authorization: Bearer
  <token>`; missing or invalid tokens return `401`. `GET /api/health` stays open
  so docker-compose healthchecks keep working. The client sends `STT_TOKEN`.
- **Configurable `STT_PORT`.** Both docker-compose files honor `STT_PORT`, so the
  published port follows the server port without editing the compose files.
- **Multilingual README.** Translations live in `docs/README_<LANG>.md` and are
  linked from the language switcher at the top of each README.

#### Fixed
- **A batch that runs out of GPU memory no longer fails every request in it.** faster-whisper
  and Parakeet now decode it in halves, down to a single request, and only a request that
  does not fit on its own gets the error. Parakeet also hands PyTorch's cached memory back to
  the driver after each batch: on a card shared with faster-whisper, whose CTranslate2 cannot
  use what PyTorch keeps cached, the first full batch of 32 after a burst of Parakeet ran out
  of memory and failed all 32 requests.
- **The speech gate no longer caps a process at about 10 requests a second.** One voice
  detector behind one lock made every request wait for every other, whatever the models
  could do, and Whisper and Parakeet loaded side by side shared that limit. Each call now
  borrows its own detector, up to one per CPU the process may run on, at about 9 MB each.
- **Parakeet spent 31 ms per phrase looking up its decoder type.** transformers infers it on
  every token for a checkpoint that does not declare it, by copying the whole vocabulary;
  it is now resolved once at load, with the same result. A 172 s recording took 2.4 s
  instead of 3.9 s.
- **More than ten requests in flight per process.** uvicorn ran Flask on 10 threads, so a
  process never held more than 10 requests whatever its pools allowed, and with all 10
  waiting for a model the health check and `/metrics` had none left. It now gets 10 plus
  one per slot of every model pool.
- **`python3 -m libs.stt` converts a file as the server converts an upload.** The CLI decoded
  the file through pydub on its own and handed Whisper the file's own rate and channels, a
  second conversion path that could drift from the server's. It now goes through
  `audio.convert_to_wav`, so a 16 kHz mono WAV is passed on untouched and anything else
  reaches the model as 16 kHz mono 16-bit, exactly as on `/api/stt`.
- **`make` works on a host without zsh.** The Makefile ran its recipes with `/bin/zsh`, so
  `make tag-rollback`, `make start` and every other target failed with "No such file or
  directory" on a stock Ubuntu server; the recipes are plain POSIX shell and now run with
  `/bin/bash`.
- **The speech gate no longer drops Parakeet's first words.** Parakeet's segments are single
  words, and on a word of a quarter of a second the voice detector's onset lag is as long as the
  word, so the 0.3 share meant for Whisper's phrases dropped the first word of 14 of 40 short
  phrases: with the gate on, its word error rate on them was 6.1% against 1.1% without it.
  A backend whose segments are words (`WORD_SEGMENTS`) now keeps a word that overlaps detected
  speech or lies within 0.3 s of it, on `/api/stt`, `/api/transcript`, `/v1`, the live stream
  and jobs alike; credit lines and words far from any speech are still dropped. Whisper's
  segments are judged exactly as before.
- **Toasts and the chosen file name reach a screen reader.** The toast stack is a polite live
  region (`role="status"`), so each toast is announced when it appears, and the read-only file
  name on the FILE source has an accessible name.
- **Background jobs, after a review.** A job whose run takes its process down - out of memory, a
  crash inside a model - is run at most three times and then fails as `Transcription failed`, instead
  of being claimed by every worker in turn and taking each one down; waiting for a busy model
  does not count as a run, while a restart in the middle of a job does: nothing hands a running
  job back on shutdown. A long recording is no longer read into memory whole and converted to
  float in one go: the decoded audio is mapped from disk and each stage converts only the window
  it works on, so an hours-long job no longer costs gigabytes of RAM. A job sent back to the queue
  because no model came free waits the poll interval before it is claimed again, instead of
  starting the same work over at once. Deleting a waiting job can no longer race a worker into
  running it, an upload cut off midway leaves no directory behind, and a failed status write no
  longer keeps a job locked until the process exits. `POST /api/jobs` answered 500 on Flask 3.0,
  where a request's size limit cannot be set; Flask 3.1 is now the minimum.
- **The catalogue, backend selection and the diarization routes.** `GET /api/models` reads every
  loaded model as `loaded` while a request or a job holds it, instead of flipping to `installed`
  whenever the only instance was in use. A typo in `STT_BACKEND` is logged once, not on every
  request, and the value is case-insensitive, so `Parakeet` no longer falls back to Whisper
  unnoticed. `/api/diarize` with no diarizer loaded answers 503 before reading the upload, as
  `/api/transcript` already did.
- **A URL source ending as the client left** is logged as the client leaving, not as an abnormal end.
- **A stopped live session in the web UI no longer hangs on a dead connection.** After STOP it
  waited for the server's last phrase with no limit, so a connection that died silently - a laptop
  that slept, a router that forgot it - left START, the source switch and the downloads locked
  until the page was reloaded. It now gives up when the server has said nothing for three minutes
  and says the connection was lost; a server still sending its last phrases is never cut off.
- **A STREAM address no longer keeps its user name and password in the browser's storage.** The
  transcript line and the hints show it without them and without its query string, and the full
  address stays only in the open page. An address that cannot be split safely - a password with a
  raw `/`, `?` or `#` - is not remembered at all, and one saved by an earlier version keeps its
  credentials until the next START.
- **405 names the allowed methods** in an `Allow` header, as RFC 9110 requires.
- **An SRT listener could still get past the URL check.** ffmpeg reads SRT options from the
  first `?` anywhere in the address, while the check read urlsplit's query, which stops at `#`, so
  `srt://0.0.0.0:9000#?mode=listener` passed and made the server listen. Options are now read the
  way ffmpeg reads them. A live segment that Whisper placed wholly past the end of the audio is
  dropped instead of coming out with its end before its start. Both found by the new tests for
  the live stream.
- **URL sources, after a review.** RTSP works: ffmpeg was given `-rw_timeout`, which the RTSP
  demuxer does not take, and aborted every RTSP source. A source that keeps ffmpeg complaining
  no longer freezes the session: its stderr is read as it comes instead of after exit. A live
  source no longer runs 7-35 s behind: `-re` paced its backlog too, and an initial burst now takes
  it at once. A malformed address or an ffmpeg that cannot start ends in an `error` and a close
  instead of a dropped or silent socket, and the string that is checked is the one ffmpeg runs.
- **A URL source can no longer reach loopback or link-local addresses.** An address that is, or
  whose name resolves to, a loopback, link-local or unspecified address - `localhost`, `127.1`,
  `[::ffff:127.0.0.1]`, the cloud metadata service at `169.254.169.254` - is refused as
  `Invalid stream URL`. Hosts on the local network stay allowed for cameras and encoders, and that
  includes the server's own LAN or container address. The check runs when the session starts;
  ffmpeg still follows redirects and playlists. The limit of four URL sources was always per
  worker process, and the docs now say so, along with the fact that the origin check cannot stop
  DNS rebinding and only `STT_TOKENS` does.
- **URL sources are fenced in.** A page on another site cannot start one (`Forbidden`), SRT
  listener and rendezvous modes and `listen` parameters are refused, at most four run at once,
  and the log no longer records credentials or query strings.
- **Live capture in the web UI, after the same review.** Switching source no longer loses a
  running upload, a file dropped on the live tabs no longer replaces the page, a quick
  START-STOP-START no longer leaves the microphone on, the remembered device is the one
  recorded, a device below 16 kHz is resampled instead of sent too fast, and a stopped session
  says it is finishing rather than "No speech recognised".
- **An upload in the web UI survives a look at another screen.** Opening MODELS while a file was
  being transcribed and coming back showed no upload at all and left TRANSCRIBE on, so a second
  press sent the same file again - twice the GPU work, or a 503 from a one-instance pool. FILE
  now shows the upload still running, with its seconds counted from the start, and keeps
  TRANSCRIBE off until it answers; if it fails meanwhile, the error is on FILE's error bar on the
  way back instead of the upload just vanishing. An answer from an earlier upload no longer
  replaces the result of a later one.
- **Gunicorn starts again.** Since the module split, `gu.py` bound the settings module to the
  name `config`, which is also a gunicorn setting; gunicorn read it as one and refused to start
  with `Invalid value for config`. The default `python3 stt_server.py` run was not affected.
  Gunicorn 26's control socket is turned off in the same file: it defaults to a path under
  `$HOME`, which the unprivileged server user cannot write, and nothing here uses it.
- **A bearer token with non-ASCII characters is a 401, not a 500.** `hmac.compare_digest`
  raised `TypeError` on such a string, so such a header failed `/api/stt`
  with a 500 and, now that health reads the token for its detailed body, made the open
  `GET /api/health` fail too. Tokens are compared as UTF-8 bytes; health answers 200 with
  the non-detailed body. A `token` in the `/api/stream` start message holding a lone
  surrogate (`"\ud800"`), which UTF-8 cannot encode, is `Unauthorized` too, instead of an
  internal close with a traceback.
- **A known language outside the model's slice is a 400, not a 500.** `?language=yue` on a
  99-language checkpoint passed the check and raised inside Whisper; it is now
  `400 Unsupported language` before any audio is decoded, `POST /api/jobs` refuses it the same
  way before a `text` or `speakers` job is created, and on `/api/stream` whose start message
  names the model it is an `Unsupported language` error before the session starts; a start
  message without `model` is checked exactly as before. Only a checkpoint whose list is
  certain refuses it: a file path whose name matches no known checkpoint (a fine-tune at
  `/models/my-large-v3-finetune.pt`) still has any known code passed on when the request
  names no model, because its list is only guessed from the name. Both that case and an
  English-only model handed another code are logged once per model and code, not on every
  request.
- **The container stops cleanly.** `entrypoint.sh` ran the server under `/bin/sh -c` without
  `exec`, so the shell stayed PID 1, never forwarded SIGTERM, and every stop and redeploy
  waited out Docker's 10 s grace period and then SIGKILLed the server with requests in flight
  (seen on the deployment host as exit 137 on every restart).
- **A live phrase under Parakeet arrives as one segment, not one per word.** Parakeet returns
  words, and `/api/stream` sent each as a `segment` of its own, so a five-word phrase showed as
  five lines in the web UI and in `stt_client.py --stream`. The words of an utterance are now
  joined the way `/api/transcript` joins them: a new phrase where the speaker changes or another
  speaker spoke in between, and `overlap` set when any of its words had it. Whisper's live
  segments are unchanged.
- **No empty segments in a speaker transcript.** A whitespace-only token became a segment of
  its own, `{"speaker": null, "text": ""}`.
- **The README no longer promises a 400 for an unknown language under Parakeet.** That holds
  only for a backend with `accepts_language: true`; Parakeet accepts and ignores the value,
  and the README and its translations now also say that it can drop speech it is unsure of
  without signalling it.
- **A speaker-attributed transcript no longer merges across another speaker's turn.**
  Found on the deployment host: when the transcriber produced no words for one voice, the
  other voice's two phrases merged into one run that claimed a single person spoke straight
  through the other's turn. A run now continues only if nobody else held a turn in the gap.
- **A live phrase cut at a speaker change belongs to the speaker who starts it.** The phrase that
  follows a cut begins where the new speaker does, yet the previous speaker's last 10 ms frame
  could still fall inside it: the phrase's start was rounded down to a whole frame, or that voice
  trailed past the cut. Its turn then began first, or tied and won on the lower speaker number, and
  the phrase was taken for the previous speaker's: the new speaker's turn was read as part of its
  opening and the next change back as no change at all, so in a quick dialog the phrase ran on
  until a pause. The phrase's speaker is now whoever talks most in its first half second.
- **Parakeet's timestamps are joined word by word.** They were grouped into phrases on a
  0.6 s silence, and speakers hand over faster than that, so a phrase could swallow the
  handover and be attributed whole to whoever spoke longer.
- **Docker builds survive a slow network.** A GPU build on aarch64 failed partway through
  the 2.5 GB of CUDA wheels on uv's default 30 s read timeout; both images now allow 300 s.
  PyTorch also moved into a layer of its own ahead of `requirements.txt`, so editing the
  requirements no longer discards the cached wheels and sends the build back for all of them.
- **The README named the wrong default model.** It said `turbo`; without `WHISPER_MODEL`
  set, the server loads `small.en`, and only `.env.example` selects `turbo`. The README and
  its translations now say so, and the Models section lists the real language counts
  (99, or 100 for the large-v3 lineage) instead of "multilingual".
- **`language` is checked against what the model knows, not against a regex.** The old
  shape check was wrong in both directions: `?language=zz` has the shape of a code, so it
  passed, reached Whisper, raised there and surfaced as a `500`; `?language=russian` was
  refused with `400` although Whisper accepts that spelling. Both now behave: an unknown
  language is a `400` before any audio is decoded, and a name resolves to its code.
- **First-run model download into bind-mounted `./models`.** The container
  runs as the unprivileged `stt` user while the host-owned bind mounts stayed
  root-owned, so `whisper.load_model` died with `PermissionError` (same trap
  for `./logs` and `./recs`). A root entrypoint now fixes ownership of the
  mounted dirs and drops privileges via `setpriv` before starting the server.
- **`overlap` means two voices at once.** It was set whenever another speaker's turn
  touched a segment, so a phrase spanning an ordinary handover was marked as contested and
  nearly every segment carried the flag; it is now set only when two different speakers talk
  at the same moment inside the segment.
- **Zero-length words are kept and attributed.** Parakeet emits them; the speech gate dropped
  them and the join left them without a speaker. One is now kept when it falls inside speech
  and goes to the speaker whose turn contains it.
- **One detector failure no longer switches the speech gate off.** A failure of the voice
  detector on one recording disabled the gate until a restart; now only a detector that cannot
  be loaded does, and any other failure costs just that request its filtering.
- **A live phrase cut short counts only its voice.** At a cut on a speaker change or on the
  length limit, quiet frames were counted as voice on both sides of the cut, so a near-silent
  fragment passed the minimum and was transcribed into a hallucination. Each side is now
  judged on its own voiced frames.
- **A long diarized live session stays the same size.** A live or URL session kept every
  speaker decision since it started; what no phrase can still ask about is now dropped.

#### Changed
- **A host can give the server one card, publish it on loopback and do without
  `/etc/timezone`.** `docker-compose.yml` reads `STT_GPU_DEVICE` (a CDI name such as
  `nvidia.com/gpu=<index or UUID>`, default every card), `STT_PUBLISH_PORT` (e.g.
  `127.0.0.1:5051`, default every interface) and `STT_TIMEZONE_FILE` (default `/etc/timezone`)
  from `.env`; unset, the compose file renders exactly as before. Needed on a shared GPU host
  whose other cards and network belong to other services.
- **The image no longer doubles in size at the end of the build.** `chown -R stt:stt /opt`
  rewrote the whole venv into a layer of its own (6.7 GB more); only the directories the
  server writes are chowned now.
- **One compose file per image, and every host difference in `.env`.** The separate
  `docker-compose-p40.yml`, which ran the Pascal build as `stt_server_p40` from an image of
  that name and without the web UI, is gone: a Pascal host uses `docker-compose.yml` with the
  CUDA build args and `WHISPER_FP16=false` in its `.env`, and its containers are `stt_server`
  and `stt_www` like everywhere else. A host that ran the old file stops it with
  `docker compose -f docker-compose-p40.yml down` before pulling, then runs
  `docker compose up -d --build`. The compose `environment:` blocks override `.env`, so the
  values a host may want to change are no longer pinned there and come from `.env` with the
  same defaults: `TZ` (`America/New_York`, both services), `STT_DEBUG` (`false`),
  `CORS_ORIGINS` (`*`), `GUNICORN_WORKERS` (`4`), `OMP_NUM_THREADS` and `MKL_NUM_THREADS`
  (`1`), and in the GPU file `DIARIZE_POOL_SIZE` (`1`). What the image or a bind mount fixes
  stays pinned, each with its reason in a comment: `STT_HOST`, the model cache roots,
  `JOBS_DIR`, `COMPUTE_TYPE`, the `NVIDIA_*` hints and, in the CPU file, `DIARIZE_ENABLED`.
  The container's command line and its healthcheck start period are `.env` settings too,
  `STT_COMMAND` (`python3 stt_server.py`) and `STT_HEALTH_START_PERIOD` (`60s`), so running
  gunicorn or waiting longer for several models no longer means editing the compose file.
- **The default API port is 5051 (was 5099).** It is the default of `STT_PORT` and of the
  client's `STT_URL` (`http://localhost:5051`), and of the port the compose files publish,
  check and pass to `stt_www`. A deployment that relied on the old default sets
  `STT_PORT=5099` in `.env`, and a client that relied on it sets `STT_URL`.
- **The web UI has one port, https by default.** `stt_www` listens on `STT_WWW_PORT`
  (default 5053, was 8080 for http and 8443 for https) and `STT_WWW_SCHEME` says what it
  speaks: `https`, the default, or `http`; any other value stops the container rather than
  serve the UI in the clear by mistake. On https a plain `http://` request to the port is
  redirected to https, and the self-signed certificate is minted as before; on http none is
  made, and the DEVICE tab says that audio devices need https. `STT_WWW_TLS_PORT` and
  `/ui-config.json` are gone. The docker healthcheck asks a listener of its own on the
  container's loopback, so it works in both modes. A deployment that kept http on its own
  port sets `STT_WWW_SCHEME=http`, or moves its users to the https address.
- **`/tmp` in the server container is a tmpfs.** Both compose files mount one for
  `stt_server`, so an upload that ffmpeg has to decode, which it copies into a temporary
  file under `/tmp` for the length of the decode, stays in memory and never reaches the disk.
  A multipart job upload over 500 KB is spooled under `JOBS_DIR` instead of `/tmp`, so a
  long recording is not held in memory while it arrives.
- **A live phrase is cut at a speaker change as soon as the diarizer can see it.** With
  `diarize` on, the open phrase used to be checked for a handover only after the worker had
  had nothing to transcribe for a second, so in a dense dialog, where people answer each other
  in less than the 0.6 s pause that ends a phrase, each phrase arrived about 2 s after it ended
  in the audio (3 s at worst). The check now runs every time another diarizer step of audio
  (about 0.72 s) has arrived inside an open phrase, still borrowing the diarizer once per step
  and releasing it at once. What counts as a handover is unchanged, and so is a session
  without `diarize`.
- **`stt_pool_pool_size` is now `stt_pool_size`.** The unlabelled pool gauges in `/metrics`
  were named `stt_pool_` plus the pool status key, which doubled the word: the default model's
  size is now `stt_pool_size` and the diarizer's `stt_pool_diarize_size` (was
  `stt_pool_diarize_pool_size`). `stt_pool_available` and `stt_pool_diarize_available` keep
  their names. Dashboards and alerts that read the old names need updating.
- **The compose files take `STT_POOL_SIZE` from `.env`.** Both pinned `STT_POOL_SIZE: "1"`
  in `environment:`, which overrides `env_file:`, so the value in `.env` was silently
  ignored; it is now `"${STT_POOL_SIZE:-1}"`. A host whose `.env` sets it gets that many
  instances per model on the next recreate, so check the value first: `.env.example` said
  8 and now says 1.
- **`libs.model_pool` keeps one pool per model.** The module attribute `MODEL_POOL` is
  replaced by `MODEL_POOLS`, a dict of queues keyed by model id, and `init_model_pool()`
  no longer takes a `size` argument: each model's size comes from its `STT_MODELS` entry
  or `STT_POOL_SIZE`. `model_ready()` and the integer `MODELS_LOADED` give way to
  `is_model_loaded(model_id)` and a per-id `MODELS_LOADED`, `WAITING` is kept per pool, and
  `acquire_model` / `release_model` require `model_id`, so an instance can never land in the
  default pool by omission. `stream.transcribe_piece`, `stream.transcribe_utterance`,
  `stream.attribute_live_segments`, `longform.transcribe_long` and `longform.run` take the
  spec of the model they serve, and `jobs.create_job` the id of a job's model.
  `catalog.describe_transcriber` is replaced by `describe_configured_model` (one
  loaded model) and `describe_unconfigured_backend` (a transcriber with nothing loaded), and
  `backends.transcriber()` is gone: every caller resolves
  `backends.transcriber_for_backend(spec["backend"])` for the model it serves. Code
  importing `libs` directly needs these new names.
- **A request that names its model has its `language` checked against that model's own
  list.** An English-only Whisper given `ru`, or Parakeet given a code outside its 25, is
  `400 Unsupported language`. A request without `model` keeps the old leniency: an
  English-only default still quietly transcribes English, and Parakeet still accepts and
  ignores any value.
- **The transcriber modules take the model to work on.** `get_model` and `describe_backend`
  accept `model_name`, and both modules gained `get_stt_result`, which returns the text, the
  language and the segments of one decode, `list_aliases`, `list_known_models` and
  (Parakeet) `resolve_languages`; `get_stt_bio` and `get_stt_segments` are now thin
  wrappers. Parakeet's catalogue row lists its short name as an alias.
- **Background jobs run on the model they were accepted for.** A `text` or `speakers` job
  resolves `model` and checks its `language` against that model when it is submitted, keeps
  the model's id in its record, and runs on that model when it is claimed, or fails as
  `Model not loaded` if a restart unloaded it in between, rather than run on a model its
  language was never checked against; the record and the result name the model. A `turns`
  job, like `/api/diarize`, reads no `model`, and its `language` is only checked for being
  one. Between pieces a job steps aside only for callers of its model's pool: a request for
  another model waits on another queue.
- **transformers comes from PyPI, not from a git commit.** 5.18.0 is the first release that
  recognises the diarization model, so the `diarize` extra and `requirements-diarize.txt` ask
  for `transformers>=5.18.0`, the same floor as Parakeet, and the two install together. The GPU
  image no longer installs git to build it, the `diarize` extra no longer carries a direct
  reference that PyPI would refuse, and the images hold transformers to 5.18.0 through
  `constraints.txt` like every other package.
- **The voice detector takes its lock per 30 s window**, so a long file's detection no longer
  holds every short request's speech gate for its whole length.
- **Builds are reproducible.** Every install step runs with `-c constraints.txt`, the versions
  of the last verified image (`make constraints` refreshes it), and the uv image is pinned; a
  moving `uv:latest` had thrown away the layer cache and cost a 20-minute rebuild. The GPU image
  now also refuses a torch without kernels for NVIDIA GB10.
- **The server can run as the host user.** `STT_UID` / `STT_GID` make `models/`, `logs/` and
  `recs/` belong to the user who owns the checkout, instead of uid 1001.
- **An upload that is not audio is logged as one WARNING line**, not an ERROR with a traceback:
  it is the client's mistake and is answered with 400.
- **The CPU image is on Python 3.12**, like the GPU image and the project's target.
- **A model backend that fails to load no longer stops the server.** The failure is
  logged and its pool left empty, so `/api/diarize` answers 503 while `/api/stt` keeps
  serving. Previously the exception surfaced inside the Gunicorn `post_fork` hook and
  every worker boot-looped.
- **Pool sizes are read when a pool is initialised**, not bound as default arguments at
  import time, so changing `MODEL_POOL_SIZE` or `DIARIZE_POOL_SIZE` is actually obeyed.
- **The upload-to-WAV step is shared** by both endpoints instead of duplicated.
- **CI mirrors the sibling text-to-speech project.** Actions are pinned by commit
  SHA, dependencies install through `pip install -e ".[dev]"`, and the lint job
  runs `mypy` after `pre-commit`.
- **Formatting widened to 128 columns**, and black and ruff moved to current
  releases. Throwaway names use an `unused_` prefix, which ruff is configured to
  accept, because the project style forbids a leading underscore.
- **`stt_server.py` split into focused modules.** The entry point now holds only
  the app wiring, the two routes and `main()`. Configuration, logging setup,
  error handling, auth, audio conversion and the model pool moved to
  `libs/config.py`, `libs/logs.py`, `libs/errors.py`, `libs/auth.py`,
  `libs/audio.py` and `libs/model_pool.py`. The WSGI target
  (`stt_server:app`) and the HTTP contract are unchanged.
- **Environment read in one place.** `libs/config.py` is the only module that
  calls `os.getenv` and `load_dotenv`; everything else imports the constants
  from it. This removes the import-ordering workaround that forced
  `import libs.stt` to sit below `load_dotenv()` in the entry point.
- **`libs/stt.py` is no longer treated as vendored.** It follows the same rules
  as the rest of the code and is covered by `black` and `ruff`, which are now
  applied to the whole repository.
- **Whisper wrapper cleanups.** The library no longer calls
  `logging.basicConfig`, so `LOG_LEVEL` set by the server finally takes effect.
  The shared mutable default `bio=io.BytesIO()` is gone, device resolution is
  no longer duplicated, waveform decoding and language normalization are
  separate named functions, and the unused `convert_to_wav()` helper was
  removed. The CLI entry point is now `python3 -m libs.stt <file>`, logs its
  usage line and reports failures with a traceback instead of exiting silently.
- **Gunicorn hooks log again.** `gu.py` configures logging on load; previously
  its `logger.info` calls were dropped because nothing had configured the root
  logger in the master process.
- **Docker images are self-contained.** Both Dockerfiles now copy `gu.py` and
  the real `libs/` package instead of creating an empty `libs/__init__.py`, so
  an image works without the compose bind mounts.
- **Uniform error responses.** Every error carries a generic `error` category and
  a `request_id` that correlates the response with the full exception in the
  server log.
- **Simplified request log.** Request lines log elapsed seconds with a plain
  separator instead of milliseconds and a duplicated status code.
