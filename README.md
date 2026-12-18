# Camouflaged Object Detection

## Project Overview
This project implements a baseline Camouflaged Object Detection model using a pretrained ResNet50 encoder and a simple decoder.

## Dataset
- Dataset: CAMO
- Training Images: 1000
- Validation Images: 200
- Testing Images: 250
- Image Size: 256 × 256

## Model Architecture
- Encoder: Pretrained ResNet50
- Decoder: CNN-based decoder
- Framework: PyTorch
- Platform: Google Colab

## Evaluation Metrics
The model is evaluated using:
1. S-measure
2. E-measure
3. Weighted F-measure
4. MAE

## Results
See results.csv for the evaluation scores.

## Training
The model was trained using Google Colab GPU.

## Model Checkpoint
The trained model is saved as cod_model.pth.
