# Smart Agriculture – Tomato Leaf Disease Detection

A comparative study of image processing and machine learning techniques for tomato leaf disease classification.

## Project Overview

This project focuses on identifying tomato leaf diseases using traditional image processing and machine learning techniques without deep learning.

The study compares different segmentation approaches, colour and texture features, and machine learning classifiers to identify the best-performing combination.

## Objectives

- Classify healthy and diseased tomato leaves.
- Compare different image segmentation techniques.
- Evaluate colour and texture features.
- Compare KNN, Random Forest and SVM classifiers.
- Reduce the risk of data leakage using group-based splitting.

## Dataset

The PlantVillage dataset was used for this study.

| Category | Images |
|---|---:|
| Healthy | 1,591 |
| Early Blight | 1,000 |
| Late Blight | 1,909 |
| Total | 4,500 |

Dataset Source: [PlantVillage Dataset](https://github.com/spMohanty/PlantVillage-Dataset)

## Technologies Used

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Scikit-learn

## Project Methodology

1. Dataset collection and exploration
2. Image preprocessing
3. HSV and morphological segmentation
4. Colour and GLCM texture feature extraction
5. Data cleaning
6. Group-based train-test splitting
7. Machine learning classification
8. Performance evaluation and comparison

## Experimental Setup

- Image size: 128 × 128 pixels
- Features per approach: 10
- Cleaned records: 4,486
- Group-matched records: 2,918
- Training images: 2,334
- Testing images: 584
- Experimental combinations: 27
- Overlapping leaf groups: 0

## Experimental Results

Classification accuracy using combined colour and texture features:

| Segmentation Approach | KNN | Random Forest | SVM |
|---|---:|---:|---:|
| No Segmentation | 91.78% | **94.18%** | 93.49% |
| HSV Segmentation | 79.28% | 78.77% | 81.16% |
| Refined Segmentation | 79.62% | 78.94% | 80.82% |

## Best Performing Model

Random Forest with combined colour and texture features without segmentation.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 94.18% |
| Macro Precision | 94.15% |
| Macro Recall | 94.07% |
| Macro F1-Score | 94.10% |
| Correct Predictions | 550 / 584 |

## Key Findings

- Combined colour and texture features performed better than individual features in all nine comparisons.
- Random Forest achieved the highest observed accuracy.
- Segmentation did not improve classification accuracy in this experiment.
- Most classification errors occurred between Early Blight and Late Blight.

## Run the Project

Open the notebook in Google Colab and execute the cells sequentially.

[Open Project Notebook](Tomato_Leaf_Disease_Detection.ipynb)

## Limitations

- Only three tomato leaf categories were considered.
- Records without matched leaf-group information were excluded from the main experiment.
- Evaluation was based on a single group-based train-test split.
- Independent real-world validation is required.

## Future Scope

- Include more plant disease categories.
- Evaluate real-world agricultural images.
- Explore improved segmentation techniques.
- Compare traditional machine learning with deep learning.

## Author

**Sophiea Saha**

BCA Honours | Brainware University

Academic Research Project – Image Processing and Machine Learning

## Project Visualizations

### Sample Tomato Leaf Images

![Sample Leaf Images](images/sample_leaf_images.png)

### Dataset Distribution

![Dataset Distribution](images/dataset_distribution.png)

### Image Preprocessing

![Image Preprocessing](images/image_preprocessing.png)

### Image Segmentation

![Image Segmentation](images/image_segmentation.png)

### Segmentation Accuracy Comparison

![Segmentation Accuracy](images/segmentation_accuracy_comparison.png)

### Colour and Texture Feature Comparison

![Feature Comparison](images/feature_accuracy_comparison.png)

### Machine Learning Model Performance

![Model Performance](images/model_performance_comparison.png)

### Confusion Matrix Comparison

![Confusion Matrix](images/confusion_matrix_comparison.png)

## Experimental Result Files

- [Segmentation and Model Comparison](results/segmentation_model_comparison.csv)
- [Complete Experimental Results](results/complete_experimental_results.csv)
- [Random Forest Classification Report](results/random_forest_classification_report.csv)



