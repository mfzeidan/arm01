# arm01 — SO-101 Sock Sorting Robot

## Project Overview

Autonomous sock sorting using an SO-101 robot arm guided by Claude Vision API. Claude identifies matching sock pairs from camera images, reads grid coordinates from a physical workspace mat, and commands the arm to pick-and-place socks into paired piles.

## Current Status

- [x] LeRobot 0.5.1 installed (editable, from source at `./lerobot/`) — Mac dev
- [x] Conda env `lerobot` (Python 3.12, PyTorch 2.10.0, MPS available) — Mac dev
- [x] Feetech servo SDK installed
- [x] TPU compliant gripper STLs identified (SO-ARM100 repo)
- [x] 2x USB cameras ordered (720p UVC, 120° DFOV, USB 2.0)
- [x] GitHub repo created (mfzeidan/arm01)
- [x] Dry-erase battle grid mat ordered (Melee Mats 35x48", 1" squares, arriving 2026-03-20)
- [x] TPU 95A filament acquired (for compliant gripper, if needed)
- [x] Jetson Orin Nano fully configured — Python 3.10, PyTorch 2.8.0 (CUDA SM 8.7 ✅), LeRobot v0.4.4, Feetech SDK, OpenCV, all deps (see `docs/jetson-setup.md`)
- [ ] Arm hardware arrives 2026-03-20 (Friday)
- [ ] Motor setup + calibration
- [ ] Camera mounting + discovery
- [ ] Grid mat workspace setup + coordinate labeling
- [ ] Grid-to-joint-angle calibration (one-time)
- [ ] Pick-and-place training data collection (80-100 episodes, 3 sessions — see `docs/training-data-guide.md`)
- [ ] ACT policy training on Jetson
- [ ] Claude Vision coordinator script
- [ ] 4-sock test (2 pairs, distinct colors)
- [ ] Scale to 30 socks (15 pairs)

## Architecture

```
┌─────────────────────────────────────┐
│         CLAUDE VISION API           │
│  - Identifies sock pairs by color/  │
│    pattern from camera images       │
│  - Reads grid coordinates from mat  │
│  - Plans pick order + placement     │
└──────────┬──────────────────────────┘
           │ camera images up / instructions down
           │
┌──────────▼──────────────────────────┐
│   COORDINATOR (Python on Jetson)    │
│  - Captures camera frames           │
│  - Sends images to Claude API       │
│  - Translates grid coords to arm    │
│    joint positions via lookup table  │
│  - Invokes LeRobot motor control    │
└──────────┬──────────────────────────┘
           │ Feetech serial bus
           │
┌──────────▼──────────────────────────┐
│         SO-101 FOLLOWER ARM         │
│  - 6x Feetech STS3215 servos       │
│  - TPU compliant gripper (Fin Ray)  │
│  - ~25-30cm reach                   │
└─────────────────────────────────────┘
```

## Hardware

| Component | Details |
|-----------|---------|
| Robot Arm | SO-101 (follower + leader), Feetech STS3215 servos |
| USB Hub | j5create JCH342EW (USB-C to 4-port USB-A) — used on MacBook Air for servo boards. OK for serial; do NOT use for cameras (frame drops). |
| Gripper | Stock rigid (default) + TPU compliant (Fin Ray, print from SO-ARM100 repo) |
| Cameras | 2x 720p USB 2.0 UVC, 120° DFOV (top-down + front/side angle) |
| Compute (training) | NVIDIA Jetson Orin Nano Super Developer Kit |
| Compute (data collection) | Mac Mini M4 16GB |
| Compute (development) | MacBook Air M4 16GB |
| 3D Printer | Bambu Lab P1S (PLA + TPU 95A for compliant gripper) |
| Workspace | Melee Mats DND battle grid mat (35x48", 1" squares, wet/dry erase) with hand-labeled chess-style coordinates |

## Coordinate System

Physical grid mat on the workspace with chess-style labels (A-J across top, 1-12 down side). Claude reads coordinates from camera images. One-time calibration maps grid positions to arm joint angles stored as a lookup table with interpolation for in-between points.

## Directory Structure

