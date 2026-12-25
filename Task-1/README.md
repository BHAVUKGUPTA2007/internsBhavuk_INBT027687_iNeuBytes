# Task 1 – Image Classification using CNN

This folder contains the DeepWeeds image classification internship task, including the CNN notebook, report, screenshots and results.
# iNeuBytes_Task1_CNN
# DeepWeeds Image Classification using CNN

## Internship
iNeuBytes Virtual Internship

## Task 1 – Part A
Traditional CNN Baseline Model

## Dataset
DeepWeeds Dataset

- Total Images: 17,509
- Classes: 9
- Input Image Size: 128 × 128 × 3

## Model Architecture
AlexNet-inspired CNN consisting of:
- Three convolutional layers
- Three max-pooling layers
- Two hidden dense layers
- One output layer

## Training Configuration
- Epochs: 10
- Batch Size: 32
- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy

## Baseline Results
- Training Accuracy: 98.52%
- Validation Accuracy: 56.36%
- Test Accuracy: 57.63%
- Test Loss: 2.3451

## Observations
The baseline model showed signs of overfitting. Further experiments will investigate techniques to improve generalization.

## Files
- Task1_CNN_Internship.ipynb: Google Colab notebook
- results/: Model evaluation outputs and graphs
