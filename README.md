# Financial Revenue Forecasting Using Machine Learning 📊

## 📌 Project Overview
This project focuses on analyzing historical retail sales data and forecasting future monthly revenue using Machine Learning techniques.

The project uses Python and Linear Regression to identify revenue patterns, understand business trends, and predict future revenue.

## 🎯 Project Objectives
- Analyze historical retail revenue.
- Clean and preprocess transaction data.
- Perform Exploratory Data Analysis (EDA).
- Identify monthly revenue trends.
- Apply Feature Engineering techniques.
- Build a Linear Regression forecasting model.
- Evaluate model performance.
- Predict future monthly revenue.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Description
**Dataset:** Online Retail Dataset

The dataset contains retail transaction information, including:

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

**Target Variable:** Monthly Revenue

Revenue = Quantity × UnitPrice

## ⚙️ Project Workflow

### 1. Data Loading
Imported the Online Retail dataset using Pandas.

### 2. Data Cleaning
- Removed duplicate records.
- Converted InvoiceDate into datetime format.
- Identified cancelled transactions.
- Removed non-positive quantities and unit prices.
- Created a Revenue column.

### 3. Exploratory Data Analysis
- Analyzed monthly revenue.
- Identified revenue trends.
- Visualized historical sales performance.

### 4. Feature Engineering
Created the following features:
- Year
- Month Number
- Quarter
- Previous Month Revenue
- 3-Month Moving Average

### 5. Machine Learning
Developed a Linear Regression model using Scikit-learn.

Used chronological training and testing splits to preserve the time order of observations.

### 6. Model Evaluation
Evaluated model performance using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Also compared the model against a previous-month revenue baseline.

### 7. Future Revenue Forecasting
Generated predictions for the next three months using historical revenue patterns.

## 📊 Project Visualizations
The project includes:
- Historical Monthly Revenue
- Actual vs Predicted Revenue
- Future Revenue Forecast
- Model Comparison

## 📁 Project Structure

```text
Financial-Revenue-Forecasting-ML/
│
├── Dataset/
├── Notebooks/
│   └── Financial_Revenue_Forecasting.ipynb
├── Visualizations/
├── Models/
├── Reports/
│   └── Project_Report.md
└── README.md
```

## 🔍 Key Learnings
- Data preprocessing using Pandas.
- Exploratory Data Analysis.
- Time-based feature engineering.
- Linear Regression implementation.
- Model evaluation and comparison.
- Revenue forecasting using Machine Learning.

## ⚠️ Limitations
- The dataset contains a limited number of monthly observations.
- Forecasts depend on historical revenue patterns.
- Predictions are estimates and not guaranteed business outcomes.

## 🚀 Conclusion
This project demonstrates the application of Data Analytics and Machine Learning techniques to financial revenue forecasting.

It helped develop practical skills in Python, data preprocessing, visualization, feature engineering, and predictive modeling.

## 👩‍💻 Author
**Aarya Waghmare**

- GitHub: [Aarya1912](https://github.com/Aarya1912)
- LinkedIn: [Connect with me](https://linkedin.com/in/aarya-waghmare-71a728294)
