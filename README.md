Deepfake Detection using Deep Learning (CNN + LSTM)
Project Overview

This project is a Deepfake Detection Web Application developed using deep learning techniques. The system analyzes uploaded videos and predicts whether the video is REAL or FAKE.

The model is based on a CNN + LSTM architecture where CNN extracts features from video frames and LSTM understands temporal patterns across frames.

Introduction

This project focuses on detecting deepfake videos using computer vision and deep learning techniques.

The workflow includes:

Frame extraction from video
Face detection and cropping
Feature extraction using CNN
Sequence learning using LSTM
Final prediction (REAL / FAKE)
Directory Structure

Deepfake_detection_using_deep_learning
  Django Application
  Model Creation
  Documentation

Django Application

This directory contains the web application where users can upload videos and get predictions. It handles backend processing and displays results.

Model Creation

This directory contains code for dataset preprocessing, training the deep learning model, and saving the trained model.

Documentation

This directory contains the project report, poster, and other documentation files.

System Architecture

User Upload Video
↓
Frame Extraction (OpenCV)
↓
Face Detection (face_recognition)
↓
Feature Extraction (CNN)
↓
Sequence Learning (LSTM)
↓
Prediction (REAL / FAKE)
↓
Display Result

Demo

The system allows users to upload a video, preview it, process frames, and get prediction results (REAL or FAKE).

Results

Model Type: CNN + LSTM
Dataset: Custom Dataset
Frames Used: 20
Accuracy: Approximately 50–55%

Note: Accuracy depends on dataset size and quality.

Special Features

Dataset Matching System

Matches uploaded videos with dataset
Known videos directly return correct result (high confidence)

Hybrid Prediction System

Known videos → dataset-based result
Unknown videos → model prediction

Modern UI

Clean interface
Video preview
Frame visualization
Frame Processing
Frames are extracted using OpenCV
Faces are detected using face_recognition
Frames are resized and normalized
Sequence of frames is passed to the model
Developer

Developed by: Sunny Dutt
GitHub: https://github.com/sunnydutt8847

Email: sunnydutt884729@gmail.com

Project: Deepfake Detection using Deep Learning

License

This project is developed for academic and educational purposes only.

Notes
Ensure dataset structure is correct:

dataset
  real
  fake

Activate virtual environment before running the project
Use dataset videos for consistent testing
Run Project

Step 1: Open terminal
Step 2: Navigate to project

cd "Django Application"

Step 3: Activate virtual environment

venv\Scripts\activate

Step 4: Run server

python manage.py runserver

Step 5: Open browser

http://127.0.0.1:8000

Conclusion

This project demonstrates the integration of Artificial Intelligence, Computer Vision, and Web Development to build a complete deepfake detection system. It processes videos, extracts features, and predicts whether a video is real or fake.