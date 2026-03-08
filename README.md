# Real-Time HCI System (Hand Tracking & Gesture Recognition) 🖐️💻

## Overview
This project is a high-performance Human-Computer Interaction (HCI) system based on computer vision. It enables touchless interaction with digital interfaces using hand gestures, captured via a standard webcam.

The system utilizes **MediaPipe** for robust hand landmark detection and **OpenCV** for real-time image processing, optimized for minimal latency on consumer-grade hardware.

## Key Features
* **Hand Landmark Tracking:** 21 distinct 3D hand joints tracked in real-time.
* **Gesture Recognition Logic:** Custom-built logic to detect gestures such as "Click", "Scroll", "Swipe", and "Zoom".
* **Low Latency Performance:** Optimized pipeline ensuring smooth user experience (30+ FPS).
* **Cross-Platform Compatibility:** Designed to work on any system with a camera and Python environment.

## How it Works
The system captures video frames and processes them through a pipeline:
1. **Detection:** Locates hands in the frame.
2. **Landmarking:** Maps 21 coordinates (landmarks) to the hand.
3. **Gesture Analysis:** Calculates the Euclidean distance between specific landmarks (e.g., Index Tip and Thumb Tip) to trigger actions.



### Mathematical Logic
The "Click" gesture is detected when the distance $d$ between the Index Tip ($x_8, y_8$) and Thumb Tip ($x_4, y_4$) falls below a specific threshold:
$$d = \sqrt{(x_8 - x_4)^2 + (y_8 - y_4)^2} < \text{threshold}$$

## Tech Stack
* **Language:** Python
* **Computer Vision:** OpenCV
* **Machine Learning:** MediaPipe (Hand Landmarking model)
* **Numerical Processing:** NumPy

## Project Structure
* `main.py` - Core execution script.
* `hand_module.py` - Encapsulated hand tracking logic.
* `gestures.py` - Defined gesture mappings and actions.

## Author
**Rafael Ibayev**
* Computer Science Student at ELTE
* International STEM Olympiad Gold Medalist

## License
MIT License
