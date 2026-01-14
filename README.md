# glove-compliance-detection
# Glove Compliance Detection System

This project implements a computer vision pipeline to detect whether workers are wearing safety gloves using image inputs from factory cameras.

## Dataset
- Kaggle Hand Gesture Dataset
- PPE glove datasets from Roboflow Universe
- Combined and re-labeled into:
  - bare_hand
  - gloved_hand

## Model
- YOLOv8 (Ultralytics)
- Selected for real-time industrial inference

## Training
- Image size: 640x640
- Epochs: 30
- Augmentations: flip, brightness, scale

## Output
- Annotated images
- JSON detection logs per image

## How to Run
```bash
pip install -r requirements.txt
python submission/Part_1_Glove_Detection/detection_script.py --input input_images/
