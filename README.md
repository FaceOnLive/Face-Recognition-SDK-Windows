<!-- faceonlive-brand:start -->
<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
<a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/docs.svg" alt="Read the docs" width="137" height="28"></a>&nbsp;
<a href="https://huggingface.co/FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/demos.svg" alt="Try live demos" width="142" height="28"></a>&nbsp;
<a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/evaluation.svg" alt="Request evaluation" width="152" height="28"></a>
<br>
<a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows" title="FaceOnLive website"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/faceonlive.svg" alt="FaceOnLive website" width="24" height="24"></a>&ensp;
<a href="mailto:contact@faceonlive.com" title="Email FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/email.svg" alt="Email FaceOnLive" width="24" height="24"></a>&ensp;
<a href="https://www.linkedin.com/company/faceonlive-sdk/" title="FaceOnLive on LinkedIn"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/linkedin.svg" alt="FaceOnLive on LinkedIn" width="24" height="24"></a>&ensp;
<a href="https://x.com/face_on_live" title="FaceOnLive on X"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/x.svg" alt="FaceOnLive on X" width="24" height="24"></a>&ensp;
<a href="https://huggingface.co/FaceOnLive" title="FaceOnLive on Hugging Face"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/huggingface.svg" alt="FaceOnLive on Hugging Face" width="24" height="24"></a>
<br>
<a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/agent-solutions-badge.png" alt="Agent Solutions" width="168" height="23" align="absmiddle"></a>&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.
</p>

<p align="center"><sub><b>Fast, accurate on-premise face recognition server for Windows: face detection, 1:1 matching, 1:N identification and liveness detection via REST API and Python. Fully offline. FaceOnLive.</b></sub></p>

> Part of the [FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) · [Face-Recognition-SDK-Windows on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows)
<!-- faceonlive-brand:end -->

# FaceOnLive Face Recognition SDK for Windows — 1:N Face Identification & Liveness, On-Premise

<!-- faceonlive-overview:start -->
<p align="center">
<img src="https://img.shields.io/badge/platform-Windows-7A5BC4?style=flat-square&logo=windows&logoColor=white" alt="badge">
<img src="https://img.shields.io/badge/runs-100%25_offline-2A1E3D?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/liveness-passive-C0541A?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/by-FaceOnLive-EC8A3A?style=flat-square" alt="badge">
</p>

On-premise **face recognition server for Windows**: face detection, 1:1 verification, **1:N face identification** and passive **liveness detection** behind a simple REST API. It runs fully offline on your own machine.

| | |
| --- | --- |
| **Platform** | Windows |
| **Integration** | REST API · Python |
| **Deployment** | On-premise server — your hardware, your network |
| **Website** | [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) |

### Highlights

- **Passive liveness detection** — one capture, no blinks or head turns; rejects photo, screen-replay and mask attacks
- **Face recognition** — detection, 1:1 matching and 1:N identification against your own enrolled people
- **Private by design** — offline, no cloud calls; biometric data stays on your device or server
- **Production licensing** — license keys bound to your app id or machine code

### Use cases

eKYC and customer onboarding · access control and face attendance · visitor and workforce check-in · fraud prevention · presentation-attack detection.
<!-- faceonlive-overview:end -->

<!-- faceonlive-seo:start -->
## Face recognition & liveness on Windows: FAQ

**What is a face recognition SDK for Windows?**
A library you embed to detect faces, match two faces (1:1) and identify people against enrolled faces (1:N). This SDK also includes passive liveness detection to reject printed photos, screen replays and masks, and it runs on your own server with no cloud calls.

**How does liveness detection stop spoofing in an eKYC flow?**
Run it on the selfie before you trust the face match. Combine it with a check that the ID document is genuine, and keep a manual review path for borderline scores.

**Does it work offline? Where does biometric data go?**
It works offline. Images and biometric data stay on your server; nothing is sent to FaceOnLive.

**Can I use it for face attendance, access control or customer identification?**
Yes. Enrol people once, then identify them against the gallery (1:N), or match a selfie to a single ID portrait (1:1) for eKYC.

**How do I get a license?**
Request a trial at [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows). License keys are bound to your server's machine code.

**Prefer an API to hosting it yourself?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows): the same kinds of checks as REST endpoints, with nothing to host.

### Related repositories

