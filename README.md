Here is a single, drop-in `README.md` draft matching that exact structure and level of detail, grounded in your AI-Powered Sign Language Translator setup:

```markdown
# AI-Powered Sign Language Translator

Real-time webcam-based hand gesture classification pipeline built in Python using OpenCV, MediaPipe/hand detection, and a legacy Teachable Machine/Keras `.h5` model (`Model/keras_model.h5`), turning raw hand gesture captures into a reproducible dataset collection, model loading, and live inference workflow.

## Project Structure

```text
AI-Powered-Sign-Language-Translator/
â”œâ”€â”€ data/                       # Class-organized gesture image dataset
â”œâ”€â”€ Model/
â”‚   â”œâ”€â”€ keras_model.h5          # Trained legacy Keras / Teachable Machine model
â”‚   â””â”€â”€ labels.txt              # Class label mapping matching model output indices
â”œâ”€â”€ create_dataset.py           # Webcam gesture capture & dataset builder
â”œâ”€â”€ test.py                     # Real-time webcam inference entry point
â”œâ”€â”€ run_local.py                # Local compatibility wrapper (ignored via .gitignore)
â”œâ”€â”€ .gitignore                  # Excludes .venv311/, temp files, and local wrappers
â””â”€â”€ README.md

```

## What's Implemented

* **Dataset Capture (`create_dataset.py`):** Captures and organizes labeled hand gesture frames from the webcam directly into class subdirectories under `data/`.
* **Legacy Model & Label Set (`Model/`):** Stores `keras_model.h5` (exported in legacy Keras format) alongside `labels.txt` so prediction indices stay aligned with gesture labels.
* **Real-Time Inference (`test.py`):** Streams live webcam frames through OpenCV, preprocesses the hand region, runs predictions against `Model/keras_model.h5`, and overlays the predicted sign label in real time.
* **Local Compatibility Layer (`run_local.py`, `.venv311/`):** Isolates Python 3.11 and `tf_keras` dependencies without modifying global Python installations, bypassing Keras 3 `DepthwiseConv2D` (`groups: 1`) deserialization errors when loading legacy `.h5` weights.
* **Repo Hygiene (`.gitignore`):** Keeps virtual environments (`.venv311/`), Python cache files (`__pycache__/`, `*.pyc`), IDE configs (`.idea/`), `hand_landmarker.task`, backup model files, and local runner scripts (`run_local.py`) out of version control.

## Key Details (Verified)

* **Reported Recognition Accuracy:** 80% accuracy on hand gesture recognition.
* **Environment Isolation:** Tested locally inside `.venv311/` using Python 3.11 + `tf_keras` compatibility loading for legacy Teachable Machine `.h5` models.
* **Repository Hosting:** Published as a standalone public repository at `https://github.com/pratyushjha03/AI-Powered-Sign-Language-Translator.git`.

## How to Run

### 1. Create and activate the isolated Python 3.11 environment (Windows PowerShell)

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1

```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install tensorflow==2.15.* tf-keras opencv-python numpy

```

### 3. Run real-time inference or capture new data

```powershell
python test.py
# Or, if using the local tf_keras compatibility wrapper:
python run_local.py

# Optional: capture/expand gesture dataset under data/
python create_dataset.py

```

## Author

Pratyush Kumar Jha â€” [GitHub](https://www.google.com/search?q=https://github.com/pratyushjha03) Â· [LinkedIn](https://www.google.com/search?q=https://www.linkedin.com/in/pratyushjha9136)

```

```
