# 🍽️ Zomato Data Analysis Project

## 📌 Overview
This project analyzes Zomato restaurant data to uncover insights related to customer preferences, restaurant ratings, pricing trends, and cuisine popularity.

---

## 🎯 Objectives
- Analyze restaurant ratings distribution  
- Understand the relationship between cost and ratings  
- Identify popular cuisines  
- Evaluate the impact of online ordering  
- Analyze location-based restaurant performance  

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Plotly  
- Jupyter Notebook (VS Code)  

---

## 🧹 Data Cleaning
- Removed irrelevant columns (URL, address, phone, etc.)  
- Cleaned the 'rate' column and converted it to numeric  
- Converted cost column into numeric format  
- Handled missing values using median imputation  
- Encoded categorical variables (Yes/No → 1/0)  
- Processed cuisines column using split and explode  

---

## 📊 Key Insights
- Most restaurants have ratings between 3.5 and 4.2  
- Higher pricing does not guarantee better ratings  
- North Indian cuisine is the most popular  
- Online ordering has a positive impact on ratings  
- Location significantly influences restaurant performance  

---

## 📂 Project Structure
zomato-analysis/
│
├── data/
│ ├── cleaned_zomato.csv
│
├── notebooks/
│ ├── 01_data_cleaning.ipynb
│ ├── 02_eda_visualization.ipynb
│
├── README.md

---

## 📈 Conclusion
Customer satisfaction depends more on service quality, cuisine variety, and accessibility rather than pricing alone.

---

## 📥 Dataset Source
https://www.kaggle.com/datasets/pranavuikey/zomato-eda/data

---

## 🚀 Future Improvements
- Build a recommendation system  
- Create an interactive dashboard using Streamlit  
- Apply machine learning for rating prediction  
