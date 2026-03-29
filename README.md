# Retinal Cyst Segmentation & Image Processing (CSC8628)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-image](https://img.shields.io/badge/scikit--image-F7931E?style=for-the-badge&logo=scikit-image&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

## Overview
This repository contains my coursework and laboratory practicals for the **CSC8628: Image Processing** module at Newcastle University. It serves as a comprehensive portfolio of both classical image processing techniques and modern deep learning architectures. 

The highlight of this repository is the final coursework project: an automated algorithm for **Retinal Cyst Segmentation in OCT Images** built entirely from scratch using classical, non-deep-learning methods.

---

## 🌟 Featured Project: Retinal Cyst Segmentation in OCT Images
**Location:** `/Image_segmentation/CSC8628_coursework`

### Objective
Retinal cysts are fluid-filled lesions associated with sight-threatening disorders like diabetic macular edema. Identifying them in Optical Coherence Tomography (OCT) scans is critical for diagnosis. The objective of this project was to design an automated pixel-level segmentation pipeline strictly using **classical image processing techniques** (explicitly avoiding Convolutional Neural Networks) to ensure low computational overhead and high interpretability.

### Methodology
The pipeline consists of three main stages, optimized via grid search over 10 annotated training images:
1. **Preprocessing & Denoising:** Applied Gaussian blur (σ = 1.33) to suppress speckle noise while preserving crucial retinal structural boundaries.
2. **Region of Interest (ROI) Extraction:** Utilized Otsu’s thresholding to separate retinal tissue from the background, followed by morphological opening, closing, and hole-filling to create an unbroken retinal mask. 1D Gaussian smoothing was applied to map the upper and lower retinal boundaries.
3. **Cyst Segmentation:** Applied an empirically determined intensity threshold (< 50.5 on a 0-255 scale) to isolate dark cyst regions. Refined the segmentation using morphological opening (radius 1.42) to remove noise and closing (radius 3.5) to connect fragmented bodies. 

### Results & Performance
The algorithm is highly computationally efficient, processing the entire dataset in roughly **~62 seconds**. 
* **Specificity:** 0.9933 (Excellent at recognizing healthy tissue and minimizing false positives)
* **Sensitivity (Recall):** 0.6972
* **Dice Coefficient:** 0.6267
* **Mean IoU:** 0.4652

---

## 📁 Repository Structure & Lab Modules

Alongside the main coursework, this repository contains Jupyter Notebooks and resources from weekly practical labs covering a wide array of computer vision topics:

<pre>
.
├── Image_segmentation/
│   ├── Cnn_architecture/
│   │   └── Lab 8 CNN-Architectures.ipynb
│   ├── color_Histogram/
│   │   ├── image_color_space-1.pdf
│   │   ├── image_histogram-1.pdf
│   │   └── image_informatics_lab_2.pdf
│   ├── CSC8628_coursework/
│   │   ├── CSC8628-Assignment-A25.pdf
│   │   ├── Image_informatics_coursework.zip
│   │   └── OCT_Dataset.zip
│   ├── Deep_learning/
│   │   └── Lab 7 Deep Learning-1.ipynb
│   ├── Filtering/
│   │   ├── Filtering Exercise.ipynb
│   │   ├── image_filtering-1.pdf
│   │   └── Image Sharpening.ipynb
│   ├── Fourier/
│   │   ├── image_fourier_2.pdf
│   │   ├── image_fourier.pdf
│   │   └── image_informatics_lab_5-1.pdf
│   ├── getting_started/
│   │   ├── image_informatics_lab_1-1.pdf
│   │   └── P1-images.zip
│   ├── Image_segmentation/
│   │   └── Lab 9 Image_segmentation (3).ipynb
│   ├── Image_segmentation2/
│   │   └── image_segmentation_2.html
│   ├── Transformations/
│   │   ├── image_transformation-1.pdf
│   │   └── image_transformation_2-1.pdf
│   └── Wavelets/
│       └── image_wavelet-1.pdf
└── README.md
</pre>

## 🛠️ Technologies Used
* **Python** (Core logic)
* **scikit-image** (Gaussian filtering, Otsu's thresholding, morphological transformations)
* **NumPy** (Efficient array and matrix computations)
* **SciPy** (1D Gaussian smoothing for boundary curves)
* **scikit-learn** (Computing evaluation metrics: IoU, Dice, etc.)
* **Matplotlib** (Visualizing intermediate steps and final segmentation masks)

## 🚀 How to Run
1. Clone the repository: 
       git clone https://github.com/shubhamsan/CSC8628_Image_processing.git

2. Ensure you have the required libraries installed: 
       pip install numpy scipy scikit-image scikit-learn matplotlib jupyter

3. Navigate to the coursework directory and launch Jupyter Notebook:
       cd Image_segmentation/CSC8628_coursework
       jupyter notebook

4. Open the coursework notebook file and run the cells to reproduce the segmentation pipeline.

---
**Author:** Shubham Parab
