# Neon Gesture Visualizer

A real-time gesture-controlled visualizer built using **OpenCV** and **MediaPipe**.
The system responds to hand gestures to control visual modes, energy, and colors.

## Features
- Real-time hand tracking using MediaPipe
- Multiple visual modes (Tunnel, Bars, Circle, Wave)
- Gesture-based interaction
- On-screen gesture guide for usability

## Improvements & Contributions
While exploring the original project, I noticed that gesture detection relied on fixed threshold values.
I improved the robustness of the system by:

- Fixing MediaPipe initialization issues
- Normalizing gesture detection relative to hand size and frame dimensions
- Adding an on-screen gesture-to-action guide
- Improving interaction stability and usability

## Gestures
- **Open Palm** → Increase visual energy
- **Pinch** → Change neon color
- **Swipe Left / Right** → Switch visual mode
- **Q** → Quit application

## Tech Stack
- Python
- OpenCV
- MediaPipe
- NumPy
