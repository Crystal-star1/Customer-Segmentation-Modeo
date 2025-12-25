# E-Commerce Customer Segmentation Analysis 

## Project Overview
This project analyzes a dataset of over 400,000 transactions from a UK-based online retailer. The goal was to transform transactional data into a customer-centric dataset and perform **RFM Analysis (Recency, Frequency, Monetary)** to segment customers into distinct groups.

By identifying these segments (e.g., "Champions," "At Risk," "New Customers"), businesses can optimize their marketing strategies to increase retention and revenue.

##  The Business Problem
Marketing to every customer in the same way is inefficient. 
* **The Challenge:** The business has a large customer base but doesn't know who their most valuable customers are or who is about to churn.
* **The Solution:** Build a data-driven segmentation model to group customers based on their actual purchasing behavior.

##  The Dataset
* **Source:** [UCI Machine Learning Repository - Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
* **Records:** 525,461 transactions
* **Period:** 2009 - 2010
* **Key Features:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`.

## 🛠️ Tech Stack
* **Python** (Core Language)
* **Pandas** (Data Cleaning & Manipulation)
* **Matplotlib & Seaborn** (Data Visualization)
* **NumPy** (Numerical Operations)

##  Methodology
1.  **Data Cleaning:**
    * Removed records with missing `Customer ID`.
    * Filtered out cancelled transactions (Invoices starting with "C").
    * Removed invalid entries (negative quantities or prices).
2.  **Feature Engineering:**
    * Created a `TotalPrice` column (`Quantity` * `Price`).
3.  **RFM Calculation:**
    * **Recency:** Days since last purchase.
    * **Frequency:** Number of unique transactions.
    * **Monetary:** Total spend.
4.  **Customer Scoring:**
    * Applied Quintile Scoring (1-5 scale) to each metric.
    * Combined scores to create customer segments (e.g., "555" for top-tier customers).

##  Key Insights
* **Customer Distribution:** Visualized the spread of customers across different segments.
* **Champions (Score 15):** Identified the most valuable customers who buy often and recently.
* **At Risk:** Identified high-spending customers who haven't visited in months, signaling a need for re-engagement campaigns.

##  Visualizations
*(Note: Please check the `notebooks` folder or the images below for the generated charts)*

1.  **Segment Distribution:** Bar chart showing the count of customers per segment.
2.  **Recency vs. Monetary:** Scatter plot highlighting the relationship between customer loyalty and spending power.

##  How to Run
1.  Clone this repository.
2.  Install requirements: `pip install pandas matplotlib seaborn openpyxl`
3.  Run the Jupyter Notebook: `Customer_Segmentation.ipynb`
    * *Note: The notebook includes a script to automatically download the dataset from the UCI repository.*

---
*Author: Mary Oluropo*
