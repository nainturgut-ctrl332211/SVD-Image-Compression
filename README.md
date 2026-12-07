# Singular Value Decomposition (SVD) – Image Compression Project

## Project Overview

This project explores **Singular Value Decomposition (SVD)**, a mathematical technique from Linear Algebra, and demonstrates its practical application in grayscale image compression.

The main objective is to understand how SVD decomposes a matrix into three smaller components and how we can use only the most important components to reconstruct an approximate version of the original image.

## Problem Statement

Images contain a large number of pixel values. Storing and processing all these values can require significant memory.

This project investigates how SVD can represent an image using fewer numerical values while preserving its important visual information.

## Mathematical Concept

SVD decomposes a matrix into three matrices:

\[
A = U\Sigma V^T
\]

Where:

- **U:** Left singular vectors.
- **Σ:** Diagonal matrix of singular values.
- **Vᵀ:** Transposed right singular vectors.

For image compression, we use a low-rank approximation:

\[
A_k = U_k\Sigma_kV_k^T
\]

Instead of using all singular components, we retain only the first \(k\) components.

## Project Workflow

1. Load an image using Python.
2. Convert the image into grayscale.
3. Convert the image into a NumPy matrix.
4. Apply SVD using NumPy.
5. Select different ranks: 5, 20, 50, and 100.
6. Reconstruct the image using the selected components.
7. Compare the number of stored values at each rank.

## Experimental Results

The original grayscale image had dimensions:

**2556 × 3408 = 8,710,848 pixel values**

The theoretical storage comparison was:

| Rank | Values Stored | Storage Reduction |
|---|---:|---:|
| 5 | 29,825 | 99.66% |
| 20 | 119,300 | 98.63% |
| 50 | 298,250 | 96.58% |
| 100 | 596,500 | 93.15% |

These percentages represent the reduction in the number of numerical values required by the compact mathematical representation. They do not represent image quality or the exact reduction in the final image file size.

## Key Observation

- Lower ranks require fewer values but generally preserve less visual detail.
- Higher ranks require more values but generally produce better image reconstruction.
- SVD demonstrates a trade-off between compact representation and reconstruction accuracy.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Pillow (PIL)
- Linear Algebra

## Applications of SVD

SVD is also used in:

- Dimensionality Reduction
- Machine Learning
- Natural Language Processing
- Recommendation Systems
- Noise Reduction
- Data Analysis

## Project Documentation

Detailed study notes, mathematical calculations, explanations, and project results are available in the `docs` folder.

## Learning Outcome

Through this project, I explored how a mathematical concept can be applied to a real-world image-processing problem. It strengthened my understanding of matrix decomposition, singular values, low-rank approximation, and practical applications of Linear Algebra.

---

**This project is part of my learning journey in Mathematics, Python, and Data Science.**
