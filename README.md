# Extreme Low-Light Image Denoising

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Framework](https://img.shields.io/badge/Framework-PyTorch%2FTensorFlow-orange)
![Computer Vision](https://img.shields.io/badge/Domain-Computer%20Vision-green)

## 📌 Project Overview

This project implements a **CNN-based low-light image enhancement pipeline** designed to restore visibility and suppress noise in extreme low-light conditions.

Developed under the **Vision and Language Group (VLG), IIT Roorkee**, this approach leverages **Retinex Theory** to decouple illumination and reflectance. By processing images in the **HSV color space**, the model separates lighting information from texture, allowing for targeted enhancement that preserves structural details while correcting exposure.

### Key Features
* **Retinex-Based Decomposition:** Separates images into illumination and reflectance components for physically grounded enhancement.
* **HSV Color Space Processing:** Enhances the Value (V) channel to adjust brightness without distorting color information (Hue/Saturation).
* **CNN Architecture:** Uses a deep convolutional network to predict the illumination map and denoised output.
* **Quantitative Validation:** Evaluated using **PSNR** (Peak Signal-to-Noise Ratio) and **SSIM** (Structural Similarity Index) to ensure high-fidelity restoration.

---

## 🖼️ Methodology

The pipeline follows a physics-inspired approach:

1.  **Input Transformation:** The raw low-light image is converted from RGB to **HSV space**.
2.  **Decomposition:** The network decomposes the image based on Retinex Theory:
    $$I = R \circ L$$
    *(Where $I$ is the observed image, $R$ is reflectance, and $L$ is illumination).*
3.  **Enhancement:**
    * **Illumination Adjustment:** The illumination map ($L$) is enhanced using the CNN to recover visibility in dark areas.
    * **Denoising:** Noise is suppressed in the reflectance component ($R$) while preserving edges.
4.  **Reconstruction:** The enhanced components are recombined and converted back to RGB space.

---

## 📊 Results

| Metric | Score (Avg) | Description |
| :--- | :--- | :--- |
| **PSNR** | **XX.XX dB** | Measures reconstruction quality (Higher is better). |
| **SSIM** | **0.XX** | Measures structural similarity (Closer to 1 is better). |

> *Note: Insert a comparison image here (Input vs. Output) to visually demonstrate the results.*

---

## 🛠️ Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/shivamrai009/Extreme-Low-Light-Image-Denoising.git](https://github.com/shivamrai009/Extreme-Low-Light-Image-Denoising.git)
    cd Extreme-Low-Light-Image-Denoising
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Requirements
* Python 3.x
* PyTorch / TensorFlow (Specify your framework)
* OpenCV (`opencv-python`)
* NumPy
* Matplotlib (for visualization)

---

## 🚀 Usage

### 1. Training (Optional)
To train the model on your own dataset (e.g., LOL Dataset, VE-LOL):
```bash
python train.py --dataset_path /path/to/dataset --epochs 100
