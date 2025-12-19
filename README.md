# Retinal Vessel Segmentation using CNN

Role: AI/ML Engineer, Computer Vision Developer  

Tools: Python, TensorFlow/Keras, OpenCV, NumPy, Matplotlib  

Type: Deep Learning, Medical Image Analysis  

Timeframe: 07/2025 - 09/2025

## Problem Overview

Manual segmentation of retinal blood vessels is time-consuming and subject to human variability. Medical professionals need automated tools to quickly analyze retinal images for signs of diseases like diabetic retinopathy, glaucoma, and hypertension. Can we build an AI model that accurately segments blood vessels from retinal images to assist clinical diagnosis?

## Methods

Built a convolutional neural network where we will process retinal fundus images and output precise binary masks highlighting blood vessel structures by performing a binary segmentation task, where the mask will only consist of background and retinal vessels. Our model will perform classification on each pixel of the image and decide whether the pixel belongs to the background (label = 0) or the vessel (label = 1). The pixel-wise aggregated classification result will form a 2D binary segmentation mask.The model achieves 0.7 ~ 0.8 accuracy/dice coefficient, comparable to clinical-grade segmentation tools.

