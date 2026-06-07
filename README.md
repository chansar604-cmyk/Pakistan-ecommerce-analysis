# Pakistan E-Commerce Data Analysis 🇵🇰🛒

An Exploratory Data Analysis (EDA) and data cleaning project focused on Pakistan's e-commerce market. This repository showcases foundational data science skills, specifically utilizing **Python** and **Pandas** to clean, manipulate, and extract meaningful insights from a large-scale retail dataset.

---

## 📌 Project Overview
The e-commerce landscape in Pakistan is growing rapidly. This project dives into a comprehensive dataset of e-commerce transactions to understand consumer behavior, order statuses, payment methods, and sales trends. 

The primary goal of this repository is to practice and demonstrate **core data manipulation skills** including handling missing values, data type conversion, and basic descriptive statistics.

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Libraries:** Pandas, NumPy
* **Environment:** Jupyter Notebook

## 📊 Dataset Focus
The analysis tackles several real-world data challenges present in the dataset, including:
* **Data Cleaning:** Identifying and handling null values, removing duplicate entries, and correcting inconsistent formatting.
* **Data Transformation:** Converting object types to datetime objects, mapping categorical variables, and structuring data for analysis.
* **Exploratory Analysis:** Examining transaction volumes, tracking successful vs. canceled orders, and identifying top-performing product categories.

## 📊 Key Insights Documented

### 🧹 Data Cleaning & Preprocessing Benchmarks
* **Null Row Removal:** Erased nearly half a million completely empty structural rows (`NaN` blocks) at the bottom of the dataset, successfully reducing the raw file size down to 584,524 authentic transaction records.
* **Mixed Schema Resolution:** Identified and corrected `DtypeWarning` alerts by explicitly casting columns like `item_id`, `qty_ordered`, and `grand_total` to numeric types, and standardizing the transaction timestamps into uniform Python `datetime` objects.
* **Category Correction:** Resolved spelling inconsistencies and placeholder formats (such as string `\N` tags) within the product category and sales commission code columns to achieve structured data schema alignment.

### 📈 Exploratory Business Insights
* **Dominant Payment Architecture:** Cash on Delivery (COD) emerges as the absolute majority choice for payment frequency across Pakistani online shoppers, significantly outpacing digital counterparts like EasyPaisa, JazzCash, and Credit Cards.
* **High-Volume Drivers:** *Mobiles & Tablets* along with *Women's Fashion* dominate total sales volume and overall revenue metrics, identifying them as the foundational anchor categories for the local digital economy.
* **Order Status Vulnerability:** Uncovered a high rate of non-completion within the order lifestyle, showcasing a steep percentage of transactions ending in `canceled` or `order_refunded` states rather than `complete`.
* **Seasonality Spikes:** Temporal analysis reveals consistent transaction spikes corresponding directly with major localized commercial activities, notably around Eid holiday shopping windows and end-of-year digital discount events.
