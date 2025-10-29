## Customer Churn Prediction Model

A simple Streamlit web app that predicts whether a customer is likely to churn based on their details such as age, gender, tenure, and monthly charges.
The model and scaler are pre-trained and loaded using joblib.

## Features

* Interactive UI built with Streamlit

* Real-time churn prediction

* Automatic scaling of input features using a saved scaler.pkl

* Pre-trained ML model loaded from model.pkl

## Requirements

```
pip install streamlit joblib numpy scikit-learn
```

## How to Run

* Clone the repository or place all files in a single folder.

* Open a terminal in that folder.

* Run the app with:

```
streamlit run app.py
```

* The app will open in your browser (usually at http://localhost:8501).
