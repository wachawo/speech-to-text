## speech-to-text: un server di trascrizione self-hosted per Whisper, faster-whisper e Parakeet

[![CI](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml/badge.svg)](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/wachawo/speech-to-text/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)

[English](https://github.com/wachawo/speech-to-text/blob/main/README.md) | [Español](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ES.md) | [Português](https://github.com/wachawo/speech-to-text/blob/main/docs/README_PT.md) | [Français](https://github.com/wachawo/speech-to-text/blob/main/docs/README_FR.md) | [Deutsch](https://github.com/wachawo/speech-to-text/blob/main/docs/README_DE.md) | **[Italiano](https://github.com/wachawo/speech-to-text/blob/main/docs/README_IT.md)** | [Русский](https://github.com/wachawo/speech-to-text/blob/main/docs/README_RU.md) | [中文](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ZH.md) | [日本語](https://github.com/wachawo/speech-to-text/blob/main/docs/README_JA.md) | [हिन्दी](https://github.com/wachawo/speech-to-text/blob/main/docs/README_HI.md) | [한국어](https://github.com/wachawo/speech-to-text/blob/main/docs/README_KR.md)

`speech-to-text` trasforma l'audio in testo con [openai-whisper](https://github.com/openai/whisper), [faster-whisper](https://github.com/SYSTRAN/faster-whisper) o [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), racchiuso in un piccolo servizio HTTP che esegui tu stesso. Invii un file audio e ricevi la trascrizione. Nessuna API esterna, nessuna fatturazione al minuto, e il tuo audio non lascia mai la tua macchina.

Il progetto si adatta all'uso locale, alla trascrizione in batch e all'esecuzione di un proprio server STT sulla rete.

* **Un server HTTP pronto all'uso.** Flask servito da uvicorn carica i suoi modelli all'avvio e, in Docker, risponde alle richieste di altre macchine sulla tua rete locale.
* **Tre backend, più modelli insieme.** openai-whisper, faster-whisper (CTranslate2) e NVIDIA Parakeet. Caricane diversi fianco a fianco e lascia che ogni richiesta ne scelga uno.
* **Sicuro in condizioni di concorrenza.** Ogni modello è precaricato nel proprio pool, così diverse richieste vengono trascritte in parallelo senza ricaricarlo; faster-whisper e Parakeet decodificano insieme le richieste concorrenti in un unico batch.
* **API compatibile con OpenAI.** `POST /v1/audio/transcriptions` funziona con qualsiasi SDK di OpenAI puntato sul server.
* **CPU o GPU, stesso codice.** Il backend viene selezionato in base all'ambiente e all'immagine Docker che costruisci. Una scheda CUDA accelera l'inferenza, ma tutto funziona anche su CPU.
* **È incluso un client a riga di comando.** `stt_client.py` invia file locali al server e stampa il risultato.
* **Trascrizione in tempo reale.** Invia l'audio in streaming su un WebSocket e ricevi ogni frase mentre viene pronunciata, attribuita a un parlante quando la diarizzazione è attiva.
* **È inclusa un'interfaccia web.** Carica un file dal browser e leggi il testo, o chi ha detto cosa; la serve un container nginx dedicato accanto al server.

### Modelli

Il server gestisce tre tipi di modello. Quali abbia davvero un'istanza in esecuzione, con i loro elenchi esatti di lingue, lo dice `GET /api/models` (oppure `python3 stt_client.py --list`); questa sezione ne è la panoramica.

**Trascrizione** - un solo modello scelto con `STT_BACKEND`, oppure diversi affiancati elencati in `STT_MODELS` (vedi [Più modelli](#più-modelli)).

Whisper (`STT_BACKEND=whisper`, il predefinito) offre diverse dimensioni. I modelli più grandi sono più accurati e più lenti; quelli più piccoli sono veloci e leggeri.

| Model      | Parameters | VRAM    | Languages       | Adatto a                                          |
| ---------- | ---------- | ------- | --------------- | ------------------------------------------------- |
| `tiny`     | 39M        | ~1 GB   | 99              | bozze rapide su hardware modesto                  |
| `base`     | 74M        | ~1 GB   | 99              | un'impostazione predefinita leggera e versatile   |
| `small`    | 244M       | ~2 GB   | 99              | un buon equilibrio tra accuratezza e velocità     |
| `medium`   | 769M       | ~5 GB   | 99              | maggiore accuratezza quando puoi dedicare memoria |
| `turbo`    | 809M       | ~6 GB   | 100             | accuratezza quasi `large`, molto più veloce       |
| `large`    | 1550M      | ~10 GB  | 100             | qualità migliore, richiede una GPU                |

La linea large-v3 (`large`, `turbo`) conosce 100 lingue, gli altri 99; le varianti solo inglese (`tiny.en`, `base.en`, `small.en`, `medium.en`) ne conoscono una e sono un po' più accurate sull'audio in inglese. `turbo` è salvato su disco come `large-v3-turbo.pt`. Senza `WHISPER_MODEL` impostato, il server carica `small.en`; `.env.example` imposta `turbo`, la scelta più equilibrata su una GPU.

faster-whisper (`STT_BACKEND=faster-whisper`) esegue gli stessi checkpoint di Whisper su CTranslate2 e decodifica insieme le richieste concorrenti in un unico batch. Richiede un'immagine costruita con `FASTER_WHISPER=true`: su x86_64 con una build per CUDA 12, oppure altrove con `CTRANSLATE2=source`.

Parakeet (`STT_BACKEND=parakeet`) è `nvidia/parakeet-tdt-0.6b-v3`: 600M parametri, circa 2,4 GB di pesi, 25 lingue europee. Rileva la lingua da solo e non accetta alcun argomento `language`, cosa che `GET /api/models` segnala come `accepts_language: false`. Richiede un'immagine costruita con `PARAKEET=true`.

#### Più modelli

`STT_MODELS` carica all'avvio più modelli di trascrizione, ciascuno con il proprio pool, e lascia che ogni richiesta ne scelga uno con `model`. Le voci sono separate da virgole nella forma `backend:model[@pool]`:

```bash
STT_MODELS=whisper:turbo@2,whisper:small.en@1,parakeet:nvidia/parakeet-tdt-0.6b-v3@1
STT_DEFAULT_MODEL=turbo    # the model a request without `model` gets; empty means the first entry
```

La scelta avviene solo tra i modelli caricati all'avvio: una richiesta non provoca mai un download né un caricamento, e un modello non caricato viene rifiutato con `400`. Ogni modello in elenco occupa memoria finché il server resta attivo, all'incirca `workers x (pool x model size)` sommato sull'elenco, più il diarizzatore. `turbo@2,small@1,parakeet@1` su una GPU richiede circa 12 + 2 + 3 = 17 GB per processo. Con gunicorn ogni worker sync gestisce una richiesta alla volta, quindi assegna `@1` a ogni voce e scala con `GUNICORN_WORKERS`. Una voce senza `@pool` riceve `STT_POOL_SIZE`, che fuori da Docker vale 8, quindi scrivi `@N` in modo esplicito. Caricare più modelli grandi richiede più tempo che caricarne uno, quindi aumenta `STT_HEALTH_START_PERIOD` in `.env` (lo `start_period` dell'healthcheck, predefinito `60s`) se il container viene segnato come unhealthy durante l'avvio.

Con `STT_MODELS` vuoto, `STT_BACKEND`, `WHISPER_MODEL` e `PARAKEET_MODEL` scelgono l'unico modello come prima e il server carica esattamente ciò che caricava prima; le risposte guadagnano solo dei campi. Quando è impostato, queste variabili non decidono più cosa viene caricato. In Docker, metti `STT_MODELS` e `STT_DEFAULT_MODEL` nel `.env`, non nel blocco `environment:` del compose, che sovrascrive il `.env`. Una voce Parakeet richiede comunque un'immagine costruita con `PARAKEET=true`, e il server si rifiuta di avviarsi con un backend sconosciuto, con gli stessi pesi elencati due volte (`turbo` e `large-v3-turbo`) o con un `STT_DEFAULT_MODEL` che non è nell'elenco. Un modello indicato come percorso di file viene servito con il nome del file senza `.pt`, così il percorso non arriva mai a un client. `STT_DEFAULT_MODEL` può indicare una voce del genere con quel nome o con il percorso esattamente come è scritto in `STT_MODELS`, e le sue lingue sono quelle del checkpoint indicato dal nome del file: `/models/large-v3.pt` conosce ciò che conosce `large-v3`. Due voci che verrebbero servite con lo stesso nome (`/a/model.pt` e `/b/model.pt`), o una voce servita con il nome di un backend (`/models/parakeet.pt`), fermano il server all'avvio.

**Diarizzazione** - `nvidia/Nemotron-3-Diarization`, 100M parametri, circa 400 MB di pesi. Dice chi ha parlato e quando, fino a otto parlanti, e non produce testo in nessuna lingua. Richiede un'immagine costruita con `DIARIZE=true` e `DIARIZE_ENABLED=true` in esecuzione, ed è documentato solo per GPU NVIDIA.

Nessuno di questi tiene conto delle sovrapposizioni: dove due persone parlano insieme, la trascrizione contrassegna l'intervallo invece di separare le voci. Il modello di NVIDIA per questo caso viene distribuito solo come checkpoint NeMo, che non è installabile con la build CUDA di PyTorch di questo progetto.

### Avvio rapido (Docker)

Il modo più semplice per eseguire il server è con Docker. I file dei modelli vengono memorizzati nella cache in `./models` sull'host, così sopravvivono alle ricostruzioni del container.

```bash
git clone https://github.com/wachawo/speech-to-text.git
cd speech-to-text

docker compose up --build                              # GPU (CUDA 13.0)
docker compose -f docker-compose-cpu.yml up --build    # CPU only
```

Una scheda Pascal come la Tesla P40 usa lo stesso file compose e lo stesso container `stt_server`: CUDA 13 non contiene più kernel per essa, quindi il suo `.env` sceglie una build per CUDA 12.6 e Whisper in fp32 con il blocco Pascal di `.env.example`. Dettagli in [docs/DEPLOY.md](DEPLOY.md).

La build GPU richiede `nvidia-container-toolkit` sull'host, e il file compose richiede la GPU tramite CDI, quindi l'host ha bisogno anche di una specifica CDI. Generala una volta, e di nuovo dopo ogni aggiornamento del driver:

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```

L'immagine GPU è costruita sulla base CUDA multi-architettura e funziona su x86_64 e su aarch64, compresa NVIDIA GB10 (DGX Spark).

La diarizzazione e Parakeet sono opzionali e vengono inclusi nell'immagine solo se richiesti. Imposta in `.env` gli interruttori di build e quelli di esecuzione:

```bash
DIARIZE=true            # build: install the diarization backend
DIARIZE_ENABLED=true    # run: serve /api/diarize and /api/transcript
PARAKEET=true           # build: install the Parakeet backend
STT_BACKEND=parakeet    # run: transcribe with Parakeet instead of Whisper
FASTER_WHISPER=true     # build: install the faster-whisper backend (x86_64 CUDA 12, or CTRANSLATE2=source)
```

poi ricostruisci con `docker compose up -d --build`. L'esercizio su un server - aggiornamenti, rollback, certificati, dipendenze - è descritto in [docs/DEPLOY.md](DEPLOY.md). I due errori sono diversi di proposito. Abilitare la diarizzazione su un'immagine costruita senza di essa fa rispondere `503` alle rotte di diarizzazione e continua a trascrivere. Scegliere `STT_BACKEND=parakeet` su un'immagine costruita senza Parakeet ferma il server all'avvio con la dipendenza mancante nel log: un servizio di trascrizione che non può trascrivere non dovrebbe dichiararsi in salute, e ripiegare in silenzio su Whisper servirebbe un modello diverso da quello configurato. La prima esecuzione scarica ogni modello in `./models`: Whisper e, se abilitati, circa 2,4 GB per Parakeet e 400 MB per il diarizzatore.

### Interfaccia web

`docker compose up` avvia anche `stt_www`, un container nginx che serve l'interfaccia del browser e inoltra `/api/` al server, così interfaccia e API condividono un unico indirizzo. Ascolta su una sola porta, `STT_WWW_PORT` (predefinita `5053`), in https a meno che non sia impostato `STT_WWW_SCHEME=http`.

Apri `https://<host>:5053`. **TRANSCRIBE** ha tre sorgenti. **FILE** carica un file audio. **DEVICE** trascrive in tempo reale da un ingresso audio: un microfono o delle cuffie con microfono, una sorgente `Monitor of ...` su Linux che porta tutto ciò che viene riprodotto da altoparlanti o cuffie, oppure, nei browser Chromium, `Tab or screen audio` per ciò che viene riprodotto in una scheda del browser, o nell'intero sistema dove il sistema operativo lo consente. **STREAM** accetta l'indirizzo di uno stream o di un file remoto - radio via internet, HLS, RTMP, RTSP, SRT - e il server lo legge da sé. In ogni caso il risultato compare sotto il modulo come testo semplice oppure, con la diarizzazione abilitata, come un blocco per frase con il suo parlante e il suo tempo, ogni parlante nel proprio colore e contrassegnate le frasi in cui due persone hanno parlato insieme; una frase in tempo reale compare circa un secondo dopo che il parlante fa una pausa. Il risultato può essere copiato o scaricato come TXT o JSON, e ogni sorgente conserva il suo ultimo risultato mentre guardi un'altra schermata. FILE ha anche una modalità **Turns**, `POST /api/diarize` da solo: chi ha parlato e quando, disegnato come una timeline con una corsia per parlante e contrassegnati i tratti in cui due persone parlano insieme. Con più modelli caricati (`STT_MODELS`), un selettore del modello accanto a modalità e lingua sceglie il modello per tutte e tre le sorgenti, FILE, DEVICE e STREAM, alimentato da `GET /api/models`, e l'elenco delle lingue segue il modello scelto; Turns non trascrive nulla e non invia alcun modello. **MODELS** mostra ciò che riporta `GET /api/models`. Quando `STT_TOKENS` è impostato, l'interfaccia chiede un token una sola volta e lo conserva nel browser.

I browser concedono i dispositivi audio solo a una pagina sicura, quindi attraverso la rete DEVICE richiede lo schema https; in http funziona solo su `http://localhost`. In https una semplice richiesta `http://` a quella porta viene reindirizzata a https, e il container crea un certificato autofirmato in `./data/certs` al primo avvio; mettici un vero `stt.crt` e un vero `stt.key` per sostituirlo. L'interfaccia non ha fase di build né CDN: Vue 2 e le sue librerie sono incluse in `www/vendor`, così funziona anche su una macchina senza accesso a internet.

### API HTTP

Una volta che il server è attivo, controlla il suo stato e invia un file audio per la trascrizione.

```bash
curl localhost:5051/api/health

curl -X POST localhost:5051/api/stt \
  -F file=@speech.mp3

curl -X POST 'localhost:5051/api/stt?language=ru' \
  -H 'Content-Type: audio/wav' \
  --data-binary @speech.wav
```

`GET /api/health` restituisce lo stato dei pool. I campi `pool_size` e `available` di primo livello descrivono il modello predefinito, quello che attende una richiesta senza `model`; `available` che scende a 0 significa che tutte le sue istanze sono occupate. `models` riporta ogni modello caricato per id:

```json
{ "status": "ok", "pool_size": 2, "available": 1, "diarize": false, "default_model": "turbo",
  "models": { "turbo": { "backend": "whisper", "pool_size": 2, "available": 1 },
              "nvidia/parakeet-tdt-0.6b-v3": { "backend": "parakeet", "pool_size": 1, "available": 1 } } }
```

Quando `STT_TOKENS` è impostato, `default_model` e `models` compaiono solo nella risposta a una richiesta con un token valido: come `GET /api/models`, descrivono la configurazione del server. Un healthcheck senza token riceve comunque `status`, `pool_size`, `available` e `diarize`.

`GET /api/health?deep=1` fa inoltre passare un secondo di silenzio attraverso ogni modello caricato, uno alla volta, e riporta ciascuno come `ok`, `busy` (nessuna istanza si è liberata entro cinque secondi) o `failed`: ogni modello di trascrizione con il suo id in `deep.models`, `deep.transcriber` come il peggiore di essi e `deep.diarizer` quando la diarizzazione è abilitata. Risponde `503` se qualcuno è fallito. Costa lavoro di GPU, quindi finché `STT_TOKENS` è impostato richiede un token; il controllo semplice resta aperto per i controlli di integrità dei container.

`GET /metrics` espone metriche Prometheus: richieste per rotta e stato, la loro durata, risposte di errore per categoria, dimensioni dei pool e istanze libere, sessioni in tempo reale attive e avviate, segmenti scartati dal rilevatore di voce e audio in tempo reale abbandonato da una sessione rimasta indietro. I gauge `stt_pool_*` senza etichette descrivono il modello predefinito e il diarizzatore; `stt_model_pool_size` e `stt_model_pool_available` riportano ogni modello caricato, con le etichette `model` e `backend`. Per ogni modello di trascrizione ci sono anche due istogrammi e un contatore: `stt_model_inference_seconds` (etichette `model` e `backend`) misura quanto ha impiegato ogni chiamata al modello per trascrivere il suo audio, `stt_model_wait_seconds` (etichetta `model`) quanto ha atteso ogni prestito per un'istanza libera, e `stt_model_wait_timeouts_total` (etichetta `model`) conta le attese scadute - un 503 dopo `STT_QUEUE_TIMEOUT`, o una sessione in tempo reale o un job che ha atteso troppo; la sonda del controllo di salute approfondito non è contata in nessuno dei due. Entrambi gli istogrammi usano i bucket 0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.4, 0.5, 0.75, 1, 2.5, 5, 10, 30, 60 e 120 secondi, fini sotto il secondo perché le frasi brevi restino distinguibili. Come health non richiede token, e `stt_www` non lo inoltra: interroga direttamente `STT_PORT`. Sempre come health, con `STT_TOKENS` impostato le serie per modello compaiono solo in una raccolta che invia un token valido, perché nominano i modelli; senza token i due gauge dei pool restano vuoti e gli istogrammi di latenza e il contatore delle attese scadute non compaiono affatto. Sotto gunicorn ogni worker conta per sé.

`POST /api/stt` accetta un campo `multipart/form-data` chiamato `file`, oppure un body `audio/*` grezzo. Un `model` facoltativo (query string o campo del modulo) sceglie uno dei modelli caricati: il suo id, un alias (`large-v3-turbo`, `parakeet-tdt-0.6b-v3`), la forma `backend:model` o il solo nome di un backend, che indica il modello predefinito se appartiene a quel backend e altrimenti il primo modello di quel backend. Senza `model` risponde il modello predefinito. Un `language` facoltativo (query string o campo del modulo) sostituisce il valore predefinito del server per quella richiesta; `auto` attiva il rilevamento automatico. In caso di successo restituisce il testo, i secondi trascorsi, il modello che ha trascritto e la lingua: il codice che Whisper ha rilevato o usato (sempre `en` per un modello solo inglese), oppure `null` per Parakeet, che non lo riporta.

```bash
curl -X POST 'localhost:5051/api/stt?model=turbo&language=en' -F file=@speech.mp3
```

```json
{ "text": "transcribed text", "elapsed": 1.23, "model": "turbo", "language": "en" }
```

La lingua può essere indicata come codice (`ru`) o con il suo nome inglese (`russian`); qualsiasi valore che il modello non conosce viene rifiutato con `400` invece di fallire a metà trascrizione. `GET /api/models` elenca ciò che conosce ogni modello. Quanto sia rigoroso il controllo di `language` dipende dal modello e dal fatto che la richiesta lo abbia nominato:

| Modello | `language` accettato | Richiesta senza `model` | Richiesta con `model` |
| --- | --- | --- | --- |
| Whisper multilingue | un codice o nome inglese del suo elenco | `400 Unsupported language` fuori dall'elenco | lo stesso |
| Whisper solo inglese (`.en`) | `en` e `auto` | un altro codice noto viene trascritto come inglese | `400 Unsupported language` |
| Parakeet | nessuno, rileva la lingua da solo | qualsiasi valore viene accettato e ignorato | un codice del suo elenco, altrimenti `400` |

Parakeet accetta solo codici, non nomi inglesi, e può tralasciare senza segnalarlo il parlato di cui non è sicuro: in una registrazione multilingue può non restituire nulla per la lingua minoritaria.

Un percorso di file Whisper il cui nome non corrisponde a nessun checkpoint noto, come un fine-tune in `/models/my-large-v3-finetune.pt`, ha un elenco di lingue soltanto dedotto da quel nome, quindi una richiesta senza `model` gli passa qualsiasi codice noto, come sempre; una richiesta che lo nomina viene ancora verificata sull'elenco dedotto.

Gli errori `400` di queste due opzioni sono `Invalid model` (nessun backend conosce il nome), `Model not loaded` (un modello reale che questo server non ha caricato), `Invalid language` (non è affatto una lingua) e `Unsupported language` (una lingua reale che il modello scelto non accetta). Tutti e quattro arrivano prima che l'audio venga decodificato.

`GET /api/models` indica ciò che questo server offre, così un client non deve tirare a indovinare. Ogni modello caricato ha una propria riga, così come ogni trascrittore senza nulla di caricato (`selectable: false`) e il diarizzatore. Ogni riga porta il proprio elenco di lingue, perché gli insiemi divergono davvero e un elenco unito sarebbe sbagliato per ciascun modello preso singolarmente.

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

`id` è ciò che una richiesta passa come `model`, ed esattamente una riga ha `default: true`: il suo id è `default_model` e il suo backend è il `default` di primo livello. `pool_size` e `available` descrivono il pool di quel modello. `status` è `loaded` quando delle istanze sono state caricate nel suo pool, libere o occupate, `installed` quando i pesi sono sul disco ma non è ancora stato caricato nulla, e `absent` altrimenti. Un backend configurato ma non installato risponde `absent` e nient'altro; il motivo finisce nel log. `accepts_language` dice se `?language=` ha un significato per quel backend. Il diarizzatore riporta `null` invece di un elenco di lingue vuoto, perché non produce testo in nessuna lingua.

Il client a riga di comando legge lo stesso endpoint:

```bash
python3 stt_client.py --list
```

`POST /api/diarize` risponde a **chi ha parlato e quando**, e a nient'altro: restituisce intervalli temporali con un numero di parlante, mai il testo. È disattivato a meno che `DIARIZE_ENABLED` non sia impostato su un'immagine costruita con `DIARIZE=true`; in caso contrario risponde `503`.

```bash
curl -X POST localhost:5051/api/diarize -F file=@meeting.wav
```

```json
{ "segments": [ { "speaker": 0, "start": 0.51, "end": 12.62 },
                { "speaker": 1, "start": 12.20, "end": 19.04 } ], "speakers": 2, "elapsed": 1.23 }
```

Due precisazioni su questi numeri. I turni possono sovrapporsi, perché ogni canale di parlante viene valutato in modo indipendente, quindi due persone che parlano contemporaneamente producono due turni che coprono gli stessi secondi. E le etichette sono posizioni all'interno di questa singola registrazione, ordinate in base a chi ha parlato per primo: non sono identità, e la stessa persona riceve un numero diverso nella richiesta successiva. Dare un nome a un parlante richiede una fase di registrazione vocale che questo servizio non prevede. Vengono distinti al massimo otto parlanti.

Sono disponibili tre backend di trascrizione. **Whisper** è quello predefinito e accetta un `language`. **Parakeet** (`nvidia/parakeet-tdt-0.6b-v3`) copre 25 lingue europee, rileva la lingua da solo e quindi non accetta alcun argomento `language`, cosa che `GET /api/models` segnala come `accepts_language: false`. Richiede un'immagine costruita con `PARAKEET=true`. Sceglilo per l'intero server con `STT_BACKEND=parakeet`, oppure caricalo accanto a Whisper tramite `STT_MODELS` e sceglilo per ogni richiesta con `model`. Una richiesta sceglie sempre e solo tra i modelli caricati all'avvio, e ogni modello caricato tiene i propri pesi in ogni worker, quindi la memoria è il numero di worker moltiplicato per la somma dei pool - tranne per Parakeet e faster-whisper, i cui pesi vengono caricati una volta per worker qualunque sia il pool.

Parakeet decodifica insieme le richieste concorrenti, come fa faster-whisper: ciò che è in attesa quando la GPU si libera entra nel batch successivo, e una richiesta isolata non aspetta nulla. `@N` su una voce Parakeet è il numero di richieste che possono stare in quel batch, non un numero di copie, quindi `parakeet:nvidia/parakeet-tdt-0.6b-v3@32` tiene una sola copia da 2,4 GB. L'audio più lungo di 30 s viene decodificato da solo. Un batch che esaurisce la memoria della GPU, con l'uno o l'altro backend, viene decodificato in due metà, e così via fino a una singola richiesta, invece di far fallire tutte le richieste che contiene, e Parakeet restituisce la memoria tenuta in cache da PyTorch dopo ogni batch, così che CTranslate2 accanto possa usarla. Ogni frase ottiene esattamente ciò che otterrebbe da sola: su 246 frasi di LibriSpeech, batch da 1, 8 e 32 hanno dato gli stessi token della decodifica precedente al batching. Sulla GB10 un processo serviva 15 frasi brevi al secondo una alla volta e 46-54 con da 16 a 48 richieste in corso, contro le 10 di prima a qualsiasi livello di concorrenza.

**faster-whisper** esegue gli stessi checkpoint di Whisper su CTranslate2 e decodifica insieme le richieste concorrenti: ciò che è in attesa quando la GPU si libera entra nel batch successivo, con un solo passaggio dell'encoder e una sola beam search per tutte, e una richiesta isolata non aspetta nulla. Caricalo con `STT_MODELS=faster-whisper:large-v3@32` e sceglilo con `model=faster-whisper`. Per questo backend `@N` non è un numero di copie: i pesi vengono caricati una volta per processo, e `@N` è il numero di richieste che possono stare insieme nel batch. L'audio più lungo di 30 s viene decodificato da solo, una finestra dopo l'altra. Accetta `language`, `prompt` e `WHISPER_BEAM_SIZE` come Whisper, e `verbose_json` riporta gli stessi campi per segmento, compresi `avg_logprob` e `no_speech_prob`. `FASTER_WHISPER_COMPUTE_TYPE` sceglie la precisione; con un tipo `int8` il risultato di una frase può dipendere da quali altre frasi hanno condiviso il suo batch, perché CTranslate2 quantizza insieme le attivazioni del batch, mentre `float16` e `float32` danno a ogni frase ciò che otterrebbe da sola. Richiede un'immagine costruita con `FASTER_WHISPER=true`. CTranslate2 distribuisce build CUDA solo per x86_64 e CUDA 12, con kernel da sm_53 in su, quindi da PyPI l'immagine deve essere una build x86_64 per CUDA 12 (il gruppo di build arg `CUDA_IMAGE`); altrove, come su una GB10 aarch64 o su una Tesla M40 Maxwell, `CTRANSLATE2=source` lo compila nell'immagine per le architetture indicate in `CTRANSLATE2_CUDA_ARCHES` (vedi [docs/DEPLOY.md](DEPLOY.md)). La build rifiuta un'immagine che non può eseguirlo. Sulla GB10 ha dato lo stesso testo di openai-whisper ma nessun guadagno di velocità, quindi la GB10 resta su openai-whisper. Un server non può caricare uno stesso checkpoint con entrambi i backend Whisper: verrebbero serviti con lo stesso id.

Nessuno dei tre backend tiene conto delle sovrapposizioni. Il modello di NVIDIA che gestisce il parlato sovrapposto viene distribuito solo come checkpoint NeMo, e NeMo vincola una versione di PyTorch diversa da quella della build CUDA di questo progetto, quindi qui non è installabile.

`POST /api/transcript` risponde a **chi ha detto cosa**: esegue la diarizzazione e la trascrizione sullo stesso audio e le unisce in base al tempo. Richiede che la diarizzazione sia abilitata, altrimenti risponde `503`. Accetta gli stessi `model` e `language` di `/api/stt` e indica in `model` il modello che ha trascritto.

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

`turns` è l'output grezzo del diarizzatore e `segments` è la giunzione dei due, tenuti separati così che un client che non si fida dell'attribuzione possa comunque vedere ciò che ha detto il diarizzatore. `text` è la trascrizione semplice, identica a quella che `/api/stt` restituisce per lo stesso file. Una frase che nessun turno copre mantiene `"speaker": null` invece di essere assegnata a quello più vicino.

`overlap` contrassegna una frase durante la quale stava parlando anche qualcun altro. NVIDIA afferma esplicitamente che abbinare un modello convenzionale a parlante singolo alla diarizzazione non equivale a un modello costruito per il parlato sovrapposto: un intervallo temporale estratto contiene comunque ogni voce che vi si sovrappone, quindi quelle frasi possono fondersi tra loro oppure selezionare le parole del parlante sbagliato. Considera un segmento contrassegnato con `overlap` come il punto in cui la trascrizione è meno affidabile.

**Le registrazioni lunghe passano da un job.** `POST /api/jobs` accetta le stesse forme di corpo di `/api/stt`, fino a `JOB_MAX_CONTENT_LENGTH_MB` (1 GB), più un `mode`: `text` (il predefinito), `speakers` (il risultato di `/api/transcript`) o `turns` (il risultato di `/api/diarize`). Risponde subito `202` con l'id del job e una `Location` da interrogare:

```bash
curl -F file=@meeting.mp3 'localhost:5051/api/jobs?mode=speakers&language=ru'
curl localhost:5051/api/jobs/1f0c3a9e7d2b4c85
```

```json
{ "id": "1f0c3a9e7d2b4c85", "status": "done", "mode": "speakers", "model": "turbo", "position": null, "seconds": 1801.6,
  "result": { "segments": ["..."], "turns": ["..."], "speakers": 4, "text": "...", "seconds": 1801.6, "model": "turbo" } }
```

`status` passa per `queued` (con la sua `position`), `running`, poi `done` con il `result`, oppure `failed` con una categoria `error`. `GET /api/jobs` li elenca e `DELETE /api/jobs/<id>` ne rimuove uno che non è in esecuzione. Un job elabora il file a pezzi di circa un minuto, tagliati sulle pause, e restituisce il modello tra un pezzo e l'altro, così le richieste brevi continuano a ricevere risposta mentre è in corso: una registrazione di 30 minuti ha richiesto 107 s sulla GPU del deploy, e le richieste di telefonate inviate nel frattempo hanno richiesto al massimo 10 s. La diarizzazione percorre l'intero file nella modalità streaming del modello, così un parlante mantiene lo stesso numero dal primo all'ultimo minuto. I job sono file sotto `JOBS_DIR`, quindi sopravvivono a un riavvio, e quelli terminati vengono rimossi dopo `JOB_RETENTION_HOURS`. Un job `text` o `speakers` accetta `model` e `language` come `/api/stt` e mantiene quel modello: il job e il suo risultato lo indicano, e un job il cui modello non è più caricato dopo un riavvio fallisce con `Model not loaded`. Un job `turns`, come `/api/diarize`, non accetta `model`.

`/api/stream` è un WebSocket per la **trascrizione in tempo reale**: l'audio entra man mano che viene registrato, e ogni frase torna circa un secondo dopo che il parlante fa una pausa. I messaggi di testo JSON trasportano il controllo, i messaggi binari trasportano l'audio:

1. Il client invia `{"type": "start", "model": "turbo", "language": "ru", "diarize": true, "token": "<token>"}`. Tutti i campi tranne `type` sono opzionali. `model` sceglie uno dei modelli caricati come fa `model` su `/api/stt`, e la lingua viene verificata rispetto a quel modello; senza di esso serve il modello predefinito e la lingua viene verificata soltanto per capire se è una lingua, come sempre, quindi un codice che il modello predefinito non conosce fallisce quando si trascrive una frase. `token` è il modo in cui un browser si autentica, dato che non può impostare header su un WebSocket; gli altri client possono invece inviare `Authorization: Bearer <token>` durante l'handshake.
2. Il server risponde `{"type": "ready", "sample_rate": 16000, "backend": "whisper", "model": "turbo", "language": "ru", "diarize": true, "source": "client"}`.
3. Il client invia PCM grezzo - 16 bit con segno, little-endian, mono, 16 kHz - come messaggi binari di qualsiasi dimensione, al ritmo con cui viene registrato, e `{"type": "stop"}` quando ha finito. Un file inviato più velocemente del tempo reale resta indietro per scelta progettuale e perde frasi (vedi `skipped` più sotto); un file va in un job.
4. Il server invia un `segment` per ogni frase, `progress` circa una volta al secondo, `skipped` con i secondi di audio scartati se la sessione accumula più di due minuti di ritardo, e `done` prima di chiudere:

```json
{ "type": "segment", "id": 3, "start": 6.88, "end": 8.2, "text": "This is the second speaker.", "speaker": 1, "overlap": false }
{ "type": "progress", "seconds": 12.3 }
{ "type": "done", "segments": 10, "seconds": 21.87, "elapsed": 22.08 }
```

L'audio può anche arrivare da altrove. Con `"source": "url", "url": "https://..."` nel messaggio di avvio il client non invia alcun audio: il server legge lo stream a quell'indirizzo tramite ffmpeg finché non termina o il client invia `stop`. Funzionano radio via internet, HLS, RTMP, RTSP e SRT; lo schema deve essere `http`, `https`, `rtmp`, `rtmps`, `rtsp` o `srt`. Ciò che una sorgente dal vivo ha già accumulato viene preso subito, e il resto al ritmo proprio della sorgente, così un file remoto arriva come arriverebbe una trasmissione.

Poiché così il server va a leggere un indirizzo scelto da un client, la funzione è delimitata. ffmpeg può usare solo protocolli di rete, quindi né un URL né una playlist possono fargli leggere un file locale, e nulla può metterlo in ascolto: le modalità SRT `listener` e `rendezvous` e qualsiasi parametro `listen` vengono rifiutati. Un indirizzo che è il server stesso o che vi si risolve (loopback), un indirizzo link-local come il servizio di metadati cloud a `169.254.169.254`, oppure `0.0.0.0` viene rifiutato con `Invalid stream URL`; il controllo avviene all'avvio della sessione, e ffmpeg segue comunque redirect e playlist. Una pagina di un altro sito non può avviarne una (`Forbidden`): i browser non applicano CORS ai WebSocket, quindi il socket verifica che l'origine della pagina sia questo host o compaia in `CORS_ORIGINS`. Al massimo quattro sorgenti URL girano contemporaneamente in ciascun processo del server (`Service Unavailable` oltre questo limite), quindi gunicorn con più worker ne consente altrettante per worker, e il log registra ogni indirizzo senza credenziali né query string. Può comunque raggiungere host sulla rete del server stesso, ed è proprio questo lo scopo per una telecamera e il motivo per impostare `STT_TOKENS` su un server raggiungibile da altri.

Un errore è un singolo `{"type": "error", "error": "<category>", "request_id": "..."}` seguito da una chiusura, con le categorie di errore HTTP più `Invalid start message`, `Invalid audio frame`, `Invalid stream URL`, `Stream source failed` e `Forbidden`.

Una frase termina a una pausa di 0,6 s, dove il diarizzatore sente un parlante passare la parola a un altro (con `diarize`, perché le persone che si rispondono lasciano spesso meno di 0,6 s), oppure nel suo punto più silenzioso una volta superati i 15 s, e viene trascritta da sola con un modello preso in prestito dallo stesso pool degli upload, così un pool occupato ritarda le frasi in tempo reale invece di farle fallire. Con `diarize`, il diarizzatore funziona in modalità streaming e porta con sé una cache dei parlanti da un blocco all'altro, così un parlante mantiene lo stesso numero per tutta la sessione. Il socket esiste quando il server gira sotto uvicorn - `python3 stt_server.py`, il predefinito in Docker, oppure gunicorn con `GUNICORN_WORKER_CLASS=uvicorn_worker.UvicornWorker` che serve `stt_server:asgi_app` - e non con il server di debug di Flask né con i worker sync predefiniti di gunicorn, che non parlano WebSocket.

**Viene restituito solo il testo parlato.** Dove non c'è parlato - un bip, musica, rumore, il tono di libero, persino silenzio digitale - Whisper risponde con i titoli di coda dei video sottotitolati da cui ha imparato (un credito russo "sottotitoli a cura di DimaTorzok", "continua...", "Grazie per la visione."), e lo fa con piena sicurezza: sul corpus di test il suo stesso `no_speech_prob` era 0,00 anche sul silenzio. Per questo ogni endpoint fa passare sull'audio un rilevatore di voce, Silero VAD, e scarta un segmento trascritto che cade per lo più fuori dal parlato rilevato, oltre a qualsiasi segmento che sia un'intera riga di titoli dei sottotitoli. Con Parakeet, i cui segmenti sono singole parole, si conserva una parola che si sovrappone al parlato rilevato o ne dista al massimo 0,3 s. Su un corpus di nove registrazioni senza parlato questo ha eliminato ogni riga del genere mantenendo ogni frase delle registrazioni con parlato. Una registrazione in cui non si dice nulla ora risulta come testo vuoto. Nello stream in tempo reale una frase senza parlato rilevato non viene nemmeno inviata al modello. Il rilevatore gira sulla CPU e aggiunge circa un secondo ogni tre minuti di audio. Lì le richieste concorrenti non si aspettano a vicenda: ciascuna prende in prestito la propria istanza, fino a una per ogni CPU su cui il processo può girare, a circa 9 MB l'una. `SPEECH_GATE=false` ripristina il comportamento precedente.

Gli upload sono limitati a `MAX_CONTENT_LENGTH_MB` (10 MB per il server da solo, 100 MB nella configurazione Docker); un corpo più grande restituisce `413`.

Gli errori sono uniformi: `error` riporta una categoria generica e `request_id` correla la risposta con il log del server, dove viene registrata l'eccezione completa.

```json
{ "error": "Invalid audio data", "request_id": "a1b2c3d4e5f6" }
```

Quando `STT_TOKENS` è impostato, ogni rotta tranne `GET /api/health` deve includere `Authorization: Bearer <token>`; `GET /api/health` resta aperto, così i controlli di integrità continuano a funzionare.

### API compatibile con OpenAI

`POST /v1/audio/transcriptions` e `GET /v1/models` seguono l'API audio di OpenAI, quindi qualsiasi SDK di OpenAI funziona non appena il suo `base_url` punta a `http://<host>:<port>/v1` e la sua chiave API è uno degli `STT_TOKENS` (una stringa qualsiasi con l'autenticazione disattivata).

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

La richiesta è `multipart/form-data` con `file` e passa esattamente per lo stesso percorso di `/api/stt`: stesso token, stesso limite di dimensione, stessa conversione, stesso filtro del parlato e stessa attesa di un'istanza libera (`STT_QUEUE_TIMEOUT`). Un WAV PCM a 16 bit, mono, 16 kHz viene passato senza decodifica, tutto il resto viene decodificato e convertito a 16 kHz mono tramite pydub, come su `/api/stt`.

- `model` è uno degli id elencati da `GET /v1/models` (gli stessi di `/api/models`), un alias o il nome di un backend, esattamente come su `/api/stt`; se assente o vuoto vale il modello predefinito. I nomi propri di OpenAI come `whisper-1` sono rifiutati con `Invalid model`.
- `language` viene verificato rispetto al modello scelto come su `/api/stt`; Parakeet lo accetta e lo ignora.
- `prompt` diventa il prompt iniziale di Whisper. openai-whisper ne conserva solo gli ultimi 223 token e lo usa per i primi 30 s di audio. Parakeet non accetta prompt e lo ignora. Un prompt che contiene un token speciale di Whisper come `<|endoftext|>` viene rifiutato con un 400, qualunque sia il modello. Il prompt non viene mai scritto nel log.
- `temperature` può solo mancare o valere `0`: la decodifica è deterministica a temperatura 0.
- `response_format` è `json` (predefinito, `{"text": ...}`), `text` (un corpo di testo semplice) o `verbose_json`; `srt` e `vtt` sono rifiutati. `timestamp_granularities[]` può chiedere solo `segment`.

`verbose_json` contiene `task`, `language` (il nome completo in minuscolo riportato da Whisper, ad esempio `english`, oppure `null` per Parakeet, che non ne riporta), `duration` in secondi, `text` e `segments`. I segmenti di Whisper sono i suoi, con `id`, `seek`, `start`, `end`, `text`, `tokens`, `temperature`, `avg_logprob`, `compression_ratio` e `no_speech_prob`. Parakeet restituisce un solo segmento con `tokens` vuoto e i campi di confidenza a `null`, perché non ne produce.

Gli errori su ogni percorso `/v1`, compresi `401`, `404`, `405`, `413` e `500`, hanno la forma di OpenAI, con la stessa categoria come `message`; ogni risposta `/v1` riporta anche l'id della richiesta nell'header `X-Request-Id`. Gli errori di `/api/*` mantengono la propria forma.

```json
{ "error": { "message": "Invalid language", "type": "invalid_request_error", "param": "language",
             "code": "invalid_language", "request_id": "a1b2c3d4e5f6" } }
```

### Client a riga di comando

`stt_client.py` è un piccolo client per lavorare con il server e testarlo. Legge l'indirizzo del server e il token da `STT_URL` e `STT_TOKEN`.

```bash
python3 stt_client.py speech.mp3
python3 stt_client.py file1.wav file2.mp3 file3.ogg
python3 stt_client.py --model small.en --language en speech.mp3
python3 stt_client.py --list
```

`--model` e `--language` (anche come `--model=NAME`) vengono inviati solo se indicati, altrimenti vale il valore predefinito del server; ogni riga di risultato mostra il modello e la lingua usati dal server. `--list` stampa il modello predefinito e una riga per modello con lo stato, se una richiesta può sceglierlo, il pool e le lingue.

`--stream` riproduce un file verso `/api/stream` alla velocità del parlato e stampa ogni frase man mano che torna, con `--speakers` per l'attribuzione dei parlanti:

```bash
python3 stt_client.py --stream meeting.wav --speakers --model turbo --language ru
```

### Variabili d'ambiente

`.env` viene caricato sia dal server sia dal client tramite `python-dotenv`.

| Variable                | Default                 | Scopo                                              |
| ----------------------- | ----------------------- | -------------------------------------------------- |
| `STT_HOST`              | `127.0.0.1`             | indirizzo di bind; `0.0.0.0` accetta connessioni da altri host, e Docker lo imposta sempre |
| `STT_PORT`              | `5051`                  | porta del server                                   |
| `STT_POOL_SIZE`         | `8`                     | istanze per modello; valore predefinito di una voce di `STT_MODELS` senza `@pool` |
| `STT_QUEUE_TIMEOUT`     | `120`                   | secondi che una richiesta sincrona attende un'istanza libera del suo modello prima di `503` |
| `STT_KEEPALIVE_SECONDS` | `5`                     | secondi per cui una connessione HTTP inattiva resta aperta (uvicorn; `keepalive` di gunicorn) |
| `STT_TOKENS`            | (vuoto)                 | token validi separati da virgola; vuoto disabilita l'autenticazione |
| `STT_DEBUG`             | `false`                 | server di sviluppo di Flask con ricaricamento automatico (nessuna console del debugger, nessuno stream live) |
| `MAX_CONTENT_LENGTH_MB` | `10`                    | dimensione massima dell'upload in MB; un corpo più grande restituisce `413` |
| `CORS_ORIGINS`          | `*`                     | origini CORS consentite: `*` o un elenco separato da virgole |
| `GUNICORN_WORKERS`      | `4`                     | processi worker (solo gunicorn)                    |
| `GUNICORN_WORKER_CLASS` | `sync`                  | `uvicorn_worker.UvicornWorker` aggiunge `/api/stream` (solo gunicorn) |
| `LOG_LEVEL`             | `INFO`                  | livello di logging                                 |
| `LOG_ACCESS`            | `false`                 | registra le righe di access di uvicorn             |
| `WHISPER_MODEL`         | `small.en`              | nome del modello Whisper (es. `small.en`, `turbo`) quando `STT_MODELS` è vuoto |
| `WHISPER_LANGUAGE`      | `en`                    | lingua predefinita di ogni modello Whisper |
| `WHISPER_BEAM_SIZE`     | `1`                     | ampiezza del beam di Whisper; `1` è greedy, un beam più ampio è più lento e un po' più preciso |
| `WHISPER_FP16`          | `true`                  | mezza precisione su CUDA; `false` sulle schede Pascal (Tesla P40), che eseguono fp16 a 1/64 della velocità |
| `WHISPER_DOWNLOAD_ROOT` | `models`                | directory della cache dei modelli (`/opt/models` in Docker) |
| `COMPUTE_TYPE`          | `auto`                  | `cpu`, `cuda`, oppure `auto`                       |
| `STT_BACKEND`           | `whisper`               | backend di trascrizione: `whisper`, `parakeet` o `faster-whisper` quando `STT_MODELS` è vuoto |
| `STT_MODELS`            | (vuoto)                 | più modelli affiancati: `backend:model[@pool]`, separati da virgole |
| `STT_DEFAULT_MODEL`     | (vuoto)                 | modello di una richiesta senza `model`; vuoto significa la prima voce di `STT_MODELS` |
| `PARAKEET_MODEL`        | `nvidia/parakeet-tdt-0.6b-v3` | id del modello Parakeet                       |
| `PARAKEET_DOWNLOAD_ROOT`| `models`                | directory della cache del modello Parakeet         |
| `FASTER_WHISPER_COMPUTE_TYPE` | `auto`          | tipo di calcolo CTranslate2 dei modelli `faster-whisper`: `auto`, `int8_float16`, `int8`, `float32`, ... |
| `DIARIZE_ENABLED`       | `false`                 | abilita `POST /api/diarize` (richiede un'immagine `DIARIZE=true`) |
| `DIARIZE_MODEL`         | `nvidia/Nemotron-3-Diarization` | id del modello di diarizzazione                    |
| `DIARIZE_POOL_SIZE`     | `1`                     | istanze di diarizzazione precaricate               |
| `DIARIZE_DOWNLOAD_ROOT` | `models`                | directory della cache del modello di diarizzazione |
| `DIARIZE_THRESHOLD`     | `0.5`                   | probabilità di attività del parlante contata come voce |
| `JOBS_DIR`              | `recs/jobs`             | dove i job tengono upload, record e risultato       |
| `JOB_MAX_CONTENT_LENGTH_MB` | `1024`              | dimensione massima dell'upload di un job in MB      |
| `JOB_RETENTION_HOURS`   | `24`                    | ore dopo le quali i job terminati vengono rimossi   |
| `SPEECH_GATE`           | `true`                  | scarta il testo trascritto che nessuno ha pronunciato (rilevatore di voce) |
| `STT_UID`, `STT_GID`    | (`stt` dell'immagine, 1001) | utente dell'host proprietario di `models/`, `logs/`, `recs/` (Docker) |
| `HF_HUB_OFFLINE`        | `0`                     | `1` una volta messi in cache i modelli: nessuna richiesta all'hub all'avvio |
| `CUDA_IMAGE`, `CUBLAS_PACKAGE`, `TORCH_VERSION`, `TORCH_CUDA`, `TORCH_ARCHES` | CUDA 13.0 | build CUDA dell'immagine GPU (compose); una scheda Pascal le imposta tutte e cinque, vedi `.env.example` |
| `CTRANSLATE2`, `CTRANSLATE2_BUILD_IMAGE`, `CTRANSLATE2_VERSION`, `CTRANSLATE2_CUDA_ARCHES` | `wheel` | `source` compila CTranslate2 per faster-whisper nell'immagine, per quelle architetture CUDA (compose); vedi docs/DEPLOY.md |
| `TZ`                    | `America/New_York`      | fuso orario dei container (compose) |
| `OMP_NUM_THREADS`, `MKL_NUM_THREADS` | `1`        | thread CPU di torch; 1 è il più veloce per il rilevatore vocale (compose) |
| `STT_COMMAND`           | `python3 stt_server.py` | riga di comando del container del server, ad es. gunicorn (compose) |
| `STT_HEALTH_START_PERIOD` | `60s`                 | quanto l'healthcheck attende il caricamento dei modelli (compose) |
| `STT_WWW_PORT`          | `5053`                  | porta dell'interfaccia web (compose)                |
| `STT_WWW_SCHEME`        | `https`                 | schema dell'interfaccia web, `https` o `http` (compose) |
| `STT_URL`               | `http://localhost:5051` | client: URL base del server                        |
| `STT_TOKEN`             | (vuoto)                 | client: bearer token inviato al server             |

### Struttura del progetto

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

### Sviluppo

Devono essere presenti i pacchetti di sistema `ffmpeg` e `libsndfile1`. Installa le dipendenze di runtime e di sviluppo:

```bash
pip install -e ".[dev]"
pre-commit install
```

Il Makefile racchiude le attività comuni:

```bash
make run            # foreground: python3 stt_server.py
make start          # background: PID -> .stt_server.pid, logs -> logs/stt_server.log
make stop           # stop the background server
make gunicorn       # run via gunicorn
make test           # pytest
make lint           # pre-commit (black + ruff)
make typecheck      # mypy
```

Avviato così, il server ascolta solo su `127.0.0.1`. Imposta `STT_HOST=0.0.0.0` per accettare connessioni da altri host, e insieme `STT_TOKENS`; le immagini Docker ascoltano sempre su tutte le interfacce.

La suite di test sostituisce i backend dei modelli con degli stub, quindi viene eseguita in pochi secondi senza scaricare un modello né richiedere una GPU. Copre le route HTTP e le categorie di errore, la selezione del modello e il registro, la risoluzione della lingua, lo stream live e il suo taglio in frasi, i job per le registrazioni lunghe, le sorgenti URL, l'attribuzione dei parlanti, il filtro del parlato, il motore di batching e la route compatibile con OpenAI. Ciò che non può coprire sono i modelli stessi (la decodifica su una GPU), che vengono verificati su un host con GPU.

### Licenza

[MIT](../LICENSE)
