# Final_Project_YOLO26_Ingrediant_Ditection
🍎 Fruit & Vegetable Detection and Counting Using YOLOv8

📌 About the Project

This project is a computer vision application that uses YOLOv8 (You Only Look Once) to detect, recognize, and count different types of fruits and vegetables from images or live webcam streams.

The model is trained using a custom dataset containing fruit and vegetable images. It can identify multiple objects in a single frame, display bounding boxes around detected objects, show their class names and confidence scores, and automatically calculate the total number of detected items.

The main goal of this project is to explore object detection using deep learning and develop a real-time system for fruit and vegetable recognition and counting.

✨ Features

Object Detection: Detect different types of fruits and vegetables.

Object Counting: Automatically count detected objects in an image or video frame.

Real-Time Detection: Support live webcam detection.

Bounding Boxes: Display boxes around detected objects.

Class Labels: Show the names of detected fruits and vegetables.

Confidence Scores: Display the model's confidence for each detection.

FPS Display: Monitor real-time detection performance.

Custom Model Training: Train YOLOv8 using a custom fruit and vegetable dataset.

🛠️ Technologies Used

Technology

Purpose

Python

Main programming language

YOLOv8

Object detection model

Ultralytics

Model training and inference

OpenCV

Image and video processing

PyTorch

Deep learning framework

Roboflow (Optional)

Dataset preparation and annotation

📂 Project Structure ( will implement soon )

Fruit-Vegetable-Detection/
│
├── dataset/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   └── labels/
│       ├── train/
│       └── val/
│
├── runs/
│   └── detect/
│
├── models/
│   └── best.pt
│
├── data.yaml
├── train.py
├── detect.py
├── webcam.py
├── requirements.txt
└── README.md

🚀 Installation

1. Clone the repository

git clone https://github.com/maybenha/Final_Project_YOLO26_Ingrediant_Ditection.git

2. Navigate to the project directory

cd Fruit-Vegetable-Detection

3. Install the required libraries

pip install -r requirements.txt

Or install the main dependencies manually:

pip install ultralytics opencv-python torch torchvision

🧠 Model Training

The YOLOv8 model is trained using a custom dataset of fruits and vegetables.

Example training command:

yolo detect train model=yolov8n.pt data=data.yaml epochs=100 imgsz=640

After training, the best-performing model weights are usually saved at:

runs/detect/train/weights/best.pt

📷 Run Detection

Detect objects in an image:

yolo detect predict model=best.pt source="image.jpg"

Run real-time webcam detection:

python webcam.py

The application will display detected objects with their bounding boxes, labels, confidence scores, and counting results.

📊 Example Output

The system is designed to display:

Detected object name (e.g., Apple, Banana, Orange, Carrot).

Confidence score for each detected object.

Bounding boxes around detected objects.

Total count of each fruit and vegetable.

Overall number of detected objects.

🎯 Project Objectives

Understand the fundamentals of deep learning and computer vision.

Learn how to prepare and annotate a custom object detection dataset.

Train and evaluate a YOLOv8 object detection model.

Implement real-time fruit and vegetable detection.

Develop an automatic object counting system.

🔮 Future Improvements

Improve model accuracy by expanding the training dataset.

Support more varieties of fruits and vegetables.

Develop a mobile application for object detection.

Add object tracking to avoid repeatedly counting the same items across video frames.

Build a user-friendly interface for image and video detection.
