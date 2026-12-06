# Traffic Sign Recognition using Deep Learning

## Project Overview

This project builds an image-classification system to recognize **43 traffic-sign classes** using deep learning. It compares a traditional machine-learning baseline (HOG + SVM), a custom Convolutional Neural Network (CNN), and MobileNetV2 transfer learning.

The final selected model is **MobileNetV2**.

## Business Objective

Develop an image-classification model that can identify the traffic-sign category from an input image. This project focuses on classifying images into traffic-sign categories; it is not a bounding-box object-detection system.

## Dataset

- **Project dataset:** `PRAICP-1002-TrafSignDetc`
- **Dataset URL:** https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1002-TrafSignDetc.zip
- **Number of classes:** 43
- **Training images used in the reported run:** 27,445
- **Validation images:** 5,882
- **Testing images:** 5,882

The training images are organized in numbered class folders (`0`–`42`). The dataset also contains a separate `test` directory. Check the notebook's dataset-loading and label-handling cells before using that directory, because test images may require a separate label file.

## Model Results

Reported evaluation results from the notebook:

| Metric | Result |
|---|---:|
| Selected model | MobileNetV2 |
| Test accuracy | 96.75% |
| Test macro F1-score | 97.54% |
| Test weighted F1-score | 96.76% |
| Expected Calibration Error (ECE) | 0.005 |
| Incorrect test predictions | 191 / 5,882 |

These are the results reported by the current notebook run. Reproduce them using the same dataset version, split, preprocessing, random seed, and model configuration. A low ECE is encouraging, but calibration should also be inspected using a reliability diagram.

## Project Workflow

1. **Data understanding and EDA**
   - Inspect dataset folders, image counts, and class distribution.
   - Review image dimensions, formats, and readability.
   - Visualize representative traffic-sign images.

2. **Data preprocessing**
   - Validate image files.
   - Detect exact duplicates using SHA-256 hashes.
   - Check for duplicate-image label conflicts.
   - Resize images and prepare model inputs.
   - Create training, validation, and test datasets.

3. **Model development**
   - Establish a traditional HOG + SVM baseline.
   - Train a custom CNN.
   - Apply MobileNetV2 transfer learning.
   - Compare models using validation metrics.

4. **Evaluation**
   - Evaluate the selected model on the test set.
   - Calculate accuracy, macro F1, weighted F1, and ECE.
   - Inspect confusion matrices and incorrect predictions.
   - Run predictions on individual images.

5. **Saving artifacts**
   - Save the trained model.
   - Save the class mapping.
   - Save model metadata and evaluation information.

## Repository Structure

A suggested repository layout:

```text
Traffic-Sign-Recognition/
│
├── Traffic_Sign_Detection.ipynb
├── README.md
├── requirements.txt
│
├── artifacts/
│   ├── class_mapping.json
│   ├── model_metadata.json
│   └── best_model.keras
│
└── Dataset/
    ├── Train/
    │   ├── 0/
    │   ├── 1/
    │   └── ... 42/
    └── test/
```

Your actual notebook and artifact filenames may differ. Update the names above to match the files in your repository. Do not upload the dataset or large model files to GitHub unless the repository size and dataset licence permit it.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

Replace the URL with your GitHub repository URL.

### 2. Create and activate a virtual environment

Windows:

```bash
py -3.13 -m venv .venv
.venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch 

```bash
Google colab notebook
```

Open the project notebook and run the cells in order. Set the dataset and artifact paths to match your local folder structure.

## Making a Prediction

The notebook includes a prediction function named `predict_traffic_sign`. After loading the saved model and class mapping, provide the path to an image:

```python
prediction_result = predict_traffic_sign(
    "path/to/traffic_sign_image.png",
    top_k=3
)

display(prediction_result)
```

The function returns the top predicted traffic-sign classes and their probabilities. The class mapping saved with the model must be used when interpreting predicted class IDs.

## Important Notes and Limitations

- This is an **image classification** project. It predicts a class for an input image; it does not locate multiple signs with bounding boxes in a full road scene.
- The reported test results are only meaningful if the test set was kept separate from training, model selection, and tuning.
- Check for exact or near-duplicate images across the training, validation, and test partitions. Related images across partitions can inflate evaluation scores.
- Evaluate the model on independent real-world images with different lighting, weather, camera angles, distances, and backgrounds before considering deployment.
- Model confidence is not a guarantee of correctness. Use confidence thresholds and human review where appropriate.
- The reported HOG + SVM result was obtained using a reduced sample as a lightweight baseline; it is not a full-dataset comparison.

## Future Improvements

- Test on independent real-world traffic-sign images and video frames.
- Investigate misclassified classes and difficult visual cases.
- Evaluate robustness to blur, shadows, low light, occlusion, and weather.
- Measure model size and inference latency.
- Add a Streamlit or FastAPI interface for demonstrations.
- Consider an object-detection architecture if the goal expands to finding and locating signs in full road scenes.

## Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- scikit-image
- Pillow


