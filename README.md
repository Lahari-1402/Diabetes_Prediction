# Diabetes_Prediction

# 🩺 Diabetes Prediction Web Application

A Machine Learning-powered web application that predicts whether a person is diabetic or not based on medical parameters. The application is built using Flask for the backend, a trained Random Forest model for prediction, and a modern responsive frontend using HTML and CSS.

---

## 🚀 Features

- Predicts diabetes risk using Machine Learning
- User-friendly web interface
- Real-time prediction results
- Responsive modern UI
- Input validation and error handling
- Uses trained Random Forest model

---

## 🛠️ Technologies Used

- Python
- Flask
- NumPy
- Scikit-Learn
- Pickle
- HTML5
- CSS3

---

## 📊 Input Parameters

The model predicts diabetes based on the following medical attributes:

| Feature | Description |
|----------|------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| Blood Pressure | Diastolic blood pressure |
| Skin Thickness | Triceps skin fold thickness |
| Insulin | 2-Hour serum insulin |
| BMI | Body Mass Index |
| Diabetes Pedigree Function | Genetic likelihood of diabetes |
| Age | Age in years |

---

## 🧠 Machine Learning Workflow

1. User enters medical information.
2. Input data is collected through the web form.
3. Missing values are handled using a trained imputer.
4. Features are standardized using a saved scaler.
5. The processed data is passed to the trained Random Forest model.
6. The model predicts:
   - Diabetic
   - Not Diabetic
7. Result is displayed on the web page.

---

## 📁 Project Structure

```text
Diabetes-Prediction/
│
├── app.py
├── rf_model.pkl
├── scaler.pkl
├── imputer.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   └── css/
│       └── style.css
│
├── requirements.txt
└── README.md
```

## 📸 Application Preview

### Input Screen

- Enter patient medical details
- Click Predict

### Output Screen

```text
Prediction: Diabetic
```

or

```text
Prediction: Not Diabetic
```

---

## 📈 Model Information

| Model | Random Forest Classifier |
|---------|-------------------------|
| Problem Type | Binary Classification |
| Target | Diabetes Prediction |
| Framework | Scikit-Learn |

---

## 🔮 Future Improvements

- Add model accuracy visualization
- Display prediction probability
- Deploy using Render or AWS
- User authentication
- Prediction history tracking
- API support
- Docker containerization

---

## 👩‍💻 Author

**Lahari Grandhi **

If you found this project useful, please consider giving it a ⭐ on GitHub.

**Grandhi Lahari**

If you found this project useful, please consider giving it a ⭐ on GitHub.
