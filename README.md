# A Detailed Analysis of Product Quality vs. Return Rates
The primary objective of this data analysis project was to investigate the relationship between product quality and high return rates at TechTrend Pro, particularly within the target categories of Smartphones and Laptops. The goal was to move beyond anecdotal evidence and provide data-driven, actionable recommendations to reduce operational costs and enhance customer satisfaction.

## Busines Problem 

TechTrend Pro faces several significant business challenges, including:

* Elevated Return Rates: The company is experiencing higher-than-desired return rates, particularly in the smartphone and laptop product categories. These frequent returns not only impact profitability but also erode customer satisfaction, potentially damaging brand loyalty.<br>
* Cost Implications: Handling returns incurs substantial operational costs associated with processing returns, restocking, and providing customer support. These costs are becoming increasingly burdensome.<br>
* Lack of Data-Driven Insights: TechTrend Pro lacks a systematic approach to understanding the relationship between product quality and return rates. This hampers the company's ability to make informed decisions regarding product development and sourcing.<br>
* Resource Allocation: Inefficiently managing returns consumes valuable resources that could otherwise be directed towards strategic growth and expansion initiatives.<br>
  
##  Methodology & Key Findings 
   The analysis followed a rigorous two-step process, utilizing <strong>MySQL</strong> for data cleaning and preparation, and <strong>Python (Pandas, Seaborn, SciPy)</strong>  for deep-dive statistical analysis.
   ### A. Statistical Validation
A Chi-Square Test of Independence was performed to determine if quality issues were uniformly distributed across product categories.<br>

<strong>Result</strong>: The test yielded a p-value of $0.038$, which is below the standard $0.05$ threshold.
Insight: This confirms a statistically significant relationship between product category and the prevalence of quality-related customer feedback. Quality issues are not random; they are concentrated in specific product lines.

  ### B. Return Driver Analysis

Exploratory Data Analysis (EDA) revealed two critical drivers of returns:

<strong>Concentrated Quality Issues:</strong> A significant proportion of returns are linked to quality-related feedback, with Accessories, Smartphones, and Laptops showing the highest incidence of these concerns.<br>
<strong>Recommendation:</strong> Implement stricter, category-specific quality checks, focusing immediately on Smartphones, Laptops, and Accessories. Use the frequency of quality feedback to trigger supplier performance audits.

<strong>Operational Flaw:</strong> The single most frequent return reason was "Wrong Item Received." This issue is distinct from product quality and points to a major flaw in the company's fulfillment, logistics, or order processing operations.<br>
<strong>Recommendation:</strong> Launch an urgent, dedicated internal initiative to investigate and correct the fulfillment process that leads to the high rate of "Wrong Item Received."

## Data Structure and Data FLow 

 ### Initial Set Up
 1. Load the Data: Import the provided datasets (`product_data.csv`, `sales_data.csv`, and `feedback_data.csv`) into myMYSQL for preliminary examination.
 2. Assess Data Quality: Perform an initial assessment of the datasets to identify missing values, data inconsistencies, or anomalies.
 3. Perform Data Preprocessing and  Cleaning

