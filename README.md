# Road Surface Conditions Analyzer

Upload a road video — get it back with potholes, cracks, and alligator cracking boxed and labeled. Powered by **Roboflow Hosted Inference**, built with **FastAPI + React + Three.js**.

> **No GPU required. No local model. No message broker.** One `docker compose up` and it runs.

```
React (Three.js 3D UI)
        ↓ upload
    FastAPI backend
        ↓ OpenCV frame extraction
    Roboflow Hosted Inference API
        ↓ bounding boxes
    ffmpeg H.264 rendering
        ↓
    3D analytics dashboard
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, SQLite, OpenCV, ffmpeg |
| Frontend | React 18, TypeScript, Three.js, Tailwind CSS, Vite |
| Inference | Roboflow Hosted API (object detection) |
| Deployment | Docker Compose (3 containers: backend, frontend, media) |

---

## Quickstart

```bash
cp .env.example .env          # add your ROBOFLOW_API_KEY
docker compose up --build     # build and start
# open http://localhost:3007
```

**No API key?** Run fully offline with synthetic detections:

```bash
MOCK_DETECTOR=1 docker compose up --build
```

---

## What it does

1. **Upload** — drag-and-drop a road video (MP4, MOV, AVI, MKV, WEBM, up to 200 MB)
2. **Analyze** — backend samples frames, sends each to Roboflow, receives detection boxes
3. **Render** — boxes drawn on every frame, encoded to H.264 with ffmpeg
4. **Dashboard** — 3D animated result view with job history, severity timeline, CSV/JSON export

---

## Key Design Decisions

- **Single-worker queue** — `ThreadPoolExecutor(max_workers=1)` keeps Roboflow API calls serialized without a message broker
- **Frame stride** — only every Nth frame is sent to Roboflow; boxes from the last analyzed frame fill the gaps, keeping the overlay continuous while reducing API cost
- **ffmpeg over OpenCV VideoWriter** — OpenCV's default `mp4v` encoder produces files browsers refuse to play; ffmpeg outputs H.264/yuv420p/+faststart for full browser compatibility
- **SQLite for persistence** — progress is written every ~1%; the React UI polls at 1 Hz, so the user always sees live progress

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `ROBOFLOW_API_KEY` | — | Required (unless `MOCK_DETECTOR=1`) |
| `MODEL_ID` | `road-damage-medium-9semt/1` | Roboflow project/version |
| `CONF_THRESHOLD` | `0.35` | Minimum detection confidence |
| `FRAME_STRIDE` | `5` | Send every Nth frame to inference |
| `MAX_UPLOAD_MB` | `200` | Upload size cap |
| `MOCK_DETECTOR` | `0` | `1` = offline demo with fake boxes |

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Config readiness check |
| `POST` | `/api/v1/jobs` | Upload video → returns `job_id` |
| `GET` | `/api/v1/jobs/{id}` | Status, progress, ETA, summary |
| `GET` | `/api/v1/jobs/{id}/detections` | Paginated results (`?format=csv\|json`) |
| `GET` | `/api/v1/jobs/{id}/timeline` | Detections bucketed over time |
| `GET` | `/api/v1/stats` | Aggregates + API call metrics |

Interactive docs: `http://localhost:8007/docs`

---

## Demo Data

```bash
# Generate a 20s synthetic road clip
docker compose exec backend python /scripts/make_sample.py /samples/road_demo.mp4 --seconds 20

# Seed 3 pre-finished jobs so the dashboard is never empty
docker compose exec backend python /scripts/seed_demo.py
```

---

## Ports

| Port | Service |
|---|---|
| `3007` | React frontend (nginx) |
| `8007` | FastAPI backend |
| `3006` | Processed video files (nginx, range requests) |

---

## Local Development (without Docker)

```bash
# Backend — requires ffmpeg on PATH
cd backend && pip install -r requirements.txt
set MEDIA_ROOT=../media & set DB_PATH=../media/app.db
uvicorn app.main:app --reload --port 8007

# Frontend
cd frontend && npm install && npm run dev
```

---

## License

MIT
