# CLAUDE.md

## What this is

Calousel (IROS 2026, Song, Song, Kim): extrinsic calibration of non-overlapping multi-camera rigs
from pure rotation. The rig turns on a turntable while one circular-pattern board stays still. Each camera's
board poses (from DiscoCal) are put into an SE(3) optimisation through a latent turntable frame.
ROS 2 Humble, C++17 (Ceres 2.2, Sophus, OpenCV, yaml-cpp), with Python helper scripts.

## Layout

- `src/discocal` (git submodule, fork of DiscoCal): circular-target intrinsic calibration, board pose and
  covariance. Builds `libdiscocal`, `pydiscocal` (pybind11) and `run_mono.py`.
- `src/calousel`: `keyframe_extractor_cli` (stage 2: decodes a rosbag2, detects the board, picks keyframes by
  rotation windows), `optimize_extrinsics_cli` (stage 3: turntable-aware Ceres optimisation), and
  `calousel_pipeline` (stages 2+3). Core code: `keyframe_extraction_impl.cpp`, `extrinsic_optimization_impl.cpp`,
  `optimize.cpp`, `CLieAlgebra.cpp`.
- `src/camera_image_saver`: helper node that saves images from a topic.
- `examples/`: DiscoCal and Calousel configs, bundled calibration images (`data/image/cam{0,1}`, 15 each),
  GT (`data/gt.yaml`: cam0 to cam1 yaw 180 deg, 10 mm z displacement testbed_A to testbed_B),
  precomputed intrinsics and keyframes (`output/`), run scripts, and `scripts/evaluate_testbed_results.py`.
  The rosbags (`testbed_A.bag`, `testbed_B.bag`) come from a Google Drive folder linked in README.

## Build / run (native)

```bash
git submodule update --init --recursive
source /opt/ros/humble/setup.bash
colcon build --packages-select discocal calousel camera_image_saver && source install/setup.bash
examples/scripts/run_optimize_extrinsics_examples.sh      # stage 3 from shipped keyframes
python3 examples/scripts/evaluate_testbed_results.py
```
All paths in the configs are relative to the repo root. The scripts write into the tracked `examples/output/`.

## Docker (replication)

- Upstream `Dockerfile` (unchanged). `docker/Dockerfile.demo` is the same file with build jobs capped at 3 and
  `docker/run_demo.sh` as the default command.
- Build: `docker build --progress=plain -f docker/Dockerfile.demo -t osrr/isornorphism__calousel:demo .`
  (the submodule must be checked out first).
- Run: `docker run --rm --cpus=3 -e ROS_DOMAIN_ID=359 osrr/isornorphism__calousel:demo`. This runs DiscoCal on
  the bundled images, optimises extrinsics from the shipped keyframes and evaluates them against GT.
  If you mount the rosbags with `-v <data>/rosbag:/workspace/examples/data/rosbag`, it also runs the full
  keyframe extraction pipeline. Prints `[demo] RESULT: PASS|FAIL`. Outputs stay inside the container
  (`/tmp/calousel_demo`, `examples/output/extrinsic_results`).
- CPU-only; no GPU code.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/isornorphism__calousel:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/isornorphism__calousel:demo osrr/isornorphism__calousel:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
