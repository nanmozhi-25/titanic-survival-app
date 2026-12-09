# titanic-survival-app

A small web app that estimates a Titanic passenger's chance of survival.
It is a learning project, not advice.

## What it does
Choose a ticket class, sex, age and fare, then click **Predict**.
The app shows the estimated chance of survival as a percentage.

## Model
- Decision Tree classifier (scikit-learn, max_depth=4)
- Trained on 714 Titanic passengers (rows with missing age were dropped)
- Features: pclass, sex, age, fare
- Test accuracy: about 80% (baseline: 59.4%)

## Files
- `app.py`: the Streamlit app
- `model.joblib`: the saved trained model
- `requirements.txt`: packages needed to run the app

## Run locally
pip install -r requirements.txt
streamlit run app.py

## Limitations
Small dataset, 20% of rows dropped, only 4 features. It describes a
historical dataset and does not prove that any factor caused survival.
