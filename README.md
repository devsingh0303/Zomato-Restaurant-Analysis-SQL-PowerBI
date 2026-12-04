# 🍽️ Zomato Restaurant & Customer Preference Analysis

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

## 📌 Project Overview

This project presents an end-to-end data analysis of Zomato restaurant data using MySQL and Microsoft Power BI.

The primary objective is to analyze restaurant performance, customer preferences, geographical distribution, cuisine popularity, pricing patterns, and customer satisfaction.

By transforming raw restaurant data into meaningful visualizations and actionable business insights, this project demonstrates the practical application of SQL and Power BI in solving real-world business problems.

## 🎯 Business Objectives

- Analyze restaurant distribution across different cities.
- Identify top-performing restaurants based on customer ratings.
- Understand customer dining and cuisine preferences.
- Evaluate restaurant pricing and customer satisfaction.
- Analyze customer engagement through votes and ratings.
- Explore online delivery and table booking availability.
- Identify restaurants requiring performance improvement.
- Provide data-driven business recommendations.

## 📂 Dataset Overview

The dataset contains restaurant-level information, including geographical details, customer ratings, cuisines, pricing, and service availability.

| Attribute | Details |
|---|---|
| Dataset | Zomato Restaurant Dataset |
| Total Records | 9,551 |
| Total Columns | 21 |
| Total Cities | 141 |
| File Format | CSV |
| Database | MySQL |
| Visualization Tool | Microsoft Power BI |

### Key Dataset Attributes

- Restaurant ID and Restaurant Name
- Country Code and City
- Address and Locality
- Latitude and Longitude
- Cuisines
- Average Cost for Two
- Currency and Price Range
- Aggregate Rating and Rating Text
- Customer Votes
- Online Delivery Availability
- Table Booking Availability

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Data querying and business analysis |
| Microsoft Power BI | Interactive dashboard development |
| CSV | Raw data source |
| SQL | Aggregation, filtering and data exploration |
| GitHub | Project documentation and version control |

## 📊 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Restaurant Records | 9,551 |
| Total Cities | 141 |
| Total Customer Votes | 1,498,645 |
| Average Restaurant Rating | 2.67 / 5 |
| Average Cost for Two | 1,199.21 |

**Note:** The dataset contains multiple currencies. The average cost represents the raw dataset average without currency normalization and should not be interpreted as a standardized global dining cost.

## 🔄 Project Workflow

### 1. Data Understanding & Preparation

- Reviewed the raw restaurant dataset.
- Identified relevant business attributes.
- Organized data for SQL-based exploration.
- Examined restaurant ratings, pricing, cuisines, and customer engagement.

### 2. SQL Data Analysis

Performed 12 business-focused SQL analyses using MySQL:

1. Total Restaurant Overview
2. City-wise Restaurant Distribution
3. Top 10 Highest Rated Restaurants
4. Restaurant Rating Analysis
5. Average Restaurant Cost Analysis
6. Price Range Distribution
7. Top 10 Most Popular Cuisine Combinations
8. Online Delivery Availability Analysis
9. Table Booking Analysis
10. City-wise Average Rating
11. Top 10 Most Voted Restaurants
12. Cost vs Rating Analysis

### SQL Concepts Used

- SELECT Statements
- WHERE Clause
- GROUP BY
- ORDER BY
- LIMIT
- Aggregate Functions
- COUNT()
- AVG()
- ROUND()
- NULL Filtering

### 3. Power BI Dashboard Development

Developed a two-page interactive Power BI dashboard to present restaurant performance, customer preferences, and business insights.

The dashboard includes KPI cards, bar charts, donut charts, scatter plots, interactive slicers, and page navigation.

## 📈 Dashboard Preview

### Page 1 — Restaurant Performance Overview

![Zomato Overview Dashboard](Screenshot%202026-12-04%20142217.png)

**Dashboard Features:**

