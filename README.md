# 🚆 Railway Ticket Booking Data Analysis

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a Railway Ticket Booking dataset using **Python**. The objective is to understand booking patterns, ticket pricing, travel schedules, passenger preferences, and train delays through data cleaning, statistical analysis, and visualizations.

---

## 📂 Dataset Description
## Raw Dataset- https://mavenanalytics.io/data-playground/uk-train-rides
## Cleaned Dataset - https://drive.google.com/file/d/1abo9FgjM1UZAH-mK0DhIvL5M8oyvPge2/view?usp=sharing

The dataset contains information about railway ticket bookings, including:

- Transaction ID
- Date of Purchase
- Time of Purchase
- Purchase Type
- Payment Method
- Railcard
- Ticket Class
- Ticket Type
- Price
- Departure Station
- Arrival Destination
- Date of Journey
- Departure Time
- Arrival Time
- Actual Arrival Time
- Journey Status
- Reason for Delay
- Refund Request

---

## 🎯 Objectives

- Perform data cleaning and preprocessing.
- Analyze booking trends over time.
- Study ticket price distribution.
- Compare ticket prices across ticket classes.
- Analyze departure and arrival time patterns.
- Examine train delays.
- Identify relationships between ticket price and delay.
- Generate meaningful business insights through visualization.

---

## 🛠️ Tools & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

---

## 📊 Exploratory Data Analysis

The project includes:

### Data Cleaning
- Handling missing values
- Removing duplicates
- Converting date and time columns
- Correcting data types
### Univariate Analysis
- Distribution of ticket prices
- Ticket class distribution
- Purchase dates
- Journey dates
- Purchase time
- Departure time
- Arrival time
- Actual arrival time

### Bivariate Analysis
- Ticket Price vs Ticket Class
- Delay vs Ticket Price

### Multivariate Analysis
- Pairplot
- Correlation Heatmap

---
## 📈 Key Findings

- Standard Class accounts for the majority of ticket bookings.
- Most passengers prefer economical travel options.
- Ticket prices are positively skewed with a few expensive outliers.
- Booking activity is highest during morning and evening hours.
- Journey dates are evenly distributed throughout the observation period.
- Most trains depart and arrive during peak travel hours.
- Actual arrival times closely match scheduled arrival times, indicating generally good punctuality.
- First Class tickets have higher median prices and greater price variation than Standard Class.
- Most train delays are below 20 minutes.
- Ticket price has only a very weak positive correlation (0.16) with delay duration.
- Scatter plots and pairplots indicate no significant relationship between ticket price and delays.

---

## 📊 Visualizations

The project includes:

- Histograms
- Count Plots
- Box Plots
- Scatter Plots
- Pair Plot
- Correlation Heatmap

---
## 📁 Project Structure

```
Railway-Ticket-Booking-EDA/
│
├── Railway_Ticket_EDA.ipynb
├── railway_raw_data.csv
├── README.md
└── images/
```

