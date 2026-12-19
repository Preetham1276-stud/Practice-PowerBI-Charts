# Practice-PowerBI-Charts


# Retail Sales & Profit Analysis - Advanced Power BI Visualizations

## Problem Statement

This project focuses on analyzing retail sales and profit performance through various Power BI visualization techniques.

The objective is to understand geographical sales distribution, product profitability, lead-stage performance, business target achievement and factors associated with overall profit.

The project demonstrates standard, analytical and AI-assisted Power BI visuals, including:

- Table Visual
- Matrix Visual
- Funnel Chart
- Gauge Chart
- KPI Visual
- Key Influencers
- Decomposition Tree
- Q&A Visual

## Tools & Technologies Used

- **Microsoft Excel:** Source dataset.
- **Power BI Desktop:** Data modeling and dashboard development.
- **Power Query Editor:** Data preparation and transformation.
- **DAX:** Analytical measures and target calculations.
- **Power BI AI Visuals:** Key Influencers and Decomposition Tree.
- **Power BI Q&A:** Natural-language data exploration.

## Dataset Description

The retail sales dataset contains 9,994 records and 21 columns.

| Column | Description |
|---|---|
| Row ID | Unique row identifier |
| Order ID | Order identifier |
| Order Date | Date of order placement |
| Ship Date | Shipment date |
| Ship Mode | Shipping method |
| Customer ID | Customer identifier |
| Customer Name | Customer name |
| Segment | Customer segment |
| Country | Country |
| City | City |
| State | State |
| Postal Code | Postal identifier |
| Region | Geographical region |
| Product ID | Product identifier |
| Category | Product category |
| Sub-Category | Product sub-category |
| Product Name | Product description |
| Sales | Recorded sales amount |
| Quantity | Number of units |
| Discount | Discount percentage |
| Profit | Recorded profit or loss |

### Dataset Overview

| Attribute | Value |
|---|---:|
| Total Records | 9,994 |
| Total Columns | 21 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| Unique Product IDs | 1,862 |
| Regions | 4 |
| Cities | 531 |
| Product Categories | 3 |
| Product Sub-Categories | 17 |
| Missing Values | 0 |
| Exact Duplicate Records | 0 |
| Reporting Period | 2014–2017 |

## Project Workflow

```text
DV Sales Data.xlsx
        |
        v
Power BI Data Preparation
        |
        v
Data Modeling
        |
        v
DAX Measures & Business Targets
        |
        v
Standard & Analytical Visualizations
        |
        v
AI-Assisted Analysis
```

## Steps Followed

### Step 1: Data Import

The Excel dataset was used as the source for the Power BI sales analysis report.

### Step 2: Data Quality Assessment

The source dataset was inspected for missing values, duplicate records and data types.

The following observations were identified:

- No missing values.
- No exact duplicate records.
- 9,994 unique row identifiers.
- 5,009 unique order identifiers.
- Negative profit values are present and represent recorded losses.

### Step 3: Data Preparation

The following transformations can be used to reproduce the analysis:

- Verify column quality and distribution.
- Convert Order Date and Ship Date into Date data types.
- Convert Sales and Profit into decimal numeric types.
- Format Discount as a percentage.
- Retain negative profit values for loss analysis.
- Verify categorical and geographical fields.

The original Power Query transformation sequence could not be independently verified.

### Step 4: Data Modeling

The Power BI model contains two tables:

- Sheet1
- Leads

**Sheet1:** Contains retail sales, customer, product and profit information.

**Leads:** Contains the lead types and counts used in the funnel chart.

The Leads table is present in the Power BI model but not in the supplied Excel workbook.

## DAX Measures & Calculations

The following measures are equivalent calculations for the verified visual aggregations.

### 1. Total Sales

```dax
Total Sales =
SUM('Sheet1'[Sales])
```

**DAX Function Used:**

- SUM()

**Purpose:**

Calculates the total recorded sales amount within the selected filter context.

**Visuals Used:**

- Table Visual
- Matrix Visual

### 2. Total Profit

```dax
Total Profit =
SUM('Sheet1'[Profit])
```

**DAX Function Used:**

- SUM()

**Purpose:**

