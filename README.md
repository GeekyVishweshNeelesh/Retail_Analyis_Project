# 🛒 Retail Analysis Project

An **end-to-end Integrated Retail Analytics Project** for forecasting weekly sales, exploring retail trends, and deploying a predictive model with an interactive dashboard.

---

## 📌 Table of Contents
1. 🎯 [Project Overview](#project-overview)  
2. 📂 [Datasets](#datasets)  
3. ⚙️ [Methodology](#methodology)  
4. 📊 [Results](#results)  
5. 🖥️ [How to Use the Streamlit App](#how-to-use-the-streamlit-app)  
6. 📁 [Model & Code Files](#model--code-files)  
7. 🛠️ [Requirements](#requirements)  
8. 🚀 [Future Improvements](#future-improvements)  

---

## 🎯 Project Overview
This project integrates **sales, store features, and economic factors** to optimize store performance.  

✅ Key Goals:  
- 🔮 Forecast weekly sales for each store & department.  
- 📈 Identify drivers of sales (holidays, markdowns, store type, store size).  
- 📊 Provide business insights through analytics & visualization.  
- 🖥️ Deploy the best model for real-time sales prediction via **Streamlit**.  

---

## 📂 Datasets
- **📑 sales-dataset.csv** → Weekly sales by store & department, holiday flags.  
- **📑 features-dataset.csv** → Temperature, fuel price, CPI, unemployment, markdowns.  
- **📑 stores-dataset.csv** → Store metadata (type, size).  

---

## ⚙️ Methodology
1. 🧹 **Data Preprocessing**  
   - Merge datasets on `Store`, `Date`, `IsHoliday`.  
   - Handle missing values (median/forward-fill/zero for markdowns).  
   - Outlier detection (IQR) and treatment.  
   - Encode categorical variables + scale numerical ones.  

2. 📊 **Exploratory Data Analysis (EDA)**  
   - Sales trends over time.  
   - Holiday vs non-holiday sales.  
   - Store type comparisons.  
   - Correlation heatmap.  

3. 🧪 **Hypothesis Testing**  
   - Holidays → higher sales?  
   - Store types → significantly different sales?  
   - Store size → correlated with weekly sales?  

4. 🤖 **Machine Learning Models**  
   - Linear Regression (baseline).  
   - Random Forest.  
   - Gradient Boosting (final).  
   - Hyperparameter tuning → GridSearchCV, RandomizedSearchCV.  

5. 🚀 **Deployment**  
   - Save best model using **joblib**.  
   - Streamlit app with **Prediction** + **EDA Dashboard**.  

---

## 📊 Results
- 🏆 **Gradient Boosting Regressor** achieved the best performance (lowest RMSE, highest R²).  
- ⭐ Feature importance: Holidays, Markdown promotions, CPI, Unemployment, Store attributes.  
- ✅ Hypotheses confirmed:  
  - Holidays boost sales.  
  - Store types perform differently.  
  - Store size strongly correlates with weekly sales.  

---

## 🖥️ How to Use the Streamlit App
1. 📥 Clone the repo:
   ```bash
   git clone https://github.com/GeekyVishweshNeelesh/Retail_Analysis_Project.git
   cd Retail_Analysis_Project


2. ⚙️ Install requirements:
    ``` bash
   pip install -r requirements.txt

3. ▶️ Run the Streamlit app:
    ``` bash
    streamlit run streamapp.py 

4. Use the Prediction Tab to input 12 features and forecast sales.

5.Use the EDA Tab to upload datasets → click Show Results to see trends, correlations & insights.



# 📁 Model & Code Files

📂 models/ → saved models (joblib).

📂 datasets/ → raw input CSVs.

📓 Proj9_Retail_Analytics.ipynb → complete workflow (EDA, models, tests).

🖥️ streamapp.py → Streamlit interface (Prediction + EDA).




# 🚀 Future Improvements

🌍 Add external data (events, competitor pricing, weather).

🤖 Try ensemble stacking & advanced models (XGBoost, LightGBM).

🔄 Automate retraining with new data.

☁️ Cloud deployment + authentication for business use.
