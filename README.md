# 📊 Mini E-commerce Sales Data Analysis

## 🧑‍💼 Project Overview
This project demonstrates an end-to-end data analysis workflow using Python (Pandas) and MySQL. The objective was to clean and transform raw e-commerce sales data and generate meaningful business insights.

---

## 🎯 Objectives
- Clean and preprocess raw data
- Handle missing and inconsistent values
- Standardize date formats
- Perform data transformation
- Load cleaned data into MySQL
- Analyze data using SQL queries

---

## 📂 Dataset Description
The dataset contains the following columns:

- order_id
- customer_name
- product
- category
- price
- quantity
- order_date
- city
- payment_method

---

## 🧹 Data Cleaning Steps

### 1. Handling Missing Values
- Filled missing categorical values with `"Unknown"`
- Handled missing numerical values using appropriate strategies

### 2. Data Type Conversion
- Converted `price` and `quantity` columns into numeric format
- Handled invalid entries using `errors='coerce'`

### 3. Date Standardization
- Converted mixed date formats into a standard datetime format
- Handled invalid dates using appropriate techniques

### 4. Removing Duplicates
- Removed duplicate records to maintain data accuracy

---

## 🔄 Data Transformation

- Created `total_amount = price * quantity`
- Extracted `order_month` from order_date

---

## 💾 Data Export

- Exported cleaned dataset using:
```python
df.to_csv("ecommerce.csv", index=False)

Then exported this cleaned data to mysql using sql alchemy
