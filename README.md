# Face Recognition Comparison Demo

This project implement a simple face recognition pipeline using OpenCV and the `face_recognition` library. The goal of the script is to demonstrate how facial encodings can be extracted from images and compared to determine whether two images contain the same person.

This serves as a lightweight computer vision demo focused on understanding face embeddings, similarity metrics, and basic image annotation.

## Overview

The pipeline follows a straightforward flow:

- Load reference and test images from disk
- Detect faces and extract facial embeddings
- Compare the embeddings using distance-based similarity
- Visualize the results directly on the images

The project emphasizes clarity and interpretability rather than performance or scalability.

## Face Detection and Encoding

- Images are loaded using `face_recognition` and converted from BGR to RGB.
- Face locations are detected using the built-in face detector.
- Each detected face is encoded into a fixed-length feature vector.
- These encodings represent key facial features used for comparison.

## Face Comparison

- The reference face encoding is compared against a test image encoding.
- Two metrics are used:
  - A boolean match result indicating whether the faces are considered the same
  - A face distance score measuring similarity between embeddings
- Lower distance values indicate a closer match between faces.

## Visualization

- Bounding boxes are drawn around detected faces using OpenCV.
- The comparison result and distance score are overlaid on the test image.
- Both the reference image and test image are displayed side-by-side for inspection.

## Design Notes

- This project uses pre-trained face embeddings rather than training a custom model.
- Designed for single-face images to keep the logic simple.
- Intended as a learning and demonstration tool rather than a production system.

## Tech Stack

- Python
- OpenCV
- NumPy
- face_recognition

## Notes

- Images must be provided in advance and contain clearly visible faces.
- Only the first detected face in each image is used for comparison.
- This project provides a baseline understanding of face recognition workflows that can be extended to video or real-time applications.
