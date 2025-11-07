# Object Counting and Shape Detection using OpenCV

This project detects **basic geometric shapes** (circles, rectangles, and triangles) in an uploaded image using **OpenCV** and **Python**.  
It utilizes **edge detection**, **contour approximation**, and **shape classification** to identify and label shapes in real time.  

---

## 📋 Table of Contents
1. [Overview](#-overview)
2. [Features](#-features)
3. [Requirements](#-requirements)

---

## 🧩 Overview

This script allows you to:
- Upload an image containing **geometric shapes**.
- Detect edges using **Canny Edge Detection**.
- Identify contours and classify shapes as **triangle**, **rectangle**, or **circle**.
- Annotate the original image with detected shape labels and draw contours.
- Print a summary of the count of each detected shape.

This implementation is designed for use in **Google Colab** for ease of uploading and visualization.

---

## ✨ Features

✅ Upload an image directly in Colab  
✅ Preprocessing using **Gaussian Blur** and **Canny Edge Detection**  
✅ Contour detection and shape classification  
✅ Automatic shape labeling and visualization  
✅ Displays intermediate steps for better understanding  

---

## 🧰 Requirements

You’ll need the following Python libraries:

| Library | Purpose |
|----------|----------|
| `opencv-python-headless` | Image processing and computer vision |
| `matplotlib` | Image display and visualization |
| `imutils` | Simplified image operations |
| `numpy` | Numerical computations |
| `google.colab` | File upload (for Colab environment) |
