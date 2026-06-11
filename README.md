# Driver-Drowsiness-Detection-Using-Deep-Learning
Driver Drowsiness Detection using Eye Closure and Yawning Analysis with Deep Learning. Implemented using Custom CNN and MobileNetV2 Transfer Learning for fatigue level classification and driver safety monitoring.

Driver Drowsiness Detection using Eye Closure and Yawning Analysis with Deep Learning

Project Overview

Driver fatigue is one of the leading causes of road accidents worldwide. This project develops a vision-based, non-intrusive Driver Drowsiness Detection System using Deep Learning techniques.

The system analyzes facial images and classifies them into four categories:

- 👁️ Open
- 😴 Closed
- 🥱 Yawn
- 🙂 No Yawn

These predictions are further converted into three fatigue stages:

| Fatigue Level | Description |

| 0 | Alert |
| 1 | Mild Fatigue |
| 2 | Severe Fatigue |

The project compares the performance of a Custom CNN model and a MobileNetV2 Transfer Learning model.


#  Business Problem

Driver fatigue significantly reduces reaction time, alertness, and decision-making ability, increasing the risk of accidents.

Traditional fatigue monitoring systems often rely on wearable sensors or vehicle behavior analysis, which can be intrusive and unreliable.

This project provides a computer vision-based solution that detects driver drowsiness using physiological facial indicators such as eye closure and yawning.


# 📂 Dataset

The dataset contains facial images categorized into four classes:

```text
train/
├── Closed
├── Open
├── no_yawn
└── yawn

Dataset Statistics
Class	Images
Closed	726
Open	726
no_yawn	725
yawn	723

Total Images: 2900

⚙️ Technologies Used
Python
TensorFlow
Keras
MobileNetV2
Convolutional Neural Networks (CNN)
NumPy
Pandas
Matplotlib
Seaborn
Scikit-Learn


🔍 Project Workflow
Step 1: Data Collection

Collected facial images representing:

Open Eyes
Closed Eyes
Yawning
No Yawning

Step 2: Data Preprocessing
Image Resizing (224 × 224)
Pixel Normalization
Data Augmentation
Rotation
Zoom
Horizontal Flip
Brightness Adjustment

Step 3: Model Development
Custom CNN
Conv2D Layers
MaxPooling Layers
Dense Layers
Dropout
MobileNetV2 Transfer Learning
ImageNet Pretrained Weights
Global Average Pooling
Dense Layers
Dropout

Step 4: Model Training
Adam Optimizer
Categorical Crossentropy Loss
Validation Split = 20%

Step 5: Evaluation
Accuracy
Loss Curves
Confusion Matrix
Classification Report

Step 6: Fatigue Classification

Four-class predictions were mapped into three fatigue stages:

Original Class	Fatigue Stage
Open	Alert
no_yawn	Alert
yawn	Mild Fatigue
Closed	Severe Fatigue
Step 7: Fatigue Progression Analysis

A fatigue progression curve was generated using sequential predictions to analyze fatigue changes over time.

📊 Results
Model Performance
Model	Validation Accuracy
Custom CNN	72.19%
MobileNetV2	79.45%
Classification Report (MobileNetV2)
Class	Precision	Recall	F1 Score
Closed	0.95	0.99	0.97
Open	0.99	0.95	0.97
no_yawn	0.61	0.60	0.61
yawn	0.61	0.62	0.61

Overall Validation Accuracy: 79.45%

🔮 Future Enhancements
Real-time webcam integration
Fine-tuning MobileNetV2 layers
Video-based fatigue monitoring
Deployment using Streamlit or Flask
Edge device implementation

📌 Conclusion

This project successfully developed a Driver Drowsiness Detection System using Deep Learning techniques. MobileNetV2 achieved the highest validation accuracy of 79.45% and demonstrated strong performance in detecting eye closure and yawning patterns. The system can support driver safety applications by identifying fatigue levels and monitoring fatigue progression over time.
