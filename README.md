# ZED Depth Perception

Python tools for experimenting with ZED stereo camera depth, point-cloud capture, and remote visualization across Jetson/Linux and macOS fallback environments.

## Overview

This repository contains two paths for working with depth data:

- `jetson_zed_sdk_pointcloud.py`: uses the native ZED SDK (`pyzed.sl`) on supported NVIDIA/CUDA systems for true depth and `XYZRGBA` point clouds.
- `mac_opencv_pointcloud.py`: uses OpenCV stereo processing from a USB/UVC camera feed on macOS as a fallback when the ZED SDK is unavailable.

The macOS path is useful for development and interface testing, while the Jetson path is intended for higher-quality depth capture on supported hardware.

## Features

- Captures point-cloud snapshots as `.ply` files
- Supports configurable resolution, frame rate, depth range, and output directory
- Prints live diagnostics for valid depth pixels and exported in-range points
- Includes a headless streaming mode for remote viewing over SSH

## macOS fallback path

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install opencv-python numpy
```

Run the fallback app:

```bash
python mac_opencv_pointcloud.py
```

Optional arguments:

```bash
python mac_opencv_pointcloud.py \
  --device 0 \
  --width 2560 \
  --height 720 \
  --fps 30 \
  --snapshot-interval 5 \
  --min-z 0.2 \
  --max-z 8
```

Controls:

- `q` or `Esc`: quit
- `p`: save the current point-cloud snapshot to `captures_uvc/*.ply`

For rough metric scaling, tune the baseline and focal length:

```bash
python mac_opencv_pointcloud.py --baseline-m 0.12 --fx 700
```

## Full ZED SDK path

On a supported Linux/Windows system with CUDA and the ZED SDK installed:

```bash
python jetson_zed_sdk_pointcloud.py
```

Optional arguments:

```bash
python jetson_zed_sdk_pointcloud.py \
  --resolution HD1080 \
  --fps 30 \
  --depth-mode NEURAL \
  --out-dir captures
```

## Remote viewing over SSH

For headless use on a Jetson:

```bash
python jetson_zed_sdk_pointcloud.py --headless --stream-port 8080
```

Then open this address from a laptop on the same network:

```text
http://<jetson-ip>:8080/
```

## Notes

The OpenCV path estimates depth from stereo disparity and should not be treated as equivalent to native ZED SDK depth quality. Use the Jetson/ZED SDK path when metric depth accuracy matters.
