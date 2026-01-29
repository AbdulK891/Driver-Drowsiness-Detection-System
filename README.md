# Drowsiness Detection Project

## Overview
This project aims to detect human drowsiness in real time using computer vision and deep learning techniques. The system analyzes facial features captured through a webcam and identifies drowsy states by monitoring eye closure patterns.

The project integrates Haar Cascade classifiers for face and eye detection with a Convolutional Neural Network (CNN) built using Keras to classify eye states as open or closed. When prolonged eye closure is detected, an audio alert is triggered to help prevent accidents caused by fatigue.

---

## Table of Contents
1. Objective
2. Data Sources
3. Methodology
4. Code Structure
5. Results
6. Interactive Visualizations
7. Future Improvements

---

## Order of Operations
1. Haar Cascade files are used to detect the face and eye regions from live webcam input.
2. Video frames are continuously captured and preprocessed.
3. Eye regions are extracted and resized for CNN input.
4. The trained CNN model classifies eyes as open or closed.
5. Eye closure duration is tracked across consecutive frames.
6. An alarm sound is triggered when the drowsiness threshold is exceeded.

---

## Objective
The primary goal of this project is to:
- Detect drowsiness in real time using webcam input.
- Classify eye states as open or closed using a CNN model.
- Identify prolonged eye closure as an indicator of fatigue.
- Trigger an alert system to improve safety and awareness.

---

## Data Sources
The project utilizes the following data components:
1. Video Stream Data: Real time webcam frames used for face and eye detection.
2. Eye Image Data: Extracted eye regions used as input for CNN classification.
3. Pre Trained Model Data: CNN models trained on labeled eye images representing open and closed states.

All input data is preprocessed to ensure consistency and compatibility with the deep learning model.

---

## Methodology

### 1. Data Preprocessing
- Capture video frames from the webcam.
- Convert frames to grayscale for faster processing.
- Detect face and eye regions using Haar Cascade classifiers.
- Resize extracted eye images for CNN input.

### 2. Feature Engineering
- Normalize pixel values of eye images.
- Track eye state changes across consecutive frames.

### 3. Model Selection
A Convolutional Neural Network is used to:
- Learn spatial features from eye images.
- Perform binary classification of eye states.

### 4. Evaluation Metrics
- Eye state classification accuracy.
- Stability of detection across frames.
- Real time responsiveness and latency.

### 5. Visualization
- Live bounding boxes around detected faces and eyes.
- Real time display of eye state classification results.

---

## Code Structure

### 1. Data Ingestion
- Capture live video feed using OpenCV.
- Load Haar Cascade classifiers for detection.

### 2. Feature Engineering
- Extract eye regions from detected faces.
- Preprocess and reshape images for CNN input.

### 3. Model Training
- Train CNN model using labeled eye image data.
- Save trained models in H5 format.

### 4. Detection and Alert System
- Perform real time predictions on webcam frames.
- Track eye closure duration.
- Trigger alarm when drowsiness threshold is crossed.

### 5. Results and Analysis
- Evaluate real time performance.
- Observe detection behavior under varying lighting conditions.

---

## Results

### Key Findings
1. The CNN model accurately classifies eye states as open or closed.
2. The system performs reliably in real time with low latency.
3. Prolonged eye closure is effectively detected as a fatigue indicator.

---

## Interactive Visualizations

### 1. Real Time Detection Output
The live camera feed displays:
- Face and eye bounding boxes.
- Eye state classification results.

### 2. Alert System
- Alarm is activated during sustained eye closure.
- System resets once normal eye activity resumes.

---

## Future Improvements
1. Replace Haar Cascade with deep learning based face detection.
2. Add head pose and gaze estimation.
3. Improve robustness under low light conditions.
4. Deploy on mobile or embedded platforms.
5. Introduce a continuous fatigue scoring mechanism.

---

## Conclusion
This project demonstrates a practical real time drowsiness detection system using computer vision and deep learning. By combining Haar Cascade detection with CNN based classification, the system effectively identifies fatigue patterns and provides timely alerts to improve safety.

---

## Acknowledgments
Libraries Used: OpenCV, TensorFlow, Keras, NumPy  
Techniques Used: Haar Cascade Classifiers, Convolutional Neural Networks