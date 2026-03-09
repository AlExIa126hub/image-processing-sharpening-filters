# Image Sharpening Filters

Digital Image Processing project exploring edge detection and sharpening techniques using Sobel and Laplacian filters.

The project implements these filters from scratch and applies them to both grayscale and RGB images to analyse how edge information can be used to enhance image details.

---

# Project Structure

```
image-sharpening-filters/
│
├── notebooks/
│   └── sharpening_techniques.ipynb
│
├── data/
│   └── example images are found here
│
└── README.md
```

---

# Project Overview

Image sharpening techniques are used to enhance edges and highlight fine details in images.

Edges correspond to regions of strong intensity changes and can be detected using gradient-based filters. These filters help emphasise object boundaries and improve image clarity.

In this project, two classical edge-based sharpening methods are implemented:

- Sobel filtering
- Laplacian sharpening

Both methods are implemented manually without relying on built-in image processing functions.

---

# Implemented Methods

The project implements the following sharpening techniques.

---

## 1. Sobel Sharpening

The Sobel operator detects edges by computing intensity gradients in horizontal and vertical directions.

Two Sobel filters are used:

- Horizontal Sobel filter
- Vertical Sobel filter

These filters detect intensity changes along different orientations.

The combined Sobel result highlights edges in both directions.

Applications include:

- edge detection
- feature extraction
- image sharpening

---

## 2. Laplacian Sharpening

The Laplacian operator detects edges using second-order derivatives.

The Laplacian filter highlights regions where intensity changes rapidly.

Sharpening is performed by combining the Laplacian result with the original image:

```
Sharpened Image = Original Image + Laplacian(Image)
```

This enhances edges while preserving the original image structure.

---

# Experiments

The implemented filters are applied to:

- grayscale images
- RGB images

Applying filters to RGB images demonstrates how sharpening behaves when processing each color channel.

The results illustrate how different sharpening methods highlight image details.

---

# Results and Observations

The experiments demonstrate that:

- Sobel filters effectively detect directional edges.
- Combining horizontal and vertical gradients produces stronger edge maps.
- Laplacian filtering highlights fine details and enhances image sharpness.
- Applying sharpening to RGB images produces stronger visual contrast.

These filters are commonly used in computer vision and image preprocessing pipelines.

---

# Technologies Used

- Python
- NumPy
- OpenCV
- Matplotlib
- Jupyter Notebook

---

# Running the Project

Clone the repository:

```
git clone <repository-url>
```

Install dependencies:

```
pip install numpy opencv-python matplotlib
```

Launch Jupyter Notebook:

```
jupyter notebook
```

Open and run:

```
notebooks/sharpening_techniques.ipynb
```

---

# Concepts Demonstrated

This project demonstrates several key image processing concepts:

- edge detection
- gradient operators
- Sobel filters
- Laplacian filtering
- image sharpening
