# Rice Leaf Disease Detection

## Overview
A hybrid deep learning model for classifying rice leaf diseases using MobileNetV2 and a custom CNN. The model also provides interpretability using Grad-CAM.

## Tech Stack
Python, TensorFlow, Keras, OpenCV, Scikit-learn

## Key Features
- Transfer learning with MobileNetV2  
- Custom CNN for feature extraction  
- Data augmentation and class balancing  
- Model evaluation (confusion matrix, ROC, PR curves)  
- Grad-CAM for visual explanations  

## Model
Combined architecture:
- MobileNetV2 (pretrained)
- Custom CNN  
- Feature fusion + dense layers for classification  

## Results
Achieves strong classification performance with clear feature separation and reliable predictions across classes.

## Run
git clone https://github.com/Shirls-0913/RiceLeaf-Disease-Detection-Dashboard/blob/main/RiceLeafDiseaseDetection(Project-4).ipynb
cd rice-leaf-disease-detection  
pip install -r requirements.txt  
python main.py  

## Output
Model saved as: Rice_Leaf_Disease_Hybrid_Model.keras
