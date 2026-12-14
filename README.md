# 👥 Customer Segmentation & Marketing Analytics Using R

![R](https://img.shields.io/badge/R-Statistical%20Programming-blue)
![K-Means](https://img.shields.io/badge/K--Means-Clustering-green)
![Regression](https://img.shields.io/badge/Regression-Statistical%20Modeling-orange)
![ggplot2](https://img.shields.io/badge/ggplot2-Data%20Visualization-blueviolet)
![Marketing Analytics](https://img.shields.io/badge/Marketing-Customer%20Analytics-red)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Unsupervised%20Learning-brightgreen)

An end-to-end marketing analytics project applying customer segmentation, statistical modeling, and data visualization to understand consumer financial characteristics, purchasing behavior, and targeted marketing opportunities.

---

## 📌 Project Overview

This project applies R programming, K-Means clustering, exploratory data analysis, and regression modeling to investigate consumer financial characteristics and purchasing behavior.

The analysis combines two complementary marketing analytics studies:

- Customer segmentation using unsupervised machine learning.
- Consumer credit card purchasing behavior using regression analysis.

The primary objective is to identify meaningful customer segments, understand the relationship between demographic and financial characteristics, and develop actionable marketing recommendations.

The project demonstrates how statistical analysis and machine learning can support customer intelligence, marketing personalization, and evidence-based business decisions.

---

## 📊 Project Highlights

| Metric | Result |
|---|---|
| Customers Included in Clustering | 2,094 |
| Customer Segments | 3 |
| Clustering Variables | 3 |
| K-Means Initializations | 20 |
| Regression Models Compared | 3 |
| Highest Adjusted R² | 0.0226 |
| Programming Language | R |
| Visualization Framework | ggplot2 |
| Analytical Techniques | Clustering and Regression |
| Business Domain | Marketing and Financial Analytics |

---

## 📑 Table of Contents

- [Business Objectives](#-business-objectives)
- [Tools and Technologies](#-tools-and-technologies)
- [Dataset](#-dataset)
- [Analytical Workflow](#-analytical-workflow)
- [Marketing Research Design](#-marketing-research-design)
- [Customer Segmentation](#-customer-segmentation)
- [Segmentation Visualizations](#-segmentation-visualizations)
- [Consumer Purchasing Behavior](#-consumer-purchasing-behavior)
- [Regression Model Performance](#-regression-model-performance)
- [Key Findings](#-key-findings)
- [Marketing Recommendations](#-marketing-recommendations)
- [Potential Business Impact](#-potential-business-impact)
- [Project Limitations](#-project-limitations)
- [Future Enhancements](#-future-enhancements)
- [My Contributions](#-my-contributions)
- [Contact](#-contact)

---

## 🎯 Business Objectives

- Identify distinct customer segments based on demographic and financial characteristics.
- Understand differences in customer income and savings patterns.
- Investigate factors associated with credit card purchasing behavior.
- Compare linear and nonlinear regression specifications.
- Support targeted marketing and customer personalization.
- Identify opportunities for financial product recommendations.
- Evaluate the limitations of demographic and financial variables in explaining consumer behavior.
- Translate analytical findings into practical marketing strategies.

---

## 🛠️ Tools and Technologies

| Category | Technologies |
|---|---|
| Programming | R |
| Data Analysis | R Statistical Computing |
| Data Preprocessing | Data Cleaning, Encoding, Standardization |
| Data Visualization | ggplot2 |
| Unsupervised Learning | K-Means Clustering |
| Statistical Modeling | Simple and Multiple Linear Regression |
| Feature Engineering | Polynomial Terms, Logarithmic Transformations |
| Model Evaluation | R², Adjusted R², RMSE, MAE |
| Statistical Diagnostics | Residual Analysis, Heteroscedasticity Assessment |
| Documentation | R Markdown, HTML |
| Version Control | Git, GitHub |

---

## 📁 Dataset

The project uses the Purchasing_data.xlsx dataset provided as part of the Marketing Analytics course at the University of Niagara Falls Canada.

The dataset contains consumer survey responses covering demographic, financial, and purchasing characteristics.

### Customer Segmentation Variables

| Variable | Description |
|---|---|
| Age Group | Customer age category |
| Income Group | Self-reported income category |
| Personal Savings | Self-reported savings category |

### Regression Analysis Variables

| Variable | Description |
|---|---|
| Number of Credit Cards | Number of credit cards owned |
| Age | Customer age derived from year of birth |
| Income Midpoint | Approximate midpoint of reported income bracket |
| Savings Midpoint | Approximate midpoint of reported savings bracket |
| Amazon Prime Subscription | Binary indicator of subscription status |
| Credit Card Purchase Share | Reported credit card purchasing measure |

The segmentation and regression analyses use different selections and transformations of the available customer attributes.

---

## 🔄 Analytical Workflow

```mermaid
flowchart TD
    A[Consumer Survey Dataset] --> B[Data Cleaning and Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Customer Segmentation]
    C --> E[Regression Analysis]
    D --> F[Feature Encoding and Standardization]
    F --> G[K-Means Clustering]
    G --> H[Customer Profiling]
    E --> I[Feature Engineering]
    I --> J[Regression Model Development]
    J --> K[Model Evaluation and Diagnostics]
    H --> L[Marketing Recommendations]
    K --> L
    L --> M[Business Decision Support]
```

---

## 📋 Marketing Research Design

The project also included a research design proposal to investigate changing consumer payment preferences, financial attitudes, and savings behavior.

### Research Question

How do consumer payment preferences, savings behavior, and financial attitudes differ across demographic segments?

### Proposed Research Methodology

| Component | Proposed Approach |
|---|---|
| Research Design | Descriptive Research |
| Primary Data Collection | Online Consumer Survey |
| Secondary Data Collection | Industry Reports |
| Sampling Method | Stratified Random Sampling |
| Estimated Population | 5,000 |
| Margin of Error | 5% |
| Recommended Sample Size | 371 Respondents |
| Reliability Assessment | Cronbach's Alpha |
| Validity Assessment | Expert Review and Survey Pretesting |

The proposed survey was designed to improve understanding of contemporary consumer behavior.

This research proposal was separate from the completed analysis of the existing purchasing dataset.

---

## 🤖 Customer Segmentation

### K-Means Clustering

K-Means clustering was implemented as an unsupervised machine learning technique to identify groups of customers with similar demographic and financial characteristics.

### Data Preparation

The segmentation process included:

- Selecting relevant customer attributes.
- Encoding demographic and financial categories.
- Preparing the selected variables for analysis.
- Standardizing variables using the R scale() function.
- Implementing K-Means clustering.
- Assigning customers to clusters.
- Visualizing and interpreting customer segments.

### Model Configuration

| Parameter | Configuration |
|---|---|
| Algorithm | K-Means |
| Number of Clusters | 3 |
| Input Variables | Age Group, Income Group, Personal Savings |
| Standardization | R scale() |
| Number of Initializations | 20 |
| Learning Type | Unsupervised Learning |

Three clusters were specified for the original analysis. Additional cluster validation would be required to establish whether this is the optimal number of segments.

### Customer Segment Distribution

| Customer Segment | Customers | Percentage |
|---|---:|---:|
| Cluster 1 | 767 | 36.63% |
| Cluster 2 | 599 | 28.61% |
| Cluster 3 | 728 | 34.77% |
| Total | 2,094 | 100% |

Percentages may not sum exactly to 100% due to rounding.

The resulting clusters provide a foundation for customer profiling and differentiated marketing strategies.

---

## 📸 Segmentation Visualizations

### 1. Customer Segmentation — Income and Savings

![Customer Segmentation](customer-segments-income-savings.png)

This visualization explores customer groupings based on income and savings characteristics, with colors representing the assigned K-Means clusters.

**Analytical Value:** Supports the identification of differences in financial characteristics across customer segments.

---

### 2. Savings Distribution by Cluster

![Savings Distribution by Cluster](savings-distribution-by-cluster.png)

The boxplot compares the distribution of encoded personal savings values across the three customer clusters.

**Analytical Value:** Highlights differences in savings characteristics and supports financial customer profiling.

---

### 3. Customer Count by Cluster

![Customer Count by Cluster](customer-count-by-cluster.png)

This visualization presents the number of customers assigned to each segment.

**Analytical Value:** Supports customer base assessment, campaign planning, and segment-level marketing resource allocation.

---

## 👥 Customer Profiling

Customer segmentation provides a framework for developing differentiated customer profiles.

The original marketing report proposed three broad customer personas:

| Proposed Persona | General Characteristics | Potential Marketing Approach |
|---|---|---|
| Financially Constrained Customers | Limited financial resources and savings | Financial education and affordable products |
| Financially Stable Customers | Moderate financial resources | Savings products and financial planning |
| High-Income Savers | Higher financial resources and stronger savings | Investment products and wealth management |

These personas represent proposed marketing interpretations.

The precise mapping between the personas and numerical cluster labels requires further validation of the original category encoding and cluster centers.

---

## 📈 Consumer Purchasing Behavior

The second analytical component investigates relationships between demographic and financial characteristics and consumers' reported credit card purchasing behavior.

The analysis evaluates whether variables such as age, income, savings, credit card ownership, and Amazon Prime subscription status provide meaningful explanatory value.

### Exploratory Data Analysis

The exploratory analysis examined:

- Credit card ownership and purchasing behavior.
- Age and purchasing behavior.
- Income and purchasing behavior.
- Personal savings and purchasing behavior.
- Amazon Prime subscription status.

### Feature Engineering

The regression analysis incorporated:

- Numeric representations of income brackets.
- Numeric representations of savings brackets.
- Age derived from year of birth.
- Binary encoding of subscription status.
- Polynomial age terms.
- Logarithmic transformation of savings.

---

## 📐 Regression Models

### Model 1 — Simple Linear Regression

The baseline model investigated the relationship between the number of credit cards owned and the credit card purchasing measure.

### Model 2 — Multiple Linear Regression

The second model incorporated multiple demographic and financial predictors:

- Age.
- Number of credit cards.
- Income midpoint.
- Savings midpoint.
- Amazon Prime subscription status.

### Model 3 — Regression with Nonlinear Terms

The third model extended the multiple regression specification by introducing:

- A quadratic age term.
- A logarithmic savings transformation.
- Additional demographic and financial predictors.

All three models were estimated using the lm() function in R.

---

## 📊 Regression Model Performance

| Model | R² | Adjusted R² | RMSE | MAE |
|---|---:|---:|---:|---:|
| Simple Linear Regression | 0.0033 | 0.0028 | 2213.570 | 1904.267 |
| Multiple Linear Regression | 0.0196 | 0.0170 | 2220.761 | 1930.801 |
| Regression with Nonlinear Terms | 0.0257 | 0.0226 | 2213.918 | 1926.177 |

### Evaluation Metrics

- R-squared (R²).
- Adjusted R-squared.
- Root Mean Squared Error (RMSE).
- Mean Absolute Error (MAE).
- Regression assumption diagnostics.

### Model Interpretation

The model incorporating nonlinear terms achieved the highest adjusted R² of approximately 0.0226.

However, the overall explanatory power remained very low across all three models.

The simple linear regression model recorded the lowest reported RMSE and MAE, demonstrating that the model with the highest adjusted R² was not necessarily superior across every evaluation metric.

These findings suggest that demographic and financial variables alone provide limited explanatory value for consumer purchasing behavior.

The reported error metrics are expressed in the original encoded target scale. The target variable requires additional encoding and unit validation before these metrics can be interpreted as percentage-point errors.

---

## 🔬 Statistical Diagnostics

Regression diagnostic assessments identified potential issues affecting model interpretation, including:

- Heteroscedasticity.
- Non-normal residual distributions.
- Limited explanatory power.
- Potential limitations in the selected predictors.

These findings highlight the importance of evaluating statistical assumptions rather than relying exclusively on model performance metrics.

The regression models should be interpreted as exploratory analytical models rather than production-ready predictive solutions.

---

## 💡 Key Findings

- K-Means clustering identified three customer groups using demographic and financial characteristics.
- The three clusters contained 767, 599, and 728 customers respectively.
- Income and savings characteristics provide useful dimensions for customer profiling.
- Customer segmentation supports the development of differentiated marketing strategies.
- The regression analysis identified limited explanatory power in the selected demographic and financial predictors.
- Introducing nonlinear terms modestly improved adjusted R².
- Additional behavioral and psychographic variables may provide greater insight into purchasing decisions.
- Statistical significance does not necessarily translate into strong predictive performance.

---

## 📣 Marketing Recommendations

### Personalized Marketing Campaigns

Develop differentiated marketing campaigns based on validated customer segment characteristics rather than applying a single strategy to all customers.

### Financial Education

Provide budgeting resources, financial literacy content, and affordable financial products to customers with limited financial resources.

### Customer Growth Opportunities

Introduce suitable savings products, financial planning tools, and personalized product recommendations to financially stable customers.

### Premium Financial Services

Evaluate investment services, wealth management products, and loyalty programs for customers with appropriate financial profiles.

### Behavioral Data Collection

Collect additional information on:

- Transaction frequency.
- Purchase history.
- Digital engagement.
- Product preferences.
- Customer satisfaction.
- Marketing campaign responses.

### Campaign Performance Measurement

Evaluate the effectiveness of segment-based campaigns using:

- Conversion rate.
- Customer acquisition cost.
- Customer retention rate.
- Email engagement rate.
- Customer lifetime value.
- Return on marketing investment.

These metrics represent proposed measures for future campaign evaluation rather than outcomes measured in the original project.

---

## 💼 Potential Business Impact

The analytical framework demonstrates how organizations could use customer analytics to support:

- Customer segmentation and profiling.
- Personalized marketing.
- Financial product recommendations.
- Customer relationship management.
- Marketing resource allocation.
- Customer engagement strategies.
- Customer retention initiatives.
- Data-driven campaign planning.
- Improved understanding of consumer behavior.

The methodology can be adapted to industries including banking, financial services, retail, e-commerce, insurance, and digital marketing.

---

## ⚠️ Project Limitations

- The original dataset contains self-reported consumer information.
- Income and savings categories may not fully represent actual financial circumstances.
- The dataset contains limited behavioral and psychographic information.
- The selected number of clusters requires additional validation.
- Customer personas require verification against the original category encoding.
- Regression models demonstrated low explanatory power.
- Heteroscedasticity and non-normal residuals may affect statistical inference.
- The regression target requires additional validation of its encoding and measurement scale.
- Marketing recommendations were not evaluated through real-world campaigns.
- The findings should not be interpreted as causal relationships.

---

## 🚀 Future Enhancements

- Apply the elbow method to assess the appropriate number of clusters.
- Evaluate clustering quality using silhouette scores.
- Investigate alternative clustering algorithms.
- Validate cluster stability and customer profiles.
- Incorporate additional behavioral and psychographic variables.
- Verify and improve the regression target encoding.
- Evaluate alternative statistical modeling approaches.
- Develop interactive customer segmentation dashboards.
- Integrate customer lifetime value analysis.
- Conduct A/B testing of segment-specific marketing campaigns.
- Validate findings using more recent customer datasets.

---

## 👨‍💻 My Contributions

This project was completed as a collaborative academic assignment.

My individual contributions included:

- Contributing to the implementation of customer segmentation analysis in R.
- Participating in data preprocessing and analytical development.
- Contributing to the interpretation of K-Means clustering results.
- Participating in customer profiling discussions.
- Supporting the development of marketing recommendations.
- Contributing to the interpretation and communication of analytical findings.

The project strengthened my practical experience in statistical programming, customer analytics, unsupervised machine learning, marketing research, and business-oriented analytical problem-solving.

---

## 🎓 Academic Context

**Program:** Master of Data Analytics (MDA)

**Course:** Marketing Analytics — DAMO 520

**Institution:** University of Niagara Falls Canada

**Academic Term:** Summer 2025

**Project Type:** Collaborative Academic Project

---

## 📚 References

- Makki, M. (2025). Purchasing_data.xlsx [Data set]. University of Niagara Falls Canada.
- R Core Team. R: A Language and Environment for Statistical Computing. https://www.r-project.org/
- Wickham, H. (2016). ggplot2: Elegant Graphics for Data Analysis. Springer.
- Yamane, T. (1967). Statistics: An Introductory Analysis.

---

## 📬 Contact

**Abe Tayo Noah**

Master of Data Analytics (MDA)

Data Analytics | Business Intelligence | Machine Learning | Marketing Analytics

📍 Niagara Falls, Ontario, Canada

- [LinkedIn](https://www.linkedin.com/in/tayo-abe-4b0ab4389/)
- [GitHub Portfolio](https://github.com/abetayonoah)

---

⭐ Feel free to explore this project and connect with me to discuss customer analytics, statistical modeling, machine learning, and data-driven marketing strategies.

**Turning Data into Actionable Insights.**