- Total Restaurants, Cities, Votes, and Average Rating
- Restaurant Hotspots by City
- Top 5 Cuisine Combinations
- Customer Rating Breakdown
- Customer Engagement vs Restaurant Ratings
- Interactive Filters for City, Cuisine, Rating, and Restaurant Name

### Page 2 — Restaurant & Customer Preference Analysis

![Restaurant and Customer Insights](Screenshot%202026-12-04%20142235.png)

**Dashboard Features:**

- Average Cost for Two
- Low-Rated Restaurant Monitoring
- City-wise Customer Satisfaction
- Cuisine-wise Rating Performance
- Restaurant Performance Table
- Key Business Insights
- Business Recommendations
- Interactive Slicers

## 🔍 Key Business Insights

- The dataset covers 9,551 restaurant records across 141 cities, providing a broad geographical view of restaurant performance.
- The overall average restaurant rating is 2.67 out of 5, including zero-rated records.
- Approximately 1.5 million customer votes provide a substantial dataset for analyzing customer engagement.
- City-wise rating analysis helps identify differences in customer satisfaction across locations.
- Cuisine-wise analysis helps identify highly rated cuisine combinations.
- Customer votes and restaurant ratings can be explored together to understand engagement patterns.
- Restaurant pricing and rating analysis helps identify potential gaps between dining costs and customer satisfaction.

## 💡 Business Recommendations

### Improve Customer Satisfaction

Restaurants with consistently low customer ratings should focus on food quality, service standards, and customer experience.

### Optimize Pricing Strategies

Evaluate pricing alongside customer ratings to identify potential value-for-money concerns. Normalize currencies before comparing costs across countries.

### Promote Popular Cuisines

Restaurants can use cuisine popularity and customer rating insights to improve menu planning and promotional strategies.

### Increase Customer Engagement

Restaurants with low customer engagement can improve visibility through marketing, customer feedback, and promotional campaigns.

### Enhance Service Availability

Evaluate online delivery and table booking availability to identify opportunities for improving customer convenience.

## 📁 Repository Structure

| File | Description |
|---|---|
| Zomato_Restaurant_Dataset.csv | Original restaurant dataset |
| zomato_sql_analysis.sql | MySQL business analysis queries |
| zomato_dashboard.pbix | Interactive Power BI dashboard |
| Screenshot 2026-12-04 142217.png | Restaurant Overview Dashboard |
| Screenshot 2026-12-04 142235.png | Restaurant & Customer Insights Dashboard |
| README.md | Project documentation |

## 🚀 How to Use This Project

1. Clone or download this GitHub repository.
2. Import the CSV dataset into MySQL.
3. Create or import the table as `zomato_restaurant`.
4. Execute the queries available in `zomato_sql_analysis.sql`.
5. Open `zomato_dashboard.pbix` using Power BI Desktop.
6. Update the data source path if required.
7. Explore the dashboard using interactive slicers and page navigation.

## 🧠 Skills Demonstrated

- SQL Data Analysis
- MySQL
- Microsoft Power BI
- Exploratory Data Analysis
- Business Intelligence
- Data Visualization
- Dashboard Development
- KPI Reporting
- Customer Behaviour Analysis
- Business Problem Solving
- Data Storytelling
- Analytical Thinking

## 📌 Conclusion

This project demonstrates how SQL and Power BI can be combined to transform raw restaurant data into meaningful business insights.

The analysis provides a structured understanding of restaurant performance, customer satisfaction, cuisine preferences, pricing patterns, and customer engagement.

Through interactive dashboards and business-focused SQL queries, this project showcases practical data analytics and business intelligence skills applicable to real-world business scenarios.

## 👨‍💻 Author

**[Deep dev]**

Aspiring Data Analyst | SQL | MySQL | Power BI | Excel | Business Intelligence

[![LinkedIn](https://www.linkedin.com/in/deep-dev-b18949387/)

[![Gmail](devsing8003@gmail.com)

## ⭐ Support

If you find this project useful, please consider giving this repository a star.

Feedback, suggestions, and professional connections are always welcome.

---

**Turning Raw Data into Meaningful Business Insights.**
