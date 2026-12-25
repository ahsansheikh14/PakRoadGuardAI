# PakRoadGuardAI

Road-safety FYP: detect potholes and risky bike crossings on IJP Road and Murree Road, and raise alerts on CPU-only edge devices.

## Architecture

- **ML & Training (Kaggle):** Dataset inspection, preparation, training, and evaluation kernels.
- **Edge Inference (CPU / ONNX):** Frame extraction, CPU benchmarking, rule checks, and alert triggers.
- **App Layers (Planned):** FastAPI backend and React dashboard for reviewing incidents.

## Structure

| Folder | What it is for | Status |
|---|---|---|
| `ml/pothole/` | Pothole detection model: Kaggle kernels, docs, results | Active |
| `ml/vehicle/` | Vehicle detection/prep notebooks and kernels | Active |
| `ml/helmet_triple/` | Helmet / triple-riding detection workspace | Not started |
| `edge/` | Runs models on video, benchmarks CPU, extracts frames, raises alerts | In progress |
| `backend/` | FastAPI server | Planned |
| `frontend/` | React dashboard | Planned |
| `models/` | Exported `.onnx` models | Planned |
| `docs/` | Project-wide notes and architecture decisions | Active |
| `data/` | Local videos and pictures (not on GitHub) | Local only |

## Workflows

- **Push a Kaggle kernel (from repo root):**
  ```bash
  kaggle kernels push -p ml/pothole/kaggle/<notebook>
