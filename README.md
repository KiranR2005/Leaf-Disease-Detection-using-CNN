# Leaf Disease Detection using CNN

This project detects plant leaf diseases using a Convolutional Neural Network (CNN).

## Dataset
PlantVillage Dataset from Kaggle

## Technologies Used
- Python  
- TensorFlow  
- OpenCV  
- Deep Learning  

## Features
- CNN model training  
- GPU training using Google Colab  
- Leaf disease prediction  

## Project Overview
Plant diseases can significantly affect agricultural productivity. This project leverages deep learning techniques, specifically Convolutional Neural Networks (CNNs), to automatically identify diseases in plant leaves from images.

The model is trained on the PlantVillage dataset, which contains labeled images of healthy and diseased plant leaves. Using this dataset, the CNN learns visual patterns associated with different diseases and can later predict the disease class for new leaf images.

## Workflow
1. Data Collection  
   - Load PlantVillage dataset from Kaggle  

2. Data Preprocessing  
   - Image resizing  
   - Normalization  
   - Train-validation split  

3. Model Building  
   - CNN architecture using TensorFlow/Keras  
   - Convolution + Pooling layers  
   - Fully connected layers  

4. Model Training  
   - Training on GPU using Google Colab  
   - Loss and accuracy monitoring  

5. Evaluation  
   - Model performance on validation data  

6. Prediction  
   - Input new leaf image  
   - Output predicted disease class  

## Installation
```bash
git clone https://github.com/your-username/leaf-disease-detection-cnn.git
cd leaf-disease-detection-cnn
pip install -r requirements.txt
