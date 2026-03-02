# 🎓 Student Performance Prediction System (End-to-End ML Project)

An end-to-end Machine Learning project that predicts a student's **Math Score** based on demographic and academic factors such as gender, parental education, lunch type, reading score, and writing score.

The project includes:

• Data Ingestion  
• Data Transformation  
• Model Training  
• Model Evaluation  
• Model Deployment using Flask  
• Production-ready pipeline structure  

---

## 🚀 Live Demo
Deployed Web App:  
👉 https://score-prediction-tcs6.onrender.com/

---

## 📌 Problem Statement

Educational institutions often want to identify factors affecting student performance.  
This project predicts **Math Score** using other available student attributes.

This helps in:

• Understanding performance trends  
• Identifying at-risk students  
• Supporting academic decision making  

---

## 📊 Dataset Features

Input Features:

- Gender
- Race / Ethnicity
- Parental Level of Education
- Lunch Type
- Test Preparation Course
- Reading Score
- Writing Score

Target:

- Math Score

---

## 🧠 Machine Learning Pipeline

The project follows a modular pipeline:

### 1. Data Ingestion
- Reads dataset
- Splits into train and test sets
- Saves into artifacts folder

### 2. Data Transformation
- Handles missing values
- Applies scaling and encoding
- Creates preprocessing pipeline

### 3. Model Training
- Trains multiple ML models
- Selects best performing model
- Saves trained model as `.pkl`

### 4. Prediction Pipeline
- Loads trained model and preprocessor
- Accepts user input via Flask UI
- Returns predicted math score

---


---

## ⚙️ Technologies Used

Python  
NumPy  
Pandas  
Scikit-Learn  
CatBoost  
Flask  
HTML / CSS  
Gunicorn  
Render (Deployment)

---

## 🖥️ How to Run Locally

### Step 1: Clone repo
git clone https://github.com/yourusername/student-performance-ml.git
cd student-performance-ml

**Step 2: Create virtual environment**
python -m venv venv
venv\Scripts\activate

**Step 3: Install dependencies**
pip install -r requirements.txt

**Step 4: Run training pipeline**
python -m src.components.model_trainer

**Step 5: Run Flask app**
python app.py

Open:
http://127.0.0.1:5000