Calculates the total profit generated across the selected records, including negative profits.

**Visuals Used:**

- Table Visual
- Matrix Visual
- Gauge Chart
- KPI Visual
- Decomposition Tree

### 3. Total Lead Count

```dax
Total Lead Count =
SUM('Leads'[Count])
```

**Purpose:**

Calculates the total lead count associated with each lead type.

**Visual Used:**

- Funnel Chart

### 4. Minimum Gauge Value

```dax
Min value = 0
```

**Purpose:**

Defines the lower boundary of the gauge chart.

### 5. Maximum Gauge Value

```dax
Max value = 400000
```

**Purpose:**

Defines the upper boundary of the gauge chart.

### 6. Target Profit

```dax
Target value = 300000
```

**Purpose:**

Defines the profit target against which recorded profit is evaluated.

### 7. KPI Target

```dax
Target fr KPI = 25000
```

**Purpose:**

Defines an illustrative profit performance benchmark.

The names of the four target and boundary measures were verified in the report. However, the numerical values above are examples, not the original saved target values.

## Additional Recommended DAX Measures

The following measures represent potential enhancements to the existing report.

### Total Quantity

```dax
Total Quantity =
SUM('Sheet1'[Quantity])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT('Sheet1'[Order ID])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT('Sheet1'[Customer ID])
```

### Profit Margin

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

### Average Discount

```dax
Average Discount =
AVERAGE('Sheet1'[Discount])
```

### Average Profit per Order

```dax
Average Profit per Order =
DIVIDE(
    [Total Profit],
    [Total Orders],
    0
)
```

### Loss-making Order Lines

```dax
Loss-making Order Lines =
CALCULATE(
    COUNTROWS('Sheet1'),
    KEEPFILTERS('Sheet1'[Profit] < 0)
)
```

### Profit Target Achievement

```dax
Profit Target Achievement =
DIVIDE(
    [Total Profit],
    [Target value],
    0
)
```

The Profit Margin and Profit Target Achievement measures should be formatted as percentages.

# Dashboard Development

The Power BI report consists of eight pages, each demonstrating a different visualization technique.

## Page 1: Table Visual

**Visual Type:** Table

### Fields Used

- Country
- Region
- City
- Sum of Sales
- Sum of Profit

### DAX Measures

- Total Sales
- Total Profit

### Purpose

- Display detailed sales and profit information.
- Compare geographical performance.
- Analyze city-level sales and profitability.

The table provides a structured representation of data in rows and columns.

### Dashboard Snapshot

<img width="500" height="501" alt="image" src="https://github.com/user-attachments/assets/fe95ca65-201d-4c1d-9838-ad9a7b46c067" />

## Page 2: Matrix Visual

**Visual Type:** Matrix

### Rows

- Country
- City

### Columns

- Region

### Values

- Sum of Sales
- Sum of Profit

### Visual-Level Filter

- Country = United States

### Purpose

- Compare sales and profits across geographical dimensions.
- Support hierarchical expansion.
- Analyze city-level performance within different geographical regions.

Unlike a standard table, the matrix allows multiple dimensions to be arranged across rows and columns.

### Dashboard Snapshot

<img width="811" height="493" alt="image" src="https://github.com/user-attachments/assets/cb4fab07-0b29-4d38-84c6-38ec37666b5d" />

## Page 3: Funnel Chart

**Visual Type:** Funnel Chart

### Category

- Leads[Type]

### Values

- Sum of Leads[Count]

### DAX Calculation

```dax
Total Lead Count =
SUM('Leads'[Count])
```

### Features Implemented

- Lead count comparison.
- Percentage of previous stage.
- Conditional color formatting.
- Descending sorting based on lead count.

### Purpose

The funnel chart provides a visual representation of the distribution of lead counts across different categories or stages.

When the categories represent sequential stages of the same sales process, the visual can also support conversion and lead-drop-off analysis.

Actual lead stages and their numerical counts could not be verified from the supplied workbook.

### Dashboard Snapshot

<img width="896" height="505" alt="image" src="https://github.com/user-attachments/assets/3352659b-7d73-40d5-9a8b-18d2394594bc" />

## Page 4: Gauge Chart

**Visual Type:** Gauge Chart

