# Hand Gesture Volume Control

A python project for controll volume using hand gestures with Mediapipe

## Requirements

- Python 3.11+ (Python 3.11 is good)
- MediaPipe
- OpenCV

## Installation 

1. Clone the repo:
```bash
git clone "User's repo link"
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Install Required Packages

```bash
pip install opencv-python
pip install mediapipe
pip install numpy
pip install pyautogui
```

### Summary
This program:

    1.Opens your webcam.

    2.Detects your hand and tracks landmarks in real time.

    3.Determines if your index finger is above or below your thumb.

    4.If above → increases system volume.

    5.If below → decreases system volume.

    6.Shows the video feed with hand skeleton drawn.
    