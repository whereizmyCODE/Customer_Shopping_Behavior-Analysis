# Customer Shopping Behavior Analysis

A comprehensive data analysis project that explores customer shopping patterns, purchase behaviors, and revenue insights to drive data-driven business decisions.

## 📋 Project Overview

This project analyzes customer shopping behavior data to uncover key insights about purchasing patterns, customer segmentation, product preferences, and revenue drivers. The analysis includes data preprocessing, SQL-based analytical queries, and interactive visualizations.

## 🎯 Business Objectives

- Analyze revenue generation by customer demographics (gender, age groups)
- Identify top-performing products and categories
- Understand customer loyalty and subscription patterns
- Evaluate the impact of discounts and shipping methods on purchases
- Segment customers based on purchase history
- Discover relationships between customer characteristics and spending behavior

## 📁 Project Structure

```
Customer_Behaviour_Analysis/
│
├── customer_shopping_behavior.csv          # Raw dataset (3,900 records)
├── customer_dataset.ipynb                 # Data preprocessing notebook
├── customer behavior sql queries.sql      # SQL analytical queries
├── customer behavior dashboard.pbix       # Power BI interactive dashboard
├── Business Problem Document.pdf          # Business requirements document
├── Customer Shopping Behavior Analysis.pdf # Analysis presentation
├── Customer Shopping Behavior Analysis.pptx # Analysis presentation slides
└── README.md                              # Project documentation
```

## 📊 Dataset Overview

The dataset contains **3,900 customer purchase records** with the following features:

### Key Attributes:
- **Customer Demographics**: Customer ID, Age, Gender, Location
- **Purchase Details**: Item Purchased, Category, Purchase Amount (USD)
- **Product Attributes**: Size, Color, Season
- **Customer Behavior**: Review Rating, Subscription Status, Previous Purchases
- **Transaction Details**: Shipping Type, Discount Applied, Payment Method
- **Purchase Frequency**: Frequency of Purchases

### Data Quality:
- Initial missing values: 37 records in Review Rating column
- Data cleaning: Missing values imputed using category-wise median
- Feature engineering: Age groups and purchase frequency metrics added

## 🛠️ Technologies Used

- **Python**: Data preprocessing and transformation
- **Pandas**: Data manipulation and cleaning
- **PostgreSQL**: Data storage and querying
- **SQL**: Analytical queries and insights extraction
- **Power BI**: Interactive data visualization and dashboards
- **Jupyter Notebook**: Interactive data exploration

## 📈 Key Analysis Areas

### 1. Revenue Analysis
- Gender-based revenue comparison
- Age group revenue contribution
- Subscription status impact on spending

### 2. Product Performance
- Top 5 products by average review rating
- Top 3 products per category by purchase volume
- Products with highest discount usage rates

### 3. Customer Segmentation
- New, Returning, and Loyal customer classification
- Repeat buyer subscription patterns
- Customer lifetime value indicators

### 4. Shipping & Discount Analysis
- Average purchase amounts by shipping type (Standard vs Express)
- Discount impact on purchase behavior
- Customers using discounts with above-average spending

### 5. Behavioral Insights
- Relationship between previous purchases and subscription status
- Purchase frequency patterns
- Payment method preferences

## 🔍 SQL Queries Included

The project includes 10 comprehensive SQL queries covering:

1. **Revenue by Gender**: Total revenue comparison between male and female customers
2. **Discount Usage Analysis**: Customers using discounts with above-average spending
3. **Top Rated Products**: Top 5 products by average review rating
4. **Shipping Impact**: Average purchase amounts for Standard vs Express shipping
5. **Subscription Analysis**: Average spend and total revenue by subscription status
6. **Discount Rate by Product**: Products with highest percentage of discounted purchases
7. **Customer Segmentation**: Classification into New, Returning, and Loyal segments
8. **Top Products by Category**: Top 3 products within each category
9. **Repeat Buyer Patterns**: Subscription likelihood for repeat buyers (>5 purchases)
10. **Age Group Revenue**: Revenue contribution by age group

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- PostgreSQL 12+
- Power BI Desktop (for dashboard visualization)
- Jupyter Notebook

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Customer_Behaviour_Analysis
```

2. Install required Python packages:
```bash
pip install pandas psycopg2-binary sqlalchemy jupyter
```

3. Set up PostgreSQL database:
   - Create a database named `customer_behavior`
   - Update connection credentials in `customer_dataset.ipynb`

### Data Loading

1. Open `customer_dataset.ipynb` in Jupyter Notebook
2. Run all cells to:
   - Load and clean the CSV data
   - Handle missing values
   - Create derived features (age groups, purchase frequency)
   - Load data into PostgreSQL

### Running Analysis

1. **SQL Analysis**: Execute queries from `customer behavior sql queries.sql` in your PostgreSQL client
2. **Dashboard**: Open `customer behavior dashboard.pbix` in Power BI Desktop to explore interactive visualizations

## 📊 Key Insights

- **Revenue Distribution**: Analysis reveals gender-based and age-group revenue patterns
- **Product Preferences**: Top-rated products and category-wise bestsellers identified
- **Customer Loyalty**: Clear segmentation shows distribution of New, Returning, and Loyal customers
- **Subscription Impact**: Subscribed customers show different spending patterns compared to non-subscribers
- **Shipping Preferences**: Standard vs Express shipping impacts average purchase amounts

## 📝 Data Preprocessing Steps

1. **Data Loading**: Import CSV file into pandas DataFrame
2. **Missing Value Treatment**: Impute missing Review Ratings using category-wise median
3. **Feature Engineering**:
   - Create age groups (Young Adult, Adult, Middle-aged, Senior)
   - Map purchase frequency to days
   - Remove redundant columns (promo_code_used identical to discount_applied)
4. **Data Standardization**: Convert column names to lowercase with underscores
5. **Database Loading**: Export cleaned data to PostgreSQL for analysis

## 📈 Visualizations

The Power BI dashboard (`customer behavior dashboard.pbix`) provides interactive visualizations for:
- Revenue trends and distributions
- Customer segmentation charts
- Product performance metrics
- Geographic distribution
- Time-based patterns
- Behavioral insights

## 🤝 Contributing

This is a personal data analysis project. Suggestions and improvements are welcome!

## 📄 License

This project is for educational and analytical purposes.


## 📅 Last Updated

February 2026

---

**Note**: Ensure PostgreSQL credentials are configured correctly before running the data loading script. The dataset file (`customer_shopping_behavior.csv`) should be in the project root directory.
