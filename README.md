# ZED Point Cloud Options

This repo has two approaches:

- `zed_pointcloud_viewer.py`: Uses the ZED SDK (`pyzed.sl`) for true ZED depth + point cloud (requires supported NVIDIA setup).
- `zed_uvc_pointcloud.py`: Uses OpenCV stereo from USB/UVC only (works on macOS, approximate depth scale).

## 1) UVC fallback on macOS (no ZED SDK)

Create/activate virtualenv and install deps:

```bash
cd /Users/agupta/Desktop/DepthPerceptionZed
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install opencv-python numpy
```

Run fallback point-cloud app:

```bash
python zed_uvc_pointcloud.py --device 0 --width 2560 --height 720 --fps 30
```

Recommended (with automatic snapshots every 5s):

```bash
python zed_uvc_pointcloud.py --device 0 --width 2560 --height 720 --fps 30 --snapshot-interval 5
```

Controls:

- `q` or `Esc`: quit
- `p`: save current point cloud snapshot to `captures_uvc/*.ply`

Live diagnostics are printed once per second:

- `valid_z`: pixels with finite depth
- `in_range`: points within `--min-z` and `--max-z` that will be exported

Notes:

- This point cloud is an approximation from stereo disparity (not ZED SDK depth quality).
- For better metric scaling, tune:

```bash
python zed_uvc_pointcloud.py --baseline-m 0.12 --fx 700
```

## 2) Full ZED SDK path (Linux/Windows + NVIDIA)

If you later move to a supported system with CUDA:

```bash
python zed_pointcloud_viewer.py
```

This uses native `pyzed.sl` depth and `XYZRGBA` point cloud.