```Sql
-- Preliminaries- creation of Schema/Database
CREATE SCHEMA techtrendpro;
SHOW DATABASES;
USE techtrendpro;

-- UNDERSTANDING DATASETS
-- Load the data into the tables using the table import data wizard.
SHOW TABLES;

-- Table inspection
SELECT COUNT(*) AS Feedback_Rows FROM feedback_data;
SELECT COUNT(*) AS Product_Rows FROM product_data;
SELECT COUNT(*) AS Sales_Rows FROM sales_data;
SELECT * FROM feedback_data LIMIT 5;
SELECT * FROM product_data LIMIT 5;
SELECT * FROM sales_data LIMIT 5;

-- Understanding the structure of the datasets, show datatypes
SHOW COLUMNS FROM feedback_data;
DESCRIBE product_data;
DESC sales_data;

-- Checking for missing values
-- Feedback_table
SELECT * FROM feedback_data
WHERE Feedback_ID IS NULL 
   OR Product_ID IS NULL 
   OR Return_Date IS NULL 
   OR Return_Reason IS NULL 
   OR Customer_Feedback IS NULL;
SELECT 
  COUNT(*) AS total_rows,
  SUM(Feedback_ID IS NULL) AS null_Feedback_ID,
  SUM(Product_ID IS NULL) AS null_Product_ID,
  SUM(Return_Date IS NULL) AS null_Return_Date,
  SUM(Return_Reason IS NULL) AS null_Return_Reason,
  SUM(Customer_Feedback IS NULL) AS null_Customer_Feedback
FROM feedback_data;

-- product_data
SELECT * FROM product_data
WHERE Product_ID IS NULL 
   OR Product_Category IS NULL 
   OR Product_Attributes IS NULL;
SELECT 
  COUNT(*) AS total_rows,
  SUM(Product_ID IS NULL) AS null_Product_ID,
  SUM(Product_Category IS NULL) AS null_Product_Category,
  SUM(Product_Attributes IS NULL) AS null_Product_Attributes
FROM product_data;

-- sales_data
SELECT * FROM sales_data
WHERE Sale_ID IS NULL 
   OR Product_ID IS NULL 
   OR Sales_Date IS NULL 
   OR Sales_Volume IS NULL 
   OR Revenue_Generated IS NULL;
SELECT 
  COUNT(*) AS total_rows,
  SUM(Sale_ID IS NULL) AS null_Sale_ID,
  SUM(Product_ID IS NULL) AS null_Product_ID,
  SUM(Sales_Date IS NULL) AS null_Sales_Date,
  SUM(Sales_Volume IS NULL) AS null_Sales_Volume,
  SUM(Revenue_Generated IS NULL) AS null_Revenue_Generated
FROM sales_data;

-- DATA CLEANING AND PREPROCESSING
# 1. Convert 'Sales Date' and 'Return Date' to datetime format
-- sales_data's sales_date column
SET SQL_SAFE_UPDATES = 0; -- turning off safe updates
ALTER TABLE sales_data MODIFY COLUMN Sales_Date DATE;
-- feedback_data's Return_date column
ALTER TABLE feedback_data MODIFY COLUMN Return_Date DATE;

# 2. Check for and remove duplicates (if any)
-- Feedback
SELECT Feedback_ID, COUNT(*) AS count_duplicates
FROM feedback_data
GROUP BY Feedback_ID
HAVING COUNT(*) > 1;
-- Product
SELECT Product_ID, COUNT(*) AS count_duplicates
FROM product_data
GROUP BY Product_ID
HAVING COUNT(*) > 1;
-- Sales
SELECT Sale_ID, COUNT(*) AS count_duplicates
FROM sales_data
GROUP BY Sale_ID
HAVING COUNT(*) > 1;
# Display the first few rows of each dataset after transformation
SELECT * FROM feedback_data LIMIT 5;
SELECT * FROM product_data LIMIT 5;
SELECT * FROM sales_data LIMIT 5;

```
### Connecting MYSQL with Jupyter Notebook
1. Importation of neccessary Libraries
2. Connecting MySql With Jupyter Notebook
```python
#Importation of neccessary Libraries
import mysql.connector
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

#Connecting MYSQL with Jupyter Notebook
connection = mysql.connector.connect(host ='localhost',
                                    user= 'xyz',
                                    password = 'abc123',
                                    db = 'techtrendpro')
```

### Data Analysis (Using Python Libraries)
#### 1. Descriptive Analysis: 
   - Use pandas for data manipulation.
   - Generate descriptive statistics to understand the data distribution.
```python
# Descriptive Analysis
# Generating descriptive statistics for each dataset
product_data_desc = Product.describe(include='all')
sales_data_desc = Sales.describe(include='all')
feedback_data_desc = Feedback.describe(include='all')

```
#### Descriptive Analysis Results
##### Product Data
<strong>Count</strong>: 200 entries.
<strong>Categories:</strong> 3 unique product categories.
<strong>Attributes:</strong> 17 unique product attributes.
##### Sales Data
<strong>Count</strong>: 2000 entries.
<strong>Date Range<s/strong>: Sales data covers a range of dates.
<strong>Sales Volume</strong>: Varies widely, with an average of around 52 units per sale.
<strong>Revenue</strong>: Average revenue generated per sale is approximately $519.68.
##### Feedback Data
<strong>Count</strong>: 1500 entries.
<strong>Return Reasons</strong>: Various return reasons provided

#### 2. Exploratory Data Analysis (EDA): 
   - Use matplotlib and seaborn for visualizations.
   - Investigate trends, patterns, and relationships in the data.
   - Specifically focus on return rates in relation to product categories, product quality, and other relevant variables.

