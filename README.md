# Phone and Yawn Detection

A real-time computer vision project that detects possible mobile phone usage and yawning using a webcam.

## Features

- **Phone Detection:** Uses YOLO11 to detect mobile phones.
- **Hand Detection:** Uses MediaPipe Hands to identify hand landmarks and check phone-hand proximity.
- **Yawning Detection:** Uses MediaPipe Face Landmarker and Mouth Aspect Ratio (MAR).
- **Duration-Based Alerts:** Displays visual alerts when the detected behaviour persists beyond a specified duration.
- **Real-Time Processing:** Uses OpenCV for webcam input and visual output.

## Technologies Used

- Python
- OpenCV
- NumPy
- MediaPipe
- YOLO11
- Ultralytics

## Installation

```bash
pip install -r requirements.txt
```

Download the required MediaPipe model files:

- face_landmarker.task
- hand_landmarker.task

The YOLO model weights are downloaded automatically when the program runs if they are not already available.

## Run the Project

```bash
python run.py
```

Press `Q` to close the webcam window.

## Detection Methods

1. YOLO detects mobile phones.
2. MediaPipe Hands detects hand landmarks.
3. The system checks whether the detected phone is near a hand.
4. MediaPipe Face Landmarker extracts facial landmarks.
5. Mouth Aspect Ratio (MAR) is calculated to identify prolonged mouth opening.

**Note:** Phone-hand proximity indicates possible phone handling, not confirmed usage. Prolonged mouth opening may also occur during talking or laughing.

## Project Status

Developed as a real-time computer vision prototype.
