# Superstore Data Analytics -- Lab Assessment 4

**Power BI and KNIME \| MCA -- Data Analysis**

## Project Overview

This project uses the Superstore sales dataset to explore business
performance through data preparation, trend analysis, forecasting,
classification, customer clustering, and dashboard reporting.

The work combines:

-   **Microsoft Power BI** for data transformation, KPI reporting,
    time-based analysis, forecasting, and business insights.
-   **KNIME Analytics Platform** for rule-based data preparation,
    Decision Tree classification, model evaluation, customer clustering,
    and exporting analytical results.

The assignment reference describes the source dataset, `superstore.csv`,
as containing **9,994 rows and 21 columns**.

## Project Objectives

1.  Analyze sales and profit trends over time.
2.  Create a monthly sales trend and a 12-month forecast.
3.  Classify orders as **Profit** or **Loss** using a Decision Tree
    model.
4.  Evaluate classification output using a confusion matrix and
    classification metrics.
5.  Segment customers into four groups using K-Means clustering.
6.  Present findings and business scenarios through Power BI visuals.

## Tools and Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Microsoft Power BI                  Data preparation, KPI cards,
                                      charts, forecast and dashboard

  Power Query Editor                  Data type checks and column
                                      transformations

  KNIME Analytics Platform            Classification and clustering
                                      workflows

  Decision Tree                       Predicting Profit/Loss status

  K-Means                             Customer segmentation

  CSV                                 Dataset input and export of
                                      workflow results
  -----------------------------------------------------------------------

## Dataset

**Input file:** `superstore.csv`

The assignment reference specifies 9,994 records and 21 columns. The
workflow uses fields such as Order Date, Order ID, Customer ID, Sales,
Profit, Quantity, Discount, Region, Category, Sub-Category, Segment and
Ship Mode.

> Add the dataset to your local project folder if redistribution is not
> permitted. This repository README does not include the dataset itself.

## Project Tasks

### Task 1 -- Trend Analysis and Forecasting (Power BI)

-   Import `superstore.csv` into Power BI.
-   Review the data in Power Query Editor and check column data types.
-   Convert `Order Date` to a date type.
-   Create an `Order Month` field from the order date.
-   Create a `ProfitStatus` field to classify records as Profit or Loss.
-   Build KPI cards for total Sales, total Profit and order count.
-   Visualize yearly sales and monthly sales trends.
-   Configure a 12-month forecast with seasonality 12 and a 95%
    confidence interval, as specified in the assignment.

### Task 2 -- Decision Tree Classification (KNIME)

The classification workflow follows these stages:

1.  **CSV Reader** -- Read the Superstore dataset.
2.  **Rule Engine** -- Create `ProfitStatus` using the Profit value.
3.  **Column Filter** -- Keep the selected input columns for modelling.
4.  **Table Partitioner** -- Split the data into training and testing
    partitions.
5.  **Decision Tree Learner** -- Train the classification model.
6.  **Decision Tree Predictor** -- Generate predictions for the test
    data.
7.  **Scorer** -- Compare actual and predicted classes and review the
    confusion matrix and classification statistics.
8.  **CSV Writer** -- Export the prediction results where required.

The model evaluation includes measures such as accuracy, precision,
recall, sensitivity and specificity, depending on the available Scorer
output.

### Task 3 -- Customer Clustering (KNIME)

The clustering workflow summarizes customer behaviour and groups
customers into four clusters.

Main stages:

1.  **GroupBy** -- Aggregate customer-level measures using Customer ID.
2.  **Column Renamer** -- Give the aggregated measures clear names.
3.  **Normalizer** -- Scale the selected measures using normalization.
4.  **k-Means** -- Create four customer clusters.
5.  **Denormalizer** -- Convert normalized measures back to their
    original scale.
6.  **GroupBy** -- Summarize the clusters using customer count and
    average measures.
7.  **Scatter Plot / Bar Chart** -- Visualize the customer groups.
8.  **CSV Writer** -- Export the customer-level cluster results.

The customer measures include total sales, total profit, order count and
average discount.

### Task 4 -- Prediction Reports and Business Insights (Power BI)

The final reporting stage uses the available prediction and
customer-cluster outputs for analysis.

The report includes analysis of:

-   ProfitStatus and loss-making orders.
-   Discount distribution and its relationship with Profit/Loss.
-   Key influencers associated with loss status.
-   Customer cluster summaries.
-   Sales and profit performance across customer groups.
-   Business scenarios for stock planning, discount policy and customer
    strategy.

## Workflow Overview

``` text
                         SUPERSTORE.CSV
                               |
                 +-------------+-------------+
                 |                           |
          POWER BI ANALYSIS             KNIME WORKFLOW
                 |                           |
          Data Preparation              CSV Reader
                 |                           |
          KPI Cards / Trends              Rule Engine
                 |                           |
          Monthly Forecast              Classification
                 |                           |
          Business Dashboard             Decision Tree
                                             |
                                          Scorer
                                             |
                                      Customer GroupBy
                                             |
                                         Normalizer
                                             |
                                          K-Means
                                             |
                                        Denormalizer
                                             |
                                     Cluster Summary
                                             |
                                         CSV Export
                                             |
                                    Power BI Reporting
```

## Key Business Scenarios

The dashboard presents three business decision areas:

1.  **Stock planning:** Review the monthly sales forecast and prepare
    inventory ahead of the expected high-demand months.
2.  **Discount policy:** Examine loss-making orders at higher discount
    levels and evaluate whether a discount cap would improve
    profitability.
3.  **Customer strategy:** Identify customer clusters with strong sales
    and positive profit, and review discounting for clusters with
    negative average profit.

The recommendations should be validated against the final dataset and
report outputs before being used for real business decisions.

## Repository Structure

A suggested GitHub folder structure is:

``` text
Superstore-Lab-Assessment-4/
│
├── README.md
├── dataset/
│   └── superstore.csv
│
├── PowerBI/
│   └── Superstore_Dashboard.pbix
│
├── KNIME/
│   └── Superstore_Analysis_Workflow/
│
├── exports/
│   ├── Predictions.csv
│   └── Customer_Clusters.csv
│
├── screenshots/
│   ├── powerbi-dashboard.png
│   ├── powerbi-analysis.png
│   └── knime-workflow.png
│
└── report/
    └── Lab_Assessment_4_Report.pdf
```

Adjust the filenames and folders to match the files actually included in
your repository. Do not upload private, restricted or unnecessarily
large source data files.

## How to Run

### Power BI

1.  Open the `.pbix` file in Power BI Desktop.
2.  If prompted, update the source path to the local location of
    `superstore.csv`.
3.  Apply the data transformations and refresh the data.
4.  Open the report pages to explore the KPI cards, trends, forecast and
    business analysis.

### KNIME

1.  Open KNIME Analytics Platform.
2.  Import or open the workflow folder.
3.  Update the CSV Reader and CSV Writer file paths to match your
    computer.
4.  Execute the workflow nodes in order.
5.  Review the Decision Tree, Scorer output, cluster summary and
    exported CSV files.

## Project Deliverables

-   Power BI report (`.pbix`).
-   KNIME workflow.
-   Prediction and customer-cluster CSV exports, where generated.
-   Screenshots of the dashboard and workflow.
-   Lab Assessment 4 report in PDF format.

## Author

**Aditya Kataria**\
**Roll Number:** 2601560012\
**Programme:** MCA

------------------------------------------------------------------------

*Academic practical project for Data Analysis using Power BI and KNIME.*
