🏡 Bengaluru House Price Prediction

## 📌 Overview
This project is an end-to-end Machine Learning solution designed to predict real estate prices in Bengaluru, India. It takes raw housing data, processes it through a robust data cleaning and feature engineering pipeline, and serves predictions via an interactive web application. 

The final model achieves an **R² score of 0.81+**, providing highly accurate price estimations based on user inputs like location, square footage, and BHK capacity.

## 🚀 Live Demo
[Insert Link to Render/Streamlit Deployment Here]

## 🛠️ Tech Stack
* **Language:** Python
* **Data Processing & EDA:** Pandas, NumPy, Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Linear Regression, Lasso, Ridge)
* **Web Framework:** Streamlit
* **Deployment:** Render

## 🧠 Model Pipeline & Performance
Building a reliable model required handling significant noise and outliers in the raw dataset. The pipeline includes:
1. **Data Cleaning:** Handled missing values and removed severe outliers using statistical thresholds (e.g., standard deviation and business logic constraints).
2. **Feature Engineering:** Mapped low-frequency locations to an "other" category to reduce dimensionality and extracted numerical values from text-heavy columns.
3. **Model Selection:** Evaluated multiple regression algorithms.
    * Linear Regression
    * Lasso Regression
    * **Ridge Regression (Selected Model)**
4. **Conclusion:** Ridge Regression was selected as the final production model for its superior ability to handle multicollinearity and provide better generalization, ultimately achieving an **R² score of over 0.81**.

## 💻 How to Run Locally

**1. Clone the repository:**
```bash
git clone [https://github.com/your-username/bengaluru-house-pricing.git](https://github.com/your-username/bengaluru-house-pricing.git)
cd bengaluru-house-pricing
2. Install dependencies:

Bash
pip install -r requirements.txt
3. Run the Streamlit application:

Bash
streamlit run app2.py
📂 Project Structure
app2.py: The main Streamlit application code.

RidgeModel.pkl: The serialized Ridge Regression model.

columns.pkl: The saved feature columns mapping for model input.

requirements.txt: The list of Python dependencies.

Bengaluru_House_Data.csv: The raw dataset used for training.

bengaluru_house_price_pred().ipynb: The Jupyter Notebook containing the full EDA, data cleaning, and model training workflow.