```python
# For the EDA, first, we need to merge the datasets appropriately
# Merging sales data with product data
sales_product_data = pd.merge(Sales, Product, on="Product_ID")

# Merging the above with feedback data
full_data = pd.merge(Feedback, sales_product_data, on="Product_ID")

# Converting 'Sales Date' and 'Return Date' to datetime for analysis
full_data['Sales_Date'] = pd.to_datetime(full_data['Sales_Date'])
full_data['Return_Date'] = pd.to_datetime(full_data['Return_Date'])

# Check the merged data
full_data.head()



# Exploratory Data Analysis (EDA)
# Univariate Analysis- to observe some trends in the dataset
# Set up subplots
fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(15, 10))

# Univariate analysis for Sales_Volume
sns.histplot(full_data['Sales_Volume'], kde=True, ax=axes[0, 0])
axes[0, 0].set_title('Distribution of Sales Volume')
axes[0, 0].set_xlabel('Sales Volume')
axes[0, 0].set_ylabel('Frequency')

# Univariate analysis for Revenue_Generated
sns.histplot(full_data['Revenue_Generated'], kde=True, ax=axes[0, 1])
axes[0, 1].set_title('Distribution of Revenue Generated')
axes[0, 1].set_xlabel('Revenue Generated')
axes[0, 1].set_ylabel('Frequency')

# Univariate analysis for Return_Reason
return_reason_counts = full_data['Return_Reason'].value_counts()
return_reason_counts.plot(kind='bar', ax=axes[1, 0])
axes[1, 0].set_title('Distribution of Return Reasons')
axes[1, 0].set_xlabel('Return Reason')
axes[1, 0].set_ylabel('Count')
axes[1, 0].tick_params(axis='x', rotation=45)  # Rotate x-axis labels

# Univariate analysis for Product_Category
product_category_counts = full_data['Product_Category'].value_counts()
product_category_counts.plot(kind='bar', ax=axes[1, 1])
axes[1, 1].set_title('Distribution of Product Categories')
axes[1, 1].set_xlabel('Product Category')
axes[1, 1].set_ylabel('Count')
axes[1, 1].tick_params(axis='x', rotation=360)  # Rotate x-axis labels

# Add a main title to the entire subplot
fig.suptitle('Univariate Analysis of Selected Columns', fontsize=16)

plt.tight_layout(rect=[0, 0, 1, 0.96])  # Adjust the subplot layout to fit the main title
plt.show()


```
<img width="1095" height="727" alt="Screenshot 2025-11-05 145610" src="https://github.com/user-attachments/assets/7b445032-3e59-4608-88fc-7312e3125cb0" />

#### Observation
For the Return Reason, wrong item received is the highest and the least is poor quality
While for Product Categories, majority are accessories the least are the Laptops, this helps us to understand the distribution of returns across different product categories
For Sales Volume and Revenue Generated proper distribution, with some skewness.

```python
#Bivariant analysis
# Next, we'll explore the relationship between return reasons and product categories
plt.figure(figsize=(12, 6))
sns.countplot(y='Return_Reason', hue='Product_Category', data=full_data)
plt.title('Return Reasons by Product Category')
plt.xlabel('Count of Returns')
plt.ylabel('Return Reason')
plt.show()

# Preparing for deep dive into Product Quality and Return Rates
# For this, we'll focus on the 'Customer Feedback' and 'Return Reason' columns
```
<img width="1095" height="523" alt="Screenshot 2025-11-05 150028" src="https://github.com/user-attachments/assets/e9b2fae8-35a4-497b-8729-8c620f651b19" />
#### Return Reasons by Product Category:
This chart provides insight into the common reasons for returns across different product categories.

#### 3. Deep Dive into Product Quality and Return Rates:
   - Analyze the relationship between product quality (as indicated in feedback data) and return rates.
   - Use statistical methods to ascertain if there’s a significant correlation