| Need | Repository |
|---|---|
| Face liveness / anti-spoofing (Windows) | [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows) |
| ID card, passport & driver license OCR (with document liveness) (Windows) | [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| Face attendance system (open source) | [face-attendance-system](https://github.com/FaceOnLive/face-attendance-system) |
| Face access control (open source) | [face-access-control](https://github.com/FaceOnLive/face-access-control) |
| Docker Compose setup for the engines | [face-recognition-docker](https://github.com/FaceOnLive/face-recognition-docker) |
| Python client for the Identity Hub API | [faceonlive-python](https://github.com/FaceOnLive/faceonlive-python) |
| eKYC, liveness and ID verification guides | [kyc-guides](https://github.com/FaceOnLive/kyc-guides) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

**Next step:** [read the Windows docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows#fr-windows) or [request a trial](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows).

<!-- faceonlive-seo:end -->


Jump: [Quick start](#quick-start) · [Get the runtime](#get-the-runtime) · [Start the API](#start-the-api) · [SDK License](#sdk-license) · [Try it](#try-it) · [1:N identification](#1n-identification) · [Setup on your own app](#setup-on-your-own-app) · [About SDK](#about-sdk)

## Quick start

- [ ] Download the runtime from [Releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows/releases) and extract it into `lib\cpu\` — [Get the runtime](#get-the-runtime)
- [ ] `pip install -r requirements.txt` then `run.bat` — API on **8092**
- [ ] Copy the machine code from the terminal (or `GET /api/v1/license/device-id`)
- [ ] Contact FaceOnLive for a license key → paste it at the prompt, or `POST /api/v1/license/activate`
- [ ] Enroll your people, then **identify any face against all of them** — [1:N identification](#1n-identification)
- [ ] Try it with Swagger (`/docs`), Postman, curl, or the Gradio demo on **9092** (`run_demo.bat`)

## Features

| Feature | API |
| ------- | --- |
| **1:N identification** — search the enrollment gallery for every face in a photo | `POST /api/v1/identify` · [how it works](#1n-identification) |
| **Gallery** — enroll, list, search, rename, delete, import a folder | `/api/v1/persons` · `/api/v1/faces` · `/api/v1/persons/import` |
| Find people who look like a given face | `POST /api/v1/similar` |
| **1:1 verification** (two images) | `POST /api/v1/faces/compare` · `sdk.match` |
| Face detection (bounding box, landmarks, pose, attributes) | `POST /api/v1/faces/detect` · `sdk.detect` |
| Face quality analysis (ICAO-style checks) | `POST /api/v1/faces/quality` · `sdk.quality` |
| Face template extraction and similarity | `POST /api/v1/faces/embeddings` · `POST /api/v1/faces/compare-embeddings` |
| Health / machine code / activate / license | `GET /api/v1/health` · `GET /api/v1/license/device-id` · `POST /api/v1/license/activate` · `GET /api/v1/licenseStatus` |

## Before you start

| Step | What you need |
| ---- | ------------- |
| 1 | Windows 10/11 **x64**, Python 3.10+ |
| 2 | The runtime in `.\lib\cpu\` — see [Get the runtime](#get-the-runtime) |
| 3 | Start **without** a license, copy the machine code, send it to FaceOnLive, then activate with your license key |

You do **not** need a license to start the API. Product endpoints unlock after you activate.

### System requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 4 GB | 8 GB |
| OS | Windows 10 x64 | Windows 11 |
| Python | 3.10+ | 3.12 |

## Get the runtime

`lib\cpu\` is empty on GitHub because the native libraries and model files are too large. Download the runtime archive from the [Releases page](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows/releases) and extract it **directly** into `lib\cpu\`. Expected layout:

```text
Face-Recognition-SDK-Windows/
└── lib/
    └── cpu/
        ├── FaceEngine.dll
        ├── facerec.dll
        ├── onnxruntime.dll
        ├── facesdk_models.dat
        └── ... (OpenCV, OpenSSL, and VC++ runtime DLLs from the export)
```

Wrong layout: `lib\cpu\SomeFolder\FaceEngine.dll` (a nested folder breaks local runs).

```bat
dir lib\cpu\FaceEngine.dll
dir lib\cpu\facerec.dll
dir lib\cpu\facesdk_models.dat
```

`run.bat` puts `lib\cpu` on `PATH`.

## Start the API

You can start **without** a license — the server prints your machine code on startup.

```bat
pip install -r requirements.txt
run.bat
```

API: **http://127.0.0.1:8092**

The API starts even if activation fails. Copy the **machine code** from the log and send it to FaceOnLive.

## SDK License

Licenses are **offline** and bound to your machine. Offline cryptography is pre-packaged within the SDK — no third-party licensing libraries or external OpenSSL installations are required.

### How to get a license

1. **Start the server** ([above](#start-the-api)). A license is not required for the first start.
2. **Copy the machine code** from the terminal, or fetch it with `GET /api/v1/license/device-id`.
3. **Send that machine code** to FaceOnLive. We will issue a license key for that code.
4. **Activate** with the license key:

```bat
:: After run.bat, paste the license key at the terminal prompt. You can try 3 times.

:: Or paste the license key into .\license.txt (overwrite the file), then:

curl -s -X POST http://127.0.0.1:8092/api/v1/license/activate -H "Content-Type: text/plain" --data-binary @license.txt
```

Use the machine code from the PC where you will deploy. **Windows machine codes are unique to each PC.**

### License capabilities

This product exposes **recognition** APIs only.

```bat
curl -s http://127.0.0.1:8092/api/v1/licenseStatus
```

## 1:N identification

This is what the product is for. **1:1 verification** answers *are these two photos the same person?*; **1:N identification** answers *who is this?* — it takes one photo, finds every face in it, and searches your whole enrollment gallery for each one, returning a ranked candidate list with similarity scores.

The gallery is a local database on this machine (`data\`: SQLite plus face crops). It holds **persons**, and each person can have **several photos** — more photos per person make identification more reliable. Nothing leaves the machine.

### 1. Enroll your people

```bat
:: One person per photo. Photos with the same name can be merged into one person.
curl -s -X POST http://127.0.0.1:8092/api/v1/persons -F "image=@anna.jpg" -F "name=Anna Lee"
curl -s -X POST http://127.0.0.1:8092/api/v1/persons -F "image=@anna2.jpg" -F "name=Anna Lee" -F "merge_by_name=true"

:: A whole folder at once, subfolders included (set FACESDK_IMPORT_ROOT first — see Security).
:: name_from=file takes each person's name from the file name, name_from=folder from its folder.
curl -s -X POST http://127.0.0.1:8092/api/v1/persons/import -F "directory=staff" -F "name_from=file"
```

Enrollment checks:

| Check | What happens |
| ----- | ------------ |
| Duplicate | On by default (`duplicate_check` in `PATCH /api/v1/settings`). Rejects a face that already matches another person (code `-7`, HTTP 409). Send `on_duplicate=add` to add the photo to that person, or `new` to enroll anyway. |
| Quality | Off by default to keep enrollment fast. Send `check_quality=true` to reject blurry, tiny, strongly turned, or low-quality faces with a reason (code `-8`, HTTP 422). Lighting and head tilt only warn. |

### 2. Identify

```bat
:: Every face in the photo, top 5 candidates each
curl -s -X POST http://127.0.0.1:8092/api/v1/identify -F "image=@probe.jpg" -F "top_k=5"

:: Override the decision threshold for one request
curl -s -X POST http://127.0.0.1:8092/api/v1/identify -F "image=@probe.jpg" -F "threshold=0.85"
```

Each face in the answer carries:

| Field | What it tells you |
| ----- | ----------------- |
| `status` | `identified` when the best candidate is at or above the decision threshold, otherwise `no_match` |
| best match | The person id, name, and similarity score |
| candidates | The ranked list, longest first, each with its own similarity |
| timing | How long the template extraction and the gallery search took |

The **decision threshold** is not hard-coded: send `threshold` with a request, change the stored default with `PATCH /api/v1/settings`, or set it in the demo's Settings panel. `top_k` is per request. `POST /api/v1/similar` answers the related question — *who in the gallery looks like this person?*

In Python, [`gallery.py`](gallery.py) is the same logic in process:

```python
import gallery

gallery.enroll(base64_image, name="Anna Lee")
result = gallery.identify(base64_probe, top_k=5)   # per-face status and candidates
```

Error codes: `-1` bad input · `-2` no face · `-4` import not allowed · `-5` too large · `-6` more than one face · `-7` duplicate · `-8` low quality · `-10` not found.

## Try it

### Health

```bat
curl -s http://127.0.0.1:8092/api/v1/health
```

### Interactive API docs (Swagger)

Open **http://127.0.0.1:8092/docs** while the API runs. Every route, parameter, and error code is listed there, and you can send requests from the page. The OpenAPI 3 description is at `/api/v1/openapi.json`, for generating clients in any language.

### Security

By default the API listens on **127.0.0.1** (this machine only) and sends no CORS headers.

| Variable | Purpose |
| -------- | ------- |
| `FACESDK_BIND_HOST` | Listen address. Default `127.0.0.1` (this machine only). |
| `FACESDK_CORS_ORIGINS` | Comma-separated browser origins allowed to call the API. |
| `FACESDK_IMPORT_ROOT` | Folder that `POST /api/v1/persons/import` may read. Import is off when unset. |
| `FACESDK_MAX_UPLOAD_MB` | Largest request (default 20). |

### Postman

Import [`postman/FaceRecognition-API.postman_collection.json`](postman/FaceRecognition-API.postman_collection.json).

Default base URL: `http://127.0.0.1:8092`. Routes are `/api/v1/*`.

### Demo UI (Gradio) — local only

A local FaceOnLive Face Recognition demo in the browser. The API must already be running on port 8092.

```bat
pip install -r requirements-demo.txt
run_demo.bat
```

Open **http://127.0.0.1:9092**. Sample images, when present, are in `assets/examples/samples/`.

| Tab | What it shows |
| --- | ------------- |
| **Face Detection** | Faces, pose, and attributes (age, emotion, glasses, mask, …), with a Result table and Raw JSON |
| **Quality Assessment** | ICAO-style face image quality checks |
| **1:1 Verification** | Compares two photos: Match or No match against the decision threshold, plus the similarity of every face pair |
| **1:N Identification** | Searches the local gallery for every face in a photo, with a ranked candidate list and timing — see [1:N identification](#1n-identification) |
| **Gallery** | Enroll from files or a whole directory, search, rename, add or remove photos, find possible duplicates |
| **API** | Endpoint list, curl examples, and links to the Swagger docs |

## Setup on your own app

Two ways to call the same engine.

| Path | When to use |
| ---- | ----------- |
| **HTTP API** (`run.bat`) | Any language. Keep the API running and send images to it. |
| **`sdk.py`** | Python on the **same** Windows machine as `lib\cpu\`. No HTTP hop. |

**HTTP (any language)**

1. Start the API with `run.bat` and activate it once.
2. Call `/api/v1/faces/detect`, `/api/v1/faces/quality`, `/api/v1/faces/compare`, `/api/v1/identify`, `/api/v1/persons`, … Images go as base64 JSON or as form-data files.
3. Check every response for the error codes listed under [Try it](#try-it).

**Python in-process**

1. Copy [`sdk.py`](sdk.py) and `lib\cpu\` into your project.
2. Put `lib\cpu` on `PATH` (that is all `run.bat` does).
3. Call `get_machine_code` → `activate` → `init_sdk`, then the recognition calls.

The Gradio demo (`demo.py` / `run_demo.bat`) is a local test UI. You do not need it in production.

## About SDK

[`sdk.py`](sdk.py) is the Python binding. Every call returns `0` on success, or an error code.

**1. Get the machine code and request a license**

```python
import sdk

print(sdk.get_machine_code())
```

**2. Activate, then initialize**

```python
ret = sdk.activate("license.txt")   # 0 on success
if ret == 0:
    ret = sdk.init_sdk()            # 0 on success

status = sdk.get_license_status()   # what the key unlocks
```

**3. Call the engine**

```python
sdk.detect(base64_image)                      # faces, pose, attributes
sdk.quality(base64_image)                     # ICAO-style quality checks
sdk.feature(base64_image)                     # face template
sdk.match(base64_image1, base64_image2)       # 1:1 verification
sdk.similarity(feature1_b64, feature2_b64)    # compare two templates
```

**4. Gallery and 1:N identification**

[`gallery.py`](gallery.py) keeps the enrolled people in SQLite and searches them with `sdk.feature` and `sdk.similarity`:

```python
import gallery

gallery.enroll(base64_image, name="Anna Lee")
result = gallery.identify(base64_probe, top_k=5)   # per-face status and candidates
```

HTTP endpoints (under `/api/v1`): `health`, `license/device-id`, `licenseStatus`, `backend`, `license/activate`, `faces/detect`, `faces/quality`, `faces/compare`, `faces/embeddings`, `faces/compare-embeddings`, `identify`, `similar`, `settings`, `persons`, `persons/{id}`, `persons/import`, `faces/{id}`, `faces/{id}/image`. Full reference: `/docs`.

<!-- faceonlive-footer:start -->
---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | [Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) · [.NET](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows-DotNet) |
| **Face Liveness Detection (anti-spoofing)** | [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS) · [Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| **ID Card, Passport & Driver License** | [Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| **ID Document Liveness** | [Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| **DeepFake Detection** | [Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| **AI agents & MCP** | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) · [solutions.faceonlive.si](https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) |

**Website** [faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=Face-Recognition-SDK-Windows) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** [contact@faceonlive.com](mailto:contact@faceonlive.com) · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
<!-- faceonlive-footer:end -->
