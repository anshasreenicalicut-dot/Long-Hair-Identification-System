# Long-Hair-Identification-System

## Project Overview

The **Long Hair Identification System** is a machine learning-based computer vision project developed using Python and deep learning techniques. The system identifies hair length (long or short) and classifies individuals into age groups based on uploaded images.

The project uses age-related information from the UTKFace dataset and hair-length image annotations to train a deep learning classification model. A graphical user interface (GUI) allows users to upload images and view prediction results.

## Project Objectives

- Classify individuals into the age groups 20–30 and outside 20–30.
- Identify long and short hair using image classification.
- Develop a custom image-classification pipeline using transfer learning.
- Build a user-friendly graphical interface.
- Display prediction results and confidence scores.

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- OpenCV
- NumPy
- Pandas
- Pillow
- Tkinter
- Scikit-learn

## Datasets

**1. UTKFace Dataset**

Used for age-related image information.

[Kaggle – UTKFace Dataset](https://www.kaggle.com/datasets/jangedoo/utkface-new)

**2. Hair Classification Dataset**

Used as a source of hair-related images. Long/short hair labels must be verified or manually annotated.

[Hair Type Dataset – Kaggle](https://www.kaggle.com/datasets/kavyasreeb/hair-type-dataset)

## Project Structure

```text
LongHairProject/
│
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
├── models/
│   ├── hair_age_model.keras
│   └── class_names.json
│
├── prepare_dataset.py
├── train_model.py
├── evaluate_model.py
├── predict.py
├── gui.py
│
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/LongHairProject.git
```

Navigate to the project directory:

```bash
cd LongHairProject
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Dataset Preparation

Download and organize the datasets:

```bash
python prepare_dataset.py
```

Verify the hair-length labels and organize images into the following categories:

- 20–30 / Long Hair
- 20–30 / Short Hair
- Outside 20–30 / Long Hair
- Outside 20–30 / Short Hair

## Model Training

Train the deep learning model:

```bash
python train_model.py
```

The trained model is saved in the `models/` directory.

## Model Evaluation

Evaluate the model using the test dataset:

```bash
python evaluate_model.py
```

Evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

## Image Prediction

Run the prediction module:

```bash
python predict.py test.jpg
```

The system displays the predicted age group, hair-length category, and confidence score.

## Graphical User Interface

Launch the application:

```bash
python gui.py
```

The GUI provides:

- Image upload functionality.
- Uploaded image preview.
- Age-group classification.
- Hair-length classification.
- Prediction confidence display.

## Model Architecture

The project uses MobileNetV2 with transfer learning.

The classification pipeline includes:

1. Image input and resizing.
2. Data augmentation.
3. MobileNetV2 feature extraction.
4. Global average pooling.
5. Dropout layers.
6. Dense classification layer.
7. Softmax prediction.

## Future Enhancements

- Real-time webcam-based detection.
- Video upload and processing.
- Improved hair-length classification.
- Larger and more diverse datasets.
- Better prediction performance.
- Enhanced GUI with prediction history and reports.

## Limitations

- Prediction quality depends on dataset size and annotation quality.
- Hair-length labels require manual verification.
- Age-group predictions may be inaccurate for some images.
- Performance can vary with lighting, pose, occlusion, and image quality.
- The system is intended for educational and research purposes.

## Project Status

Development project – dataset preparation, model training, prediction, and GUI integration.

## Author

**Ansha T V**

## License

This project is intended for educational and academic purposes.