```python
# Deep Dive into Product Quality and Return Rates

# Extracting insights from 'Customer Feedback' related to product quality
# We assume feedback mentioning terms like 'defective', 'poor quality', 'not as described' indicate quality issues
quality_related_terms = ['defective', 'poor quality', 'not as described', 'disappointing', 'poor']

# Adding a new column 'Quality Issue' to indicate if the feedback suggests a quality issue
full_data['Quality_Issue'] = full_data['Customer_Feedback'].apply(
    lambda x: any(term in x.lower() for term in quality_related_terms)
)

# Analyzing the frequency of returns due to quality issues
quality_issue_returns = full_data['Quality_Issue'].value_counts()

# Visualizing the relationship between product category and quality issues
plt.figure(figsize=(12, 6))
sns.countplot(x='Product_Category', hue='Quality_Issue', data=full_data)
plt.title('Quality Issues by Product Category')
plt.ylabel('Count')
plt.xlabel('Product Category')
plt.show()
```
<img width="1010" height="537" alt="Screenshot 2025-11-05 150234" src="https://github.com/user-attachments/assets/d7ae5e67-4020-4d2e-84c2-4d3d0bd095b3" />

```python
# To statistically ascertain the relationship between quality issues and return rates,
# we can perform a chi-square test of independence
from scipy.stats import chi2_contingency

# Preparing a contingency table for the chi-square test
contingency_table = pd.crosstab(full_data['Product_Category'], full_data['Quality_Issue'])

# Performing the chi-square test
chi2, p, dof, expected = chi2_contingency(contingency_table)

# Results of the chi-square test
chi2_test_result = {
    "Chi-Square Statistic": chi2,
    "p-value": p,
    "Degrees of Freedom": dof,
    "Expected Frequencies": expected
}

# Visualizing result
# Convert the expected frequencies to a DataFrame for easy plotting
expected_df = pd.DataFrame(expected,
                           index=contingency_table.index,
                           columns=contingency_table.columns)

# Plotting
fig, ax = plt.subplots(1, 2, figsize=(12, 6))

# Heatmap for Observed Frequencies
sns.heatmap(contingency_table, annot=True, cmap='viridis', ax=ax[0])
ax[0].set_title('Observed Frequencies')

# Heatmap for Expected Frequencies
sns.heatmap(expected_df, annot=True, cmap='viridis', ax=ax[1])
ax[1].set_title('Expected Frequencies')

plt.tight_layout()
plt.show()

```
<img width="1093" height="555" alt="Screenshot 2025-11-05 150401" src="https://github.com/user-attachments/assets/29aa1162-b7f7-4d5a-a1c7-40e58dd2ad21" />

### Quality Issue Analysis
#### Frequency of Returns Due to Quality Issues:
There are 2,717 instances where the customer feedback suggests a quality issue.<br>
12,404 instances do not indicate a quality issue in customer feedback.<br>
Visualization: Quality Issues by Product Category<br>
The chart shows the count of quality-related issues across different product categories.<br>

## Recommendations and Insights
### Insights
### 1. Quality-Related Returns Vary Across Categories:<br>
A significant proportion of returns are linked to quality issues, especially in certain product categories.<br>
The chi-square test indicated a statistically significant relationship between product categories and quality issues.<br>

### 2. Specific Categories with Higher Quality Issues:
Among the product categories, some show a higher prevalence of quality-related feedback. These categories warrant closer inspection and targeted improvements.<br>

### 3. Customer Feedback as a Quality Indicator:
Customer feedback frequently mentions quality issues like 'defective products' or 'poor quality', highlighting the importance of addressing these concerns.

## Recommendations
### 1. Enhanced Quality Control for Targeted Categories:
TechTrend Pro should implement stricter quality control measures, especially for the product categories with a higher incidence of quality-related returns. This could involve more rigorous testing and inspection processes.

### 2. Review and Strengthen Supplier Relationships:
Analyze and review supplier performance. For suppliers consistently linked to quality issues, consider renegotiation of terms, additional quality checks, or seeking alternative suppliers.

### 3. Leverage Customer Feedback for Product Improvements:
Utilize the insights from customer feedback to inform product development. Identify common complaints and address these in future product designs or updates.

### 4. Enhance Customer Education and Support:
Some returns may be due to misunderstandings about product use. Providing better educational materials and proactive customer support could reduce such returns.

### 5. Regular Data Analysis for Continuous Improvement:
Continue to analyze sales, feedback, and return data regularly to identify emerging trends or new issues, allowing for timely corrective actions.
Invest in Predictive Analytics:
Implement predictive analytics to identify potential quality issues before products are shipped. This could help in proactively addressing problems and reducing future returns.

## Conclusion
By focusing on these areas, TechTrend Pro can potentially reduce return rates, leading to increased customer satisfaction and reduced operational costs associated with handling returns. The key is a combination of proactive quality management, continuous data monitoring, and leveraging customer feedback for ongoing improvements.