### Fields Used

| Field | Measure |
|---|---|
| Value | Sum of Profit |
| Minimum Value | Min value |
| Maximum Value | Max value |
| Target Value | Target value |

### Purpose

- Monitor business profitability.
- Compare recorded profit against target profit.
- Visualize business target achievement.
- Provide a consolidated overview of profit performance.

The gauge target and range are controlled through the DAX measures referenced by the report.

### Dashboard Snapshot

<img width="917" height="511" alt="image" src="https://github.com/user-attachments/assets/988f7d8c-6b2d-4219-b921-189aebb41bcb" />

## Page 5: KPI Visual

**Visual Type:** KPI Visual

### Indicator

- Sum of Profit

### Trend Axis

- Order Date - Month

### Target Goal

- Target fr KPI

### Purpose

- Monitor profit performance against a target.
- Analyze profit patterns across months.
- Identify whether performance meets the defined benchmark.

The original report uses the Month level of the date hierarchy.

A Year-Month field is recommended when comparing chronological monthly performance across multiple years.

### Dashboard Snapshot

<img width="916" height="489" alt="image" src="https://github.com/user-attachments/assets/b8b83177-32a7-4c1c-a05c-8fd9db4544b5" />

## Page 6: Key Influencers

**Visual Type:** Key Influencers

### Analyze

- Profit

### Explain By

- Discount

### Purpose

The Key Influencers visual explores the statistical relationship between discount values and recorded profitability.

It helps identify factors associated with increases or decreases in profit.

### Business Applications

- Understand the relationship between discounts and profit.
- Identify comparatively unprofitable discount segments.
- Support further pricing and discount analysis.

Statistical associations identified by the visual should not be interpreted as proof of causation.

### Dashboard Snapshot

<img width="880" height="496" alt="image" src="https://github.com/user-attachments/assets/b85f06c8-d2a3-47be-8727-9d3306205fe8" />

## Page 7: Decomposition Tree

**Visual Type:** Decomposition Tree

### Analyze

- Sum of Profit

### Explain By

- Region
- City
- Category
- Sub-Category

### DAX Measure

```dax
Total Profit =
SUM('Sheet1'[Profit])
```

### Purpose

The Decomposition Tree supports multidimensional profit analysis by breaking down a consolidated profit value into separate contributing categories.

### Hierarchical Analysis

```text
Total Profit
     |
     v
Region
     |
     v
City
     |
     v
Category
     |
     v
Sub-Category
```

The saved report includes the following analysis path:

```text
Total Profit
   └── West
       └── San Diego
           └── Office Supplies
```

### Benefits

- Supports root-cause exploration.
- Identifies regional and product-level contributions.
- Enables interactive hierarchical analysis.
- Provides AI-assisted analytical exploration.

### Dashboard Snapshot

<img width="876" height="490" alt="image" src="https://github.com/user-attachments/assets/eae61fe5-51d1-47e0-a254-4632a0d4fa7f" />

## Page 8: Q&A Visual

**Visual Type:** Q&A

The Q&A visual enables users to explore the dataset through natural-language questions.

The saved question is:

"Maximum sales value by all city"

### Additional Example Questions

- What are total sales by city?
- Which city has the highest total sales?
- Show total profit by region.
- What is the maximum individual sale?
- Show profit by category.
- Which product category generates the highest profit?

### Purpose

- Enable natural-language data exploration.
- Generate visualizations without manually configuring chart fields.
- Support interactive business intelligence reporting.

### Dashboard Snapshot

<img width="901" height="503" alt="image" src="https://github.com/user-attachments/assets/e8e49ed8-4efe-4a1e-ae30-466441cd323a" />

# Insights

The following insights were independently calculated from the original Excel dataset.

The source workbook does not explicitly specify a currency.

## 1. Overall Sales Performance

| Metric | Value |
|---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Total Quantity | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Profit Margin | 12.47% |
| Average Order-line Discount | 15.62% |
| Loss-making Order Lines | 1,871 |

## 2. Regional Sales & Profit Analysis

| Region | Total Sales | Total Profit |
|---|---:|---:|
| West | 725,457.82 | 108,418.45 |
| East | 678,781.24 | 91,522.78 |
| Central | 501,239.89 | 39,706.36 |
| South | 391,721.90 | 46,749.43 |

