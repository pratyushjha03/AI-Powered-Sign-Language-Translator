# AI-Powered Sign Language Translator

A real-time webcam-based hand gesture classification pipeline built in Python using OpenCV, MediaPipe hand tracking, TensorFlow/Keras (`Model/keras_model.h5`), and Google Text-to-Speech (`gTTS`), turning raw webcam gesture captures into a reproducible dataset collection, legacy model loading, and live inference workflow.

## Project Structure

```text
AI-Powered-Sign-Language-Translator/
├── data/                       # Class-organized gesture image dataset
├── Model/
│   ├── keras_model.h5          # Trained legacy Keras / Teachable Machine model weights
│   └── labels.txt              # Class label mapping aligned with model output indices
├── create_dataset.py           # Webcam gesture capture & dataset builder
├── test.py                     # Real-time webcam inference entry point
├── run_local.py                # Local tf_keras compatibility wrapper (ignored via .gitignore)
├── .gitignore                  # Excludes .venv311/, temp files, IDE configs, and local wrappers
└── README.md
```

## What's Implemented

- **Dataset Capture (`create_dataset.py`):** Captures and organizes labeled hand gesture frames from the webcam directly into class subdirectories under `data/`.
- **Legacy Model & Label Set (`Model/`):** Stores `keras_model.h5` (exported in legacy Keras format via Teachable Machine) alongside `labels.txt` so prediction indices stay mapped to the exact gesture classes.
- **Real-Time Inference (`test.py`):** Streams live webcam frames through OpenCV, isolates and preprocesses the hand region, runs predictions against `Model/keras_model.h5`, overlays the predicted sign label, and supports audio output via `gTTS`.
- **Local Compatibility Layer (`run_local.py`, `.venv311/`):** Isolates Python 3.11 and `tf_keras` dependencies without modifying global Python installations, resolving Keras 3 `DepthwiseConv2D` (`groups: 1`) deserialization errors when loading legacy `.h5` models.
- **Repository Hygiene (`.gitignore`):** Keeps virtual environments (`.venv311/`), Python bytecode caches (`__pycache__/`, `*.pyc`), IDE configs (`.idea/`), `hand_landmarker.task`, backup model files (`Model/keras_model_backup.h5`, `Model/keras_model_fixed.h5`), and local runner scripts (`run_local.py`) out of version control.

## Tech Stack

- **Language:** Python 3.11
- **Computer Vision & Hand Tracking:** OpenCV, MediaPipe
- **Deep Learning & Legacy Compatibility:** TensorFlow 2.15, Keras, `tf_keras`
- **Data Processing:** NumPy
- **Audio Output:** Google Text-to-Speech (`gTTS`)
- **System Design & Architecture:** draw.io

## Key Details

- **Recognition Accuracy:** 80% accuracy on hand gesture recognition.
- **Environment Isolation:** Verified locally inside an isolated `.venv311/` virtual environment using Python 3.11 and `tf_keras` fallback loading for legacy `.h5` models.
- **Repository:** `https://github.com/pratyushjha03/AI-Powered-Sign-Language-Translator.git`

## How to Run

### 1. Create and activate the isolated Python 3.11 environment (Windows PowerShell)

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install tensorflow==2.15.* tf-keras opencv-python mediapipe numpy gTTS
```

### 3. Run real-time inference or capture new data

```powershell
python test.py
# Or, if using the local tf_keras compatibility wrapper:
python run_local.py

# Optional: capture/expand gesture dataset under data/
python create_dataset.py
```

## Notes

- If you retrain or replace `Model/keras_model.h5`, keep `Model/labels.txt` in sync with the exact class order used during training.
- On systems with newer TensorFlow/Keras 3 installed globally, always run inside `.venv311/` with `tf_keras` to avoid `.h5` deserialization mismatches.