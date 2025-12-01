# Data

## 1. Overview
The dataset includes sidewalk scenes with:
- people
- bicycles
- cars / buses
- traffic lights
- stop signs
- benches
- crosswalks
- general sidewalk obstacles

These images were used for fine-tuning and testing the EfficientDet-Lite0 detector.

## 2. Example Images
Below are sample images used for training/testing:

### Bicycle Street
![Bicycle Street](https://raw.githubusercontent.com/niazanas8/sidewalk-detection-training/main/bicyclestreet.avif)

### Bus Street
![Bus Street](https://raw.githubusercontent.com/niazanas8/sidewalk-detection-training/refs/heads/main/busstreet.avif)

### Car street
![Car street](https://raw.githubusercontent.com/niazanas8/sidewalk-detection-training/refs/heads/main/carstreet.avif)

### Cross Walk
![Cross Walk](https://raw.githubusercontent.com/niazanas8/sidewalk-detection-training/refs/heads/main/crosswalk1.avif)

### Bench View
![Bench View](https://raw.githubusercontent.com/niazanas8/sidewalk-detection-training/main/bench-view.jpg)

## 3. Google Drive Dataset
Full dataset is stored here:

👉 **Drive Link: https://drive.google.com/drive/folders/11a6LOig37ps95heGBDbgzDlzIg1PYcbb?usp=sharing

Inside the Drive folder:
- `images/` — example scenes
- `README.txt` — description of how each data type was collected

## 4. Preprocessing
- All images resized to 320x320 or 640x640
- Applied random flip, scale jitter, brightness/contrast augmentation
