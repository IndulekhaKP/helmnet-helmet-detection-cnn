# HelmNet: Helmet Detection using Computer Vision

This project builds a computer vision-based image classification model to detect whether workers are wearing safety helmets in hazardous workplace environments such as construction sites, factories, and industrial plants.

The goal is to support automated safety monitoring by classifying images into two categories: workers with helmets and workers without helmets.

## Business Context

Workplace safety is critical in hazardous environments where workers may be exposed to falling objects, machinery, and industrial risks. Safety helmets reduce the risk of head injuries, but manual monitoring of helmet compliance can be inefficient and error-prone, especially in large-scale operations.

SafeGuard Corp aims to develop an automated image analysis system that can monitor helmet usage and support safety compliance enforcement.

## Objective

- Build an image classification model for helmet detection.
- Classify images into two categories: with helmet and without helmet.
- Support automated monitoring of workplace safety compliance.
- Prepare a model pipeline suitable for future deployment in real-time image analysis systems.

## Dataset

The dataset contains images of workers in different workplace environments.

- images.npy: Image data used for model training and evaluation.
- Labels.csv: Labels corresponding to the image classes.

## Classes

- With Helmet: Workers wearing safety helmets.
- Without Helmet: Workers not wearing safety helmets.

## Dataset Characteristics

The dataset includes images captured under varied real-world conditions, including different lighting, angles, postures, and industrial backgrounds. Workers may be standing, moving, or using tools, making the classification task more realistic.

## Methodology

1. Load image and label datasets.
2. Explore image samples and class distribution.
3. Preprocess image data.
4. Normalize pixel values.
5. Split data into training and validation sets.
6. Build convolutional neural network models.
7. Train and tune the model.
8. Evaluate classification performance.
9. Interpret model results for workplace safety monitoring.

## Models Used

- Convolutional Neural Networks
- Tuned CNN models
- Transfer learning models, if applicable

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

For this problem, recall for the without-helmet class is important because missing non-compliance cases can increase workplace safety risk.

## Files

| File | Description |
|---|---|
| images.npy | Image dataset |
| Labels.csv | Class labels for the images |
| helmnet_helmet_detection_cnn.ipynb | Main notebook containing image preprocessing, model building, and evaluation |
| requirements.txt | Python dependencies |

## How to Run

Install the required dependencies:

pip install -r requirements.txt

Open the notebook:

jupyter notebook helmnet_helmet_detection_cnn.ipynb

## Author

Indulekha K. P.  
GitHub: https://github.com/IndulekhaKP
