🚗 Cars Dataset – Exploratory Data Analysis

Technologies: Python, Pandas, NumPy, Matplotlib, Seaborn

📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a Cars dataset to understand key factors affecting pricing, mileage, engine performance, fuel type trends, and overall market patterns.

The goal is to extract actionable insights and visualize trends that help in understanding automobile characteristics and their influence on price.


---

📂 Dataset Description

The dataset typically includes columns such as:

Feature	Description

Name	Car model name
Year	Manufacturing year
Selling_Price	Current market price
Present_Price	Original showroom price
Kms_Driven	Mileage driven
Fuel_Type	Petrol / Diesel / CNG
Transmission	Manual / Automatic
Owner	Ownership count
Engine	Engine capacity
Mileage	Mileage (km/l)
Max_Power	Max engine power



---

🎯 Objectives

✔ Perform data cleaning (handling missing values, transformation, type conversions)
✔ Analyze trends in price, mileage, engine power, and manufacturing year
✔ Identify relationships between numerical features
✔ Compare fuel types and transmission types
✔ Build visualizations for deeper insights


---

🔧 Tools & Libraries

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns


---

🧹 Data Preprocessing Steps

Removed null or inconsistent values

Converted string numerical columns (e.g., Engine, Max_Power, Mileage) into numeric format

Extracted relevant numeric values

Handled outliers using IQR

Standardized column formats



---

📊 Exploratory Data Analysis (EDA)

1️⃣ Univariate Analysis

Distribution of car prices

Most common fuel types

Count of manual vs automatic cars

Engine capacity and mileage distribution


2️⃣ Bivariate Analysis

Price vs Mileage

Price vs Engine

Price vs Max Power

Fuel type impact on Selling Price

Transmission type comparison


3️⃣ Correlation Analysis

Heatmap created using Seaborn to understand relationships between features.


---

📈 Visualizations Used

✔ Bar Charts – Fuel type, transmission distribution
✔ Scatter Plots – Engine vs Price, Mileage vs Price
✔ Line Plots – Price trend by year
✔ Heatmap – Correlation between numeric features
✔ Boxplots – Price variation across fuel types


---

🔍 Key Insights

📌 Cars with higher engine capacity and max power tend to have higher prices.
📌 Diesel cars often show higher resale value compared to petrol.
📌 Cars driven less (low mileage) retain more value.
📌 Newer cars have significantly higher price trends.
📌 Automatic cars are generally priced higher than manual ones.
