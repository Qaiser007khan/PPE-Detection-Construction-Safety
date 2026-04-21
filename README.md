# PPE Compliance Detection for Construction Site Safety

<p align="center">
	<img src="assets/videoconstruc2.gif" alt="PPE detection demo preview" width="900" />
</p>

<p align="center">
	<a href="demo_git.avi">Front-page demo video: demo_git.avi</a>
</p>

This project focuses on Personal Protective Equipment (PPE) compliance detection for construction and industrial environments using object detection.

## Project Overview

The model is trained to detect workers, safety equipment, and non-compliance cases from site images/video for real-time monitoring.

### Detection Classes

- Hardhat
- Mask
- NO-Hardhat
- NO-Mask
- NO-Safety Vest
- Person
- Safety Cone
- Safety Vest
- machinery
- vehicle

## Dataset

- Source: Roboflow Universe, Construction Site Safety (v28)
- URL: https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety/dataset/28
- License: CC BY 4.0
- Images: 2801
- Format: YOLO

## Repository Structure

- data/: dataset split files and labels, plus dataset configs
- assets/: project visuals (webp/gif)
- runs/: training and detection runs
- output/: exported model outputs
- demo.mp4, demo_git.avi: sample demo videos

## Training Configuration

Captured training arguments are available in runs/detect/train5/args.yaml.

Key settings:

- task: detect
- model: yolo26s.pt
- epochs: 100
- imgsz: 640
- batch: 16
- data config: data/data.yaml

## Quick Start (Ultralytics)

1. Install dependencies:

```bash
pip install ultralytics
```

2. Train:

```bash
yolo detect train model=yolo26s.pt data=data/data.yaml epochs=100 imgsz=640 batch=16
```

3. Run prediction on demo video:

```bash
yolo predict model=runs/detect/train/weights/best.pt source=demo.mp4
```

## Notes

- This folder currently stores dataset/configs, training artifacts, and demos.
- For deployment, use the best checkpoint from runs/detect/.../weights/best.pt.
