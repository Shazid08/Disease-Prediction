# 🩺 Disease Prediction from Symptoms

A desktop app that predicts a likely **disease from the symptoms a user selects** and suggests which **type of doctor** to see. It uses a Naive Bayes classifier trained on a dataset of 132 symptoms and 41 diseases, with a simple Tkinter interface.

> This is the 2022 starting point that grew into **[Dis-Easify-Local](https://github.com/Shazid08/Dis-Easify-Local)** and **[Dis-Easify-Azure](https://github.com/Shazid08/Dis-Easify-Azure)**, full Django web apps covering several diseases.

## ✨ Features

- Pick symptoms from drop-down menus in a Tkinter GUI
- Predicts one of **41 diseases** (e.g. fungal infection, allergy, GERD, diabetes, malaria, dengue, typhoid, hepatitis A–E, tuberculosis, pneumonia)
- Recommends a specialist (dermatologist, allergist, etc.) using `doctor_list.csv`
- Prints model accuracy on the test set to the console

## 📂 Contents

| File | Description |
|---|---|
| `disease_prediction.py` | Main app: data loading, Multinomial Naive Bayes model, Tkinter GUI |
| `Training.csv` / `Testing.csv` | Symptom → prognosis dataset (132 binary symptom columns) |
| `doctor_list.csv` | Disease → recommended specialist mapping |
| `requirements.txt` | Required libraries |

## 🛠️ Tech stack

Python · scikit-learn (MultinomialNB) · pandas · NumPy · Tkinter

## 🚀 Running it

```bash
git clone https://github.com/Shazid08/Disease-Prediction.git
cd Disease-Prediction
pip install pandas numpy scikit-learn
python disease_prediction.py
```

> ⚠️ This is an educational project. It is not a medical diagnosis tool.
