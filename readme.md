# 🖐️ Hand Gesture Controller

A Python project that uses **MediaPipe** and **OpenCV** to control your computer with **hand gestures**.  
You can **move the mouse cursor**, **scroll pages**, and **adjust system volume** — all touchless, using only your webcam.  

---

## ✨ Features
- **Cursor Mode**: Control mouse with index finger, perform left/right clicks with gestures.
- **Scroll Mode**: Scroll pages up and down using finger positions.
- **Volume Mode (Windows only)**: Adjust system volume by changing the distance between thumb and index finger.
- **Neutral Mode**: Resting state to avoid accidental actions.

---

## 🛠️ Requirements
- **Python** 3.9 or 3.10 (recommended for Mediapipe compatibility)
- **Webcam**
- **Windows** (required for volume control via `pycaw`; scrolling/cursor works on other OS)

---

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/hand-gesture-controller.git
   cd hand-gesture-controller