```
arm01/
├── CLAUDE.md              # This file — project memory
├── README.md              # Human-readable overview
├── lerobot/               # LeRobot (editable install from source)
├── backend/               # Coordinator server (Python, runs on Jetson)
│   ├── app.py             # Main coordinator: camera → Claude API → arm commands
│   ├── calibration.py     # Grid-to-joint-angle calibration + lookup
│   ├── requirements.txt
│   └── .env.example
├── enclosure/             # 3D printed parts (OpenSCAD source + STL exports)
├── scripts/               # Operational shell scripts
├── docs/                  # Status docs, troubleshooting, lessons learned
└── .claude/               # Claude Code settings
```

## Software Stack

| Layer | Tech |
|-------|------|
| Motor control (Jetson) | LeRobot v0.4.4 + Feetech SDK (`scservo_sdk`) — Python 3.10 |
| Motor control (Mac dev) | LeRobot v0.5.0 + Feetech SDK — Python 3.12 |
| Policy training | ACT (Action Chunking Transformers) on Jetson (CUDA 12.6) |
| PyTorch (Jetson) | 2.8.0 from `pypi.jetson-ai-lab.io/jp6/cu126` (Python 3.10, SM 8.7, numpy 1.26.4) |
| PyTorch (Mac dev) | 2.10.0 (MPS, Python 3.12) |
| Vision/reasoning | Claude Vision API (Anthropic) |
| Coordinator | Python (FastAPI or Flask) on Jetson |
| Camera capture | OpenCV 4.12.0 (`cv2.VideoCapture`) |
| 3D design | OpenSCAD (parametric), Bambu Studio (slicer) |

## Key Commands

```bash
# Activate environment
conda activate lerobot

# Find USB ports for arms
lerobot-find-port

# Setup motors (one at a time, follower then leader)
lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/tty.PORT
lerobot-setup-motors --teleop.type=so101_leader --teleop.port=/dev/tty.PORT

# Calibrate arms
lerobot-calibrate --robot.type=so101_follower --robot.port=/dev/tty.PORT
lerobot-calibrate --teleop.type=so101_leader --teleop.port=/dev/tty.PORT

# Find cameras
lerobot-find-cameras

# Teleoperate (test)
lerobot-teleoperate \
  --robot.type=so101_follower --robot.port=/dev/tty.FOLLOWER \
  --teleop.type=so101_leader --teleop.port=/dev/tty.LEADER

# Record episodes (with 2 cameras, local only)
lerobot-record \
  --robot.type=so101_follower --robot.port=/dev/tty.FOLLOWER \
  --robot.cameras.top.type=opencv --robot.cameras.top.index_or_path=0 \
  --robot.cameras.top.width=640 --robot.cameras.top.height=480 --robot.cameras.top.fps=30 \
  --robot.cameras.front.type=opencv --robot.cameras.front.index_or_path=1 \
  --robot.cameras.front.width=640 --robot.cameras.front.height=480 --robot.cameras.front.fps=30 \
  --teleop.type=so101_leader --teleop.port=/dev/tty.LEADER \
  --dataset.repo_id=sock_sorting --dataset.push_to_hub=false

# Train ACT policy (on Jetson)
lerobot-train \
  --dataset.repo_id=sock_sorting \
  --dataset.root=/path/to/data \
  --policy.type=act \
  --policy.push_to_hub=false

# Eval (autonomous)
lerobot-eval \
  --robot.type=so101_follower --robot.port=/dev/tty.FOLLOWER \
  --policy.path=outputs/train/model
```

## Network / Access

| Device | Access |
|--------|--------|
| Mac Air (dev) | Local — current machine |
| Mac Mini | SSH from Mac Air (TODO: document IP/hostname) |
| Jetson Orin Nano | Tailscale: `ssh <user>@<jetson-tailscale-ip>` / Local WiFi: `ssh <user>@<jetson-lan-ip>` (DHCP, may change) |

## Shopping List

