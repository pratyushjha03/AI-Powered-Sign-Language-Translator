# AI-Powered Sign Language Translator

Real-time webcam-based hand gesture classification in Python using OpenCV and a Keras/Teachable Machine `.h5` model (`Model/keras_model.h5`), paired with `Model/labels.txt` and dataset collection utilities (`create_dataset.py`).

## Overview

This repository contains the local training/data-collection and inference scripts for a sign language gesture translator:
- **Dataset preparation (`create_dataset.py`):** Captures and organizes gesture images into `data/` directories.
- **Inference (`test.py`):** Runs real-time webcam capture and classifies frames against the labels in `Model/labels.txt`.
- **Model artifacts (`Model/`):** Stores `keras_model.h5` and `labels.txt`.

## Repository Layout

```text
AI-Powered-Sign-Lang-Translator-master/
├── create_dataset.py      # Dataset capture / preparation script
├── test.py                # Real-time webcam inference entry point
├── Model/
│   ├── keras_model.h5     # Legacy Keras / Teachable Machine model weights
│   └── labels.txt         # Label mapping corresponding to model output indices
└── data/                  # Gesture image folders (tracked or local depending on .gitignore)