# Person Approach Robot
This project uses a PiCar-X robot with a Raspberry Pi camera and YOLO object detection to detect a person and move toward them.
## Features

- Streams camera from Raspberry Pi
- Detects people using YOLO
- Moves camera head smoothly
- Searches center, right, and left
- Moves toward the detected person

## Hardware

- PiCar-X robot
- Raspberry Pi
- Raspberry Pi camera
- Laptop/desktop running Python

## Requirements

```bash
pip install opencv-python paramiko ultralytics
