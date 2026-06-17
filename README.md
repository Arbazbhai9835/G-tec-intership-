# NumPy & PIL Image Processing

A hands-on Python notebook demonstrating digital image processing fundamentals using **NumPy** and **PIL (Pillow)**. Every image in this project is treated as a NumPy array, and all transformations — cropping, brightness, contrast, thresholding, edge detection, and more — are performed using plain array operations.

## Overview

This notebook covers 19 core image processing techniques, going from reading an image into a NumPy array all the way to adding Gaussian noise. It's built as a practical reference for understanding how image processing works under the hood, without relying on high-level libraries like OpenCV.

## Tech Stack

- Python 3
- NumPy
- Pillow (PIL)
- Matplotlib

## Setup

```bash
pip install numpy pillow matplotlib
```

Open `document.ipynb` in Jupyter Notebook / JupyterLab and run the cells in order.

> Note: The notebook expects sample images named `arbaz_analysis.png` and `channel.png` in the same directory. Replace these paths with your own image to experiment.

## Operations Covered

| # | Operation | What it does |
|---|-----------|---------------|
| 1 | Image Read | Loads an image and converts it into a NumPy array |
| 2 | Image Display | Visualises the array using Matplotlib |
| 3 | Cropping | Extracts a sub-region of the image using array slicing |
| 4 | Face Detection (manual crop) | Crops a specific region corresponding to a face |
| 5 | Save Cropped Image | Saves a processed array back to disk using PIL |
| 6 | RGB Channel Extraction | Splits an image into Red, Green, and Blue channels |
| 7 | Grayscale Conversion | Converts a colour image to grayscale using the luminance formula |
| 8 | Brightness Increase | Brightens a grayscale image using `np.clip()` |
| 9 | Brightness Decrease | Darkens an image to control overexposed regions |
| 10 | Contrast Increase | Enhances detail by scaling pixel intensities |
| 11 | Negative Image | Inverts pixel intensities (255 − pixel) |
| 12 | Thresholding | Converts a grayscale image into binary using `np.where()` |
| 13 | Clipping | Restricts pixel values to a fixed range |
| 14 | Flipping & Rotation | Horizontal flip, vertical flip, and 90° rotation |
| 15 | Normalization | Scales pixel values to the 0–1 range for deep learning use |
| 16 | Masking | Applies a boolean mask for object segmentation |
| 17 | Histogram Analysis | Plots the pixel intensity distribution |
| 18 | Padding | Adds extra border pixels using `np.pad()` |
| 19 | Edge Detection | Detects edges using `np.diff()` along both axes |
| 20 | Image Blending | Combines two images using weighted averaging |
| 21 | Gaussian Noise | Adds random Gaussian noise to simulate sensor noise |

## Key Concepts

- **Images as arrays** — every operation relies on the fact that an image is just a NumPy array of pixel values (height × width × channels).
- **`np.clip()`** — used throughout to keep pixel values within the valid 0–255 range after arithmetic operations.
- **Slicing** — cropping, flipping, and channel extraction are all done with simple NumPy slicing, no extra libraries needed.
- **`np.where()` and boolean masks** — power thresholding and masking operations.
- **`np.diff()`** — approximates gradients between neighbouring pixels for edge detection.

## Project Structure

```
.
├── document.ipynb     # Main notebook with all 19 operations
└── README.md          # This file
```

## Author

Arbaz — B.Sc. Artificial Intelligence & Machine Learning, Marwari College, Ranchi