The West region contributes the highest total sales and profit.

The Central region generates more sales than the South region but records lower profit.

## 3. Product Category Performance

| Category | Total Sales | Total Profit |
|---|---:|---:|
| Technology | 836,154.03 | 145,454.95 |
| Furniture | 741,999.80 | 18,451.27 |
| Office Supplies | 719,047.03 | 122,490.80 |

Technology generates the highest total sales and profit.

Furniture generates substantial sales but comparatively low profitability.

## 4. Highest Profit Sub-Categories

| Sub-Category | Profit |
|---|---:|
| Copiers | 55,617.82 |
| Phones | 44,515.73 |
| Accessories | 41,936.64 |

Copiers contribute the highest total profit among the product sub-categories.

## 5. Loss-Making Sub-Categories

| Sub-Category | Profit/Loss |
|---|---:|
| Tables | -17,725.48 |
| Bookcases | -3,472.56 |
| Supplies | -1,189.10 |

Tables contribute the largest negative sub-category profit.

## 6. Discount & Profit Analysis

| Discount Category | Records | Total Profit | Average Profit |
|---|---:|---:|---:|
| No Discount | 4,798 | 320,987.60 | 66.90 |
| Above 0% to 20% | 3,803 | 100,785.47 | 26.50 |
| Above 20% | 1,393 | -135,376.06 | -97.18 |

Higher discounts are associated with lower average profits in the source dataset.

This supports further investigation of pricing strategies, product costs and product mix.

## 7. Yearly Sales & Profit Performance

| Year | Total Sales | Total Profit |
|---|---:|---:|
| 2014 | 484,247.50 | 49,543.97 |
| 2015 | 470,532.51 | 61,618.60 |
| 2016 | 609,205.60 | 81,795.17 |
| 2017 | 733,215.26 | 93,439.27 |

2017 recorded the highest annual sales and profit.

## 8. City-Level Analysis

- Highest aggregate city sales: New York City, 256,368.16.
- Highest aggregate city profit: New York City, 62,036.98.
- Highest single order-line sales amount: Jacksonville, 22,638.48.

The highest aggregate sales and highest individual sale are distinct analytical measures.

## 9. Decomposition Tree Analysis

| Analytical Level | Profit |
|---|---:|
| Total Profit | 286,397.02 |
| West Region | 108,418.45 |
| West - San Diego | 6,377.20 |
| West - San Diego - Office Supplies | 1,963.55 |
| West - San Diego - Office Supplies - Fasteners | 11.82 |

The decomposition tree allows profit performance to be investigated at increasingly detailed levels.

## Skills Demonstrated

- Data Cleaning & Transformation
- DAX Measures
- Target Calculations
- Profitability Analysis
- Table Visualization
- Matrix Visualization
- Hierarchical Analysis
- Funnel Chart Development
- Gauge Chart Development
- KPI Development
- Conditional Formatting
- Key Influencers Analysis
- Decomposition Tree
- AI-Assisted Power BI Visualizations
- Natural-Language Q&A

## Project Structure

```text
Retail-Sales-BI-Visualizations/
│
├── README.md
├── DV+Sales+Data.xlsx
├── BI Charts.pbix
│
└── Screenshots/
    ├── 01_Table_Visual.png
    ├── 02_Matrix_Visual.png
    ├── 03_Funnel_Chart.png
    ├── 04_Gauge_Chart.png
    ├── 05_KPI_Visual.png
    ├── 06_Key_Influencers.png
    ├── 07_Decomposition_Tree.png
    └── 08_QA_Visual.png
```

## Conclusion

This project demonstrates the application of various Power BI visualization techniques for retail sales, profitability and business performance analysis.

The report combines standard visuals, KPI-based reporting, multidimensional analysis and AI-assisted visualizations to support interactive data exploration.

The project demonstrates practical proficiency in DAX, business intelligence reporting, analytical visualization and data-driven problem-solving.

---

**Author:** Preetham Chinthakindi

**Tools Used:** Excel | Power BI | Power Query | DAX | Power BI AI Visuals
