# 📊 Churn Prediction App

![App Demo](https://github.com/chirathlv/Churn-Prediction-App/blob/pre-prod/Images/Demo.gif)

---

## 🧭 Table of Contents
1. [Introduction](#introduction)
2. [Data, Technology, and Coding Standards](#data-technology-and-coding-standards)
   - [Data Sources](#data-sources)
   - [Technology Stack](#technology-stack)
   - [Before Starting](#before-starting)
   - [RESTful API Deployment](#restful-api-deployment)
   - [Run the App](#run-the-app)
   - [Technical Solution](#technical-solution)
   - [Coding and Release Standards](#coding-and-release-standards)
3. [Analysis and Data Cleanse](#analysis-and-data-cleanse)
4. [Data Pre-processing](#data-pre-processing)
5. [Model Development](#model-development)
   - [Machine Learning Overview](#machine-learning-overview)
   - [Models](#models)
   - [Model Training](#model-training)
   - [Model Prediction](#model-prediction)
   - [Model Evaluation](#model-evaluation)
6. [Web Application](#web-application)
7. [References](#references)

---

## 🏁 Introduction
**ChatCo** is a telecommunications company based in the US. The company observed that retaining existing customers is more cost-effective than acquiring new ones.  

This project presents a **web-based application** that uses **machine learning algorithms** to predict customer churn. The application processes customer data and predicts whether the customer will **churn (1)** or **stay (0)**.

---

## ⚙️ Data, Technology, and Coding Standards

### 🗂️ Data Sources
Dataset used: **IBM Cognos Analytics 11.1.3+ Telco Customer Churn dataset**  
Further details are available on [Kaggle](https://www.kaggle.com/).

| Number of Observations | Number of Features |
|------------------------|-------------------|
| 7043                  | 33                |

---

### 💻 Technology Stack

| Package | Version |
|----------|----------|
| pandas | 1.0.5 |
| numpy | 1.18.5 |
| fastapi | 0.72.0 |
| pydantic | 1.8.2 |
| uvicorn | 0.17.0 |
| streamlit | 1.3.1 |
| seaborn | 0.10.1 |
| plotly | 5.3.1 |
| matplotlib | 3.2.2 |
| imblearn | 0.8.1 |
| scikit-learn | 1.0.0 |
| xgboost | 1.5.1 |
| catboost | 1.0.4 |
| tensorflow | 2.7.0 |
| joblib | 0.16.0 |

---

### 🧾 Before Starting
You need a **Mapbox Access Token** before running the app.  
1. Visit [Mapbox](https://account.mapbox.com/auth/signin/?route-to=https%3A%2F%2Fstudio.mapbox.com%2F).  
2. Create an account and generate a token.  
3. Add it to your `.env` file in this format:
   ```
   MAPBOX_ACCESS_TOKEN=your_token_here
   ```

---

### ☁️ RESTful API Deployment
Currently, the REST API runs on **AWS EC2**. You can still run it locally for testing.

**To run locally:**
1. Clone the repository.  
2. Open a terminal and navigate to the `API` folder.  
3. Run:
   ```bash
   python3 main.py
   ```
4. Visit `http://localhost:8000/` — if you see  
   ```json
   {"message": "System is up and running"}
   ```  
   the API is live.

**Update Client Configuration:**
- Open `app.py`
- Change **line 219** from:
  ```
  "http://ec2-3-25-148-140.ap-southeast-2.compute.amazonaws.com:8000/predict/"
  ```
  to
  ```
  "http://localhost:8000/predict/"
  ```

To revert, restore the original AWS URL.

---

### ▶️ Run the App
Clone the repository and run:
```bash
streamlit run app.py
```

You can test with the sample dataset:
```
Data/churn_customer_batch.csv
```

---

### 🧱 Technical Solution
**Application Architecture:**
![Application Architecture](https://github.com/chirathlv/Churn-Prediction-App/blob/pre-prod/Images/Application%20Architecture.png)

---

### 🧮 Coding and Release Standards
1. Variable names must clearly reflect their purpose.  
2. Add comments for clarity in every code block.  
3. All developers work in **separate branches**.  
4. Lead developer reviews and merges all changes.  
5. Always pull the latest `main` branch before coding.  
6. Each release must include a short commit message explaining changes.

---

## 🧹 Analysis and Data Cleanse
The dataset (7043 customers) represents a **binary classification** problem.

**Cleaning steps performed:**
1. Removed unnecessary or derived columns:  
   `Customer ID`, `Count`, `Country`, `County`, `State`, `Lon`, `Lat`, `Partner`, `Churn Score`, `CLTV`, `Churn Reason`.  
2. Removed duplicates and blank records (`Total Charges`: 11).  
3. Reassigned proper column headers.  
4. Validated dataset integrity.

---

## 🧪 Data Pre-processing
1. Selected **target variable**: `Churn`.  
2. Used **Label Encoding** for categorical data.  
3. Applied **K-Fold Cross Validation** to prevent overfitting.  
4. Normalized numerical features with **StandardScaler**.  
5. Used **oversampling** to balance the dataset.

---

## 🤖 Model Development

### 🧠 Machine Learning Overview
![Machine Learning Overview](https://github.com/chirathlv/Churn-Prediction-App/blob/pre-prod/Images/Machine%20Learning%20Workflow.png)

### 🧩 Models Trained
1. **Logistic Regression** – baseline binary classifier.  
2. **Support Vector Machine (SVM)** – separates data with optimal hyperplane.  
3. **Decision Tree** – hierarchical flowchart for decisions.  
4. **Random Forest** – ensemble of decision trees with majority voting.  
5. **XGBoost** – gradient boosting for high accuracy.  
6. **CatBoost** – optimized for categorical data.  
7. **Deep Learning (Keras)** – neural network-based classifier.

---

### 🏋️ Model Training
- Used **K-Fold Cross Validation** for model selection.  
- Performed **hyperparameter tuning** iteratively for better accuracy.  

---

### 📈 Model Predictions
**Model Results:**
![Summary Results](https://github.com/chirathlv/Churn-Prediction-App/blob/pre-prod/Images/Model%20Results.PNG)

**Accuracy Comparison:**
![Accuracy Graph](https://github.com/chirathlv/Churn-Prediction-App/blob/pre-prod/Images/Accuracy%20Score%20Graph.PNG)

---

### ✅ Model Evaluation
- **XGBoost** achieved the best accuracy and was chosen for integration.
- Note: Model performance is limited by dataset size and variability.

---

## 🌐 Web Application
A simple **Streamlit-based interface** communicates with a **FastAPI backend** deployed on **AWS EC2**.

**User Workflow:**
1. Upload customer data (`.csv` or `.xlsx`).  
2. Verify the data preview.  
3. Click **Predict** to get churn results.  
4. Review predictions in the first column.  
5. Use filters for detailed analysis.

---

## 📚 References
1. [Kaggle](https://www.kaggle.com/)  
2. [CatBoost](https://catboost.ai/)  
3. [Scikit-learn](https://scikit-learn.org/)  
4. [Pandas](https://pandas.pydata.org/)  
5. [FastAPI](https://fastapi.tiangolo.com/)  
6. [Streamlit](https://streamlit.io/)  
7. [AWS](https://aws.amazon.com/)  
8. [TensorFlow](https://www.tensorflow.org/)  
9. [XGBoost](https://xgboost.readthedocs.io/en/stable/)

---

**Author:** Gyanendra Behera  
**Repository:** [Churn-Prediction-App-main](https://github.com/Gyanendra-tech/Churn-Prediction-App-main)
