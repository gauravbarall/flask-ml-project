# Flight Price Prediction Web App

A lightweight web application that predicts **flight prices** using a trained **Random Forest Regression** model and **Flask**.

Try the app online: [Flight Price Prediction Web App](https://flight-price-prediction-project-zp6a.onrender.com)

## Overview

End users can input values through a web form and receive real-time predictions from a trained model.

## Contents

- `data/` – Raw data used to train and evaluate the model  
- `model_train.ipynb` – Notebook used to train the model  
- `model.joblib` – Trained Random Forest Regression model  
- `app.py` – Flask backend  
- `forms.py` – WTForms definitions for the input form  
- `templates/` – Minimal HTML frontend  
- `requirements.txt` – Python dependencies

## Requirements

pandas
scikit-learn
feature-engine
flask
flask-wtf
gunicorn