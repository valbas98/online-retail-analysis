# online-retail-analysis
Sales and customer analysis using PostgreSQL and the Online Retail dataset
# Online Retail Sales Analysis

## Project overview

This project explores sales data from a UK-based online retail
company using PostgreSQL.

The main goal is to understand sales performance, customer
activity and purchasing patterns, as well as identify potential
data quality issues.

## Dataset

The dataset contains transactions from December 2010
to December 2011.

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)

CSV file: [Online Retail Dataset](https://github.com/dbdmg/data-science-lab/blob/master/datasets/online_retail.csv)

The dataset contains 8 columns:

| Column | Description |
|---|---|
| invoice_no | Invoice number |
| stock_code | Product code |
| description | Product description |
| quantity | Number of units |
| invoice_date | Date and time of the transaction |
| unit_price | Price per unit in GBP |
| customer_id | Customer identifier |
| country | Customer's country |

## Tools

- PostgreSQL
- pgAdmin 4
- SQL

## Business questions

- What is the total sales amount?
- What percentage of records have missing customer IDs?
- What percentage of invoice numbers are marked as cancelled?
- Which countries generate the highest sales?
- Which products are the most popular?
- How do sales change over time?

## Data preparation

The original CSV file was imported into a table called
`retail_raw`.

All columns were initially stored as text to preserve
the original data.

A view called `retail_clean` was created to prepare
the data for analysis.

The following changes were made:

- Converted quantity to integer.
- Converted unit price to numeric.
- Converted invoice date to timestamp.
- Removed leading and trailing spaces from converted fields.
- Converted empty strings to null before type conversion.
- Kept product, invoice and customer identifiers as text.

## Data quality

- 24.93% of records have a missing customer ID.
- 3,836 unique invoice numbers are marked as cancelled.
- Cancelled invoice numbers represent 14.81% of all
  unique invoice numbers.

Records with missing customer IDs were retained for sales
analysis because they still contain transaction information.

## Sales overview

The following metrics were calculated after excluding
invoice numbers starting with 'C'.

| Metric | Value |
|---|---:|
| Total quantity | 5,454,024 |
| Total sales | £10,644,560.42 |
| Average unit price per invoice line | £3.85 |
| Average invoice line value | £19.99 |

## SQL files

| File | Description |
|---|---|
| [01_create_table.sql](sql/01_create_table.sql) | Create the raw table |
| [02_data_cleaning.sql](sql/02_data_cleaning.sql) | Prepare data for analysis |
| [03_data_quality.sql](sql/03_data_quality.sql) | Check data quality |
| [04_sales_overview.sql](sql/04_sales_overview.sql) | Calculate sales metrics |

## How to run the project

1. Download the CSV file from the dataset link above.
2. Create a PostgreSQL database called `online_retail`.
3. Run `01_create_table.sql` to create the raw table.
4. Import the CSV file into `public.retail_raw` using pgAdmin.
5. Run `02_data_cleaning.sql` to create the cleaned view.
6. Run the remaining SQL files in numerical order.

## Limitations

- December 2011 is incomplete, as the dataset ends
  on December 9.
- Missing customer IDs limit customer-level analysis.
- The percentage of cancelled invoice numbers does not
  represent the percentage of original orders returned.
- Sales figures do not represent profit.
- Additional checks for unusual prices, quantities and
  non-sales transactions are planned.
