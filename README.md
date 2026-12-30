# 📊 Amazon Sales Analysis Dashboard | Power BI

An interactive business intelligence project developed using **Microsoft Power BI** to analyze Amazon sales performance, product trends, customer reviews, and key business metrics.

This project transforms raw sales data into meaningful business insights using DAX calculations, time-intelligence functions, data modeling, and interactive visualizations.

## 📸 Dashboard Preview

![Amazon Sales Dashboard](Dashboard_Preview.png.png)

---

## 📌 Project Overview

The Amazon Sales Analysis Dashboard provides a comprehensive view of business performance through key performance indicators and interactive visualizations.

The primary objective is to understand sales trends, evaluate product performance, monitor customer engagement, and identify important business patterns.

The dashboard focuses on:

- Sales performance analysis.
- Monthly and weekly sales trends.
- Product category performance.
- Top-performing products.
- Customer review analysis.
- Year-to-Date (YTD) and Quarter-to-Date (QTD) metrics.

---

## 🎯 Business Objectives

The project aims to answer the following business questions:

1. How are sales performing throughout the year?
2. Which months generate higher sales?
3. What are the weekly sales fluctuations?
4. Which product categories contribute to overall sales?
5. Which five products generate the highest YTD sales?
6. Which five products receive the highest number of reviews?
7. How does sales performance change across quarters?

---

## 📈 Key Performance Indicators (KPIs)

The dashboard tracks four major business KPIs:

| KPI | Business Purpose |
|---|---|
| YTD Sales | Monitors cumulative revenue performance throughout the year. |
| QTD Sales | Tracks quarterly sales performance. |
| YTD Products Sold | Measures year-to-date product records. |
| YTD Reviews | Tracks cumulative customer reviews. |

---

## 📊 Dashboard Visualizations

The dashboard includes the following visualizations:

| Visualization | Chart Type | Purpose |
|---|---|---|
| YTD Sales by Month | Line Chart | Identifies monthly sales trends and seasonal patterns. |
| YTD Sales by Week | Column Chart | Highlights weekly sales fluctuations. |
| Sales by Product Category | Text / Heat Map | Provides category-wise sales performance. |
| Top 5 Products by YTD Sales | Bar Chart | Identifies the highest revenue-generating products. |
| Top 5 Products by YTD Reviews | Bar Chart | Identifies products with the highest customer reviews. |

---

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and reporting |
| DAX | Measures and calculated columns |
| Power Query | Data transformation and preparation |
| Microsoft Excel | Dataset storage and management |
| Data Modeling | Date table and relationship management |
| Data Visualization | Interactive business reporting |

---

## 🧮 DAX Calculations

DAX (Data Analysis Expressions) was used to create calculated columns and measures for business analysis.

### 1. Date Table

Created a dedicated calendar table using the minimum and maximum order dates.

```dax
Date Table =
CALENDAR(
    MIN(Amazon_Data[Order Date]),
    MAX(Amazon_Data[Order Date])
)
```

### 2. Month Name

Extracts abbreviated month names.

```dax
Month Name =
FORMAT('Date Table'[Date], "MMM")
```

### 3. YTD Sales

Calculates cumulative sales from the beginning of the year.

```dax
YTD Sales =
TOTALYTD(
    SUM(Amazon_Data[Price(Dollar)]),
    'Date Table'[Date]
)
```

### 4. YTD Products Sold

Counts non-blank product category records on a year-to-date basis.

```dax
YTD Products Sold =
TOTALYTD(
    COUNT(Amazon_Data[Product Category]),
    'Date Table'[Date]
)
```

### 5. YTD Reviews

Calculates cumulative customer reviews.

```dax
YTD Reviews =
TOTALYTD(
    SUM(Amazon_Data[Number of reviews]),
    'Date Table'[Date]
)
```

### 6. Week Number

Extracts the week number from the date.

```dax
Week =
WEEKNUM('Date Table'[Date])
```

### 7. Quarter Number

Extracts the quarter number.

```dax
Quarter Number =
QUARTER('Date Table'[Date])
```

### 8. Quarter Label

Creates readable quarter labels.

```dax
Qtr =
CONCATENATE(
    "Qtr",
    'Date Table'[Quarter Number]
)
```

### 9. QTD Sales

Calculates cumulative sales within the current quarter.

```dax
QTD Sales =
TOTALQTD(
    SUM(Amazon_Data[Price(Dollar)]),
    'Date Table'[Date]
)
```

---

## 🗂️ Data Modeling

A dedicated Date Table was created to support time-based analysis.

The Date Table includes:

- Date
- Month Name
- Month Number
- Week
- Quarter Number
- Quarter Label

The Date Table is connected to the main Amazon sales dataset through the Order Date column.

This relationship supports time-intelligence calculations such as YTD and QTD.

**Additional modeling considerations:**

- Mark the Date Table as a Date Table in Power BI.
- Sort Month Name using Month Number.
- Maintain an appropriate relationship between the Date Table and the sales dataset.

---

## 🔍 Business Value

The dashboard helps business stakeholders:

- Monitor overall revenue performance.
- Identify monthly and weekly sales patterns.
- Understand product category contributions.
- Recognize high-performing products.
- Monitor customer engagement through reviews.
- Evaluate quarterly business performance.

---

## 📁 Repository Structure

```text
amazon-sales-analysis-powerbi/
│
├── Amazon.pbix
│   └── Power BI dashboard file
│
├── Amazon_Combined_Data.xlsx
│   └── Source dataset
│
├── Dashboard_Preview.png.png
│   └── Dashboard screenshot
│
└── README.md
    └── Project documentation
```

---

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Open `Amazon.pbix` using Microsoft Power BI Desktop.
3. If necessary, update the dataset source path.
4. Load `Amazon_Combined_Data.xlsx` if prompted.
5. Refresh the dataset.
6. Explore the dashboard and its visualizations.

---

## 📚 Key Learning Outcomes

Working on this project helped strengthen my understanding of:

- Power BI dashboard development.
- DAX measures and calculated columns.
- Time-intelligence functions.
- Date Table creation.
- Data modeling and relationships.
- Business KPI development.
- Data visualization and analytical storytelling.

---

## 👨‍💻 Author

**Utkarsh Arora**

B.Tech – Electronics and Communication Engineering

Aspiring Data Analyst | Power BI | SQL | Python | Data Analytics

- **GitHub:** [arorautkarsh05-web](https://github.com/arorautkarsh05-web)
- **LinkedIn:** [Utkarsh Arora](https://linkedin.com/in/utkarsh-arora-9b0887336/)

---

⭐ If you find this project useful, feel free to star the repository!
