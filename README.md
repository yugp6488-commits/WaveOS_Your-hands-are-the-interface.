# 🖐️ WaveOS / GESTURE.IO
**Computer Control by Human Gesture · Deep Learning Project**</br>
<a href=https://gesture-io.vercel.app/>Gesture.io</a></br>
<p align="center">
  <em>Attention — your screen will be treated by gesture very soon. No mouse. No keyboard. Just you.</em>
</p>

---  

## 📖 Overview
**Gesture.IO (WaveOS)** is a real-time gesture-based computer control system built on deep learning. It replaces physical peripherals with human intent, allowing users to control their operating system naturally using hand gestures. 

## ❗ The Problem
Current Human-Computer Interaction (HCI) heavily relies on physical peripherals. This creates unnecessary friction for **presenters, surgeons, musicians**, and people with **motor disabilities**. 

**Our Solution:** We built a system that listens to your body — not your keyboard. 

## 🧠 Architecture & ML Pipeline

The pipeline is designed for low latency and high accuracy, running at 30 FPS.

1. **Backend Intelligence (CV Layer):** 
   Real-time hand landmark extraction at 30 FPS. Each frame produces a compact 126-value keypoint vector using MediaPipe (21 landmarks) — eliminating the need for heavy raw image processing.
   
2. **Dual-Model Logic (ML Layer):**
   - **Static Poses:** Processed instantly via a **Dense/Conv1D network**. (Confidence threshold: 0.9)
   - **Motion Gestures:** Processed using a **3-layer LSTM** reading 30 consecutive frames via a sliding window. (Confidence threshold: 0.8)

3. **OS Execution Layer:**
   Gestures are mapped to native OS commands (e.g., tab switching, volume control, keyboard shortcuts) natively executed via PyAutoGUI. Includes profile-aware routing for applications like **Chrome, VS Code, and Spotify**.

## ⚙️ Tech Stack

### Computer Vision
- **OpenCV (4.x):** Webcam capture, frame preprocessing, and visual overlay rendering.
- **MediaPipe (0.10):** Hand landmark detection (126-dim feature vector per frame).
- **NumPy (1.26):** Keypoint normalization and sliding-window buffer management.

### Machine Learning
- **TensorFlow (2.15) & Keras (3.x):** Core deep learning runtime to train and run Dense, Conv1D, and LSTM models.
- **ONNX Runtime (1.17):** Optimized fast inference for production.
- **Hugging Face Hub:** Model weights and MediaPipe task file hosting.

### OS & Desktop Automation
- **PyAutoGUI (0.9):** Simulates keyboard shortcuts, mouse clicks, and system hotkeys.
- **pygetwindow (0.0.9):** Reads active application windows for context-aware controls.
- **customtkinter (5.2):** Modern Tk-based desktop GUI hosting the live webcam feed and gesture log.

### Runtime & Deployment
- **Python 3.10:** Core execution language.
- **PyInstaller (6.x):** Bundles the app, models, and dependencies into a single standalone `.exe`.
- **Target OS:** Windows 10/11 (x64)

## 🖐️ Supported Gestures

| Gesture Type | Recognized Gestures | Actions Triggered |
| :--- | :--- | :--- |
| **Static Gestures** | `fist`, `open_palm`, `peace` | Contextual clicks, play/pause, etc. |
| **Motion Gestures** | `swipe_left`, `swipe_right`, `circle` | Tab switching, volume control, scrubbing |

## 📦 Installation & Setup

Go touchless in two simple steps. **No setup headaches.**

1. **Download the app:** Download the latest `GestureControl_v1.zip` executable release bundle from our GitHub Releases.
2. **Run it:** Extract the ZIP and double-click `GestureControl.exe`.

> **Requirements:** 
> - Windows 10/11 Operating System
> - A working Webcam
> - Bundle size is approximately 145-156 MB.

## 👥 The Team (NeuralTouch.IO)
Built by a passionate group of engineers and researchers from Unitedworld Institute of Technology, Karnavati University.

- **Avinash** - Lead Developer & ML Engineer 
  *(Architected the full gesture pipeline and LSTM sliding-window architecture)*
- **Yug Patel** - Data Engineer, Model Trainer & Frontend Engineer 
  *(Dataset collection, hyperparameter tuning, and frontend pipelines)*
  *(Led research, benchmarking CNN/LSTM approaches, and real-time optimization)*

---
*© 2026 Gesture.IO · Team NeuralTouch.IO · Built at KU, Ahmedabad*
