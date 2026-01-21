# Analysis-Project


# Project Report: Social Media User Engagement Analysis

## 1. Project Overview

The objective of this project is to analyze social media user trends and engagement patterns. By examining a dataset of 10,000 users, we aim to identify which platforms command the most attention, the ownership landscape of these platforms, and how daily time spent varies across different demographics and countries.

## 2. Dataset Description

The analysis is based on a dataset titled `Social Media Users.csv`, consisting of **10,000 rows** and **7 features**:

* **Platform:** Social media site (e.g., WhatsApp, Instagram, WeChat).
* **Owner:** Corporate entity owning the platform (e.g., Meta, Tencent, ByteDance).
* **Primary Usage:** Main function of the app (e.g., Messaging, Photo sharing).
* **Country:** User's geographical location.
* **Daily Time Spent (min):** Numerical value representing user engagement.
* **Verified Account:** Binary status (Yes/No).
* **Date Joined:** User registration timestamp.

## 3. Data Cleaning and Preprocessing

The data underwent several cleaning steps to ensure accuracy:

* **Standardization:** Column names were standardized (lowercase and underscore-separated).
* **Duplicate Handling:** Removed duplicate records to prevent biased results.
* **Type Conversion:** Converted `date_joined` into a proper datetime format.
* **Outlier Removal:** Used the **Interquartile Range (IQR)** method to identify and remove extreme outliers in "Daily Time Spent" to normalize the distribution.

## 4. Exploratory Data Analysis (EDA)

### User Engagement Distribution

A statistical analysis of the "Daily Time Spent" reveals:

* **Average Usage:** Users spend approximately **152 minutes** per day on social media.
* **Range:** Engagement fluctuates significantly, ranging from roughly 5 minutes to 300 minutes daily.
* **Distribution:** The histogram indicates a relatively uniform distribution with slight peaks, suggesting diverse usage patterns across the user base.

### Platform Landscape

Initial data samples show a heavy presence of **Meta-owned platforms** (WhatsApp, Instagram, Threads) alongside international competitors like **Tencent** (WeChat) and **Snap Inc.** (Snapchat).

## 5. Visualizations

The project utilizes `Seaborn` and `Matplotlib` for visual insights:

* **Histogram with KDE:** Illustrates the density and distribution of time spent.
* **Boxplot:** Highlights the median usage and confirms the removal of outliers.

## 6. Technical Stack

* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 7. Conclusions and Future Work

The project successfully maps out the baseline for social media engagement. Future updates will focus on:

* Correlation between account verification and time spent.
* Trend analysis based on user "Join Date" (cohort analysis).
* Geographical heatmaps to visualize global engagement variations.

---

### How to use this for your GitHub README:

1. Save the content above as `README.md` in your repository.
2. Add a folder named `images` and save the plots generated in your notebook (like the distribution histogram).
3. Link those images in the `Visualizations` section using: `![alt text](images/plot_name.png)`.


