# Frameworks Assignment: CORD-19 Data Explorer

## 📌 Overview
This project analyzes the CORD-19 COVID-19 research dataset and builds a simple **Streamlit application** to visualize key insights.  
It demonstrates the basic data science workflow: loading data, cleaning, exploring, visualizing, and deploying in a web app.

## 🛠 Tools Used
- Python 3.7+
- pandas (data manipulation)
- matplotlib & seaborn (visualization)
- wordcloud (text visualization)
- Streamlit (web application)

## 📂 Project Structure
Frameworks_Assignment/
│── README.md # Project documentation
│── requirements.txt # Required packages
│── cord19_analysis.ipynb # Jupyter notebook for analysis
│── app.py # Streamlit web app
│── sample_metadata.csv # Small dataset subset for quick testing

## 🚀 How to Run

### 1. Clone the repo
```bash
git clone https://github.com/StephenHenya/Frameworks_Assignment.git
cd Frameworks_Assignment
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```
### 3. Run the Jupyter Notebook

Open cord19_analysis.ipynb to see step-by-step analysis.

### 4. Launch the Streamlit App
```bash
streamlit run app.py
```

## 📊 Features

Data cleaning & preparation (dates, missing values, abstract word counts)

Publications trend analysis

Top publishing journals

Word cloud of paper titles

Interactive Streamlit interface

## ✨ Reflection

Challenges: Handling missing values and large file sizes.

Learnings: Practical experience with real-world datasets, visualizations, and web deployment.