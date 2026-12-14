## speech-to-text: Whisper, faster-whisper, Parakeet을 위한 직접 호스팅 음성 인식 서버

[![CI](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml/badge.svg)](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/wachawo/speech-to-text/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)

[English](https://github.com/wachawo/speech-to-text/blob/main/README.md) | [Español](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ES.md) | [Português](https://github.com/wachawo/speech-to-text/blob/main/docs/README_PT.md) | [Français](https://github.com/wachawo/speech-to-text/blob/main/docs/README_FR.md) | [Deutsch](https://github.com/wachawo/speech-to-text/blob/main/docs/README_DE.md) | [Italiano](https://github.com/wachawo/speech-to-text/blob/main/docs/README_IT.md) | [Русский](https://github.com/wachawo/speech-to-text/blob/main/docs/README_RU.md) | [中文](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ZH.md) | [日本語](https://github.com/wachawo/speech-to-text/blob/main/docs/README_JA.md) | [हिन्दी](https://github.com/wachawo/speech-to-text/blob/main/docs/README_HI.md) | **[한국어](https://github.com/wachawo/speech-to-text/blob/main/docs/README_KR.md)**

`speech-to-text`는 [openai-whisper](https://github.com/openai/whisper), [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 또는 [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)을 사용해 오디오를 텍스트로 변환하며, 직접 운영하는 작은 HTTP 서비스로 감싸져 있습니다. 오디오 파일을 보내면 전사 결과를 돌려받습니다. 외부 API도, 분당 과금도 없으며, 오디오는 절대 사용자의 기기를 벗어나지 않습니다.

이 프로젝트는 로컬 사용, 일괄 전사, 그리고 네트워크에서 자체 STT 서버를 운영하는 데 적합합니다.

* **바로 사용할 수 있는 HTTP 서버.** uvicorn으로 구동되는 Flask가 시작 시 모델을 로드하고, Docker에서는 로컬 네트워크의 다른 기기에서 오는 요청에 응답합니다.
* **세 가지 백엔드, 여러 모델 동시 사용.** openai-whisper, faster-whisper(CTranslate2), NVIDIA Parakeet. 여러 모델을 나란히 로드하고 요청마다 그중 하나를 고르게 할 수 있습니다.
* **동시성에 안전함.** 모든 모델은 각자의 풀에 미리 로드되므로, 모델을 다시 로드하지 않고도 여러 요청을 병렬로 전사합니다. faster-whisper와 Parakeet은 동시에 들어온 요청을 하나의 배치로 묶어 함께 디코딩합니다.
* **OpenAI 호환 API.** `POST /v1/audio/transcriptions`는 이 서버를 가리키는 모든 OpenAI SDK와 함께 동작합니다.
* **CPU 또는 GPU, 동일한 코드.** 백엔드는 환경 변수와 빌드하는 Docker 이미지에 따라 선택됩니다. CUDA 카드는 추론 속도를 높여 주지만, 모든 기능은 CPU에서도 동작합니다.
* **CLI 클라이언트 포함.** `stt_client.py`는 로컬 파일을 서버로 전송하고 결과를 출력합니다.
* **실시간 전사.** WebSocket으로 오디오를 스트리밍하면 말하는 대로 구절마다 결과를 돌려받으며, 화자 분리가 켜져 있으면 각 구절에 화자도 함께 지정됩니다.
* **웹 UI 포함.** 브라우저에서 파일을 업로드하고 텍스트나 누가 무엇을 말했는지를 읽을 수 있습니다. 서버 옆에서 동작하는 전용 nginx 컨테이너가 이를 제공합니다.

### 모델

서버는 세 종류의 모델을 갖추고 있습니다. 실행 중인 인스턴스가 실제로 어떤 모델을 가지고 있는지와 각 모델의 정확한 언어 목록은 `GET /api/models`(또는 `python3 stt_client.py --list`)가 알려 주며, 이 절은 개요입니다.

**전사** - `STT_BACKEND`로 고른 모델 하나, 또는 `STT_MODELS`에 나열해 나란히 쓰는 여러 모델입니다([여러 모델](#여러-모델) 참고).

Whisper(`STT_BACKEND=whisper`, 기본값)는 여러 크기의 모델을 제공합니다. 큰 모델은 더 정확하지만 느리고, 작은 모델은 빠르고 가볍습니다.

| 모델       | 매개변수    | VRAM    | 언어            | 적합한 용도                                   |
| ---------- | ---------- | ------- | --------------- | --------------------------------------------- |
| `tiny`     | 39M        | ~1 GB   | 99              | 성능이 낮은 하드웨어에서의 빠른 초안 작성     |
| `base`     | 74M        | ~1 GB   | 99              | 가벼운 범용 기본값                            |
| `small`    | 244M       | ~2 GB   | 99              | 정확도와 속도의 좋은 균형                     |
| `medium`   | 769M       | ~5 GB   | 99              | 메모리 여유가 있을 때의 더 높은 정확도        |
| `turbo`    | 809M       | ~6 GB   | 100             | `large`에 가까운 정확도, 훨씬 빠름            |
| `large`    | 1550M      | ~10 GB  | 100             | 최고 품질, GPU 필요                           |

large-v3 계열(`large`, `turbo`)은 100개 언어를, 나머지는 99개 언어를 압니다. 영어 전용 변형(`tiny.en`, `base.en`, `small.en`, `medium.en`)은 한 언어만 알며 영어 오디오에서 조금 더 정확합니다. `turbo`는 디스크에 `large-v3-turbo.pt`로 저장됩니다. `WHISPER_MODEL`을 설정하지 않으면 서버는 `small.en`을 로드합니다. `.env.example`은 GPU에서 가장 무난한 선택인 `turbo`를 설정합니다.

faster-whisper(`STT_BACKEND=faster-whisper`)는 같은 Whisper 체크포인트를 CTranslate2에서 실행하며, 동시에 들어온 요청을 하나의 배치로 묶어 함께 디코딩합니다. `FASTER_WHISPER=true`로 빌드한 이미지가 필요합니다. x86_64에서는 CUDA 12 빌드로, 그 밖의 환경에서는 `CTRANSLATE2=source`로 빌드합니다.

Parakeet(`STT_BACKEND=parakeet`)은 `nvidia/parakeet-tdt-0.6b-v3`입니다. 매개변수 600M, 가중치 약 2.4 GB이며 유럽 언어 25개를 지원합니다. 언어를 스스로 감지하므로 `language` 인수를 받지 않으며, `GET /api/models`는 이를 `accepts_language: false`로 보고합니다. `PARAKEET=true`로 빌드한 이미지가 필요합니다.

#### 여러 모델

`STT_MODELS`는 시작할 때 여러 전사 모델을 각자의 풀과 함께 로드하고, 각 요청이 `model`로 그중 하나를 고르게 합니다. 항목은 쉼표로 구분된 `backend:model[@pool]` 형식입니다.

```bash
STT_MODELS=whisper:turbo@2,whisper:small.en@1,parakeet:nvidia/parakeet-tdt-0.6b-v3@1
STT_DEFAULT_MODEL=turbo    # the model a request without `model` gets; empty means the first entry
```

선택은 시작할 때 로드된 모델 안에서만 이루어집니다. 요청이 다운로드나 로드를 일으키는 일은 없고, 로드되지 않은 모델은 `400`으로 거부됩니다. 목록의 각 모델은 서버가 실행되는 동안 메모리를 차지하며, 대략 `workers x (pool x model size)`를 목록 전체에 대해 더한 값에 화자 분리기를 더한 만큼입니다. GPU에서 `turbo@2,small@1,parakeet@1`은 프로세스당 약 12 + 2 + 3 = 17 GB입니다. gunicorn에서는 각 sync 워커가 한 번에 요청 하나만 처리하므로 모든 항목에 `@1`을 주고 `GUNICORN_WORKERS`로 확장하십시오. `@pool`이 없는 항목은 `STT_POOL_SIZE`를 받는데 Docker 밖에서는 8이므로 `@N`을 명시하십시오. 큰 모델 여러 개를 로드하면 하나보다 오래 걸리므로, 시작하는 동안 컨테이너가 unhealthy로 표시되면 `.env`의 `STT_HEALTH_START_PERIOD`(healthcheck의 `start_period`, 기본값 `60s`)를 늘리십시오.

`STT_MODELS`가 비어 있으면 `STT_BACKEND`, `WHISPER_MODEL`, `PARAKEET_MODEL`이 예전처럼 단일 모델을 고르고, 서버는 예전과 정확히 같은 것을 로드합니다. 응답에는 필드만 추가됩니다. 값이 설정되면 이 변수들은 무엇을 로드할지 더 이상 결정하지 않습니다. Docker에서는 `STT_MODELS`와 `STT_DEFAULT_MODEL`을 compose의 `environment:` 블록이 아니라 `.env`에 넣으십시오. `environment:` 블록은 `.env`를 덮어씁니다. Parakeet 항목에는 여전히 `PARAKEET=true`로 빌드한 이미지가 필요하며, 알 수 없는 백엔드, 두 번 나열된 같은 가중치(`turbo`와 `large-v3-turbo`), 목록에 없는 `STT_DEFAULT_MODEL`이 있으면 서버는 시작을 거부합니다. 파일 경로로 지정한 모델은 `.pt`를 뺀 파일 이름으로 제공되므로 경로가 클라이언트에 전달되지 않습니다. `STT_DEFAULT_MODEL`은 이런 항목을 그 이름으로도, `STT_MODELS`에 적힌 경로 그대로도 지정할 수 있으며, 그 언어는 파일 이름이 가리키는 체크포인트의 언어입니다. `/models/large-v3.pt`는 `large-v3`가 아는 언어를 압니다. 같은 이름으로 제공될 두 항목(`/a/model.pt`와 `/b/model.pt`)이나 백엔드 이름으로 제공될 항목(`/models/parakeet.pt`)이 있으면 서버는 시작할 때 멈춥니다.

**화자 분리** - `nvidia/Nemotron-3-Diarization`, 매개변수 100M, 가중치 약 400 MB입니다. 최대 여덟 명의 화자에 대해 누가 언제 말했는지를 답하며, 어떤 언어로도 텍스트를 만들지 않습니다. `DIARIZE=true`로 빌드한 이미지와 실행 시 `DIARIZE_ENABLED=true`가 필요하며, NVIDIA GPU 전용으로만 문서화되어 있습니다.

이 중 어느 것도 겹쳐 말하는 음성을 인식하지 못합니다. 두 사람이 동시에 말하는 곳에서 전사문은 목소리를 분리하는 대신 그 구간을 표시합니다. 이를 위한 NVIDIA의 모델은 NeMo 체크포인트로만 배포되며, 이 프로젝트의 CUDA 빌드 PyTorch와 함께 설치할 수 없습니다.

### 빠른 시작 (Docker)

서버를 실행하는 가장 쉬운 방법은 Docker를 사용하는 것입니다. 모델 파일은 호스트의 `./models`에 캐시되므로 컨테이너를 다시 빌드해도 유지됩니다.

```bash
git clone https://github.com/wachawo/speech-to-text.git
cd speech-to-text

docker compose up --build                              # GPU (CUDA 13.0)
docker compose -f docker-compose-cpu.yml up --build    # CPU only
```

Tesla P40 같은 Pascal 카드도 같은 compose 파일과 같은 `stt_server` 컨테이너로 실행됩니다. CUDA 13에는 이 카드용 커널이 더 이상 없으므로, `.env.example`의 Pascal 블록을 `.env`에 넣어 CUDA 12.6 빌드와 fp32 Whisper를 선택합니다. 자세한 내용은 [docs/DEPLOY.md](DEPLOY.md)를 참고하세요.

GPU 빌드는 호스트에 `nvidia-container-toolkit`가 필요하고, compose 파일이 CDI로 GPU를 요청하므로 호스트에 CDI 사양도 있어야 합니다. 한 번 생성하고, 드라이버를 업데이트할 때마다 다시 생성하십시오.

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```

GPU 이미지는 멀티 아키텍처 CUDA 베이스 위에 빌드되며, x86_64와 NVIDIA GB10(DGX Spark)을 포함한 aarch64에서 실행됩니다.

화자 분리와 Parakeet은 선택 사항이며, 요청할 때만 이미지에 포함됩니다. 빌드 스위치와 실행 스위치를 `.env`에 설정하십시오.

```bash
DIARIZE=true            # build: install the diarization backend
DIARIZE_ENABLED=true    # run: serve /api/diarize and /api/transcript
PARAKEET=true           # build: install the Parakeet backend
STT_BACKEND=parakeet    # run: transcribe with Parakeet instead of Whisper
FASTER_WHISPER=true     # build: install the faster-whisper backend (x86_64 CUDA 12, or CTRANSLATE2=source)
```

그런 다음 `docker compose up -d --build`로 다시 빌드합니다. 서버에서의 운영(업데이트, 롤백, 인증서, 의존성)은 [docs/DEPLOY.md](DEPLOY.md)에서 다룹니다. 두 실패 방식은 의도적으로 다릅니다. 화자 분리 없이 빌드한 이미지에서 화자 분리를 켜면 화자 분리 경로는 `503`을 반환하고 전사는 계속됩니다. Parakeet 없이 빌드한 이미지에서 `STT_BACKEND=parakeet`을 선택하면 서버는 시작할 때 멈추고 누락된 의존성을 로그에 남깁니다. 전사할 수 없는 전사 서비스가 스스로를 정상이라고 보고해서는 안 되며, 조용히 Whisper로 대체하면 설정한 것과 다른 모델을 제공하게 되기 때문입니다. 첫 실행 시 각 모델을 `./models`로 내려받습니다. Whisper를 받고, 활성화한 경우 Parakeet 약 2.4 GB와 화자 분리기 400 MB도 받습니다.

### 웹 UI

`docker compose up`은 `stt_www`도 함께 시작합니다. 이는 브라우저 UI를 제공하고 `/api/`를 서버로 넘겨 주는 nginx 컨테이너이므로, UI와 API가 하나의 주소를 공유합니다. 포트는 `STT_WWW_PORT`(기본값 `5053`) 하나이며, `STT_WWW_SCHEME=http`로 지정하지 않으면 https로 동작합니다.

`https://<host>:5053`을 엽니다. **TRANSCRIBE**에는 세 가지 소스가 있습니다. **FILE**은 오디오 파일을 업로드합니다. **DEVICE**는 오디오 입력에서 실시간으로 전사합니다. 입력으로는 마이크나 헤드셋, 스피커나 헤드폰으로 재생되는 모든 소리를 담는 Linux의 `Monitor of ...` 소스, 또는 Chromium 계열 브라우저에서는 브라우저 탭에서 재생되는 소리(운영 체제가 허용하면 시스템 전체)를 위한 `Tab or screen audio`를 쓸 수 있습니다. **STREAM**은 스트림이나 원격 파일의 주소(인터넷 라디오, HLS, RTMP, RTSP, SRT)를 받아 서버가 직접 읽습니다. 어느 경우든 결과는 폼 아래에 일반 텍스트로 나타나며, 화자 분리가 켜져 있으면 구절마다 화자와 시간이 붙은 블록으로 나타납니다. 화자마다 고유한 색이 붙고, 두 사람이 동시에 말한 구절은 따로 표시됩니다. 실시간 구절은 화자가 말을 멈춘 뒤 약 1초 후에 나타납니다. 결과는 복사하거나 TXT 또는 JSON으로 내려받을 수 있으며, 다른 화면을 보는 동안에도 각 소스는 마지막 결과를 유지합니다. FILE에는 **Turns** 모드도 있는데, 이는 `POST /api/diarize`만 단독으로 쓰는 것으로, 누가 언제 말했는지를 화자마다 레인이 하나씩 있는 타임라인으로 그리고 두 사람이 동시에 말하는 구간을 표시합니다. 여러 모델을 로드한 경우(`STT_MODELS`), 모드와 언어 옆의 모델 선택으로 FILE, DEVICE, STREAM 세 소스 모두에서 사용할 모델을 고릅니다. 목록은 `GET /api/models`에서 가져오며, 언어 목록은 선택한 모델을 따릅니다. Turns는 아무것도 전사하지 않으므로 모델을 보내지 않습니다. **MODELS**는 `GET /api/models`가 알려 주는 내용을 보여 줍니다. `STT_TOKENS`가 설정되어 있으면 UI는 토큰을 한 번만 묻고 브라우저에 보관합니다.

브라우저는 안전한 페이지에만 오디오 장치를 넘겨주므로, 네트워크를 통해서는 DEVICE에 https가 필요합니다. http에서는 `http://localhost`에서만 동작합니다. https에서는 해당 포트로 들어온 일반 `http://` 요청이 https로 리디렉션되며, 컨테이너는 처음 시작할 때 `./data/certs`에 자체 서명 인증서를 만듭니다. 이를 교체하려면 실제 `stt.crt`와 `stt.key`를 그곳에 두십시오. UI에는 빌드 단계도 CDN도 없습니다. Vue 2와 그 라이브러리는 `www/vendor`에 함께 들어 있으므로, 인터넷에 연결되지 않은 기기에서도 동작합니다.

### HTTP API

서버가 올라오면 상태를 확인하고 전사할 오디오 파일을 보냅니다.

```bash
curl localhost:5051/api/health

curl -X POST localhost:5051/api/stt \
  -F file=@speech.mp3

curl -X POST 'localhost:5051/api/stt?language=ru' \
  -H 'Content-Type: audio/wav' \
  --data-binary @speech.wav
```

`GET /api/health`는 풀 상태를 반환합니다. 최상위 `pool_size`와 `available`은 기본 모델, 즉 `model`이 없는 요청이 기다리는 모델을 나타내며, `available`이 0으로 떨어지면 그 인스턴스가 모두 처리 중이라는 뜻입니다. `models`는 로드된 각 모델을 id별로 보고합니다.

```json
{ "status": "ok", "pool_size": 2, "available": 1, "diarize": false, "default_model": "turbo",
  "models": { "turbo": { "backend": "whisper", "pool_size": 2, "available": 1 },
              "nvidia/parakeet-tdt-0.6b-v3": { "backend": "parakeet", "pool_size": 1, "available": 1 } } }
```

`STT_TOKENS`가 설정되어 있으면 `default_model`과 `models`는 유효한 토큰이 있는 요청의 응답에만 포함됩니다. `GET /api/models`처럼 서버 구성을 드러내기 때문입니다. 토큰이 없는 헬스체크도 계속 `status`, `pool_size`, `available`, `diarize`를 받습니다.

`GET /api/health?deep=1`은 여기에 더해 로드된 모든 모델에 하나씩 차례로 1초 분량의 무음을 통과시키고, 각 모델을 `ok`, `busy`(5초 안에 비는 인스턴스가 없음), `failed` 중 하나로 보고합니다. 전사 모델은 각각 id별로 `deep.models`에, `deep.transcriber`는 그중 가장 나쁜 결과로 보고되며, 화자 분리가 켜져 있으면 `deep.diarizer`도 보고됩니다. 하나라도 실패하면 `503`을 반환합니다. GPU 작업이 들기 때문에 `STT_TOKENS`가 설정되어 있는 동안에는 토큰이 필요하며, 일반 검사는 컨테이너 헬스체크를 위해 열린 채로 둡니다.

`GET /metrics`는 Prometheus 메트릭을 제공합니다. 경로와 상태별 요청, 그 소요 시간, 범주별 오류 응답, 풀 크기와 빈 인스턴스 수, 실행 중이거나 시작된 실시간 세션, 음성 검출기가 버린 구간, 뒤처진 세션이 흘려 버린 실시간 오디오가 포함됩니다. 레이블이 없는 `stt_pool_*` 게이지는 기본 모델과 화자 분리기를 나타내고, `stt_model_pool_size`와 `stt_model_pool_available`은 로드된 각 모델을 `model`과 `backend` 레이블과 함께 보여 줍니다. 전사 모델마다 히스토그램 두 개와 카운터 하나도 있습니다. `stt_model_inference_seconds`(`model`, `backend` 레이블)는 각 모델 호출이 오디오를 전사하는 데 걸린 시간, `stt_model_wait_seconds`(`model` 레이블)는 각 대여가 빈 인스턴스를 기다린 시간이며, `stt_model_wait_timeouts_total`(`model` 레이블)은 대기 시간이 다 된 횟수를 셉니다. `STT_QUEUE_TIMEOUT` 이후의 503과 너무 오래 기다린 실시간 세션이나 작업이 여기에 해당합니다. 심층 헬스체크의 프로브는 어느 쪽에도 집계되지 않습니다. 두 히스토그램 모두 0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.4, 0.5, 0.75, 1, 2.5, 5, 10, 30, 60, 120초 버킷을 사용하며, 짧은 문구를 구별할 수 있도록 1초 미만을 촘촘하게 나눕니다. 헬스체크와 마찬가지로 토큰이 필요 없으며, `stt_www`는 이를 프록시하지 않으므로 `STT_PORT`를 직접 수집하십시오. 이 역시 헬스체크와 마찬가지로, `STT_TOKENS`가 설정되어 있으면 모델별 시계열은 모델 이름을 드러내므로 유효한 토큰을 보내는 수집에만 포함되며, 토큰이 없으면 두 풀 게이지는 비어 있고 지연 시간 히스토그램과 시간 초과 카운터는 아예 포함되지 않습니다. gunicorn에서는 워커마다 따로 집계합니다.

`POST /api/stt`는 `file`이라는 이름의 `multipart/form-data` 필드나 원시 `audio/*` 본문을 받습니다. 선택 사항인 `model`(쿼리 문자열 또는 폼 필드)은 로드된 모델 중 하나를 고릅니다. id, 별칭(`large-v3-turbo`, `parakeet-tdt-0.6b-v3`), `backend:model` 형식, 또는 백엔드 이름만 쓸 수 있으며, 백엔드 이름은 기본 모델이 그 백엔드에 속하면 기본 모델을, 아니면 그 백엔드의 첫 번째 모델을 뜻합니다. `model`이 없으면 기본 모델이 응답합니다. 선택 사항인 `language`(쿼리 문자열 또는 폼 필드)는 해당 요청에 한해 서버 기본값을 덮어쓰며, `auto`는 자동 감지합니다. 성공하면 텍스트, 경과 시간(초), 전사한 모델, 언어를 반환합니다. 언어는 Whisper가 감지했거나 사용한 코드(영어 전용 모델은 항상 `en`)이고, 언어를 보고하지 않는 Parakeet은 `null`입니다.

```bash
curl -X POST 'localhost:5051/api/stt?model=turbo&language=en' -F file=@speech.mp3
```

```json
{ "text": "transcribed text", "elapsed": 1.23, "model": "turbo", "language": "en" }
```

언어는 코드(`ru`)로도, 영어 이름(`russian`)으로도 지정할 수 있습니다. 모델이 모르는 값은 전사 도중 실패하는 대신 `400`으로 거부됩니다. 각 모델이 아는 언어는 `GET /api/models`가 나열합니다. `language`를 얼마나 엄격하게 확인하는지는 모델과, 요청이 모델을 지정했는지에 따라 달라집니다.

| 모델 | 받는 `language` | `model` 없는 요청 | `model` 있는 요청 |
| --- | --- | --- | --- |
| 다국어 Whisper | 목록에 있는 코드나 영어 이름 | 목록 밖은 `400 Unsupported language` | 동일 |
| 영어 전용 Whisper(`.en`) | `en`과 `auto` | 다른 알려진 코드는 영어로 전사 | `400 Unsupported language` |
| Parakeet | 없음, 언어를 스스로 감지 | 어떤 값이든 받아들이고 무시 | 목록에 있는 코드, 아니면 `400` |

Parakeet은 영어 이름이 아니라 코드만 받으며, 확신하지 못하는 발화를 알리지 않고 빠뜨릴 수 있습니다. 여러 언어가 섞인 녹음에서는 소수 언어에 대해 아무것도 반환하지 않을 수도 있습니다.

이름이 알려진 체크포인트와 일치하지 않는 Whisper 파일 경로(예: `/models/my-large-v3-finetune.pt`에 둔 파인튜닝 모델)는 언어 목록을 그 이름으로 추측할 뿐입니다. 그래서 `model` 없는 요청은 예전처럼 알려진 코드를 그대로 넘기고, 모델을 지정한 요청은 여전히 추측된 목록으로 검사합니다.

이 두 옵션의 `400` 오류는 `Invalid model`(어떤 백엔드도 모르는 이름), `Model not loaded`(실제 모델이지만 이 서버가 로드하지 않음), `Invalid language`(언어가 아님), `Unsupported language`(실제 언어이지만 선택한 모델이 받지 않음)입니다. 네 가지 모두 오디오를 디코딩하기 전에 반환됩니다.

`GET /api/models`는 이 서버가 갖춘 것을 보고하므로 클라이언트가 추측할 필요가 없습니다. 로드된 각 모델은 자기 행을 가지며, 아무것도 로드되지 않은 전사 백엔드(`selectable: false`)와 화자 분리기도 마찬가지입니다. 각 행은 자체 언어 목록을 가지는데, 집합이 실제로 서로 다르고 합친 목록은 어느 모델에 대해서도 틀리기 때문입니다.

```bash
curl -H 'Authorization: Bearer <token>' localhost:5051/api/models
```

```json
{
  "default": "whisper",
  "default_model": "turbo",
  "models": [
    { "id": "turbo", "backend": "whisper", "model": "turbo", "aliases": ["large-v3-turbo"], "status": "loaded",
      "selectable": true, "default": true, "pool_size": 2, "available": 2,
      "multilingual": true, "accepts_language": true, "languages_source": "derived",
      "languages": ["en", "zh", "de", "..."], "default_language": "en" },
    { "id": "small.en", "backend": "whisper", "model": "small.en", "aliases": [], "status": "loaded",
      "selectable": true, "default": false, "pool_size": 1, "available": 1,
      "multilingual": false, "accepts_language": true, "languages": ["en"], "default_language": "en" },
    { "id": "nvidia/Nemotron-3-Diarization", "backend": "diarize", "model": "nvidia/Nemotron-3-Diarization",
      "status": "installed", "selectable": false, "default": false, "pool_size": 1, "available": 0,
      "accepts_language": false, "languages": null, "max_speakers": 8 }
  ]
}
```

`id`는 요청이 `model`로 넘기는 값이며, `default: true`인 행은 정확히 하나입니다. 그 id가 `default_model`이고, 그 백엔드가 최상위 `default`입니다. `pool_size`와 `available`은 그 모델의 풀을 나타냅니다. `status`는 그 모델의 풀에 인스턴스가 로드되어 있으면 유휴든 사용 중이든 `loaded`, 가중치는 디스크에 있지만 아직 아무것도 로드되지 않았으면 `installed`, 그 밖에는 `absent`입니다. 구성되었지만 설치되지 않은 백엔드는 `absent`만 보고하고, 이유는 로그에 남습니다. `accepts_language`는 그 백엔드에서 `?language=`가 의미가 있는지를 알려 줍니다. 화자 분리기는 어떤 언어로도 텍스트를 만들지 않으므로 빈 목록 대신 `null` 언어를 보고합니다.

CLI 클라이언트도 같은 엔드포인트를 읽습니다.

```bash
python3 stt_client.py --list
```

`POST /api/diarize`는 **누가 언제 말했는지**만 답하며, 그 외에는 아무것도 반환하지 않습니다. 화자 번호가 붙은 시간 구간을 돌려줄 뿐, 텍스트는 절대 반환하지 않습니다. `DIARIZE=true`로 빌드한 이미지에서 `DIARIZE_ENABLED`가 설정되어 있지 않으면 비활성 상태이며, 그 경우 `503`을 반환합니다.

```bash
curl -X POST localhost:5051/api/diarize -F file=@meeting.wav
```

```json
{ "segments": [ { "speaker": 0, "start": 0.51, "end": 12.62 },
                { "speaker": 1, "start": 12.20, "end": 19.04 } ], "speakers": 2, "elapsed": 1.23 }
```

이 숫자들에 대해 두 가지를 알아 두어야 합니다. 먼저, 화자 채널마다 따로 점수를 매기기 때문에 구간이 서로 겹칠 수 있습니다. 두 사람이 동시에 말하면 같은 시간대를 덮는 구간이 두 개 생깁니다. 그리고 화자 번호는 이 녹음 하나 안에서의 순서이며, 먼저 말한 사람부터 매겨집니다. 신원이 아니므로 다음 요청에서는 같은 사람이 다른 번호를 받습니다. 화자에게 이름을 붙이려면 등록 단계가 필요한데, 이 서비스에는 그런 단계가 없습니다. 구분되는 화자는 최대 여덟 명입니다.

전사 백엔드는 세 가지입니다. **Whisper**가 기본이며 `language`를 받습니다. **Parakeet**(`nvidia/parakeet-tdt-0.6b-v3`)은 유럽 언어 25개를 지원하고 언어를 스스로 감지하므로 `language` 인수를 전혀 받지 않으며, `GET /api/models`는 이를 `accepts_language: false`로 보고합니다. `PARAKEET=true`로 빌드한 이미지가 필요합니다. 서버 전체에 쓰려면 `STT_BACKEND=parakeet`으로 선택하고, Whisper와 나란히 쓰려면 `STT_MODELS`로 로드한 뒤 요청마다 `model`로 고르십시오. 요청은 시작할 때 로드된 모델 중에서만 고르며, 로드된 각 모델은 모든 워커에 가중치를 유지하므로 메모리는 워커 수에 풀 합계를 곱한 값이 됩니다. 다만 Parakeet과 faster-whisper는 풀 크기와 관계없이 가중치를 워커당 한 번만 로드합니다.

Parakeet은 faster-whisper처럼 동시에 들어온 요청을 함께 디코딩합니다. GPU가 비었을 때 기다리고 있던 요청은 모두 다음 배치에 들어가고, 혼자 온 요청은 아무것도 기다리지 않습니다. Parakeet 항목의 `@N`은 사본 수가 아니라 그 배치에 들어갈 수 있는 요청 수이므로, `parakeet:nvidia/parakeet-tdt-0.6b-v3@32`는 2.4 GB 사본 하나만 유지합니다. 30초보다 긴 오디오는 따로 디코딩됩니다. 어느 백엔드든 GPU 메모리가 부족해진 배치는 그 안의 모든 요청을 실패시키는 대신 요청 하나가 될 때까지 절반씩 나누어 디코딩되며, Parakeet은 배치마다 PyTorch가 캐시한 메모리를 돌려주어 옆에서 동작하는 CTranslate2가 쓸 수 있게 합니다. 모든 구절은 혼자 디코딩할 때와 정확히 같은 결과를 받습니다. LibriSpeech 구절 246개에서 배치 크기 1, 8, 32는 배치 도입 전의 디코딩과 같은 토큰을 냈습니다. GB10에서 프로세스 하나는 짧은 구절을 하나씩 처리할 때 초당 15개, 16개에서 48개가 동시에 처리 중일 때 초당 46-54개를 처리했으며, 이전에는 동시성과 관계없이 초당 10개였습니다.

**faster-whisper**는 같은 Whisper 체크포인트를 CTranslate2에서 실행하며 동시에 들어온 요청을 함께 디코딩합니다. GPU가 비었을 때 기다리고 있던 요청은 모두 다음 배치에 들어가 인코더 패스 한 번과 빔 탐색 한 번으로 함께 처리되며, 혼자 온 요청은 아무것도 기다리지 않습니다. `STT_MODELS=faster-whisper:large-v3@32`로 로드하고 `model=faster-whisper`로 고르십시오. 이 백엔드에서 `@N`은 사본 수가 아닙니다. 가중치는 프로세스당 한 번 로드되며, `@N`은 한 번에 배치에 들어갈 수 있는 요청 수입니다. 30초보다 긴 오디오는 윈도 단위로 차례차례 따로 디코딩됩니다. Whisper처럼 `language`, `prompt`, `WHISPER_BEAM_SIZE`를 받으며, `verbose_json`에는 `avg_logprob`과 `no_speech_prob`를 포함해 같은 세그먼트별 필드가 들어 있습니다. `FASTER_WHISPER_COMPUTE_TYPE`이 정밀도를 고릅니다. `int8` 계열 타입에서는 CTranslate2가 배치의 활성값을 함께 양자화하기 때문에 한 구절의 결과가 같은 배치에 들어간 다른 구절에 따라 달라질 수 있지만, `float16`과 `float32`는 모든 구절에 혼자 디코딩할 때와 같은 결과를 줍니다. `FASTER_WHISPER=true`로 빌드한 이미지가 필요합니다. CTranslate2는 x86_64와 CUDA 12용 CUDA 빌드만, 그것도 sm_53 이상의 커널로만 배포하므로, PyPI에서 받으려면 이미지가 x86_64 CUDA 12 빌드여야 합니다(`CUDA_IMAGE` 빌드 인수 묶음). aarch64 GB10이나 Maxwell Tesla M40처럼 그 밖의 환경에서는 `CTRANSLATE2=source`가 `CTRANSLATE2_CUDA_ARCHES`의 아키텍처용으로 이미지 안에서 컴파일합니다([docs/DEPLOY.md](DEPLOY.md) 참고). 빌드는 이를 실행할 수 없는 이미지를 거부합니다. GB10에서는 openai-whisper와 같은 텍스트를 냈지만 속도 이점이 없었으므로, GB10은 openai-whisper를 계속 사용합니다. 한 서버는 하나의 체크포인트를 두 Whisper 백엔드로 함께 로드할 수 없습니다. 둘 다 같은 id로 제공되기 때문입니다.

세 백엔드 모두 겹쳐 말하는 음성을 인식하지 못합니다. NVIDIA의 겹침 인식 모델은 NeMo 체크포인트로만 배포되는데, NeMo가 이 프로젝트의 CUDA 빌드와는 다른 PyTorch 버전을 고정하기 때문에 여기서는 설치할 수 없습니다.

`POST /api/transcript`는 **누가 무엇을 말했는지**에 답합니다. 같은 오디오에 대해 화자 분리와 전사를 모두 수행한 뒤 시간을 기준으로 둘을 결합합니다. 화자 분리가 활성화되어 있어야 하며, 그렇지 않으면 `503`을 반환합니다. `/api/stt`와 같은 `model`과 `language`를 받으며, 전사한 모델을 `model`로 알려 줍니다.

```bash
curl -X POST localhost:5051/api/transcript -F file=@meeting.wav
```

```json
{
  "segments": [ { "speaker": 0, "start": 0.5, "end": 4.2, "text": "so where are we", "overlap": false },
                { "speaker": 1, "start": 4.0, "end": 9.8, "text": "green since this morning", "overlap": true } ],
  "turns": [ { "speaker": 0, "start": 0.51, "end": 4.24 }, { "speaker": 1, "start": 4.0, "end": 9.81 } ],
  "speakers": 2,
  "text": "so where are we green since this morning",
  "elapsed": 3.41,
  "model": "turbo"
}
```

`turns`는 화자 분리기의 원본 출력이고 `segments`는 그 결합 결과입니다. 귀속 결과를 믿지 못하는 호출자도 화자 분리기가 무엇이라고 말했는지를 그대로 볼 수 있도록 둘을 따로 두었습니다. `text`는 일반 전사문이며, 같은 파일에 대해 `/api/stt`가 반환하는 것과 동일합니다. 어느 구간에도 덮이지 않는 구절은 가장 가까운 화자에게 넘겨지는 대신 `"speaker": null`을 유지합니다.

`overlap`은 다른 사람도 함께 말하고 있던 구절을 표시합니다. NVIDIA는 일반적인 단일 화자 모델을 화자 분리와 짝짓는 것이 겹쳐 말하는 음성을 위해 만들어진 모델과 동등하지 않다고 분명히 밝히고 있습니다. 잘라낸 시간 구간에는 그 구간과 겹치는 모든 목소리가 여전히 들어 있으므로, 그런 구절들은 서로 섞이거나 엉뚱한 화자의 말을 고를 수 있습니다. `overlap`이 표시된 구간은 전사문에서 가장 신뢰하기 어려운 지점으로 다루십시오.

**긴 녹음은 작업으로 처리합니다.** `POST /api/jobs`는 `/api/stt`와 같은 형태의 본문을 `JOB_MAX_CONTENT_LENGTH_MB`(1 GB)까지 받으며, 여기에 `mode`를 더합니다. `text`(기본값), `speakers`(`/api/transcript` 결과), `turns`(`/api/diarize` 결과) 중 하나입니다. 응답은 곧바로 `202`로 오며, 작업 id와 폴링할 `Location`이 함께 옵니다.

```bash
curl -F file=@meeting.mp3 'localhost:5051/api/jobs?mode=speakers&language=ru'
curl localhost:5051/api/jobs/1f0c3a9e7d2b4c85
```

```json
{ "id": "1f0c3a9e7d2b4c85", "status": "done", "mode": "speakers", "model": "turbo", "position": null, "seconds": 1801.6,
  "result": { "segments": ["..."], "turns": ["..."], "speakers": 4, "text": "...", "seconds": 1801.6, "model": "turbo" } }
```

`status`는 `queued`(`position` 포함), `running`을 거쳐 `result`가 담긴 `done`이 되거나, `error` 범주가 담긴 `failed`가 됩니다. `GET /api/jobs`는 작업 목록을 보여 주고, `DELETE /api/jobs/<id>`는 실행 중이 아닌 작업을 삭제합니다. 작업은 파일을 멈춤에서 자른 약 1분 길이의 조각으로 나누어 처리하고 조각 사이마다 모델을 돌려주므로, 작업이 도는 동안에도 짧은 요청은 계속 응답을 받습니다. 배포 환경의 GPU에서 30분짜리 녹음은 107초가 걸렸고, 그동안 보낸 전화 통화 요청은 길어야 10초가 걸렸습니다. 화자 분리는 모델의 스트리밍 모드로 파일 전체에 걸쳐 실행되므로, 한 화자는 첫 1분부터 마지막 1분까지 같은 번호를 유지합니다. 작업은 `JOBS_DIR` 아래의 파일이므로 재시작 후에도 남으며, 끝난 작업은 `JOB_RETENTION_HOURS`가 지나면 삭제됩니다. `text`와 `speakers` 작업은 `/api/stt`처럼 `model`과 `language`를 받고 그 모델을 유지합니다. 작업과 그 결과에 모델 이름이 표시되며, 재시작으로 모델이 더 이상 로드되지 않은 작업은 `Model not loaded`로 실패합니다. `turns` 작업은 `/api/diarize`처럼 `model`을 받지 않습니다.

`/api/stream`은 **실시간 전사**를 위한 WebSocket입니다. 오디오는 녹음되는 대로 들어가고, 각 구절은 화자가 말을 멈춘 뒤 약 1초 후에 돌아옵니다. JSON 텍스트 메시지는 제어를, 바이너리 메시지는 오디오를 전달합니다.

1. 클라이언트가 `{"type": "start", "model": "turbo", "language": "ru", "diarize": true, "token": "<token>"}`을 보냅니다. `type`을 제외한 모든 필드는 선택 사항입니다. `model`은 `/api/stt`의 `model`과 같은 방식으로 로드된 모델 중 하나를 고르며, 언어는 그 모델을 기준으로 검사됩니다. 생략하면 기본 모델이 사용되고, 언어는 예전처럼 언어인지 여부만 검사합니다. 그래서 기본 모델이 모르는 코드는 구절을 전사할 때 실패합니다. `token`은 브라우저가 인증하는 방법인데, 브라우저는 WebSocket에 헤더를 설정할 수 없기 때문입니다. 다른 클라이언트는 대신 핸드셰이크 때 `Authorization: Bearer <token>`을 보내도 됩니다.
2. 서버가 `{"type": "ready", "sample_rate": 16000, "backend": "whisper", "model": "turbo", "language": "ru", "diarize": true, "source": "client"}`로 응답합니다.
3. 클라이언트는 원시 PCM(부호 있는 16비트, 리틀 엔디언, 모노, 16 kHz)을 임의 크기의 바이너리 메시지로 녹음되는 속도에 맞춰 보내고, 끝나면 `{"type": "stop"}`을 보냅니다. 실시간보다 빠르게 보낸 파일은 설계상 뒤처지며 구절을 잃습니다(아래의 `skipped` 참고). 파일은 작업으로 보내십시오.
4. 서버는 구절마다 `segment`를, 약 1초마다 `progress`를 보내고, 세션이 2분 넘게 뒤처지는 일이 생기면 버린 오디오의 초 수와 함께 `skipped`를 보내며, 닫기 전에 `done`을 보냅니다.

```json
{ "type": "segment", "id": 3, "start": 6.88, "end": 8.2, "text": "This is the second speaker.", "speaker": 1, "overlap": false }
{ "type": "progress", "seconds": 12.3 }
{ "type": "done", "segments": 10, "seconds": 21.87, "elapsed": 22.08 }
```

오디오는 다른 곳에서 올 수도 있습니다. 시작 메시지에 `"source": "url", "url": "https://..."`를 넣으면 클라이언트는 오디오를 전혀 보내지 않습니다. 서버가 ffmpeg로 그 주소의 스트림을 읽으며, 스트림이 끝나거나 클라이언트가 `stop`을 보낼 때까지 계속합니다. 인터넷 라디오, HLS, RTMP, RTSP, SRT가 동작합니다. 스킴은 `http`, `https`, `rtmp`, `rtmps`, `rtsp`, `srt` 중 하나여야 합니다. 라이브 소스에 이미 쌓여 있는 분량은 한 번에 가져오고 나머지는 소스 자체의 속도대로 읽으므로, 원격 파일도 방송과 같은 방식으로 도착합니다.

이 기능은 클라이언트가 고른 주소를 서버가 가져오게 만들기 때문에 제한이 걸려 있습니다. ffmpeg는 네트워크 프로토콜만 쓸 수 있으므로 URL이든 재생 목록이든 로컬 파일을 읽게 만들 수 없고, 어떤 방법으로도 연결을 기다리는 상태로 만들 수 없습니다. SRT의 `listener`와 `rendezvous` 모드, 그리고 모든 `listen` 매개변수는 거부됩니다. 서버 자신(루프백), 클라우드 메타데이터 서비스 `169.254.169.254` 같은 링크 로컬 주소, 또는 `0.0.0.0`이거나 그런 주소로 해석되는 주소는 `Invalid stream URL`로 거부됩니다. 이 검사는 세션을 시작할 때 이루어지며, ffmpeg는 그 뒤에도 리디렉션과 재생 목록을 따라갑니다. 다른 사이트의 페이지는 이를 시작할 수 없습니다(`Forbidden`). 브라우저는 WebSocket에 CORS를 적용하지 않으므로, 소켓이 페이지의 오리진이 이 호스트인지, 또는 `CORS_ORIGINS`에 나열되어 있는지 확인합니다. URL 소스는 서버 프로세스마다 동시에 최대 네 개까지 실행되므로(그 이상은 `Service Unavailable`) 워커가 여러 개인 gunicorn에서는 워커마다 그만큼 실행되며, 로그에는 각 주소가 자격 증명과 쿼리를 뺀 채로 기록됩니다. 그래도 서버 자신의 네트워크에 있는 호스트에는 여전히 닿을 수 있는데, 카메라라면 바로 그것이 목적이고, 다른 사람이 접근할 수 있는 서버에 `STT_TOKENS`를 설정해야 하는 이유이기도 합니다.

실패는 `{"type": "error", "error": "<category>", "request_id": "..."}` 하나로 전달되고 그 뒤에 연결이 닫힙니다. 범주는 HTTP 오류 범주에 `Invalid start message`, `Invalid audio frame`, `Invalid stream URL`, `Stream source failed`, `Forbidden`이 더해진 것입니다.

구절은 0.6초의 멈춤에서 끝나거나, 화자 분리기가 한 화자에서 다른 화자로 말이 넘어가는 것을 들은 지점에서 끝나거나(`diarize` 사용 시, 서로 대답을 주고받는 사람들은 흔히 0.6초보다 짧게 쉬기 때문), 15초를 넘기면 가장 조용한 지점에서 끝나며, 업로드와 같은 풀에서 빌린 모델로 따로 전사됩니다. 그래서 풀이 바쁘면 실시간 구절은 실패하지 않고 늦어질 뿐입니다. `diarize`를 쓰면 화자 분리기가 스트리밍 모드로 동작하며 청크에서 청크로 화자 캐시를 이어 가므로, 한 화자는 세션 내내 같은 번호를 유지합니다. 이 소켓은 서버가 uvicorn에서 실행될 때 존재합니다. 곧 `python3 stt_server.py`(Docker 기본값)이거나, `GUNICORN_WORKER_CLASS=uvicorn_worker.UvicornWorker`로 `stt_server:asgi_app`을 제공하는 gunicorn입니다. Flask 디버그 서버나 gunicorn의 기본 sync 워커에서는 존재하지 않는데, 이들은 WebSocket을 지원하지 않기 때문입니다.

**실제로 말한 텍스트만 반환됩니다.** 음성이 없는 곳(신호음, 음악, 잡음, 연결음, 심지어 디지털 무음)에서 Whisper는 자신이 학습한 자막 영상의 크레딧으로 답하며(러시아어 "자막 제작: DimaTorzok" 크레딧, "다음 편에 계속...", "시청해 주셔서 감사합니다."), 그것도 완전한 확신을 가지고 그렇게 합니다. 테스트 코퍼스에서 Whisper 자신의 `no_speech_prob`는 무음에서조차 0.00이었습니다. 그래서 모든 엔드포인트는 오디오에 음성 검출기인 Silero VAD를 돌려, 검출된 음성 밖에 대부분 놓인 전사 구간과, 자막 크레딧 한 줄 전체로 이루어진 구간을 버립니다. 구간이 단어 하나씩인 Parakeet에서는 검출된 음성과 겹치거나 음성에서 0.3초 이내에 있는 단어를 남깁니다. 음성이 없는 녹음 아홉 개로 이루어진 코퍼스에서 이 방식은 그런 줄을 모두 없애면서도 음성 녹음의 구절은 하나도 잃지 않았습니다. 아무 말도 없는 녹음은 이제 빈 텍스트가 됩니다. 실시간 스트림에서는 음성이 검출되지 않은 구절은 아예 모델로 보내지지 않습니다. 검출기는 CPU에서 동작하며, 오디오 3분당 약 1초가 더 걸립니다. 동시 요청은 여기서 서로를 기다리지 않습니다. 각 요청은 자기 인스턴스를 빌리며, 프로세스가 실행될 수 있는 CPU 하나당 최대 하나씩, 각각 약 9 MB입니다. `SPEECH_GATE=false`로 이전 동작을 되돌릴 수 있습니다.

업로드는 `MAX_CONTENT_LENGTH_MB`(서버만 단독으로 실행하면 10 MB, Docker 구성에서는 100 MB)로 제한되며, 더 큰 본문은 `413`을 반환합니다.

오류는 형식이 일관됩니다. `error`는 일반적인 범주를 담고, `request_id`는 전체 예외가 기록된 서버 로그와 응답을 연결합니다.

```json
{ "error": "Invalid audio data", "request_id": "a1b2c3d4e5f6" }
```

`STT_TOKENS`가 설정되어 있으면 `GET /api/health`를 제외한 모든 경로는 `Authorization: Bearer <token>`을 포함해야 합니다. `GET /api/health`는 헬스체크가 계속 동작하도록 열려 있습니다.

### OpenAI 호환 API

`POST /v1/audio/transcriptions`와 `GET /v1/models`는 OpenAI의 오디오 API를 따르므로, `base_url`을 `http://<host>:<port>/v1`로 지정하고 API 키를 `STT_TOKENS` 중 하나(인증이 꺼져 있으면 아무 문자열)로 두면 어떤 OpenAI SDK든 동작합니다.

```bash
curl localhost:5051/v1/audio/transcriptions \
  -H 'Authorization: Bearer <token>' \
  -F file=@phrase.wav -F model=turbo -F language=en -F response_format=verbose_json
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:5051/v1", api_key="<token>")
print(client.audio.transcriptions.create(model="turbo", file=open("phrase.wav", "rb")).text)
```

요청은 `file`이 담긴 `multipart/form-data`이며 `/api/stt`와 정확히 같은 과정을 거칩니다. 같은 토큰, 같은 크기 제한, 같은 변환, 같은 음성 게이트, 그리고 빈 인스턴스를 기다리는 같은 대기 시간(`STT_QUEUE_TIMEOUT`)입니다. 16 kHz 모노 16비트 PCM WAV는 디코딩 없이 그대로 전달되며, 그 밖의 입력은 `/api/stt`와 같이 pydub로 디코딩되어 16 kHz 모노로 변환됩니다.

- `model`은 `GET /v1/models`가 나열하는 id(`/api/models`와 같은 id), 별칭 또는 백엔드 이름이며 `/api/stt`와 똑같습니다. 없거나 비어 있으면 기본 모델이 사용됩니다. `whisper-1` 같은 OpenAI 고유의 이름은 `Invalid model`로 거부됩니다.
- `language`는 `/api/stt`처럼 선택된 모델에 대해 검사됩니다. Parakeet은 이를 받아들이고 무시합니다.
- `prompt`는 Whisper의 initial prompt가 됩니다. openai-whisper는 그 마지막 223개 토큰만 유지하고 오디오의 처음 30초에만 사용합니다. Parakeet은 프롬프트를 받지 않으며 무시합니다. `<|endoftext|>` 같은 Whisper 특수 토큰이 들어 있는 프롬프트는 모델과 관계없이 400으로 거부됩니다. 프롬프트는 절대 로그에 남지 않습니다.
- `temperature`는 없거나 `0`이어야 합니다. 디코딩은 온도 0에서 결정적으로 이루어집니다.
- `response_format`은 `json`(기본값, `{"text": ...}`), `text`(일반 텍스트 본문) 또는 `verbose_json`입니다. `srt`와 `vtt`는 거부됩니다. `timestamp_granularities[]`는 `segment`만 요청할 수 있습니다.

`verbose_json`에는 `task`, `language`(Whisper가 보고하는 소문자 전체 언어 이름, 예: `english`. 언어를 보고하지 않는 Parakeet은 `null`), 초 단위의 `duration`, `text`, `segments`가 들어 있습니다. Whisper의 세그먼트는 Whisper 자신의 것으로 `id`, `seek`, `start`, `end`, `text`, `tokens`, `temperature`, `avg_logprob`, `compression_ratio`, `no_speech_prob`를 가집니다. Parakeet은 신뢰도 값을 만들지 않으므로 `tokens`가 비어 있고 신뢰도 필드가 `null`인 세그먼트 하나를 돌려줍니다.

모든 `/v1` 경로의 오류는 `401`, `404`, `405`, `413`, `500`을 포함해 OpenAI 형식을 따르며 `message`에 같은 카테고리가 들어갑니다. 모든 `/v1` 응답은 `X-Request-Id` 헤더에 요청 id도 담습니다. `/api/*` 오류는 원래 형식을 유지합니다.

```json
{ "error": { "message": "Invalid language", "type": "invalid_request_error", "param": "language",
             "code": "invalid_language", "request_id": "a1b2c3d4e5f6" } }
```

### CLI 클라이언트

`stt_client.py`는 서버를 다루고 테스트하기 위한 작은 클라이언트입니다. 서버 주소와 토큰을 `STT_URL`과 `STT_TOKEN`에서 읽어 옵니다.

```bash
python3 stt_client.py speech.mp3
python3 stt_client.py file1.wav file2.mp3 file3.ogg
python3 stt_client.py --model small.en --language en speech.mp3
python3 stt_client.py --list
```

`--model`과 `--language`(`--model=NAME` 형식도 가능)는 지정한 경우에만 전송되고, 그렇지 않으면 서버 기본값이 적용됩니다. 각 결과 줄에는 서버가 사용한 모델과 언어가 표시됩니다. `--list`는 기본 모델과, 모델마다 상태, 요청에서 선택할 수 있는지, 풀, 언어를 한 줄씩 출력합니다.

`--stream`은 파일 하나를 말하는 속도로 `/api/stream`에 흘려 보내고, 구절이 돌아올 때마다 출력합니다. `--speakers`를 붙이면 화자도 지정합니다.

```bash
python3 stt_client.py --stream meeting.wav --speakers --model turbo --language ru
```

### 환경 변수

`.env`는 `python-dotenv`를 통해 서버와 클라이언트 양쪽에서 로드됩니다.

| 변수                    | 기본값                  | 용도                                               |
| ----------------------- | ----------------------- | -------------------------------------------------- |
| `STT_HOST`              | `127.0.0.1`             | 바인드 주소. `0.0.0.0`은 다른 호스트의 연결을 받으며, Docker는 항상 이 값을 설정합니다 |
| `STT_PORT`              | `5051`                  | 서버 포트                                          |
| `STT_POOL_SIZE`         | `8`                     | 모델당 인스턴스 수, `@pool`이 없는 `STT_MODELS` 항목의 기본값 |
| `STT_QUEUE_TIMEOUT`     | `120`                   | 동기 요청이 `503`을 받기 전에 모델의 빈 인스턴스를 기다리는 초 |
| `STT_KEEPALIVE_SECONDS` | `5`                     | 유휴 HTTP 연결을 열어 두는 초(uvicorn, gunicorn `keepalive`) |
| `STT_TOKENS`            | (비어 있음)             | 쉼표로 구분된 유효 토큰, 비어 있으면 인증 비활성화 |
| `STT_DEBUG`             | `false`                 | 리로더가 있는 Flask 개발 서버(디버거 콘솔 없음, 라이브 스트림 없음) |
| `MAX_CONTENT_LENGTH_MB` | `10`                    | 최대 업로드 크기(MB), 더 큰 본문은 `413` 반환      |
| `CORS_ORIGINS`          | `*`                     | 허용되는 CORS 출처: `*` 또는 쉼표로 구분된 목록    |
| `GUNICORN_WORKERS`      | `4`                     | 워커 프로세스 수(gunicorn 전용)                    |
| `GUNICORN_WORKER_CLASS` | `sync`                  | `uvicorn_worker.UvicornWorker`는 `/api/stream`을 추가(gunicorn 전용) |
| `LOG_LEVEL`             | `INFO`                  | 로깅 레벨                                          |
| `LOG_ACCESS`            | `false`                 | uvicorn 액세스 로그 기록                           |
| `WHISPER_MODEL`         | `small.en`              | Whisper 모델 이름(예: `small.en`, `turbo`)(`STT_MODELS`가 비어 있을 때) |
| `WHISPER_LANGUAGE`      | `en`                    | 모든 Whisper 모델의 기본 언어 |
| `WHISPER_BEAM_SIZE`     | `1`                     | Whisper 빔 너비. `1`은 탐욕 탐색이며, 넓은 빔은 느리지만 조금 더 정확함 |
| `WHISPER_FP16`          | `true`                  | CUDA에서 반정밀도. fp16을 1/64 속도로 실행하는 Pascal 카드(Tesla P40)에서는 `false` |
| `WHISPER_DOWNLOAD_ROOT` | `models`                | 모델 캐시 디렉터리(Docker에서는 `/opt/models`)     |
| `COMPUTE_TYPE`          | `auto`                  | `cpu`, `cuda`, 또는 `auto`                         |
| `STT_BACKEND`           | `whisper`               | 전사 백엔드: `whisper`, `parakeet` 또는 `faster-whisper`(`STT_MODELS`가 비어 있을 때) |
| `STT_MODELS`            | (비어 있음)                 | 여러 모델 동시 사용: 쉼표로 구분된 `backend:model[@pool]` |
| `STT_DEFAULT_MODEL`     | (비어 있음)                 | `model` 없는 요청의 모델, 비어 있으면 `STT_MODELS`의 첫 항목 |
| `PARAKEET_MODEL`        | `nvidia/parakeet-tdt-0.6b-v3` | Parakeet 모델 ID                             |
| `PARAKEET_DOWNLOAD_ROOT`| `models`                | Parakeet 모델 캐시 디렉터리                        |
| `FASTER_WHISPER_COMPUTE_TYPE` | `auto`          | `faster-whisper` 모델의 CTranslate2 연산 타입: `auto`, `int8_float16`, `int8`, `float32` 등 |
| `DIARIZE_ENABLED`       | `false`                 | `POST /api/diarize` 활성화(`DIARIZE=true` 이미지 필요) |
| `DIARIZE_MODEL`         | `nvidia/Nemotron-3-Diarization` | 화자 분리 모델 ID                          |
| `DIARIZE_POOL_SIZE`     | `1`                     | 미리 로드되는 화자 분리기 인스턴스 수              |
| `DIARIZE_DOWNLOAD_ROOT` | `models`                | 화자 분리 모델 캐시 디렉터리                       |
| `DIARIZE_THRESHOLD`     | `0.5`                   | 음성으로 간주하는 화자 활동 확률                   |
| `JOBS_DIR`              | `recs/jobs`             | 작업이 업로드, 기록, 결과를 보관하는 곳             |
| `JOB_MAX_CONTENT_LENGTH_MB` | `1024`              | 작업 하나의 최대 업로드 크기(MB)                    |
| `JOB_RETENTION_HOURS`   | `24`                    | 끝난 작업을 삭제하기까지의 시간 수                  |
| `SPEECH_GATE`           | `true`                  | 아무도 말하지 않은 전사 텍스트 제거(음성 검출기)    |
| `STT_UID`, `STT_GID`    | (이미지의 `stt`, 1001)  | `models/`, `logs/`, `recs/`를 소유하는 호스트 사용자(Docker) |
| `HF_HUB_OFFLINE`        | `0`                     | 모델이 캐시된 뒤 `1`: 시작 시 허브 요청 없음        |
| `CUDA_IMAGE`, `CUBLAS_PACKAGE`, `TORCH_VERSION`, `TORCH_CUDA`, `TORCH_ARCHES` | CUDA 13.0 | GPU 이미지의 CUDA 빌드(compose). Pascal 카드는 다섯 개를 모두 설정, `.env.example` 참고 |
| `CTRANSLATE2`, `CTRANSLATE2_BUILD_IMAGE`, `CTRANSLATE2_VERSION`, `CTRANSLATE2_CUDA_ARCHES` | `wheel` | `source`는 faster-whisper용 CTranslate2를 이미지 안에서 그 CUDA 아키텍처용으로 컴파일(compose). docs/DEPLOY.md 참고 |
| `TZ`                    | `America/New_York`      | 컨테이너의 시간대(compose) |
| `OMP_NUM_THREADS`, `MKL_NUM_THREADS` | `1`        | torch CPU 스레드 수. 음성 검출기에는 1이 가장 빠름(compose) |
| `STT_COMMAND`           | `python3 stt_server.py` | 서버 컨테이너의 명령줄, 예: gunicorn(compose) |
| `STT_HEALTH_START_PERIOD` | `60s`                 | healthcheck가 모델 로드를 기다리는 시간(compose) |
| `STT_WWW_PORT`          | `5053`                  | 웹 UI 포트(compose)                                 |
| `STT_WWW_SCHEME`        | `https`                 | 웹 UI 스킴, `https` 또는 `http`(compose)              |
| `STT_URL`               | `http://localhost:5051` | 클라이언트: 서버 기본 URL                          |
| `STT_TOKEN`             | (비어 있음)             | 클라이언트: 서버로 전송되는 베어러 토큰            |

### 프로젝트 구조

```text
speech-to-text/
├── stt_server.py        # Flask app wiring, routes, entry point
├── stt_client.py        # CLI client that posts files to the server
├── gu.py                # Gunicorn config and hooks
├── libs/
│   ├── config.py        # every environment variable, read once
│   ├── logs.py          # logging format shared by the app, uvicorn and the CLIs
│   ├── errors.py        # uniform JSON error responses and Flask error handlers
│   ├── auth.py          # optional static-token authentication
│   ├── audio.py         # upload -> 16 kHz mono WAV conversion
│   ├── model_pool.py    # a pool per transcription model, and one for the diarizer
│   ├── catalog.py       # what the server can do, for GET /api/models
│   ├── openai_api.py    # the OpenAI-compatible /v1 API: its options, answers and model list
│   ├── align.py         # joins transcription segments to speaker turns
│   ├── live.py          # the /api/stream websocket: protocol and sessions
│   ├── stream.py        # live transcription core: pauses, phrases, per-phrase transcription
│   ├── url_source.py    # URL sources for /api/stream: vetting the address, running ffmpeg
│   ├── speech_gate.py   # voice detector that drops text nobody spoke
│   ├── metrics.py       # Prometheus metrics for GET /metrics
│   ├── jobs.py          # background jobs: stored on disk, claimed with a lock, run by a worker thread
│   ├── longform.py      # a long recording in pieces: one borrowed model per piece, speakers across the file
│   ├── stt.py           # Whisper wrapper
│   ├── parakeet.py      # NVIDIA Parakeet wrapper, the second transcriber
│   ├── fast_whisper.py  # faster-whisper (CTranslate2) wrapper that batches concurrent requests
│   ├── batching.py      # the thread that decodes the requests waiting for a model as one batch
│   ├── backends.py      # backend name -> transcriber module (STT_BACKEND or an STT_MODELS entry)
│   ├── registry.py      # which models are loaded and what a request may select
│   └── diarize.py       # speaker diarization (who spoke when, no text)
├── Dockerfile           # GPU build (CUDA 13.0; build args for CUDA 12.6 and Pascal)
├── Dockerfile-cpu       # CPU build
├── Dockerfile-www       # web UI image (nginx)
├── nginx/               # stt_www config: static UI, /api/ proxy, self-signed TLS
├── www/                 # web UI: Vue 2 without a build step, libraries vendored
├── constraints.txt      # every dependency version the tested image resolved
├── docker/              # CTranslate2 patch for Maxwell (sm_52), applied by CTRANSLATE2=source builds
├── docs/                # DEPLOY.md and the README translations
└── tests/               # pytest tests, no model downloads and no GPU
```

### 개발

시스템 패키지 `ffmpeg`와 `libsndfile1`이 설치되어 있어야 합니다. 런타임 및 개발 의존성을 설치하세요.

```bash
pip install -e ".[dev]"
pre-commit install
```

Makefile은 자주 쓰는 작업들을 감싸 줍니다.

```bash
make run            # foreground: python3 stt_server.py
make start          # background: PID -> .stt_server.pid, logs -> logs/stt_server.log
make stop           # stop the background server
make gunicorn       # run via gunicorn
make test           # pytest
make lint           # pre-commit (black + ruff)
make typecheck      # mypy
```

이렇게 실행하면 서버는 `127.0.0.1`에서만 수신합니다. 다른 호스트의 연결을 받으려면 `STT_HOST=0.0.0.0`을 설정하고 `STT_TOKENS`도 함께 설정하세요. Docker 이미지는 항상 모든 인터페이스에서 수신합니다.

테스트 스위트는 모델 백엔드를 스텁으로 대체하므로 모델을 내려받거나 GPU가 필요하지 않고 몇 초 만에 실행됩니다. HTTP 라우트와 오류 범주, 모델 선택과 레지스트리, 언어 결정, 라이브 스트림과 구절 분할, 긴 녹음 작업, URL 소스, 화자 매칭, 스피치 게이트, 배치 엔진, OpenAI 호환 라우트를 다룹니다. 다룰 수 없는 것은 모델 자체(GPU에서의 디코딩)이며, 이는 GPU 호스트에서 확인합니다.

### 라이선스

[MIT](../LICENSE)
