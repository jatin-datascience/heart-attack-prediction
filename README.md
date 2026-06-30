# ❤️ Heart Disease Prediction using Machine Learning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?style=for-the-badge&logo=streamlit)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)

### 🩺 Predict Heart Disease Risk in Seconds Using Machine Learning

*A responsive web application that uses a trained Machine Learning model to estimate heart disease risk based on clinical parameters.*

</div>

---

# 🌟 Overview

Heart disease remains one of the leading causes of death worldwide.

This project leverages **Machine Learning** to analyze patient health metrics and predict whether a person is at **High Risk** or **Low Risk** of heart disease.

Built with **Streamlit**, the application provides a clean and interactive interface where users can enter health details and instantly receive a prediction.

---

# 🎯 Features

✅ Interactive Streamlit Web App

✅ Real-time Heart Disease Prediction

✅ User-friendly Interface

✅ Data Preprocessing & Feature Scaling

✅ One-Hot Encoded Categorical Features

✅ Machine Learning Classification Model

✅ Instant Risk Assessment

---

# 📸 Application Preview

```
┌──────────────────────────────────────────┐
│        ❤️ Heart Disease Predictor        │
├──────────────────────────────────────────┤
│ Age                    [45]              │
│ Sex                    [Male ▼]          │
│ Chest Pain             [ATA ▼]           │
│ Resting BP             [120]             │
│ Cholesterol            [220]             │
│ Fasting Blood Sugar    [0 ▼]             │
│ Resting ECG            [Normal ▼]        │
│ Max Heart Rate         [150]             │
│ Exercise Angina        [No ▼]            │
│ Oldpeak                [1.2]             │
│ ST Slope               [Up ▼]            │
│                                          │
│        🔍 Predict Heart Disease          │
└──────────────────────────────────────────┘
```

---

# ⚙️ Tech Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Web Framework | Streamlit |
| Data Processing | Pandas |
| Model Storage | Joblib |

---

# 🏗️ Project Structure

```
Heart-Disease-Prediction/
│
├── app.py
├── knn_heart.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
└── README.md
```

---

# 🧠 Machine Learning Workflow

```
Patient Data
      │
      ▼
Input Collection
      │
      ▼
Feature Encoding
      │
      ▼
Feature Alignment
      │
      ▼
Feature Scaling
      │
      ▼
ML Model Prediction
      │
      ▼
High Risk / Low Risk
```

---

# 📋 Input Parameters

The model uses the following health indicators:

- 👤 Age
- 🚻 Sex
- ❤️ Chest Pain Type
- 🩸 Resting Blood Pressure
- 🧪 Cholesterol
- 🍬 Fasting Blood Sugar
- 📈 Resting ECG
- 💓 Maximum Heart Rate
- 🏃 Exercise-Induced Angina
- 📉 Oldpeak
- 📊 ST Slope

---

# 🤖 Model Prediction

The model classifies patients into:

🟢 **Low Risk of Heart Disease**

🔴 **High Risk of Heart Disease**

---

# 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/heart-disease-prediction.git
```

### Navigate to Project

```bash
cd heart-disease-prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

Open your browser:

```
http://localhost:8501
```

---

# 📦 Requirements

```text
streamlit
pandas
numpy
scikit-learn
joblib
```

Install them with:

```bash
pip install -r requirements.txt
```

---

# 💡 How It Works

1. User enters health information.
2. Categorical values are one-hot encoded.
3. Missing features are automatically added.
4. Input features are arranged in the expected order.
5. Data is scaled using the trained scaler.
6. The trained Machine Learning model predicts the patient's risk.
7. The result is displayed instantly as **High Risk** or **Low Risk**.

---

# 🎯 Future Improvements

- 📈 Probability Score
- 🧠 Deep Learning Model
- 📊 Risk Visualization
- 📄 Download Medical Report
- ☁️ Deploy on Streamlit Cloud
- 🩺 Doctor Recommendation System
- 📱 Mobile Responsive UI

---

# 📚 Learning Outcomes

This project demonstrates:

- Machine Learning Classification
- Feature Engineering
- One-Hot Encoding
- Feature Scaling
- Model Serialization
- Streamlit Deployment
- End-to-End ML Pipeline

---

# 👨‍💻 Author

## **Jatin Jangid**

🎓 **B.Tech – Artificial Intelligence & Data Science**

### Skills

- Python
- Machine Learning
- Data Analysis
- Streamlit
- Scikit-learn
- SQL
- Generative AI

---

# ⭐ Support

If you found this project useful,

⭐ **Star this repository**

🍴 **Fork it**

💬 **Share your feedback**

Every star motivates me to build more Machine Learning projects!

---

# 📜 License

This project is licensed under the **MIT License**.

---

<div align="center">

### ❤️ Thanks for Visiting!

*"Machine Learning has the power to transform healthcare through intelligent predictions."*

</div>
