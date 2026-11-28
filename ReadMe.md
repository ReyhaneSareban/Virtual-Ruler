# Virtual Ruler | Python + OpenCV + MediaPipe

A real-time distance measurement project that turns two index fingertips into a virtual ruler using a webcam.

### How It Works
1. Calibrate the camera using a reference object with a known length.
2. Detect hand landmarks using MediaPipe.
3. Track both index fingertips.
4. Calculate the distance in centimeters.

### Requirements
- Python 3.8
- OpenCV
- MediaPipe


### Installation
```bash
pip install opencv-python mediapipe 
```

### Run
Open `camera_ruler.ipynb` in Jupyter Notebook or VS Code and run the cells.

### Controls
- `R` — Recalibrate
- `Q` — Quit

### Note
For reliable measurements, keep the camera fixed and place your fingertips approximately at the same distance from the camera as the calibration object.

### Built With
Python · OpenCV · MediaPipe