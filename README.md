# 🎤 Voice Gender Classification System

## 📌 Project Overview

This project is a **Voice Gender Classification System** that predicts whether a voice belongs to a **male or female speaker** using machine learning techniques.

The system processes audio files, extracts **MFCC (Mel Frequency Cepstral Coefficients) features**, and uses a trained machine learning model to classify the gender.

A **Flask web application** is used to deploy the model so users can easily upload an audio file and get predictions.

---

## 🚀 Features

* Upload voice audio file
* Automatic gender prediction
* MFCC feature extraction
* Machine learning classification
* Flask API based deployment
* Simple web interface

---

## 🧠 Technologies Used

* Python
* Machine Learning
* Flask
* Librosa
* NumPy
* Scikit-learn
* HTML / CSS

---

## 📂 Project Structure

```
Voice-Gender-Classification/
│
├── app.py
├── model.pkl
├── requirements.txt
│
├── templates/
│   └── index.html
│
├── notebook/
│   └── Flask_Gender_API_Deployment.ipynb
│
├── presentation/
│   └── Voice_Gender_Classification_PPT.pptx
│
└── dataset/
    ├── Male
    └── Female
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```
git clone https://github.com/yourusername/voice-gender-classification.git
```

### 2️⃣ Go to the Project Directory

```
cd voice-gender-classification
```

### 3️⃣ Install Required Libraries

```
pip install -r requirements.txt
```

### 4️⃣ Run the Flask Application

```
python app.py
```

### 5️⃣ Open in Browser

```
http://127.0.0.1:5000
```

---

## 🔍 How the System Works

1. User uploads a voice audio file
2. Audio features are extracted using **MFCC**
3. Extracted features are given to the trained ML model
4. The model predicts **Male or Female voice**

---

## 📊 Dataset

The dataset contains **voice samples of male and female speakers** organized into two folders:

* Male
* Female

These samples are used to train the gender classification model.

---

## 🔮 Future Improvements

* Deep learning models (CNN / LSTM)
* Higher accuracy with larger datasets
* Real-time voice prediction
* Cloud deployment

---

## 👨‍💻 Author

**Tikendra Pathe**

---

## ⭐ Support

If you like this project, please **star ⭐ the repository** on GitHub.
