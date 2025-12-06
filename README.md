# 🏠 House Price Prediction – Machine Learning Project

This project is a complete **end-to-end house price prediction system** built with Python and Machine Learning.  
It includes data preprocessing, model training, evaluation, and an **interactive Gradio UI** where users can input house features and get a predicted price.

---

## ✨ Features

- 📂 Load and explore a real housing dataset  
- 📊 Perform EDA (summary stats, correlations, distributions)  
- 🧹 Data preprocessing (handling missing values, feature scaling, etc. – if needed)  
- 🤖 Train regression models (e.g., Linear Regression / others)  
- 📈 Evaluate model performance using metrics like MSE and R²  
- 💾 Save the trained model (`.pkl`)  
- 🌐 Interactive **Gradio web app** for user-friendly prediction UI  
- ☁️ Fully runnable in **Google Colab**

---

## 📚 Dataset

The project uses a **housing price dataset** (Boston Housing / similar) for learning and practice.

> ⚠️ Note:  
> The original Boston Housing dataset has known ethical and fairness concerns (it contains a race-related feature and is no longer included in recent versions of scikit-learn).  
> This project is for **educational purposes only**, not for real-world deployment or decision making.

You can easily swap this dataset for others like:

- California Housing (`fetch_california_housing` in scikit-learn)
- Ames Housing (Kaggle)
- Other city/region house price datasets

---

## 🛠 Tech Stack

- **Language:** Python  
- **Libraries:**
  - `pandas`, `numpy`
  - `matplotlib` / `seaborn` (for visualization, if used)
  - `scikit-learn`
  - `joblib` (for saving the model)
  - `gradio` (for the interactive UI)
- **Environment:** Google Colab / Jupyter Notebook

---

## 📂 Project Structure

Example structure (you can adjust to match your repo):

```bash
.
├── house_price_prediction.ipynb   # Main notebook: EDA, training, evaluation, UI
├── house_price_model.pkl          # Saved trained model (or pipeline)
├── requirements.txt               # Python dependencies (optional but recommended)
└── README.md                      # Project documentation (this file)
