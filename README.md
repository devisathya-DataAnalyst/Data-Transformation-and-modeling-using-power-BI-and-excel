# Data-Transformation-and-modeling-using-power-BI-and-excel
# E-Commerce Sales Data Analysis using Power BI

## 📌 Project Overview

This project focuses on data preparation, transformation, cleansing, aggregation, and data modeling using **Microsoft Power BI** and **Power Query Editor**.

The objective is to transform raw E-commerce sales datasets into a structured and consistent data model that supports meaningful business analysis and reporting.

The project uses three datasets containing order information, product details, and sales targets are combined in a single data set and transformed in excel and loaded in POWER BI to demonstrate essential data analytics techniques.

## 🎯 Project Objectives

- Import multiple CSV datasets into Power BI.
- Perform data cleaning and transformation using Power Query Editor.
- Handle missing values and duplicate records.
- Create calculated and conditional columns.
- Merge related datasets using appropriate join operations.
- Group and aggregate data for business analysis.
- Apply sorting and filtering operations.
- Establish relationships between tables using data modeling.
- Prepare a structured dataset for future dashboard development.

## 📂 Dataset Description

This project uses three datasets:

### 1. List of Orders

Contains customer and order-level information.

| Column Name | Description |
|---|---|
| Order ID | Unique order identifier |
| Order Date | Date when the order was placed |
| Customer Name | Name of the customer |
| City | Customer's city |
| State | Customer's state |
| Category | Product category |
| Amount | Total order amount |
| Profit | Profit earned from the order |

### 2. Order Details

Contains product-level and transaction information.

| Column Name | Description |
|---|---|
| Order ID | Order identifier |
| Category | Product category |
| Sub-Category | Product sub-category |
| Quantity | Number of products ordered |
| Amount | Transaction amount |
| Profit | Profit generated |

### 3. Sales Target

Contains monthly sales targets by product category.

| Column Name | Description |
|---|---|
| Category | Product category |
| Month of Order Date | Month associated with the target |
| Target | Monthly sales target |

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Data modeling and analysis
- **Power Query Editor** – Data cleaning and transformation
- **CSV Files** – Source datasets
- **Power BI Data Model** – Relationship management and data organization

## 🔄 Project Implementation

### 1. Data Import

- Imported `List of Orders.csv` into Power BI.
- Opened Power Query Editor using the Transform Data option.
- Imported Ecommerce_sales_cleaned_transformed.csv.
- Verified the structure and column names of all datasets.

### 2. Row Limiting & Data Types

- Restricted the List of Orders table to the first 500 rows.
- Changed the Order Date column to Date data type.
- Converted Amount and Target columns to Fixed Decimal Number.

### 3. Text Formatting

- Applied Proper Case formatting to the Customer Name column.
- Standardized customer names to maintain consistency.

### 4. Column Creation

Created the following calculated columns using Power Query:

**Location**

Merged City and State columns into a single column.

Format:

`City, State`

**Profit Margin**

Calculated profit margin as a percentage of the order amount.

Formula:

`Profit Margin = (Profit / Amount) * 100`

### 5. Conditional Column

Created a conditional column named `Profit Status` based on profitability.

| Condition | Profit Status |
|---|---|
| Profit < 0 | Loss |
| Profit = 0 | Break-Even |
| Profit > 0 | Profit |

### 6. Merging Data (Joins)

- Merged List of Orders and Order Details using Order ID.
- Used the appropriate join operation to combine related records.
- Named the merged output table **Orders Data**.

### 7. Handling Missing & Duplicate Data

Performed data quality checks across all three datasets.

**Missing Values:**
- Identified null and blank values across columns.
- Evaluated missing values based on business relevance.
- Replaced missing values where appropriate.
- Removed records only when essential information was unavailable.
- Retained valid null values where replacement could introduce misleading information.

**Duplicate Records:**
- Identified duplicate rows across datasets.
- Evaluated duplicates based on business logic.
- Removed unnecessary duplicate records while preserving valid order-detail transactions.

### 8. Sorting & Filtering

- Sorted the Orders Data table by Order Date in descending order.
- Applied state-level filters to analyze orders from Tamil Nadu.
- Used filters to focus on specific business segments.

### 9. Grouping & Aggregation

**Order Details – Grouped Analysis**

Created a duplicate of the Order Details table and performed the following aggregations:

| Grouping | Aggregation |
|---|---|
| Order ID | Count of Order ID |
| Category | Average Profit |
| Sub-Category | Total Amount |

**Sales Target – Monthly Analysis**

- Created a duplicate of the Sales Target table.
- Grouped records by Month of Order Date.
- Calculated the total Target for each month.

### 10. Data Modeling

Established relationships between the datasets using Power BI's Manage Relationships feature.

**Relationships:**

1. List of Orders ↔ Order Details
   - Common Column: Order ID

2. Order Details ↔ Sales Target
   - Common Column: Category

Verified that the relationships were active and correctly configured.

## 📊 Key Concepts Demonstrated

- Data Import and Transformation
- Data Cleaning and Standardization
- Data Type Conversion
- Text Formatting
- Custom Column Creation
- Conditional Columns
- Merge Queries and Join Operations
- Missing Value Handling
- Duplicate Detection
- Sorting and Filtering
- Grouping and Aggregation
- Relationship Modeling
- Power Query Editor

## 📁 Repository Structure

```text
E-Commerce-Sales-Analysis/
│
├── Dataset/
│   ├── List of Orders.csv
│   ├── Order Details.csv
│   └── Sales Target.csv
│
├── PowerBI/
│   └── E-Commerce-Sales-Analysis.pbix

Through this project, I gained practical experience in:

- Working with multiple related datasets in Power BI.
- Preparing raw data for analysis using Power Query.
- Improving data quality through cleansing techniques.
- Creating calculated columns and conditional logic.
- Combining datasets through merge operations.
- Performing business-oriented aggregations.
- Building relationships between tables.
- Understanding the importance of data consistency and structured data modeling.

## 🚀 Conclusion

This project demonstrates the end-to-end data preparation and modeling process using Microsoft Power BI.

By importing, transforming, cleaning, merging, grouping, and modeling multiple E-commerce datasets, the project establishes a reliable foundation for business intelligence and further sales performance analysis.

<img width="1483" height="794" alt="image" src="https://github.com/user-attachments/assets/2ec92a1a-4a4c-4b0c-9dfb-12a09ec88bbf" />

Data modeling and transformation
