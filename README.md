# Phone and Yawn Detection

A real-time computer vision system that detects possible mobile phone usage and yawning using webcam input. The project combines YOLO11, MediaPipe and OpenCV to monitor phone-hand proximity and prolonged mouth opening.

## Features

### 1. Mobile Phone Detection
- Uses the YOLO11n pretrained model to detect mobile phones.
- Identifies the `cell phone` object class from the COCO dataset.
- Uses MediaPipe Hand Landmarker to detect hand landmarks internally.
- Checks whether the detected mobile phone is near a detected hand.
- Displays a visual alert when phone-hand proximity persists for a specified duration.

### 2. Yawning Detection
- Uses MediaPipe Face Landmarker to extract facial landmarks.
- Calculates Mouth Aspect Ratio (MAR) using upper lip, lower lip and mouth corner landmarks.
- Monitors prolonged mouth opening.
- Displays a visual alert when the MAR threshold is exceeded for the configured duration.

## Technologies Used

- Python
- YOLO11n
- MediaPipe
- OpenCV
- NumPy
- Ultralytics

## Detection Methodology

**Phone Detection:**

1. YOLO11n processes webcam frames and detects mobile phones.
2. MediaPipe Hand Landmarker identifies hand landmarks.
3. The system checks whether the phone's centre lies within an expanded hand bounding region.
4. If phone-hand proximity continues for the configured duration, a possible phone usage alert is displayed.

**Yawning Detection:**

1. MediaPipe Face Landmarker extracts facial landmarks.
2. Mouth Aspect Ratio (MAR) is calculated.
3. The system checks whether MAR exceeds the configured threshold.
4. If the condition persists for the required duration, a yawning alert is displayed.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Phone-and-Yawn-Detection.git
cd Phone-and-Yawn-Detection
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the required MediaPipe model files:

- `face_landmarker.task`
- `hand_landmarker.task`

YOLO11n weights (`yolo11n.pt`) are downloaded automatically by Ultralytics when required.

## Run the Project

```bash
python run.py
```

The webcam will start and process frames in real time.

Press `Q` to close the application.

## Configuration

The detection thresholds and durations can be adjusted in the Python source code.

| Parameter | Default Value | Purpose |
|---|---:|---|
| MAR_THRESHOLD | 0.35 | Mouth opening threshold |
| YAWN_DURATION | 0.75 seconds | Required duration for yawning alert |
| PHONE_CONFIDENCE | 0.35 | YOLO phone detection confidence |
| PHONE_DURATION | 1.0 second | Required phone-hand proximity duration |
| HAND_PADDING | 80 pixels | Expansion of hand bounding region |


## Limitations

- Phone-hand proximity indicates possible phone handling, not confirmed phone usage.
- Phone detection depends on visibility, lighting and object size.
- Prolonged mouth opening may also occur during talking or laughing.
- Detection performance depends on webcam quality and positioning.

## Project Status

Real-time computer vision prototype for mobile phone handling and yawning detection.
