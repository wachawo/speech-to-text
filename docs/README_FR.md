## speech-to-text: un serveur de transcription auto-hébergé pour Whisper, faster-whisper et Parakeet

[![CI](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml/badge.svg)](https://github.com/wachawo/speech-to-text/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/wachawo/speech-to-text/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)

[English](https://github.com/wachawo/speech-to-text/blob/main/README.md) | [Español](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ES.md) | [Português](https://github.com/wachawo/speech-to-text/blob/main/docs/README_PT.md) | **[Français](https://github.com/wachawo/speech-to-text/blob/main/docs/README_FR.md)** | [Deutsch](https://github.com/wachawo/speech-to-text/blob/main/docs/README_DE.md) | [Italiano](https://github.com/wachawo/speech-to-text/blob/main/docs/README_IT.md) | [Русский](https://github.com/wachawo/speech-to-text/blob/main/docs/README_RU.md) | [中文](https://github.com/wachawo/speech-to-text/blob/main/docs/README_ZH.md) | [日本語](https://github.com/wachawo/speech-to-text/blob/main/docs/README_JA.md) | [हिन्दी](https://github.com/wachawo/speech-to-text/blob/main/docs/README_HI.md) | [한국어](https://github.com/wachawo/speech-to-text/blob/main/docs/README_KR.md)

`speech-to-text` convertit l'audio en texte avec [openai-whisper](https://github.com/openai/whisper), [faster-whisper](https://github.com/SYSTRAN/faster-whisper) ou [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), enveloppé dans un petit service HTTP que vous exécutez vous-même. Vous envoyez un fichier audio, vous récupérez la transcription. Aucune API externe, aucune facturation à la minute, et votre audio ne quitte jamais votre machine.

Le projet convient à l'usage local, à la transcription par lots et à l'exploitation de votre propre serveur STT sur le réseau.

* **Un serveur HTTP prêt à l'emploi.** Flask servi par uvicorn charge ses modèles au démarrage et, sous Docker, répond aux requêtes des autres machines de votre réseau local.
* **Trois backends, plusieurs modèles à la fois.** openai-whisper, faster-whisper (CTranslate2) et NVIDIA Parakeet. Chargez-en plusieurs côte à côte et laissez chaque requête en choisir un.
* **Sûr en cas de concurrence.** Chaque modèle est préchargé dans son propre pool, de sorte que plusieurs requêtes sont transcrites en parallèle sans le recharger ; faster-whisper et Parakeet décodent ensemble les requêtes simultanées en un seul lot.
* **API compatible OpenAI.** `POST /v1/audio/transcriptions` fonctionne avec n'importe quel SDK OpenAI pointé vers le serveur.
* **CPU ou GPU, le même code.** Le backend est sélectionné par l'environnement et par l'image Docker que vous construisez. Une carte CUDA accélère l'inférence, mais tout fonctionne aussi sur CPU.
* **Un client en ligne de commande est inclus.** `stt_client.py` envoie des fichiers locaux au serveur et affiche le résultat.
* **Transcription en direct.** Diffusez l'audio via un WebSocket et recevez chaque phrase au fil de la parole, attribuée à un locuteur lorsque la diarisation est activée.
* **Une interface web est incluse.** Envoyez un fichier depuis le navigateur et lisez le texte, ou qui a dit quoi ; elle est servie par son propre conteneur nginx à côté du serveur.

### Modèles

Le serveur embarque trois sortes de modèles. Ceux dont dispose réellement une instance en cours d'exécution, avec leurs listes exactes de langues, sont donnés par `GET /api/models` (ou `python3 stt_client.py --list`) ; cette section en est la vue d'ensemble.

**Transcription** - un modèle choisi avec `STT_BACKEND`, ou plusieurs côte à côte listés dans `STT_MODELS` (voir [Plusieurs modèles](#plusieurs-modèles)).

Whisper (`STT_BACKEND=whisper`, par défaut) propose plusieurs tailles. Les modèles plus grands sont plus précis et plus lents ; les plus petits sont rapides et légers.

| Modèle     | Paramètres | VRAM    | Langues         | Adapté à                                      |
| ---------- | ---------- | ------- | --------------- | --------------------------------------------- |
| `tiny`     | 39M        | ~1 GB   | 99              | brouillons rapides sur matériel modeste       |
| `base`     | 74M        | ~1 GB   | 99              | une option polyvalente légère par défaut      |
| `small`    | 244M       | ~2 GB   | 99              | un bon équilibre précision / vitesse          |
| `medium`   | 769M       | ~5 GB   | 99              | meilleure précision quand la mémoire le permet |
| `turbo`    | 809M       | ~6 GB   | 100             | précision proche de `large`, bien plus rapide |
| `large`    | 1550M      | ~10 GB  | 100             | meilleure qualité, nécessite un GPU           |

La lignée large-v3 (`large`, `turbo`) connaît 100 langues, les autres 99 ; les variantes uniquement anglaises (`tiny.en`, `base.en`, `small.en`, `medium.en`) n'en connaissent qu'une et sont un peu plus précises sur l'audio en anglais. `turbo` est stocké sur le disque sous le nom `large-v3-turbo.pt`. Sans `WHISPER_MODEL` défini, le serveur charge `small.en` ; `.env.example` définit `turbo`, le meilleur choix tout-terrain sur un GPU.

faster-whisper (`STT_BACKEND=faster-whisper`) exécute les mêmes checkpoints Whisper sur CTranslate2 et décode ensemble les requêtes simultanées en un seul lot. Il nécessite une image construite avec `FASTER_WHISPER=true` : sur x86_64 avec une build CUDA 12, ou partout ailleurs avec `CTRANSLATE2=source`.

Parakeet (`STT_BACKEND=parakeet`) est `nvidia/parakeet-tdt-0.6b-v3` : 600M paramètres, environ 2,4 Go de poids, 25 langues européennes. Il détecte lui-même la langue et n'accepte aucun argument `language`, ce que `GET /api/models` signale par `accepts_language: false`. Il nécessite une image construite avec `PARAKEET=true`.

#### Plusieurs modèles

`STT_MODELS` charge plusieurs modèles de transcription au démarrage, chacun avec son propre pool, et permet à chaque requête d'en choisir un avec `model`. Les entrées sont séparées par des virgules et prennent la forme `backend:model[@pool]` :

```bash
STT_MODELS=whisper:turbo@2,whisper:small.en@1,parakeet:nvidia/parakeet-tdt-0.6b-v3@1
STT_DEFAULT_MODEL=turbo    # the model a request without `model` gets; empty means the first entry
```

Le choix se fait uniquement parmi les modèles chargés au démarrage : une requête ne déclenche jamais de téléchargement ni de chargement, et un modèle non chargé est refusé avec `400`. Chaque modèle listé occupe de la mémoire tant que le serveur tourne, environ `workers x (pool x model size)` additionné sur la liste, plus le diariseur. `turbo@2,small@1,parakeet@1` sur un GPU représente environ 12 + 2 + 3 = 17 Go par processus. Sous gunicorn, chaque worker sync traite une requête à la fois : donnez donc `@1` à chaque entrée et montez en charge avec `GUNICORN_WORKERS`. Une entrée sans `@pool` prend `STT_POOL_SIZE`, qui vaut 8 hors Docker : écrivez donc `@N` explicitement. Charger plusieurs gros modèles prend plus de temps qu'un seul : augmentez `STT_HEALTH_START_PERIOD` dans `.env` (le `start_period` du healthcheck, `60s` par défaut) si le conteneur est marqué unhealthy pendant son démarrage.

Avec `STT_MODELS` vide, `STT_BACKEND`, `WHISPER_MODEL` et `PARAKEET_MODEL` choisissent le modèle unique comme avant, et le serveur charge exactement ce qu'il chargeait auparavant ; les réponses ne font que gagner des champs. Une fois `STT_MODELS` défini, ces variables ne décident plus de ce qui est chargé. Sous Docker, placez `STT_MODELS` et `STT_DEFAULT_MODEL` dans `.env`, pas dans le bloc `environment:` du compose, qui écrase `.env`. Une entrée Parakeet exige toujours une image construite avec `PARAKEET=true`, et le serveur refuse de démarrer face à un backend inconnu, aux mêmes poids listés deux fois (`turbo` et `large-v3-turbo`) ou à un `STT_DEFAULT_MODEL` absent de la liste. Un modèle donné sous forme de chemin de fichier est servi sous son nom de fichier sans `.pt`, si bien que le chemin n'atteint jamais un client. `STT_DEFAULT_MODEL` peut désigner une telle entrée par ce nom ou par le chemin exactement tel qu'il est écrit dans `STT_MODELS`, et ses langues sont celles du checkpoint que nomme le nom de fichier : `/models/large-v3.pt` connaît ce que connaît `large-v3`. Deux entrées qui seraient servies sous le même nom (`/a/model.pt` et `/b/model.pt`), ou une entrée servie sous un nom de backend (`/models/parakeet.pt`), arrêtent le serveur au démarrage.

**Diarisation** - `nvidia/Nemotron-3-Diarization`, 100M paramètres, environ 400 Mo de poids. Il indique qui a parlé et quand, pour huit locuteurs au plus, et ne produit de texte dans aucune langue. Il nécessite une image construite avec `DIARIZE=true` et `DIARIZE_ENABLED=true` à l'exécution, et n'est documenté que pour les GPU NVIDIA.

Aucun de ces modèles ne gère la parole superposée : là où deux personnes parlent en même temps, la transcription signale le passage au lieu de séparer les voix. Le modèle de NVIDIA conçu pour cela n'est distribué que sous forme de checkpoint NeMo, qui n'est pas installable avec la build CUDA de PyTorch de ce projet.

### Démarrage rapide (Docker)

La façon la plus simple d'exécuter le serveur est avec Docker. Les fichiers de modèle sont mis en cache dans `./models` sur l'hôte, ils survivent donc aux reconstructions de conteneurs.

```bash
git clone https://github.com/wachawo/speech-to-text.git
cd speech-to-text

docker compose up --build                              # GPU (CUDA 13.0)
docker compose -f docker-compose-cpu.yml up --build    # CPU only
```

Une carte Pascal comme la Tesla P40 utilise le même fichier compose et le même conteneur `stt_server` : CUDA 13 ne contient plus de noyaux pour elle, donc son `.env` choisit une build CUDA 12.6 et Whisper en fp32 avec le bloc Pascal de `.env.example`. Détails dans [docs/DEPLOY.md](DEPLOY.md).

La construction GPU nécessite `nvidia-container-toolkit` sur l'hôte, et le fichier compose demande le GPU via CDI : l'hôte a donc aussi besoin d'une spécification CDI. Générez-la une fois, puis à nouveau après chaque mise à jour du pilote :

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```

L'image GPU est construite sur la base CUDA multi-architecture et fonctionne sur x86_64 comme sur aarch64, y compris NVIDIA GB10 (DGX Spark).

La diarisation et Parakeet sont optionnels et ne sont intégrés à l'image que sur demande. Définissez les options de build et d'exécution dans `.env` :

```bash
DIARIZE=true            # build: install the diarization backend
DIARIZE_ENABLED=true    # run: serve /api/diarize and /api/transcript
PARAKEET=true           # build: install the Parakeet backend
STT_BACKEND=parakeet    # run: transcribe with Parakeet instead of Whisper
FASTER_WHISPER=true     # build: install the faster-whisper backend (x86_64 CUDA 12, or CTRANSLATE2=source)
```

puis reconstruisez avec `docker compose up -d --build`. L'exploitation sur un serveur - mises à jour, retours arrière, certificats, dépendances - est traitée dans [docs/DEPLOY.md](DEPLOY.md). Les deux échecs diffèrent à dessein. Activer la diarisation sur une image construite sans elle fait répondre `503` aux routes de diarisation, et la transcription continue. Choisir `STT_BACKEND=parakeet` sur une image construite sans lui arrête le serveur au démarrage, avec la dépendance manquante dans le journal : un service de transcription incapable de transcrire ne doit pas se déclarer en bonne santé, et se rabattre discrètement sur Whisper servirait un autre modèle que celui configuré. Le premier lancement télécharge chaque modèle dans `./models` : Whisper et, lorsqu'ils sont activés, environ 2,4 Go pour Parakeet et 400 Mo pour le diariseur.

### Interface web

`docker compose up` démarre aussi `stt_www`, un conteneur nginx qui sert l'interface du navigateur et transmet `/api/` au serveur, de sorte que l'interface et l'API partagent une même adresse. Il écoute sur un seul port, `STT_WWW_PORT` (par défaut `5053`), en https sauf si `STT_WWW_SCHEME=http`.

Ouvrez `https://<host>:5053`. **TRANSCRIBE** propose trois sources. **FILE** envoie un fichier audio. **DEVICE** transcrit en direct depuis une entrée audio : un microphone ou un micro-casque, une source `Monitor of ...` sous Linux qui transporte tout ce qui est joué par les haut-parleurs ou les écouteurs, ou, dans les navigateurs Chromium, `Tab or screen audio` pour ce qui est joué dans un onglet du navigateur, ou dans tout le système lorsque le système d'exploitation le permet. **STREAM** prend l'adresse d'un flux ou d'un fichier distant - radio sur Internet, HLS, RTMP, RTSP, SRT - et le serveur la lit lui-même. Dans tous les cas, le résultat apparaît sous le formulaire en texte brut ou, avec la diarisation activée, sous forme d'un bloc par phrase avec son locuteur et son horodatage, chaque locuteur dans sa propre couleur et les phrases où deux personnes ont parlé en même temps signalées ; une phrase en direct apparaît environ une seconde après que le locuteur a marqué une pause. Le résultat peut être copié ou téléchargé en TXT ou en JSON, et chaque source conserve son dernier résultat pendant que vous consultez un autre écran. FILE propose aussi un mode **Turns**, `POST /api/diarize` seul : qui a parlé et quand, dessiné sous forme de frise chronologique avec une ligne par locuteur, les passages où deux personnes parlent en même temps étant signalés. Avec plusieurs modèles chargés (`STT_MODELS`), un sélecteur de modèle à côté du mode et de la langue choisit le modèle pour les trois sources, FILE, DEVICE et STREAM, alimenté par `GET /api/models`, et la liste des langues suit le modèle choisi ; Turns ne transcrit rien et n'envoie aucun modèle. **MODELS** affiche ce que renvoie `GET /api/models`. Lorsque `STT_TOKENS` est défini, l'interface demande un jeton une seule fois et le conserve dans le navigateur.

Les navigateurs ne confient les périphériques audio qu'à une page sécurisée : à travers le réseau, DEVICE a donc besoin du schéma https ; en http, il ne fonctionne que sur `http://localhost`. En https, une simple requête `http://` sur ce port est redirigée vers https, et le conteneur crée un certificat auto-signé dans `./data/certs` à son premier démarrage ; placez-y un vrai `stt.crt` et un vrai `stt.key` pour le remplacer. L'interface n'a ni étape de build ni CDN : Vue 2 et ses bibliothèques sont embarquées dans `www/vendor`, elle fonctionne donc sur une machine sans accès à Internet.

### API HTTP

Une fois le serveur démarré, vérifiez son état et envoyez un fichier audio pour transcription.

```bash
curl localhost:5051/api/health

curl -X POST localhost:5051/api/stt \
  -F file=@speech.mp3

curl -X POST 'localhost:5051/api/stt?language=ru' \
  -H 'Content-Type: audio/wav' \
  --data-binary @speech.wav
```

`GET /api/health` renvoie l'état des pools. Les `pool_size` et `available` de premier niveau décrivent le modèle par défaut, celui qu'attend une requête sans `model` ; la chute de `available` à 0 signifie que toutes ses instances sont occupées. `models` rend compte de chaque modèle chargé par son identifiant :

```json
{ "status": "ok", "pool_size": 2, "available": 1, "diarize": false, "default_model": "turbo",
  "models": { "turbo": { "backend": "whisper", "pool_size": 2, "available": 1 },
              "nvidia/parakeet-tdt-0.6b-v3": { "backend": "parakeet", "pool_size": 1, "available": 1 } } }
```

Lorsque `STT_TOKENS` est défini, `default_model` et `models` n'apparaissent que dans la réponse à une requête munie d'un jeton valide : comme `GET /api/models`, ils décrivent la configuration du serveur. Un contrôle de santé sans jeton reçoit toujours `status`, `pool_size`, `available` et `diarize`.

`GET /api/health?deep=1` fait en plus passer une seconde de silence dans chaque modèle chargé, l'un après l'autre, et indique pour chacun `ok`, `busy` (aucune instance libérée en cinq secondes) ou `failed` : chaque modèle de transcription sous son identifiant dans `deep.models`, `deep.transcriber` comme le pire d'entre eux et `deep.diarizer` lorsque la diarisation est activée. Il répond `503` si l'un a échoué. Cela coûte du travail GPU : tant que `STT_TOKENS` est défini, il faut donc un jeton ; le contrôle simple reste ouvert pour les contrôles de santé des conteneurs.

`GET /metrics` expose des métriques Prometheus : requêtes par route et par statut, leurs durées, réponses d'erreur par catégorie, taille des pools et instances libres, sessions en direct en cours et démarrées, segments écartés par le détecteur de voix et audio en direct abandonné par une session qui a pris du retard. Les jauges `stt_pool_*` sans étiquette décrivent le modèle par défaut et le diariseur ; `stt_model_pool_size` et `stt_model_pool_available` couvrent chaque modèle chargé, avec les étiquettes `model` et `backend`. Par modèle de transcription, il y a aussi deux histogrammes et un compteur : `stt_model_inference_seconds` (étiquettes `model` et `backend`) mesure le temps pris par chaque appel au modèle pour transcrire son audio, `stt_model_wait_seconds` (étiquette `model`) le temps d'attente de chaque emprunt d'une instance libre, et `stt_model_wait_timeouts_total` (étiquette `model`) compte les attentes qui ont expiré - un 503 après `STT_QUEUE_TIMEOUT`, ou une session en direct ou une tâche qui a attendu trop longtemps ; la sonde du contrôle de santé approfondi n'est comptée dans aucun des deux. Les deux histogrammes utilisent les buckets 0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.4, 0.5, 0.75, 1, 2.5, 5, 10, 30, 60 et 120 secondes, fins sous la seconde pour distinguer les phrases courtes. Comme l'état de santé, cette route ne demande aucun jeton, et `stt_www` ne la relaie pas : interrogez directement `STT_PORT`. Toujours comme l'état de santé, lorsque `STT_TOKENS` est défini, les séries par modèle n'apparaissent que pour une collecte qui envoie un jeton valide, puisqu'elles nomment les modèles ; sans jeton, les deux jauges de pool restent vides et les histogrammes de latence et le compteur d'attentes expirées sont absents. Sous gunicorn, chaque worker compte pour lui-même.

`POST /api/stt` accepte un champ `multipart/form-data` nommé `file`, ou un corps brut `audio/*`. Un paramètre `model` facultatif (chaîne de requête ou champ de formulaire) choisit l'un des modèles chargés : son identifiant, un alias (`large-v3-turbo`, `parakeet-tdt-0.6b-v3`), la forme `backend:model` ou le simple nom d'un backend, qui désigne le modèle par défaut s'il appartient à ce backend et sinon le premier modèle de ce backend. Sans `model`, c'est le modèle par défaut qui répond. Un paramètre `language` facultatif (chaîne de requête ou champ de formulaire) remplace la valeur par défaut du serveur pour cette requête ; `auto` active la détection automatique. En cas de succès, il renvoie le texte, les secondes écoulées, le modèle qui a transcrit et la langue : le code que Whisper a détecté ou utilisé (toujours `en` pour un modèle anglais uniquement), ou `null` pour Parakeet, qui ne l'indique pas.

```bash
curl -X POST 'localhost:5051/api/stt?model=turbo&language=en' -F file=@speech.mp3
```

```json
{ "text": "transcribed text", "elapsed": 1.23, "model": "turbo", "language": "en" }
```

La langue peut être donnée sous forme de code (`ru`) ou par son nom anglais (`russian`) ; toute valeur inconnue du modèle est refusée avec `400` au lieu d'échouer en pleine transcription. `GET /api/models` liste ce que chaque modèle connaît. La rigueur de la vérification de `language` dépend du modèle et du fait que la requête l'a nommé ou non :

| Modèle | `language` accepté | Requête sans `model` | Requête avec `model` |
| --- | --- | --- | --- |
| Whisper multilingue | un code ou un nom anglais de sa liste | `400 Unsupported language` hors de la liste | idem |
| Whisper anglais uniquement (`.en`) | `en` et `auto` | un autre code connu est transcrit comme de l'anglais | `400 Unsupported language` |
| Parakeet | aucun, il détecte la langue lui-même | toute valeur est acceptée et ignorée | un code de sa liste, sinon `400` |

Parakeet n'accepte que des codes, pas les noms anglais, et peut omettre sans le signaler la parole dont il n'est pas sûr : dans un enregistrement multilingue, il peut ne rien renvoyer du tout pour la langue minoritaire.

Un chemin de fichier Whisper dont le nom ne correspond à aucun checkpoint connu, par exemple un fine-tune dans `/models/my-large-v3-finetune.pt`, a une liste de langues seulement devinée d'après ce nom : une requête sans `model` lui transmet donc n'importe quel code connu, comme toujours, et une requête qui le nomme reste vérifiée contre la liste devinée.

Les erreurs `400` de ces deux options sont `Invalid model` (aucun backend ne connaît ce nom), `Model not loaded` (un vrai modèle que ce serveur n'a pas chargé), `Invalid language` (ce n'est pas une langue du tout) et `Unsupported language` (une vraie langue que le modèle choisi n'accepte pas). Les quatre sont renvoyées avant le décodage de l'audio.

`GET /api/models` indique ce que ce serveur embarque, afin qu'un client n'ait pas à le deviner. Chaque modèle chargé a sa propre ligne, de même que chaque transcripteur sans modèle chargé (`selectable: false`) et le diariseur. Chaque ligne apporte sa propre liste de langues, car les ensembles divergent réellement et une liste fusionnée serait fausse pour chaque modèle pris isolément.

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

`id` est ce qu'une requête passe comme `model`, et une seule ligne a `default: true` : son identifiant est `default_model` et son backend le `default` de premier niveau. `pool_size` et `available` décrivent le pool de ce modèle. `status` vaut `loaded` lorsque des instances ont été chargées dans son pool, libres ou occupées, `installed` lorsque les poids sont présents sur le disque mais que rien n'est encore chargé, et `absent` sinon. Un backend configuré mais non installé répond `absent` et rien de plus ; la raison est consignée dans le journal. `accepts_language` indique si `?language=` a un sens pour ce backend. Le diariseur renvoie `null` plutôt qu'une liste de langues vide, car il ne produit de texte dans aucune langue.

Le client en ligne de commande lit la même route :

```bash
python3 stt_client.py --list
```

`POST /api/diarize` répond à la question **qui a parlé et quand**, et à rien d'autre : il renvoie des plages temporelles assorties d'un numéro de locuteur, jamais du texte. Il est désactivé sauf si `DIARIZE_ENABLED` est défini sur une image construite avec `DIARIZE=true` ; sinon il répond `503`.

```bash
curl -X POST localhost:5051/api/diarize -F file=@meeting.wav
```

```json
{ "segments": [ { "speaker": 0, "start": 0.51, "end": 12.62 },
                { "speaker": 1, "start": 12.20, "end": 19.04 } ], "speakers": 2, "elapsed": 1.23 }
```

Deux remarques sur ces nombres. Les tours de parole peuvent se chevaucher, car chaque canal de locuteur est évalué indépendamment : deux personnes qui parlent en même temps produisent donc deux tours couvrant les mêmes secondes. Et les étiquettes sont des positions dans cet enregistrement précis, ordonnées selon qui a parlé en premier : ce ne sont pas des identités, et la même personne recevra un numéro différent à la requête suivante. Nommer un locuteur exigerait une étape d'enrôlement dont ce service ne dispose pas. Huit locuteurs au maximum sont distingués.

Trois backends de transcription sont disponibles. **Whisper** est celui par défaut et accepte un paramètre `language`. **Parakeet** (`nvidia/parakeet-tdt-0.6b-v3`) couvre 25 langues européennes, détecte lui-même la langue et n'accepte donc aucun argument `language`, ce que `GET /api/models` signale par `accepts_language: false`. Il nécessite une image construite avec `PARAKEET=true`. Choisissez-le pour tout le serveur avec `STT_BACKEND=parakeet`, ou chargez-le à côté de Whisper via `STT_MODELS` et choisissez-le à chaque requête avec `model`. Une requête ne choisit jamais que parmi les modèles chargés au démarrage, et chaque modèle chargé garde ses poids dans chaque worker : la mémoire vaut donc le nombre de workers multiplié par la somme des pools - sauf pour Parakeet et faster-whisper, dont les poids sont chargés une seule fois par worker quel que soit le pool.

Parakeet décode ensemble les requêtes simultanées, comme faster-whisper : tout ce qui attend quand le GPU se libère part dans le lot suivant, et une requête isolée n'attend rien. `@N` sur une entrée Parakeet est le nombre de requêtes que peut contenir ce lot, pas un nombre de copies : `parakeet:nvidia/parakeet-tdt-0.6b-v3@32` ne garde donc qu'une copie de 2,4 Go. Un audio de plus de 30 s est décodé seul. Un lot qui épuise la mémoire GPU, quel que soit le backend, est décodé par moitiés jusqu'à une seule requête au lieu de faire échouer toutes ses requêtes, et Parakeet rend après chaque lot la mémoire que PyTorch garde en cache, afin que CTranslate2, à côté, puisse l'utiliser. Chaque phrase obtient exactement ce qu'elle obtient seule : sur 246 phrases LibriSpeech, des lots de 1, 8 et 32 ont donné les mêmes tokens que le décodage d'avant le traitement par lots. Sur le GB10, un processus servait 15 phrases courtes par seconde une à une et 46-54 avec 16 à 48 en cours, contre 10 auparavant quelle que soit la concurrence.

**faster-whisper** exécute les mêmes checkpoints Whisper sur CTranslate2 et décode ensemble les requêtes simultanées : tout ce qui attend quand le GPU se libère part dans le lot suivant, une passe d'encodeur et une recherche en faisceau pour toutes, et une requête isolée n'attend rien. Chargez-le avec `STT_MODELS=faster-whisper:large-v3@32` et choisissez-le avec `model=faster-whisper`. Pour ce backend, `@N` n'est pas un nombre de copies : les poids sont chargés une fois par processus, et `@N` est le nombre de requêtes que le lot peut contenir à la fois. Un audio de plus de 30 s est décodé seul, fenêtre après fenêtre. Il accepte `language`, `prompt` et `WHISPER_BEAM_SIZE` comme Whisper, et `verbose_json` porte les mêmes champs par segment, `avg_logprob` et `no_speech_prob` compris. `FASTER_WHISPER_COMPUTE_TYPE` choisit la précision ; avec un type `int8`, le résultat d'une phrase peut dépendre des autres phrases qui partageaient son lot, car CTranslate2 quantifie ensemble les activations du lot, tandis que `float16` et `float32` donnent à chaque phrase ce qu'elle obtient seule. Il nécessite une image construite avec `FASTER_WHISPER=true`. CTranslate2 ne publie de builds CUDA que pour x86_64 et CUDA 12, avec des noyaux à partir de sm_53 : depuis PyPI, l'image doit donc être une build x86_64 CUDA 12 (le groupe d'arguments de build `CUDA_IMAGE`) ; partout ailleurs, par exemple sur un GB10 aarch64 ou une Tesla M40 Maxwell, `CTRANSLATE2=source` le compile dans l'image pour les architectures de `CTRANSLATE2_CUDA_ARCHES` (voir [docs/DEPLOY.md](DEPLOY.md)). La construction refuse une image incapable de l'exécuter. Sur le GB10, il a donné le même texte qu'openai-whisper mais aucun gain de vitesse : le GB10 reste donc sur openai-whisper. Un même serveur ne peut pas charger un checkpoint sous les deux backends Whisper : tous deux seraient servis sous le même identifiant.

Aucun backend ne gère la parole superposée. Le modèle de NVIDIA conçu pour la parole superposée n'est distribué que sous forme de checkpoint NeMo, et NeMo impose une version de PyTorch différente de celle de la construction CUDA de ce projet : il n'est donc pas installable ici.

`POST /api/transcript` répond à la question **qui a dit quoi** : il exécute la diarisation et la transcription sur le même audio et les joint par le temps. Il exige que la diarisation soit activée, sinon il répond `503`. Il accepte les mêmes `model` et `language` que `/api/stt` et indique dans `model` le modèle qui a transcrit.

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

`turns` est la sortie brute du diariseur et `segments` est la jointure, tenus séparés afin qu'un client qui se méfie de l'attribution puisse tout de même voir ce que le diariseur a dit. `text` est la transcription simple, identique à ce que renvoie `/api/stt` pour le même fichier. Une phrase qu'aucun tour de parole ne couvre conserve `"speaker": null` plutôt que d'être attribuée au tour le plus proche.

`overlap` signale une phrase pendant laquelle quelqu'un d'autre parlait également. NVIDIA est explicite sur ce point : associer un modèle classique mono-locuteur à la diarisation n'équivaut pas à un modèle conçu pour la parole superposée. Une plage temporelle extraite contient toujours toutes les voix qui la chevauchent, de sorte que ces phrases peuvent fusionner ou retenir les mots du mauvais locuteur. Considérez un segment marqué `overlap` comme l'endroit où la transcription est la moins fiable.

**Les longs enregistrements passent par une tâche.** `POST /api/jobs` accepte les mêmes formes de corps que `/api/stt`, jusqu'à `JOB_MAX_CONTENT_LENGTH_MB` (1 Go), plus un `mode` : `text` (par défaut), `speakers` (le résultat de `/api/transcript`) ou `turns` (le résultat de `/api/diarize`). Il répond aussitôt `202` avec l'identifiant de la tâche et une `Location` à interroger :

```bash
curl -F file=@meeting.mp3 'localhost:5051/api/jobs?mode=speakers&language=ru'
curl localhost:5051/api/jobs/1f0c3a9e7d2b4c85
```

```json
{ "id": "1f0c3a9e7d2b4c85", "status": "done", "mode": "speakers", "model": "turbo", "position": null, "seconds": 1801.6,
  "result": { "segments": ["..."], "turns": ["..."], "speakers": 4, "text": "...", "seconds": 1801.6, "model": "turbo" } }
```

`status` passe par `queued` (avec sa `position`), `running`, puis `done` avec le `result`, ou `failed` avec une catégorie `error`. `GET /api/jobs` liste les tâches et `DELETE /api/jobs/<id>` en supprime une qui n'est pas en cours d'exécution. Une tâche traite le fichier par morceaux d'environ une minute, coupés aux pauses, et rend le modèle entre deux morceaux, de sorte que les requêtes courtes continuent d'obtenir une réponse pendant qu'elle tourne : un enregistrement de 30 minutes a pris 107 s sur le GPU du déploiement, et les requêtes d'appels téléphoniques envoyées pendant ce temps ont pris 10 s au pire. La diarisation parcourt tout le fichier dans le mode streaming du modèle, si bien qu'un locuteur garde le même numéro de la première minute à la dernière. Les tâches sont des fichiers sous `JOBS_DIR`, elles survivent donc à un redémarrage, et celles qui sont terminées sont supprimées après `JOB_RETENTION_HOURS`. Une tâche `text` ou `speakers` accepte `model` et `language` comme `/api/stt` et garde ce modèle : la tâche et son résultat le nomment, et une tâche dont un redémarrage a déchargé le modèle échoue avec `Model not loaded`. Une tâche `turns`, comme `/api/diarize`, ne prend pas de `model`.

`/api/stream` est un WebSocket de **transcription en direct** : l'audio entre au fur et à mesure de l'enregistrement, et chaque phrase revient environ une seconde après que le locuteur a marqué une pause. Les messages texte JSON portent le contrôle, les messages binaires portent l'audio :

1. Le client envoie `{"type": "start", "model": "turbo", "language": "ru", "diarize": true, "token": "<token>"}`. Tous les champs sauf `type` sont optionnels. `model` choisit l'un des modèles chargés comme le fait `model` sur `/api/stt`, et la langue est vérifiée par rapport à ce modèle ; sans lui, c'est le modèle par défaut qui sert et la langue n'est vérifiée, comme toujours, que pour savoir si c'en est une ; un code que le modèle par défaut ne connaît pas échoue lors de la transcription d'une phrase. `token` est le moyen pour un navigateur de s'authentifier, puisqu'il ne peut pas définir d'en-têtes sur un WebSocket ; les autres clients peuvent envoyer à la place `Authorization: Bearer <token>` lors de la poignée de main.
2. Le serveur répond `{"type": "ready", "sample_rate": 16000, "backend": "whisper", "model": "turbo", "language": "ru", "diarize": true, "source": "client"}`.
3. Le client envoie du PCM brut - 16 bits signés little-endian, mono, 16 kHz - sous forme de messages binaires de taille quelconque, au rythme de l'enregistrement, puis `{"type": "stop"}` lorsqu'il a terminé. Un fichier envoyé plus vite que le temps réel prend du retard par conception et perd des phrases (voir `skipped` ci-dessous) ; un fichier a sa place dans une tâche.
4. Le serveur envoie un `segment` pour chaque phrase, `progress` environ une fois par seconde, `skipped` avec les secondes d'audio abandonnées si la session prend un jour plus de deux minutes de retard, et `done` avant de fermer :

```json
{ "type": "segment", "id": 3, "start": 6.88, "end": 8.2, "text": "This is the second speaker.", "speaker": 1, "overlap": false }
{ "type": "progress", "seconds": 12.3 }
{ "type": "done", "segments": 10, "seconds": 21.87, "elapsed": 22.08 }
```

L'audio peut aussi venir d'ailleurs. Avec `"source": "url", "url": "https://..."` dans le message de démarrage, le client n'envoie aucun audio : le serveur lit le flux à cette adresse via ffmpeg jusqu'à ce qu'il se termine ou que le client envoie `stop`. La radio sur Internet, HLS, RTMP, RTSP et SRT fonctionnent ; le schéma doit être `http`, `https`, `rtmp`, `rtmps`, `rtsp` ou `srt`. Ce qu'une source en direct a déjà en réserve est pris d'un coup, et le reste au rythme propre de la source, de sorte qu'un fichier distant arrive comme le ferait une diffusion.

Comme cela amène le serveur à récupérer une adresse choisie par un client, c'est strictement encadré. ffmpeg ne peut utiliser que des protocoles réseau, de sorte que ni une URL ni une playlist ne peut lui faire lire un fichier local, et rien ne peut le mettre en écoute : les modes SRT `listener` et `rendezvous` et tout paramètre `listen` sont refusés. Une adresse qui est le serveur lui-même ou qui s'y résout (loopback), une adresse link-local comme le service de métadonnées cloud à `169.254.169.254`, ou `0.0.0.0` est refusée avec `Invalid stream URL` ; la vérification a lieu au démarrage de la session, et ffmpeg suit toujours les redirections et les playlists. Une page d'un autre site ne peut pas en démarrer une (`Forbidden`) : les navigateurs n'appliquent pas CORS aux WebSockets, le socket vérifie donc que l'origine de la page est cet hôte ou figure dans `CORS_ORIGINS`. Au plus quatre sources URL tournent en même temps dans chaque processus du serveur (`Service Unavailable` au-delà), donc gunicorn avec plusieurs workers en autorise autant par worker, et le journal enregistre chaque adresse sans ses identifiants ni sa chaîne de requête. Une source URL peut toujours atteindre des hôtes du réseau du serveur lui-même, ce qui est tout l'intérêt pour une caméra et la raison de définir `STT_TOKENS` sur un serveur que d'autres peuvent atteindre.

Un échec se traduit par un unique `{"type": "error", "error": "<category>", "request_id": "..."}` suivi d'une fermeture, avec les catégories d'erreur HTTP plus `Invalid start message`, `Invalid audio frame`, `Invalid stream URL`, `Stream source failed` et `Forbidden`.

Une phrase se termine à une pause de 0,6 s, là où le diariseur entend un locuteur passer la parole à un autre (avec `diarize`, car des personnes qui se répondent laissent souvent moins de 0,6 s), ou à son moment le plus calme dès qu'elle dépasse 15 s, et elle est transcrite seule avec un modèle emprunté au même pool que les envois, de sorte qu'un pool occupé retarde les phrases en direct au lieu de les faire échouer. Avec `diarize`, le diariseur fonctionne en mode streaming et conserve un cache de locuteurs d'un bloc à l'autre, si bien qu'un locuteur garde le même numéro pendant toute la session. Le socket existe lorsque le serveur tourne sous uvicorn - `python3 stt_server.py`, le mode par défaut de Docker, ou gunicorn avec `GUNICORN_WORKER_CLASS=uvicorn_worker.UvicornWorker` servant `stt_server:asgi_app` - et non sous le serveur de débogage de Flask ni sous les workers sync par défaut de gunicorn, qui ne parlent pas WebSocket.

**Seul le texte réellement prononcé est renvoyé.** Là où il n'y a pas de parole - une tonalité, de la musique, du bruit, un retour d'appel, voire un silence numérique -, Whisper répond par le générique des vidéos sous-titrées sur lesquelles il a appris (une mention russe "sous-titres par DimaTorzok", "à suivre...", "Merci d'avoir regardé."), et il le fait avec une confiance totale : sur le corpus de test, son propre `no_speech_prob` valait 0,00 même sur du silence. Chaque route fait donc passer sur l'audio un détecteur de voix, Silero VAD, et écarte un segment transcrit qui se trouve en majeure partie hors de la parole détectée, ainsi que tout segment qui constitue à lui seul une ligne de générique de sous-titres. Pour Parakeet, dont les segments sont des mots isolés, un mot est conservé s'il chevauche la parole détectée ou s'en trouve à 0,3 s au plus. Sur un corpus de neuf enregistrements sans parole, cela a supprimé toutes ces lignes tout en conservant chaque phrase des enregistrements de parole. Un enregistrement où rien n'est dit donne désormais un texte vide. Dans le flux en direct, une phrase sans parole détectée n'est même pas envoyée au modèle. Le détecteur tourne sur le CPU et ajoute environ une seconde par tranche de trois minutes d'audio. Les requêtes simultanées ne s'y attendent pas les unes les autres : chacune emprunte sa propre instance, jusqu'à une par CPU sur lequel le processus peut tourner, à environ 9 Mo chacune. `SPEECH_GATE=false` rétablit l'ancien comportement.

Les envois sont limités à `MAX_CONTENT_LENGTH_MB` (10 Mo pour le serveur seul, 100 Mo dans l'installation Docker) ; un corps plus grand renvoie `413`.

Les erreurs sont uniformes : `error` porte une catégorie générique et `request_id` met en corrélation la réponse avec le journal du serveur, où l'exception complète est enregistrée.

```json
{ "error": "Invalid audio data", "request_id": "a1b2c3d4e5f6" }
```

Lorsque `STT_TOKENS` est défini, chaque route à l'exception de `GET /api/health` doit comporter `Authorization: Bearer <token>` ; l'état de santé reste ouvert afin que les contrôles de santé continuent de fonctionner.

### API compatible OpenAI

`POST /v1/audio/transcriptions` et `GET /v1/models` suivent l'API audio d'OpenAI : n'importe quel SDK OpenAI fonctionne dès que son `base_url` pointe vers `http://<host>:<port>/v1` et que sa clé d'API est l'un des `STT_TOKENS` (n'importe quelle chaîne quand l'authentification est désactivée).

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

La requête est en `multipart/form-data` avec `file` et passe exactement par le même chemin que `/api/stt` : même jeton, même limite de taille, même conversion, même filtre de parole et même attente d'une instance libre (`STT_QUEUE_TIMEOUT`). Un WAV PCM 16 bits mono à 16 kHz est transmis sans décodage, tout le reste est décodé et converti en 16 kHz mono par pydub, comme sur `/api/stt`.

- `model` est l'un des identifiants listés par `GET /v1/models` (les mêmes que `/api/models`), un alias ou un nom de backend, exactement comme sur `/api/stt` ; absent ou vide, c'est le modèle par défaut. Les noms propres à OpenAI comme `whisper-1` sont refusés avec `Invalid model`.
- `language` est vérifié par rapport au modèle choisi comme sur `/api/stt` ; Parakeet l'accepte et l'ignore.
- `prompt` devient le prompt initial de Whisper. openai-whisper n'en garde que les 223 derniers tokens et ne l'utilise que pour les 30 premières secondes d'audio. Parakeet ne prend pas de prompt et l'ignore. Un prompt contenant un token spécial de Whisper comme `<|endoftext|>` est refusé par un 400, quel que soit le modèle. Le prompt n'est jamais journalisé.
- `temperature` ne peut qu'être absente ou valoir `0` : le décodage est déterministe à température 0.
- `response_format` vaut `json` (par défaut, `{"text": ...}`), `text` (un corps en texte brut) ou `verbose_json` ; `srt` et `vtt` sont refusés. `timestamp_granularities[]` ne peut demander que `segment`.

`verbose_json` contient `task`, `language` (le nom complet en minuscules que rapporte Whisper, par exemple `english`, ou `null` pour Parakeet, qui n'en rapporte aucun), `duration` en secondes, `text` et `segments`. Les segments de Whisper sont les siens, avec `id`, `seek`, `start`, `end`, `text`, `tokens`, `temperature`, `avg_logprob`, `compression_ratio` et `no_speech_prob`. Parakeet renvoie un seul segment avec `tokens` vide et les champs de confiance à `null`, car il n'en produit aucun.

Les erreurs sur tout chemin `/v1`, y compris `401`, `404`, `405`, `413` et `500`, prennent la forme d'OpenAI, avec la même catégorie comme `message` ; chaque réponse `/v1` porte aussi l'identifiant de requête dans l'en-tête `X-Request-Id`. Les erreurs de `/api/*` gardent leur propre forme.

```json
{ "error": { "message": "Invalid language", "type": "invalid_request_error", "param": "language",
             "code": "invalid_language", "request_id": "a1b2c3d4e5f6" } }
```

### Client en ligne de commande

`stt_client.py` est un petit client pour travailler avec le serveur et le tester. Il lit l'adresse du serveur et le jeton depuis `STT_URL` et `STT_TOKEN`.

```bash
python3 stt_client.py speech.mp3
python3 stt_client.py file1.wav file2.mp3 file3.ogg
python3 stt_client.py --model small.en --language en speech.mp3
python3 stt_client.py --list
```

`--model` et `--language` (aussi sous la forme `--model=NAME`) ne sont envoyés que s'ils sont indiqués, sinon la valeur par défaut du serveur s'applique ; chaque ligne de résultat affiche le modèle et la langue utilisés par le serveur. `--list` affiche le modèle par défaut puis une ligne par modèle avec son état, la possibilité pour une requête de le choisir, son pool et ses langues.

`--stream` joue un fichier dans `/api/stream` au rythme de la parole et affiche chaque phrase dès son retour, avec `--speakers` pour l'attribution des locuteurs :

```bash
python3 stt_client.py --stream meeting.wav --speakers --model turbo --language ru
```

### Variables d'environnement

`.env` est chargé à la fois par le serveur et par le client via `python-dotenv`.

| Variable                | Défaut                  | Rôle                                                |
| ----------------------- | ----------------------- | --------------------------------------------------- |
| `STT_HOST`              | `127.0.0.1`             | adresse d'écoute ; `0.0.0.0` accepte les connexions d'autres hôtes, et Docker le définit toujours |
| `STT_PORT`              | `5051`                  | port du serveur                                      |
| `STT_POOL_SIZE`         | `8`                     | instances par modèle ; valeur par défaut d'une entrée `STT_MODELS` sans `@pool` |
| `STT_QUEUE_TIMEOUT`     | `120`                   | secondes pendant lesquelles une requête synchrone attend une instance libre de son modèle avant `503` |
| `STT_KEEPALIVE_SECONDS` | `5`                     | secondes pendant lesquelles une connexion HTTP inactive reste ouverte (uvicorn ; `keepalive` de gunicorn) |
| `STT_TOKENS`            | (vide)                  | jetons valides séparés par des virgules ; vide désactive l'authentification |
| `STT_DEBUG`             | `false`                 | serveur de développement Flask avec rechargement automatique (pas de console de débogage, pas de flux en direct) |
| `MAX_CONTENT_LENGTH_MB` | `10`                    | taille maximale d'envoi en Mo ; un corps plus grand renvoie `413` |
| `CORS_ORIGINS`          | `*`                     | origines CORS autorisées : `*` ou une liste séparée par des virgules |
| `GUNICORN_WORKERS`      | `4`                     | processus de travail (gunicorn uniquement)           |
| `GUNICORN_WORKER_CLASS` | `sync`                  | `uvicorn_worker.UvicornWorker` ajoute `/api/stream` (gunicorn uniquement) |
| `LOG_LEVEL`             | `INFO`                  | niveau de journalisation                             |
| `LOG_ACCESS`            | `false`                 | journaliser les lignes d'accès uvicorn               |
| `WHISPER_MODEL`         | `small.en`              | nom du modèle Whisper (par ex. `small.en`, `turbo`) lorsque `STT_MODELS` est vide |
| `WHISPER_LANGUAGE`      | `en`                    | langue par défaut de chaque modèle Whisper |
| `WHISPER_BEAM_SIZE`     | `1`                     | largeur du faisceau (beam) de Whisper ; `1` est glouton, un faisceau plus large est plus lent et un peu plus précis |
| `WHISPER_FP16`          | `true`                  | demi-précision sur CUDA ; `false` sur les cartes Pascal (Tesla P40), qui exécutent le fp16 à 1/64 de la vitesse |
| `WHISPER_DOWNLOAD_ROOT` | `models`                | répertoire de cache des modèles (`/opt/models` dans Docker) |
| `COMPUTE_TYPE`          | `auto`                  | `cpu`, `cuda` ou `auto`                              |
| `STT_BACKEND`           | `whisper`               | backend de transcription : `whisper`, `parakeet` ou `faster-whisper` lorsque `STT_MODELS` est vide |
| `STT_MODELS`            | (vide)                  | plusieurs modèles côte à côte : `backend:model[@pool]`, séparés par des virgules |
| `STT_DEFAULT_MODEL`     | (vide)                  | modèle d'une requête sans `model` ; vide signifie la première entrée de `STT_MODELS` |
| `PARAKEET_MODEL`        | `nvidia/parakeet-tdt-0.6b-v3` | identifiant du modèle Parakeet                       |
| `PARAKEET_DOWNLOAD_ROOT`| `models`                | répertoire de cache des modèles Parakeet             |
| `FASTER_WHISPER_COMPUTE_TYPE` | `auto`          | type de calcul CTranslate2 des modèles `faster-whisper` : `auto`, `int8_float16`, `int8`, `float32`, ... |
| `DIARIZE_ENABLED`       | `false`                 | active `POST /api/diarize` (nécessite une image `DIARIZE=true`) |
| `DIARIZE_MODEL`         | `nvidia/Nemotron-3-Diarization` | identifiant du modèle de diarisation                 |
| `DIARIZE_POOL_SIZE`     | `1`                     | nombre d'instances de diarisation préchargées        |
| `DIARIZE_DOWNLOAD_ROOT` | `models`                | répertoire de cache des modèles de diarisation       |
| `DIARIZE_THRESHOLD`     | `0.5`                   | probabilité d'activité d'un locuteur comptée comme parole |
| `JOBS_DIR`              | `recs/jobs`             | où les tâches gardent leur envoi, leur fiche et leur résultat |
| `JOB_MAX_CONTENT_LENGTH_MB` | `1024`              | taille maximale de l'envoi d'une tâche en Mo        |
| `JOB_RETENTION_HOURS`   | `24`                    | heures après lesquelles les tâches terminées sont supprimées |
| `SPEECH_GATE`           | `true`                  | écarte le texte transcrit que personne n'a prononcé (détecteur de voix) |
| `STT_UID`, `STT_GID`    | (`stt` de l'image, 1001) | utilisateur hôte propriétaire de `models/`, `logs/`, `recs/` (Docker) |
| `HF_HUB_OFFLINE`        | `0`                     | `1` une fois les modèles en cache : aucune requête au hub au démarrage |
| `CUDA_IMAGE`, `CUBLAS_PACKAGE`, `TORCH_VERSION`, `TORCH_CUDA`, `TORCH_ARCHES` | CUDA 13.0 | build CUDA de l'image GPU (compose) ; une carte Pascal définit les cinq, voir `.env.example` |
| `CTRANSLATE2`, `CTRANSLATE2_BUILD_IMAGE`, `CTRANSLATE2_VERSION`, `CTRANSLATE2_CUDA_ARCHES` | `wheel` | `source` compile CTranslate2 pour faster-whisper dans l'image, pour ces architectures CUDA (compose) ; voir docs/DEPLOY.md |
| `TZ`                    | `America/New_York`      | fuseau horaire des conteneurs (compose) |
| `OMP_NUM_THREADS`, `MKL_NUM_THREADS` | `1`        | threads CPU de torch ; 1 est le plus rapide pour le détecteur de voix (compose) |
| `STT_COMMAND`           | `python3 stt_server.py` | ligne de commande du conteneur serveur, par ex. gunicorn (compose) |
| `STT_HEALTH_START_PERIOD` | `60s`                 | durée pendant laquelle le healthcheck attend le chargement des modèles (compose) |
| `STT_WWW_PORT`          | `5053`                  | port de l'interface web (compose)                   |
| `STT_WWW_SCHEME`        | `https`                 | schéma de l'interface web, `https` ou `http` (compose) |
| `STT_URL`               | `http://localhost:5051` | client : URL de base du serveur                      |
| `STT_TOKEN`             | (vide)                  | client : jeton bearer envoyé au serveur              |

### Structure du projet

```text
speech-to-text/
├── stt_server.py        # Assemblage de l'application Flask, routes, point d'entrée
├── stt_client.py        # Client CLI qui envoie des fichiers au serveur
├── gu.py                # Configuration et hooks Gunicorn
├── libs/
│   ├── config.py        # toutes les variables d'environnement, lues une seule fois
│   ├── logs.py          # format de log partagé par l'application, uvicorn et les CLI
│   ├── errors.py        # réponses d'erreur JSON uniformes et handlers Flask
│   ├── auth.py          # authentification optionnelle par jeton statique
│   ├── audio.py         # conversion de l'envoi en WAV mono 16 kHz
│   ├── model_pool.py    # un pool par modèle de transcription, et un pour le diariseur
│   ├── catalog.py       # ce que le serveur sait faire, pour GET /api/models
│   ├── openai_api.py    # l'API /v1 compatible OpenAI : ses options, ses réponses et sa liste de modèles
│   ├── align.py         # joint les segments de transcription aux tours de parole
│   ├── live.py          # le WebSocket /api/stream : protocole et sessions
│   ├── stream.py        # cœur de la transcription en direct : pauses, phrases, transcription par phrase
│   ├── url_source.py    # sources URL pour /api/stream : vérification de l'adresse, lancement de ffmpeg
│   ├── speech_gate.py   # détecteur de voix qui écarte le texte que personne n'a prononcé
│   ├── metrics.py       # métriques Prometheus pour GET /metrics
│   ├── jobs.py          # tâches de fond : stockées sur disque, réservées sous verrou, exécutées par un thread worker
│   ├── longform.py      # un long enregistrement par morceaux : un modèle emprunté par morceau, locuteurs sur tout le fichier
│   ├── stt.py           # wrapper Whisper
│   ├── parakeet.py      # wrapper NVIDIA Parakeet, le second transcripteur
│   ├── fast_whisper.py  # wrapper faster-whisper (CTranslate2) qui regroupe les requêtes simultanées
│   ├── batching.py      # le thread qui décode en un lot les requêtes en attente d'un modèle
│   ├── backends.py      # nom de backend -> module de transcription (STT_BACKEND ou une entrée de STT_MODELS)
│   ├── registry.py      # quels modèles sont chargés et ce qu'une requête peut choisir
│   └── diarize.py       # diarisation des locuteurs (qui a parlé et quand, sans texte)
├── Dockerfile           # Construction GPU (CUDA 13.0 ; arguments de build pour CUDA 12.6 et Pascal)
├── Dockerfile-cpu       # Construction CPU
├── Dockerfile-www       # Image de l'interface web (nginx)
├── nginx/               # Configuration de stt_www : interface statique, proxy /api/, TLS auto-signé
├── www/                 # Interface web : Vue 2 sans étape de build, bibliothèques embarquées
├── constraints.txt      # Chaque version de dépendance résolue par l'image testée
├── docker/              # correctif CTranslate2 pour Maxwell (sm_52), appliqué par les builds CTRANSLATE2=source
├── docs/                # DEPLOY.md et les traductions du README
└── tests/               # Tests pytest, sans téléchargement de modèle ni GPU
```

### Développement

Les paquets système `ffmpeg` et `libsndfile1` doivent être présents. Installez les dépendances d'exécution et de développement :

```bash
pip install -e ".[dev]"
pre-commit install
```

Le Makefile enveloppe les tâches courantes :

```bash
make run            # foreground: python3 stt_server.py
make start          # background: PID -> .stt_server.pid, logs -> logs/stt_server.log
make stop           # stop the background server
make gunicorn       # run via gunicorn
make test           # pytest
make lint           # pre-commit (black + ruff)
make typecheck      # mypy
```

Lancé ainsi, le serveur n'écoute que sur `127.0.0.1`. Définissez `STT_HOST=0.0.0.0` pour accepter les connexions d'autres hôtes, et `STT_TOKENS` avec lui ; les images Docker écoutent toujours sur toutes les interfaces.

La suite de tests remplace les backends de modèles par des stubs, elle s'exécute donc en quelques secondes sans télécharger de modèle ni nécessiter de GPU. Elle couvre les routes HTTP et les catégories d'erreurs, la sélection du modèle et le registre, la résolution de la langue, le flux en direct et son découpage en phrases, les tâches sur de longs enregistrements, les sources par URL, l'attribution des locuteurs, le filtre de parole, le moteur de traitement par lots et la route compatible OpenAI. Ce qu'elle ne peut pas couvrir, ce sont les modèles eux-mêmes (le décodage sur un GPU), vérifiés sur un hôte GPU.

### Licence

[MIT](../LICENSE)
