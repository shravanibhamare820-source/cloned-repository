Project Description

This project reproduces the official implementation of UFNet (Uncertainty-Aware Fusion Network), proposed for accessible and at-home detection of Parkinson's Disease through multi-task video analysis. The framework combines multiple motor assessment tasks, including finger tapping, facial expression (smile), and quick brown fox speech tasks, to improve Parkinson's Disease classification performance using deep learning.

The repository contains unimodal models for individual tasks and fusion models that integrate predictions from multiple modalities using an uncertainty-aware fusion strategy. The implementation includes data preprocessing, feature extraction, model training, evaluation, and performance analysis.

The project was reproduced in Google Colab by configuring the required Python environment, installing dependencies, adapting file paths for Colab compatibility, and executing the baseline models for experimental reproduction.

Features
Parkinson's Disease detection using deep learning
Finger Tapping analysis
Facial Expression (Smile) analysis
Quick Brown Fox speech analysis
Uncertainty-aware multimodal fusion (UFNet)
Baseline unimodal and fusion models
Performance evaluation using Accuracy, AUROC, F1-score, Precision, Recall, and Average Precision
GPU acceleration using PyTorch and CUDA
Technologies Used
Python
PyTorch
CUDA
OpenCV
NumPy
Pandas
Scikit-learn
Matplotlib
Google Colab
Project Objectives
Reproduce the published UFNet baseline model.
Configure the execution environment for deep learning experiments.
Train and evaluate unimodal Parkinson's Disease detection models.
Compare reproduced performance with published experimental results.
Analyze implementation challenges and reproducibility issues.
