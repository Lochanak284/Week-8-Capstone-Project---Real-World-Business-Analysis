## 1. Introduction
This technical report documents the complete analytical workflow of the Week 8
Capstone Project. The objective is to demonstrate an end-to-end data analysis
process while providing statistically validated business insights.


## 2. Data Description

### 2.1 Sales Dataset
Contains transactional sales data including quantity sold, pricing, region, and
total sales value.

### 2.2 Customer Churn Dataset
Includes customer tenure, billing details, contract information, and churn
status.

### 2.3 House Prices Dataset
Provides property-level details such as area, number of rooms, age, location,
and market price.



## 3. Data Preparation
Data cleaning steps included:
- Date parsing and type conversions
- Handling missing values
- Removing invalid records
- Validating calculated fields
- Feature engineering (e.g., churn flags)



## 4. Exploratory Data Analysis
EDA was conducted using histograms, line plots, bar charts, scatter plots, and
heatmaps. Key patterns such as sales trends, churn distribution, and property
price behavior were identified.



## 5. Statistical Analysis

### 5.1 Descriptive Statistics
Mean, median, standard deviation, and distribution metrics were calculated for
all numerical variables.

### 5.2 Correlation Analysis
Correlation matrices revealed strong relationships between quantity and total
sales, and between property area and price.

### 5.3 Hypothesis Testing
- Independent t-tests were used to compare sales and churn groups.
- One-way ANOVA tested property price differences across property types.
All tests were conducted at a 95% confidence level.



## 6. Regression Analysis
Linear regression models were built for:
- Total Sales as a function of Quantity and Price
- House Price as a function of Area, Bedrooms, Bathrooms, and Age

Results showed statistically significant predictors with strong explanatory
power (R² values).



## 7. Key Insights
- Quantity is the dominant driver of sales revenue.
- Higher monthly charges significantly increase churn risk.
- Real estate pricing is most influenced by property size and layout.



## 8. Business Recommendations
- Adopt volume-based sales strategies.
- Focus churn prevention on high-value customers.
- Optimize regional marketing and pricing.
- Prioritize high-return real estate assets.



## 9. Validation & Testing
- Cross-checked statistical assumptions
- Verified regression diagnostics
- Ensured reproducibility of results



## 10. Conclusion
This capstone project demonstrates the effective application of data science and
statistics to solve real-world business problems. The findings provide clear,
actionable guidance for strategic decision-making.



## 11. Tools Used
Python, Pandas, NumPy, Seaborn, SciPy, StatsModels, Jupyter Notebook
