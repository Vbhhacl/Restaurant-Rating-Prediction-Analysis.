# Restaurant Rating Prediction & Consumer Preference Analysis 

## 📊 Project Overview
This project leverages **Machine Learning (Regression)** and **Exploratory Data Analysis (EDA)** to identify the key drivers of restaurant popularity and customer satisfaction. By analyzing a dataset of thousands of restaurants, the project determines how factors like **location, price range, and service availability** (online delivery/table booking) influence aggregate customer ratings.

The core objective was to build a predictive model that estimates a restaurant's rating based on its objective features, aiding in strategic decision-making for business owners and investors.

## 📂 Repository Structure
This project is structured into three logical modules for reproducibility and clarity:

| File Name | Description |
| :--- | :--- |
| **`01_Data_Cleaning_and_EDA.ipynb`** | **Data Preprocessing:** Handling missing values, standardizing data types, and performing initial statistical analysis to understand distributions. |
| **`02_Feature_Engineering.ipynb`** | **Transformation:** Encoding categorical variables (One-Hot/Label Encoding), extracting new features from text data, and preparing the dataset for modeling. |
| **`03_Predictive_Modeling_Regression.ipynb`** | **Machine Learning:** Training and evaluating Regression models (Linear Regression, Decision Trees) to predict the `Aggregate Rating`. |
| **`restaurant_data.csv`** | **Dataset:** The raw dataset containing geospatial, financial, and review data for restaurants. |

## 🔍 Key Insights & Findings
- **Service Impact:** A strong correlation exists between **Table Booking** availability and higher aggregate ratings.
- **Price Sensitivity:** Higher price ranges generally correlate with better ratings, but **Online Delivery** is most prevalent in mid-range segments, dropping off in premium tiers.
- **Geospatial Trends:** Specific localities demonstrate significantly higher average ratings, suggesting clustering of high-quality dining establishments.
- **Model Performance:** The regression model successfully captures the relationship between objective features (Cost, Votes, Price Range) and the target variable (Rating).

## 🛠️ Tech Stack
- **Python** (Core Logic)
- **Pandas & NumPy** (Data Manipulation)
- **Matplotlib & Seaborn** (Data Visualization)
- **Scikit-Learn** (Machine Learning & Metrics)

## 🚀 How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn

Run the notebooks in numerical order (01 → 02 → 03) to reproduce the analysis pipeline.

## Author: Vaibhavi Halloli
  
