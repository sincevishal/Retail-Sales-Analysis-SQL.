# Retail Sales Analysis Using PostgreSQL

## Project Overview

This project explores a retail sales dataset using **PostgreSQL**. It
demonstrates how SQL can be used to inspect data, check for missing
values, explore transactions, and answer business questions about sales,
customers, product categories, and order timing.

The project is intended as a beginner-to-intermediate SQL portfolio
project.

## Tools and Technologies

-   **Database:** PostgreSQL
-   **Language:** SQL
-   **Dataset format:** CSV
-   **Key SQL concepts:** `SELECT`, `WHERE`, aggregate functions,
    `GROUP BY`, `ORDER BY`, `COUNT(DISTINCT)`, `CASE`, Common Table
    Expressions (CTEs), and window functions (`RANK()`).

## Dataset

The SQL script expects a table named `retail_sales` with the following
columns:

  Column              Description
  ------------------- ----------------------------------------------------------
  `transactions_id`   Unique transaction identifier and primary key
  `sale_date`         Date of the sale
  `sale_time`         Time of the sale
  `customer_id`       Customer identifier
  `gender`            Customer gender recorded in the dataset
  `age`               Customer age
  `category`          Product category
  `quantiy`           Quantity sold (column name as written in the source SQL)
  `price_per_unit`    Price per unit
  `cogs`              Cost of goods sold
  `total_sale`        Total sale amount for the transaction

> **Note:** The source SQL uses the column name `quantiy` (misspelled).
> Queries must use that exact name unless the column is renamed in both
> the table and the queries.

## Project Workflow

### 1. Create and inspect the table

The script defines the `retail_sales` table and includes a query to view
its records.

### 2. Data cleaning checks

The script: - Counts the records. - Checks for rows with missing values
in important columns. - Includes a `DELETE` statement to remove rows
where specified fields are `NULL`.

**Important:** Review the data and make a backup before running the
`DELETE` statement. Deleting rows is permanent unless you use a
transaction and roll it back.

### 3. Data exploration

The script counts: - Total sales records. - Distinct customers.

### 4. Business analysis

The script contains 10 business questions and corresponding SQL queries:

1.  Retrieve all transactions made on `2022-11-05`.
2.  Retrieve Clothing transactions in November 2022 where quantity is at
    least 4.
3.  Calculate total sales and order count for each category.
4.  Calculate the average customer age for purchases in the Beauty
    category.
5.  Find transactions with a total sale greater than 1,000.
6.  Count transactions by gender within each category.
7.  Find the best-selling month by average sale in each year, using
    `RANK()`.
8.  Identify the top five customers by total sales.
9.  Count unique customers in each product category.
10. Classify orders into Morning, Afternoon, and Evening shifts and
    count orders in each shift.

## How to Run the Project

1.  Install PostgreSQL and open a SQL client such as pgAdmin or DBeaver.
2.  Create a database for the project.
3.  Import the retail sales CSV into a table named `retail_sales`, or
    create the table using the schema in the SQL script and then import
    the data.
4.  Check that the imported column names and data types match the table
    definition.
5.  Open the SQL file and run the statements in order.
6.  Review each result set and compare it with the business question in
    the comments.

## Repository Files

A suggested repository structure:

``` text
Retail-Sales-Analysis-SQL/
├── README.md
├── Retail Sales Analysis sql qurey.sql
└── retail_sales.csv
```

Add the CSV file to the repository only if you have permission to share
the dataset.

## Skills Demonstrated

-   PostgreSQL table creation and data inspection
-   Identifying missing values
-   Filtering records with `WHERE`
-   Aggregation with `SUM()`, `AVG()`, and `COUNT()`
-   Grouping and sorting results
-   Counting distinct customers
-   Conditional logic with `CASE`
-   Common Table Expressions (CTEs)
-   Ranking results with window functions

## Notes and Limitations

-   The SQL file is a learning/practice script, not a production-ready
    database deployment.
-   The source script appears to contain a duplicated/incomplete
    `CREATE TABLE` fragment near the beginning. Review and correct that
    section before executing the full script from top to bottom.
-   The `DELETE` statement removes rows containing `NULL` values in the
    listed fields. Consider whether deletion is appropriate for the
    analysis before running it.
-   The shift definition in the script is: Morning before 12:00,
    Afternoon from hour 12 through 17, and Evening after 17:00.
-   The monthly ranking is based on **average transaction value**, not
    total monthly revenue.

## Future Improvements

-   Add monthly and yearly revenue comparisons.
-   Analyse profit by category using `total_sale - cogs`.
-   Add customer segmentation and repeat-purchase analysis.
-   Use joins if additional customer or product tables become available.
-   Add indexes and compare query performance with `EXPLAIN ANALYZE`.
-   Include screenshots or exported result tables to document findings.

## Author

**Vishal Chauhan**\
Aspiring Database Developer \| PostgreSQL \| SQL
For more content on SQL, data analysis, and other data-related topics, make sure to follow me on social media
- **Linkedin**:https://www.linkedin.com/feed/

------------------------------------------------------------------------

*This project was created for SQL practice and portfolio development.*
