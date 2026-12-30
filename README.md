# 💇 Long Hair Identification System

### AI-Based Hair Length Classification Using Deep Learning

An intelligent image classification application developed using **Python, TensorFlow, Keras, OpenCV, and Streamlit** to identify whether a person's hair is long or short.

The application provides an interactive dashboard where users can upload an image or capture a photo, enter the person's age, and obtain an AI-based hair-length classification result with a confidence score.

---

## 📌 Project Overview

The Long Hair Identification System is a deep learning-based computer vision project designed to classify human hairstyles into two categories:

- **Long Hair**
- **Short Hair**

The application includes an age eligibility condition. Hair-length classification is performed only when the manually entered age is between 20 and 30 years.

For ages outside this range, the application displays an eligibility message without performing hair classification.

---

## 🎯 Objectives

- Develop an AI-based hair-length classification system.
- Classify images into Long Hair and Short Hair categories.
- Apply an age eligibility condition.
- Implement image preprocessing using OpenCV and NumPy.
- Display prediction results and confidence scores.
- Develop an interactive web interface using Streamlit.

---

## ✨ Key Features

### 1. AI-Based Image Classification
Uses a trained deep learning model to classify uploaded images into long-hair and short-hair categories.

### 2. Image Upload
Supports uploading images in JPG, JPEG, and PNG formats.

### 3. Camera Capture
Allows users to capture images directly through the application.

### 4. Age Eligibility Verification
Checks the manually entered age before performing classification.

- Age 20–30: Hair classification enabled.
- Below 20 or above 30: Classification skipped.

### 5. Prediction Confidence
Displays the model's reported confidence score through a percentage and progress bar.

### 6. Interactive Dashboard
Provides a modern Streamlit interface with:
- AI model status
- System overview
- Image preview
- Prediction results
- Analysis details
- Project information

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| TensorFlow | Deep learning framework |
| Keras | Model development and training |
| OpenCV | Image processing |
| NumPy | Numerical operations |
| Pandas | Dataset and annotation handling |
| Scikit-learn | Model evaluation and class weighting |
| Streamlit | Interactive web application |
| Pillow (PIL) | Image loading and processing |

---

## 📂 Project Structure

```text
Long Hair Identification/
│
├── dataset/
│   ├── train/
│   │   ├── images/
│   │   └── _classes.csv
│   │
│   ├── valid/
│   │   ├── images/
│   │   └── _classes.csv
│   │
│   └── test/
│       ├── images/
│       └── _classes.csv
│
├── models/
│   └── hair_classifier.keras
│
├── outputs/
│
├── src/
│   ├── __init__.py
│   ├── preprocessing.py
│   ├── model.py
│   ├── train.py
│   └── prediction.py
│
├── train_model.py
├── evaluate_model.py
├── app.py
├── requirements.txt
└── README.md
```

*Note: The exact dataset image folder and module names should match your actual project structure.*

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd "Long Hair Identification"
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Train the Model

```bash
python train_model.py
```

The trained model is saved in the `models/` directory.

### Step 5: Evaluate the Model

```bash
python evaluate_model.py
```

This evaluates the trained model using the test dataset.

### Step 6: Run the Streamlit Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 🔄 System Workflow

```text
        START
          |
          v
    Open Streamlit App
          |
          v
   Upload / Capture Image
          |
          v
     Enter Person's Age
          |
          v
    Age Eligibility Check
          |
      +---+---+
      |       |
   Age 20-30  Outside Range
      |       |
      v       v
 Image       Display
Preprocessing Eligibility
      |       Message
      v
 Trained Deep Learning
       Model
          |
          v
   Hair Length Prediction
          |
      +---+---+
      |       |
   Long Hair Short Hair
      |       |
      +---+---+
          |
          v
 Display Prediction
 and Confidence Score
          |
          v
         END
```

---

## 📊 Dataset Information

The project uses an annotated hair image dataset containing six hairstyle categories:

- Long Curly Hair
- Long Straight Hair
- Long Wavy Hair
- Short Curly Hair
- Short Straight Hair
- Short Wavy Hair

These categories are grouped into two classification classes:

| Original Categories | Final Class |
|---|---|
| Long Curly, Long Straight, Long Wavy | Long Hair |
| Short Curly, Short Straight, Short Wavy | Short Hair |

### Dataset Distribution

| Dataset | Total Images | Long Hair | Short Hair |
|---|---:|---:|---:|
| Training | 615 | 270 | 345 |
| Validation | 57 | 24 | 33 |
| Testing | 34 | 11 | 23 |
| **Total** | **706** | **305** | **401** |

---

## 🧠 Model Description

The application uses a trained deep learning image classification model.

The model processes image data and produces a prediction for one of the two hair-length categories.

**Classification output:**
- Long Hair
- Short Hair

The application displays the predicted category along with the model's confidence score.

---

## 🖥️ Application Interface

The Streamlit application provides:

1. **Dashboard:** Overview of the classification system.
2. **Image Input:** Upload or camera capture functionality.
3. **Age Verification:** Checks the age eligibility condition.
4. **Prediction:** Displays the predicted hair-length category.
5. **Confidence Visualization:** Displays the model confidence score.
6. **Analysis Details:** Provides information about the prediction.

---

## ⚠️ Limitations

- The system classifies hair length and does not independently identify biological gender.
- Age is entered manually and is not estimated from the image.
- Prediction performance depends on dataset quality and model training.
- Image quality, lighting, hairstyle, and framing can affect classification.
- Model confidence does not guarantee prediction correctness.
- The age eligibility condition is a project-defined rule.

---

## 🚀 Future Enhancements

- Improve classification performance using additional training images.
- Implement more advanced deep learning architectures.
- Add prediction history and result management.
- Generate downloadable PDF analysis reports.
- Add model performance visualizations.
- Improve image preprocessing and prediction reliability.
- Expand the system to support additional hairstyle categories.

---

## 👩‍💻 Author

**Developed as a Deep Learning and Computer Vision Project.**

### Technologies
Python | TensorFlow | Keras | OpenCV | NumPy | Streamlit

---

⭐ If you find this project interesting, consider giving the repository a star!

