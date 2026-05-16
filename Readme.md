# Indian License Plate Recognition System using Deep Learning

## Overview

This project implements an AI-based Indian License Plate Recognition System using:

- OpenCV for image processing
- Haar Cascade for license plate detection
- CNN (Convolutional Neural Network) for character recognition
- TensorFlow/Keras for deep learning model training

The system detects a vehicle license plate from an image, segments individual characters, and predicts the final license plate number.

---

# Features

- Automatic Indian license plate detection
- Character segmentation using contour detection
- Deep learning-based character recognition
- Adaptive thresholding preprocessing
- Noise reduction using morphological operations
- Real-time prediction pipeline
- High validation accuracy (~99%)

---

# Project Workflow

```text
Input Vehicle Image
        ↓
License Plate Detection
        ↓
Plate Cropping
        ↓
Image Preprocessing
        ↓
Character Segmentation
        ↓
CNN Character Recognition
        ↓
Final License Plate Prediction
```

---

# Dataset

Dataset contains:

- 36 classes
  - Digits: 0-9
  - Alphabets: A-Z

Dataset Structure:

```text
data/
│
├── train/
│   ├── class_0
│   ├── class_1
│   ├── ...
│   └── class_Z
│
└── val/
    ├── class_0
    ├── class_1
    ├── ...
    └── class_Z
```

---

# Technologies Used

- Python
- OpenCV
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn

---

# Model Architecture

The CNN model consists of:

- Conv2D Layers
- BatchNormalization
- MaxPooling2D
- Dropout Layers
- Dense Layers
- Softmax Output Layer

### Model Input Size

```python
32 x 32 x 3
```

### Number of Classes

```python
36
```

---

# Data Augmentation

The following augmentations were used:

- Rotation
- Width Shift
- Height Shift
- Zoom
- Brightness Adjustment
- Shear Transformation

---

# Training Configuration

| Parameter | Value |
|---|---|
| Epochs | 100 |
| Batch Size | 32 |
| Optimizer | Adam |
| Learning Rate | 0.0005 |
| Loss Function | Sparse Categorical Crossentropy |

---

# Performance

## Final Results

| Metric | Score |
|---|---|
| Train Accuracy | 97.34% |
| Validation Accuracy | 99.54% |
| Validation Loss | 0.0409 |

---

# Character Segmentation

Character segmentation is performed using:

- Adaptive Thresholding
- Morphological Operations
- Contour Detection
- Bounding Box Filtering

---

# Final Prediction Example

```text
Input Image → Car Image

Predicted License Plate:
DL8CAF5030
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/license-plate-recognition.git
cd license-plate-recognition
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Required Files

Place these files in the project directory:

```text
indian_license_plate.xml
car.jpg
```

---

# Run Project

```bash
python app.py
```

---

# Project Structure

```text
project/
│
├── data/
├── models/
├── outputs/
├── indian_license_plate.xml
├── app.py
├── train.py
├── requirements.txt
└── README.md
```

---

# Future Improvements

- Replace Haar Cascade with YOLOv8
- Real-time webcam detection
- Video stream processing
- OCR using CRNN/LSTM
- Better handling of tilted plates
- Multi-line plate recognition

---

# Conclusion

This project demonstrates a complete end-to-end Automatic License Plate Recognition (ALPR) system using Deep Learning and Computer Vision techniques. The model achieved high validation accuracy and successfully predicts Indian vehicle license plates from real-world images.

---

