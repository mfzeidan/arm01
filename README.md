# arm01 — SO-101 Sock-Sorting Robot

Autonomous sock-sorting prototype built on an **SO-101** robot arm (Feetech STS3215 servos), **LeRobot**, **NVIDIA Jetson Orin Nano**, and the **Claude Vision API**.

## How It Works
1. **Vision & planning (Claude Vision API):** Reads overhead/side camera frames of a labeled workspace grid, identifies matching pairs, and returns structured pick/place coordinates.
2. **Coordinator (`backend/`):** Python service capturing OpenCV camera feeds, translating workspace grid coordinates into calibrated servo joint angles, and sending motion commands.
3. **Actuation & edge inference (`scripts/`, Jetson Orin Nano):** Feetech serial bus control (`scservo_sdk`) and LeRobot ACT policy training/evaluation on CUDA (SM 8.7), plus custom 3D-printed mounts in `enclosure/`.

## Repository Layout
- `backend/` — Vision coordinator, arm skills, and grid-to-joint calibration (`app.py`, `arm_skills.py`, `calibration.py`)
- `scripts/` — Teleoperation (`teleop.py`), motor setup, camera calibration, and dataset sync helpers
- `enclosure/` — Custom STL mounts for the SO-101 base and pitch assembly
- `docs/` — Jetson Orin Nano setup, grid calibration, and recording guides

## Setup
Copy `backend/.env.example` to `backend/.env` and configure your `ANTHROPIC_API_KEY` and Jetson host settings before running.
