# Superstore Sales & Profit Dashboard

A Power BI project that cleans and visualizes US Superstore sales, profit, and shipping data from 2014 to 2017.

[38fc82b9-6dc3-4830-a225-5fe394b691b6.jpeg]

## Dataset

- File: `Sample - Superstore.csv`
- Main columns: `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Segment`, `Country`, `City`, `State`, `Postal Code`, `Region`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`

## Data Cleaning (Power Query)

- Removed the unnecessary `Row ID` column
- Padded 449 4-digit `Postal Code` values to 5 digits using `Text.PadStart`
- Trimmed trailing whitespace from 16 `Product Name` rows
- Set the correct data types (`Date`, `Text`, `Decimal`, `Whole Number`) and geographic categories
- Added a calculated `Shipping Days` column (`Ship Date - Order Date`)

## Dashboard

- Total Sales (`$2.30M`), Total Profit (`$286.40K`), Profit Margin (`12.47%`), Total Orders, and Avg Shipping Days (`3.96`)
- Sales & Profit over time (`Year` & `Quarter`)
- Sales & Profit by `Sub-Category`
- Sales by `Segment`
- `Year`, `Region`, and `Segment` slicers

## Tools

- Power BI Desktop
- Power Query & DAX
- Git & GitHub

## Repository Structure

```text
├── Sample - Superstore.csv
├── Superstore-Sales-Dashboard.zip
├── 38fc82b9-6dc3-4830-a225-5fe394b691b6.jpeg
└── README.md
