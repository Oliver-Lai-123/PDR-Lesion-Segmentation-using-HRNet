# PDR-Lesion-Segmentation-using-HRNet

This project implements a deep learning pipeline for the automated segmentation of lesions associated with Proliferative Diabetic Retinopathy (PDR) in retinal images. It specifically utilizes the HRNet (High-Resolution Network) architecture to maintain high-resolution representations throughout the feature extraction process, which is critical for precise medical image segmentation.

## Project Overview
The primary goal is to segment specific diabetic retinopathy lesions from retinal fundus images. The code is structured to handle multiple ground truth categories, including:

Intraretinal Microvascular Abnormalities (IRMA)

Nonperfusion Areas

Neovascularization

## Model Architecture
The project utilizes a custom implementation of HRNet.

Stem: Reduces input resolution while increasing channel depth.

Multi-Resolution Parallelism: Features multiple resolution branches that interact via fusion layers to maintain spatial precision.

Final Layer: Bilinear upsampling to restore the segmentation mask to the original input resolution (512x512).

## Data Pre-processing & Augmentation
### Pre-processing
Fourier Transform: Used for frequency-domain filtering.

CLAHE: Contrast Limited Adaptive Histogram Equalization is applied to enhance local contrast in retinal images.

### Augmentation Pipeline
Built using the albumentations library, including:

Horizontal Flip

Random Scaling

Sharpening and Blurring

Image Downscaling

Random Rotation (up to 180°) and Zooming

## Training Configuration
Loss Functions: A combination of Tversky Loss and Dice Loss to handle potential class imbalance in lesion masks.

Optimizer: Adam with a learning rate of 0.001.

Validation: 4-fold Cross-Validation strategy.

Epochs: 50 per fold.

Batch Size: 4.

## Results
The model's performance is evaluated using the Dice Similarity Coefficient (DSC) and Intersection over Union (IoU/Jaccard Index).

Cross-Validation Summary (Example results from notebook):

Average Test Loss: ~0.52

Average Test DSC: ~0.447

Average Test IoU: ~0.296

## Requirements
Python 3.x

PyTorch

OpenCV

Albumentations

Segmentation Models PyTorch (smp)

Torchmetrics

Matplotlib, Numpy, Scikit-learn
