# Real-Time Traffic Density Estimation with YOLOv8

## Overview

This project uses YOLOv8 for real-time vehicle detection and traffic density estimation. The goal is to count vehicles in video frames to analyze traffic flow and support urban management.

## File Descriptions

- `images/`: Contains project images and sample images for demonstration.
- `models/`: Includes the trained YOLOv8 model in `.pt` and `.onnx` formats.
- `README.md`: Project overview and instructions.
- `real_time_traffic_analysis.py`: Python script for real-time traffic density estimation.
- `real-time_traffic_density_estimation_yolov8.ipynb`: Jupyter notebook for model development and evaluation.
- `sample_video.mp4`: Sample video for testing traffic estimation.

## Instructions for Local Execution

1. Install required Python packages:
   ```bash
   pip install ultralytics
   ```
2. Run the analysis script:
   ```bash
   python real_time_traffic_analysis.py
   ```
3. The video window will display live traffic analysis. Press 'q' to exit.

## Note

Update paths in the notebook and script to match your local file locations if needed.
