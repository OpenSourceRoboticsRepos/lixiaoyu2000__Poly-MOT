# CLAUDE.md

## What this is
Poly-MOT (IROS 2023): a learning-free 3D multi-object tracker for nuScenes (tracking-by-detection).
It chooses tracking criteria per object category: category-specific motion models (CTRA, Bicycle, CA, CV, CTRV)
in linear/extended Kalman filters, category-specific similarity metrics (GIoU 3D/BEV, IoU, Euclidean) and
thresholds, and a two-stage data association. Paper: AMOTA 73.1 on nuScenes val with CenterPoint detections.

## Build / environment
Python 3.7 (`environment.yaml`, `requirements.txt`): numpy, numba, shapely, pyquaternion, lap, motmetrics 1.1.3,
nuscenes-devkit. No compiled code, no GPU, no neural network.

## Run
1. Detections in nuScenes `.json` format (e.g. CenterPoint val), ordered chronologically
   (`data/script/reorder_detection.py`) plus a first-frame token table (`data/script/first_frame.py`); both
   scripts need the nuScenes trainval metadata and have hard-coded paths.
2. `python test.py --nusc_path <nuscenes> --detection_path <ordered dets> --first_token_path <table>`
   tracks all scenes (`--process N` for multiprocessing) and runs nuScenes `TrackingEval` (hard-coded
   `v1.0-trainval` / `val`).

## Architecture
- `test.py`: argparse at import time; `main()` = tracking loop writing `results.json`; `eval()` = nuScenes eval.
- `dataloader/nusc_loader.py`: per-frame score filter + NMS (`pre_processing/`).
- `tracking/nusc_tracker.py`: prediction, two-stage association (`geometry/nusc_distance.py` metrics,
  `utils/matching.py` Hungarian/Greedy/MNN), trajectory management (`nusc_trajectory.py`, `nusc_life_manage.py`,
  `nusc_score_manage.py`).
- `motion_module/`: `kalman_filter.py` (LinearKalmanFilter, ExtendKalmanFilter), `motion_model.py` (CA, CV, CTRA,
  CTRV, BICYCLE).
- `config/nusc_config.yaml`: all hyperparameters (the paper's CenterPoint setting).

## Docker (replication)
- `Dockerfile`: python:3.7-slim-bullseye with pinned era-compatible packages (nuscenes-devkit 1.1.10 `--no-deps`),
  non-root user, CMD runs `docker/run_demo.py`.
- `docker/fetch_data.sh <dir>`: CenterPoint val detections (312 MB, public Google Drive) + nuScenes v1.0-mini
  metadata tables (streamed from the public v1.0-mini.tgz, no account).
- `docker/prepare_mini.py`: ordered detection file + first-token table for the 2 `mini_val` scenes.
- `docker/run_demo.py`: imports upstream `test.main()` unchanged, tracks mini_val with the repo config and with an
  ablation (CA + linear KF for every class, one-stage association), evaluates both with
  `TrackingEval(eval_set='mini_val', nusc_version='v1.0-mini')`, prints `[demo] RESULT: PASS|FAIL`.
  Outputs go to `$POLYMOT_OUT` or a temp dir.

```bash
bash docker/fetch_data.sh /path/polymot_data
docker build -t osrr/lixiaoyu2000__poly-mot:demo .
docker run --rm -v /path/polymot_data:/data:ro osrr/lixiaoyu2000__poly-mot:demo
```