| Item | Status | Notes |
|------|--------|-------|
| SO-101 arm kit (leader + follower) | Arriving 2026-03-20 | Includes Feetech STS3215 servos |
| 2x 720p USB cameras (120° DFOV) | Ordered | UVC, plug-and-play on Mac/Jetson |
| Dry-erase battle grid mat (35x48") | Arriving 2026-03-20 | Melee Mats DND Starter Set, 1" squares, label with chess-style coordinates |
| TPU 95A filament (1kg, 1.75mm) | Acquired | For compliant gripper — only if stock gripper fails on socks |
| Test socks | TODO | 4-5 very distinct colors, cheap multi-packs for initial testing |

## Sock Sorting Architecture (Claude + ACT Hybrid)

```
┌──────────────────────────────────────────┐
│            CLAUDE VISION API             │
│  1. Sees camera image of workspace       │
│  2. Reads grid coordinates from mat      │
│  3. Identifies sock pairs by color/      │
│     pattern                              │
│  4. Returns: "pick from B3, place at J1" │
└──────────┬───────────────────────────────┘
           │  ~1-2s per API call
           │
┌──────────▼───────────────────────────────┐
│    COORDINATOR (Python on Jetson/Mac)    │
│  - Captures camera frames (OpenCV)       │
│  - Sends images to Claude API            │
│  - Parses grid coords from response      │
│  - Looks up joint angles from grid       │
│    calibration table                     │
│  - Commands arm via LeRobot              │
│  - Loops: pick → verify → next           │
└──────────┬───────────────────────────────┘
           │  Feetech serial bus
           │
┌──────────▼───────────────────────────────┐
│    SO-101 FOLLOWER ARM                   │
│  - ACT policy for pick-and-place skill   │
│    (OR direct joint position control     │
│     via calibration lookup table)        │
│  - 6x Feetech STS3215 servos            │
│  - Stock rigid gripper (→ TPU if needed) │
└──────────────────────────────────────────┘
```

### Claude API Call Pattern (per sorting run)

| Phase | Calls | What Claude Does |
|-------|-------|------------------|
| Initial scan | 1 | Identify all socks + match pairs from camera image |
| Per sock move | 1-2 | "Pick from X, place at Y" + verify after move |
| Error recovery | ~5-10 | Re-scan after drops, failed grips |
| **Total (30 socks)** | **~40-70** | **~$0.50-2.00 per full sort** |

### Future Upgrade Path: SmolVLA

[SmolVLA](https://huggingface.co/blog/smolvla) is a 450M param VLA from HuggingFace, trained on SO-100/101 data via LeRobot. Could replace ACT for the low-level pick-and-place skill. Keep Claude for high-level reasoning (pair matching, sort planning). SmolVLA may run on the Jetson Orin Nano (8GB, 67 TOPS) — needs testing.

## Gripper Options

1. **Stock rigid gripper** — default, try first
2. **TPU grip pads** — snap-on friction pads ([Thingiverse](https://www.thingiverse.com/thing:7153144))
3. **TPU compliant gripper** — Fin Ray effect, drop-in replacement. STLs at `SO-ARM100/Optional/Compliant_Gripper/stl/`. Print in TPU 95A, 20% infill on Bambu P1S.
4. **Fin-Ray gripper** — community design ([MakerWorld](https://makerworld.com/en/models/2075813))
5. **PincOpen** — advanced, interchangeable fingertips ([pollen-robotics](https://pollen-robotics.github.io/PincOpen/))

## Camera Mounts

- Overhead mount STLs at `../so101-camera-mounts/overhead/`
- Wrist mount STL at `../so101-camera-mounts/wrist/`
- Snap-on gripper camera mount ([Thingiverse](https://www.thingiverse.com/thing:7033586))

## Training Data Collection

### Camera Setup (3 cameras)
- **Right camera**: ~20" high, to the right of arm, looking down at workspace. Captures sock position + grid labels.
- **Wrist camera**: Mounted on gripper. Moves with arm — close-up view of gripper-to-sock contact.
- **Across camera**: Opposite side of arm, looking down at workspace. Second angle for depth/context.
- Plug all 3 cameras **directly into USB ports** — NOT through a USB hub (too slow, drops frames).
- **Mount right + across cameras rigidly** — clamp, bracket, or tape. Never move after recording starts.
- Wrist camera moves with the arm — ensure cable has enough slack and won't snag.

### What to Train
Multiple manipulation skills — not just a single grab. See `docs/training-data-guide.md` for the full breakdown. The model does NOT decide which sock to pick — Claude handles that. The ACT policy only handles physical manipulation.

### Episode Count
- **80-100 episodes** across 3 recording sessions (~60 min total teleoperation)
- Each episode: ~20-30 seconds
- **Session 1 (40 eps):** Pick flat socks, place on empty mat — grid coverage + sock variety
- **Session 2 (25 eps):** Pick sock, place ON TOP of another sock (the actual sorting move)
- **Session 3 (35 eps):** Bunched/folded socks + intentional failed grasps with recovery

### Variation (Critical)
Vary across episodes to help the model generalize:
- Pick from different grid positions (left, right, near, far)
- Place at different target locations (empty mat AND on top of existing socks)
- Different sock states (flat, bunched, folded, crumpled)
- Different sock types (thin dress, thick athletic, different sizes)
- Different approach angles
- Include failed grasps with re-approach recovery

### Recording Tips
- Watch through camera feeds, NOT directly at the follower arm
- Clean workspace — nothing but grid mat + sock in frame
- Consistent lighting (no moving shadows)
- Remove clutter from camera view

See `docs/recording-checklist.md` for the full pre-recording checklist.

## Known Issues / Gotchas

- **Do NOT train on Mac MPS** — known gradient explosion / NaN loss with ACT on Apple Silicon ([GitHub #1066](https://github.com/huggingface/lerobot/issues/1066)). Train on Jetson (CUDA) only.
- **Jetson uses LeRobot v0.4.4, Mac uses v0.5.0** — v0.5.0 requires Python 3.12 (uses `type` statement syntax), but Jetson PyTorch wheels are cp310 only. v0.4.4 natively supports Python 3.10 and has all SO-101 features. Import paths differ slightly (e.g. `lerobot.motors.feetech.feetech` vs `lerobot.common.robot_devices.motors.feetech`).
- **Jetson PyTorch must use NVIDIA wheels** — standard PyPI `torch` lacks SM 8.7 kernels for the Orin GPU. Install from `https://pypi.jetson-ai-lab.io/jp6/cu126` (use `curl`, not `wget`). See `docs/jetson-setup.md`.
- **Jetson numpy pinned to 1.26.4** — Jetson torch 2.8.0 crashes with numpy 2.x. After any `pip install` that upgrades numpy, run: `pip install 'numpy==1.26.4' --force-reinstall --no-deps`
- **Jetson wheels cached at `~/wheels/`** — the `pypi.jetson-ai-lab.io` index is unreliable (403s, outages). Always keep local wheel copies.
- **Feetech SDK import name is `scservo_sdk`** — not `feetech_servo_sdk` despite the pip package being named `feetech-servo-sdk`.
- **Non-interactive SSH needs conda sourced** — `ssh <user>@jetson "source ~/miniforge3/etc/profile.d/conda.sh && conda activate lerobot && ..."`.
- **ffmpeg 8.x not yet supported** by LeRobot — conda installs 8.x by default, may need to pin to 7.x if issues arise.
- **Sock grasping is hard** — flat, floppy fabric. Start with stock gripper, escalate to TPU compliant if needed.
- **Camera positions must be fixed** — never move between recording and evaluation. Model learns pixel-to-position mapping.
- **USB cameras direct only** — no USB hubs, they drop frames at 30fps.
- **120° wide-angle lens** — slight barrel distortion at edges. Fine for training; Claude may struggle reading grid labels at very edge of frame.
- **Jetson glibc 2.35 limit** — JetPack 6 (Ubuntu 22.04) cannot run wheels built for manylinux_2_38+. This blocks Python 3.12 torch wheels from the cu129 index.
- **Never dual-connect servos** — opening a second serial connection while arm_server runs corrupts servo EEPROM registers (lock bit, torque enable). Always use arm_server as the single connection point.
- **`lerobot-teleoperate` is broken on SO-101** — crashes after 1-2 loops with `ConnectionError: Failed to sync read 'Present_Position'` ("no status packet"). Root cause: `teleop_loop` does a redundant `sync_read` on the follower every iteration alongside leader reads and follower writes, causing Feetech bus corruption. Known LeRobot bug (GitHub #3131, #1252, #1389), no upstream fix as of v0.5.0. **Use `scripts/teleop.py` instead** — it skips the follower read and runs reliably at 30Hz with zero errors. Retries, port clearing, and lower FPS do not fix `lerobot-teleoperate`.
- **Servo controller boards need separate USB ports** — never use a USB hub for the servo boards. Two 1Mbaud serial devices through a shared hub causes additional bus corruption. Plug each arm directly into its own USB port.

## Milestones

1. **Day 1 (2026-03-20)**: Assemble arm, setup motors, calibrate, teleoperate
2. **Weekend**: Mount cameras, record 50+ pick-and-place episodes, sync to Jetson, train ACT
3. **Week 2**: Grid mat setup + coordinate labeling, grid-to-joint calibration, Claude Vision coordinator script, 4-sock test (2 pairs)
4. **Week 3**: Scale to 30 socks (15 pairs), iterate on gripper (TPU compliant if needed)
