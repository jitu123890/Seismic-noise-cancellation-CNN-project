# CNN-Based Seismic Noise Cancellation

A deep learning-based seismic data denoising project using a **Residual Convolutional Neural Network (ResCNN)** to remove noise from synthetic seismic sections while preserving important geological reflections.

## Project Overview
This project implements a CNN-based approach for seismic noise cancellation using Python and PyTorch. Synthetic 2D seismic sections containing dipping and curved reflectors are generated, and different noise types are introduced to train and evaluate the denoising model.

The network learns to predict noise from noisy seismic data and reconstruct cleaner seismic sections.

## Key Features
- Generation of synthetic 2D seismic sections.
- Simulation of Gaussian and coloured noise.
- Residual CNN architecture using PyTorch.
- Noise prediction and seismic signal reconstruction.
- Training and validation over 20 epochs.
- Adam optimizer and MSE loss function.
- Model checkpoint saving using NumPy.
- Training and validation loss visualization.
- Comparison framework using SNR, RMSE, PSNR and SSIM.
- Comparison with Gaussian, Median and Wiener filtering methods.

## Technologies Used
- Python
- NumPy
- PyTorch
- Matplotlib
- SciPy
- Scikit-image
- Jupyter Notebook

## Model Configuration
| Parameter | Value |
|---|---|
| Architecture | Residual CNN |
| Input channels | 1 |
| Feature filters | 32 |
| Kernel size | 3 × 3 |
| Training epochs | 20 |
| Batch size | 32 |
| Patch size | 32 × 32 |
| Training patches | 1,600 |
| Optimizer | Adam |
| Loss function | Mean Squared Error |

## Applications
- Seismic signal processing
- Noise reduction in seismic sections
- Geophysical data analysis
- Deep learning applications in exploration geophysics

## Objective
To explore how deep learning techniques can improve seismic data quality by reducing unwanted noise while retaining important subsurface reflection patterns.
