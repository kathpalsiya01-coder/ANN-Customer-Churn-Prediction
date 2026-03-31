# 🔄 Customer Churn Prediction using ANN

## 📌 Overview
An end-to-end deep learning project that predicts whether a bank customer 
will churn (leave the bank) using an Artificial Neural Network (ANN). 
The model is deployed as an interactive web application using Streamlit.

## 🛠️ Tech Stack
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** Pandas, NumPy, Scikit-learn
- **Visualization:** Matplotlib, TensorBoard
- **Deployment:** Streamlit
- **Experiment Tracking:** TensorBoard logs

## 📊 Model Performance
| Metric | Score |
|---|---|
| Training Accuracy | 86.89% |
| Validation Accuracy | 85.80% |
| Epochs Trained | 100 |

## 📁 Project Structure
```
ANN_CHURN/
├── app.py                        → Streamlit web application
├── model.h5                      → Trained ANN model
├── experiments.ipynb             → Model training & experiments
├── hyperparametertuning1.ipynb   → Hyperparameter tuning
├── prediction.ipynb              → Predictions notebook
├── Churn_Modelling.csv           → Dataset
├── label_encoder_gender.pkl      → Label encoder for gender
├── onehot_encoder_geo.pkl        → One-hot encoder for geography
├── scaler.pkl                    → Feature scaler
└── requirements.txt              → Dependencies
```

## 🚀 How to Run Locally
```bash
# Clone the repository
git clone https://github.com/kathpalsiya01-coder/ANN-Customer-Churn-Prediction.git

# Navigate to project folder
cd ANN-Customer-Churn-Prediction

# Install dependencies
pip install -r requirements.txt

# Run the Streamlit app
streamlit run app.py
```

## 🧠 Model Architecture
- Input Layer → customer features (geography, age, balance, etc.)
- Hidden Layers → Dense layers with ReLU activation
- Output Layer → Sigmoid activation (binary: churn or not)
- Optimizer: Adam | Loss: Binary Crossentropy

## 📈 Key Features
- Predicts churn probability for individual customers
- Preprocessing pipeline with saved encoders and scaler
- Hyperparameter tuning experiments included
- TensorBoard integration for training visualization

## 📂 Dataset
- **Source:** Churn_Modelling.csv
- **Rows:** 10,000 customers
- **Features:** Geography, Gender, Age, Balance, Credit Score, etc.
- **Target:** Exited (1 = Churned, 0 = Stayed)
