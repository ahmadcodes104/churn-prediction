# 📉 Customer Churn Prediction System

A machine learning system that predicts whether a subscription customer is likely to **leave (churn)**, and how likely it is, based on their usage, payment and support history.

A **Random Forest** classifier is served through a **Flask** REST API, and a separate interactive **console client** sends customer details to it and shows the prediction. Training, the API and the client are separate pieces, so any other client, such as a web or mobile app, could use the same API.

---

## ✨ Features

- Predicts churn as a **yes/no result plus a probability** (e.g. "Churn Risk: 82.5%")
- Uses 10 customer features: age, gender, tenure, usage frequency, support calls, payment delay, subscription type, contract length, total spend and days since last interaction
- REST API with input validation that returns clear error messages, including the list of valid options when a categorical value is wrong
- Console client with guided input and range checking
- Training script reports accuracy, a classification report and a confusion matrix

---

## 🏗️ Architecture

```
┌──────────────────┐   POST /predict   ┌───────────────────────────────┐
│   console.py     │ ────────────────▶ │   Flask API  (app2.py)        │
│  (client)        │ ◀──────────────── │   encode → scale → predict    │
└──────────────────┘   JSON result     └───────────────────────────────┘
                                                      ▲
                                                      │ loads
                                     model/churn_model.pkl, scaler.pkl,
                                     encoders.pkl, feature_cols.pkl
                                                      ▲
                                                      │ created by
                                           MLProjChurn.py (training)
```

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Machine Learning | scikit-learn (Random Forest Classifier), pandas, NumPy, joblib |
| API | Flask |
| Client | Python console app (`requests`) |

---

## 📁 Project Structure

```
├── MLProjChurn.py               # Preprocessing, training, evaluation, saving the model
├── app2.py                      # Flask API exposing the /predict endpoint
├── console.py                   # Interactive terminal client
├── customer_churn_dataset.csv   # Dataset
└── requirements.txt
```

---

## 🧹 Data Processing

- Label-encoded the categorical columns: Gender, Subscription Type, Contract Length
- Standardised all features with `StandardScaler`
- 80/20 train-test split
- Saved the encoders, scaler and feature order so the API processes new inputs exactly the same way as the training data

---

## 📊 Model Evaluation

The model is evaluated on a held-out 20% test set using:
- **Accuracy**
- **Precision, recall and F1-score** for both classes (classification report)
- **Confusion matrix**, showing correct and incorrect predictions for customers who stay and customers who leave

All metrics are printed when you run the training script.

---

## 🚀 How to Run

**1. Clone the repository and install the dependencies**
```bash
git clone https://github.com/ahmadcodes104/churn-prediction.git
cd churn-prediction
pip install -r requirements.txt
```

**2. Train the model** (creates the `model/` folder)
```bash
python MLProjChurn.py
```

**3. Start the API**
```bash
python app2.py
```
The API runs at `http://127.0.0.1:5000`.

**4. Run the client** (in a second terminal)
```bash
python console.py
```

---

## 🔌 API Example

**POST** `/predict`
```json
{
  "Age": 35,
  "Gender": "Male",
  "Tenure": 24,
  "Usage Frequency": 10,
  "Support Calls": 2,
  "Payment Delay": 5,
  "Subscription Type": "Standard",
  "Contract Length": "Monthly",
  "Total Spend": 500,
  "Last Interaction": 15
}
```

**Response**
```json
{
  "prediction": 1,
  "result": "Will Churn ⚠️",
  "churn_probability": "78.0%",
  "safe_probability": "22.0%"
}
```
*(Example values only.)*

---

## 🔮 Future Improvements

- Compare Random Forest with Logistic Regression and XGBoost
- Show which features drive churn the most (feature importance / SHAP)
- Add a web interface and deploy the API online

---

## 👤 Author

**Ahmad Mustafa Kiani**, BS Artificial Intelligence, Barani Institute of IT
[LinkedIn](https://www.linkedin.com/in/ahmad-mustafa-kiani-5787b9436) · [GitHub](https://github.com/ahmadcodes104)
