# AI Virtual Gesture Control System

## Overview

AI Virtual Gesture Control System is a computer vision project that enables users to control their computer using hand gestures captured through a webcam.

The system uses OpenCV and MediaPipe for real-time hand tracking and gesture recognition. Users can perform tasks such as mouse movement, mouse clicking, volume control, opening YouTube, and controlling media playback without using a keyboard or physical mouse.

---

## Features

### Mouse Control

* Move the mouse cursor using the index finger.
* Perform left-click actions using hand gestures.

### Volume Control

* Adjust system volume by changing the distance between the thumb and index finger.

### YouTube Access

* Open YouTube directly using a predefined hand gesture.

### Media Control

* Play or pause music and videos using hand gestures.

### Real-Time Hand Tracking

* Detects and tracks hand landmarks using MediaPipe.

---

## Technologies Used

* Python
* OpenCV
* MediaPipe
* NumPy
* PyAutoGUI
* Pycaw
* Keyboard

---

## Project Workflow

1. Capture video from webcam.
2. Detect hand landmarks using MediaPipe.
3. Recognize gestures based on finger positions.
4. Map gestures to system actions.
5. Execute actions such as mouse movement, clicking, volume adjustment, YouTube access, and media control.

---

## Gesture Mapping

| Gesture                     | Action            |
| --------------------------- | ----------------- |
| Index Finger                | Move Mouse Cursor |
| Index + Middle Finger Close | Mouse Click       |
| Thumb + Index Distance      | Volume Control    |
| Open Palm                   | Open YouTube      |
| Fist                        | Play/Pause Media  |

---

## Installation

```bash
pip install opencv-python mediapipe numpy pyautogui pycaw keyboard comtypes
```

---

## Run the Project

```bash
python virtual_assistant.py
```

---

## Applications

* Touchless Human-Computer Interaction
* Smart Home Interfaces
* Accessibility Solutions
* Computer Vision Learning
* Gesture-Based Automation

---

## Future Enhancements

* Gesture-based browser navigation
* Application launching through gestures
* Virtual keyboard support
* Voice assistant integration
* Multi-hand gesture recognition

---

## Author

Rajavarthini A

Data Science | Machine Learning | Computer Vision Enthusiast
