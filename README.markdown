# Sales Dashboard using Power BI

## Overview

This repository hosts a Power BI dashboard (`Power BI_Sales_Dashboard.pbix`) and a PowerPoint presentation (`Power BI_Sales_Dashboard_Summary.pptx`) for analyzing sales performance using two datasets: `sales_data_sample.csv` (raw data) and `sales_data_cleaned.csv` (preprocessed data). The dashboard provides interactive visualizations and key performance indicators (KPIs) to explore sales trends, product performance, and geographic insights. The presentation summarizes key findings for stakeholders.

## Datasets

The repository includes two datasets:

- `sales_data_sample.csv`: Raw sales transaction data with the following key columns:
  - **ORDERNUMBER**: Unique order identifier
  - **QUANTITYORDERED**: Number of items ordered
  - **PRICEEACH**: Price per unit
  - **SALES**: Total sales amount (QUANTITYORDERED \* PRICEEACH)
  - **ORDERDATE**: Date of the order
  - **STATUS**: Order status (e.g., Shipped, Cancelled)
  - **QTR_ID**, **MONTH_ID**, **YEAR_ID**: Time dimensions
  - **PRODUCTLINE**: Product category (e.g., Motorcycles, Classic Cars)
  - **MSRP**: Manufacturer's suggested retail price
  - **CUSTOMERNAME**, **COUNTRY**, **TERRITORY**: Customer and geographic details
  - **DEALSIZE**: Size of the deal (Small, Medium, Large)
- `sales_data_cleaned.csv`: Preprocessed version of the dataset, used by the Power BI dashboard. Assumed to have the same columns as `sales_data_sample.csv` with cleaned or transformed data (e.g., removed duplicates, formatted dates, or calculated fields).

## Repository Contents

- `sales_data_sample.csv`: Raw dataset.
- `sales_data_cleaned.csv`: Cleaned dataset used by the Power BI dashboard.
- `Power BI_Sales_Dashboard.pbix`: Power BI dashboard with interactive visualizations and KPIs.
- `Power BI_Sales_Dashboard_Summary.pptx`: PowerPoint presentation summarizing dashboard insights.

## Power BI Dashboard (`Power BI_Sales_Dashboard.pbix`)

### Features

The dashboard is divided into three pages:

1. **Overview**:
   - **KPIs**: Total Sales, Profit, Profit Margin, Order Count, Average Deal Size.
   - **Visuals**:
     - Bar chart: Sales by `PRODUCTLINE`.
     - Map: Sales by `COUNTRY` with bubble size by `SALES` and color by `Order Count`.
   - **Slicers**: Filter by `YEAR_ID`, `QTR_ID`, `PRODUCTLINE`, `COUNTRY`, `DEALSIZE`.
2. **Product & Region Analysis**:
   - **Matrix**: Sales by `PRODUCTLINE` and `TERRITORY`.
   - **Stacked Bar Chart**: Profit by `PRODUCTLINE` and `DEALSIZE`.
   - **Slicers**: Filter by `YEAR_ID`, `CUSTOMERNAME`, `STATUS`.
3. **Time-Series Analysis**:
   - **Line Chart**: Sales trend over time by `PRODUCTLINE`.
   - **Area Chart**: Profit trend over time.
   - **KPI**: Year-over-Year (YoY) Sales Growth.

### DAX Measures

Key calculations in the dashboard include:

- **Total Sales**: `SUM('sales_data_cleaned'[SALES])`
- **Profit**: `SUM('sales_data_cleaned'[SALES]) - SUM('sales_data_cleaned'[QUANTITYORDERED] * 'sales_data_cleaned'[MSRP])`
- **Profit Margin**: `DIVIDE([Profit], [Total Sales], 0) * 100`
- **Order Count**: `DISTINCTCOUNT('sales_data_cleaned'[ORDERNUMBER])`
- **Average Deal Size**: `DIVIDE([Total Sales], [Order Count], 0)`
- **YoY Sales Growth**:

  ```DAX
  VAR CurrentYearSales = [Total Sales]
  VAR PreviousYearSales = CALCULATE([Total Sales], PREVIOUSYEAR('sales_data_cleaned'[ORDERDATE]))
  RETURN
  DIVIDE(CurrentYearSales - PreviousYearSales, PreviousYearSales, 0) * 100
  ```

### Setup Instructions

1. **Install Power BI Desktop**: Download for free from Microsoft Power BI.
2. **Clone the Repository**:

   ```bash
   git clone https://github.com/your-username/sales-dashboard.git
   ```
3. **Open the Dashboard**:
   - Launch Power BI Desktop.
   - Open `Power BI_Sales_Dashboard.pbix`.
   - Ensure `sales_data_cleaned.csv` is in the same directory for data refresh (falls back to `sales_data_sample.csv` if needed).
4. **Interact with the Dashboard**:
   - Use slicers to filter by year, product line, country, etc.
   - Navigate between pages using buttons (Overview, Product & Region, Time-Series).
   - Right-click on visuals (e.g., customer names) for drillthrough details.

## PowerPoint Presentation (`Power BI_Sales_Dashboard_Summary.pptx`)

### Slide Structure

The presentation summarizes the dashboard insights in 8 slides:

1. **Title Slide**: Sales Performance Dashboard (2003–2005).
2. **Key Metrics Overview**: Displays Total Sales, Profit, Profit Margin, Order Count, and Average Deal Size.
3. **Sales by Product Line**: Bar chart showing sales distribution by `PRODUCTLINE`.
4. **Geographic Performance**: Map highlighting sales by `COUNTRY`.
5. **Time-Series Analysis**: Line chart of sales trends over time.
6. **Interactivity Features**: Describes slicers, drillthrough, and navigation.
7. **Key Insights and Recommendations**: Highlights top products, regions, and strategies (e.g., focus on Classic Cars, Q4 promotions).
8. **Conclusion**: Summarizes benefits and next steps for stakeholders.

### Setup Instructions

1. **Open the Presentation**:
   - Use Microsoft PowerPoint (desktop or online via office.com).
   - Open `Power BI_Sales_Dashboard_Summary.pptx`.
2. **View and Edit**:
   - Review slides for stakeholder presentations.
   - Update text or visuals as needed using PowerPoint’s editing tools.

## Usage

- **Dashboard**: Use `Power BI_Sales_Dashboard.pbix` in Power BI Desktop to explore sales data interactively. Filter by year, product, or region to uncover insights.
- **Presentation**: Use `Power BI_Sales_Dashboard_Summary.pptx` for stakeholder meetings to communicate key findings and recommendations.
- **Data Updates**:
  - The dashboard uses `sales_data_cleaned.csv` by default. Update this file with new data and refresh in Power BI Desktop.
  - `sales_data_sample.csv` is included for reference or fallback.

## Requirements

- **Power BI Desktop**: Free, available for Windows.
- **Microsoft PowerPoint**: Desktop version or free PowerPoint Online (via Microsoft 365 account).
- **CSV Files**: Ensure `sales_data_cleaned.csv` and `sales_data_sample.csv` are accessible for data refresh.

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a new branch: `git checkout -b feature/your-feature`.
3. Make changes (e.g., update visuals, add slides, enhance data cleaning).
4. Commit: `git commit -m "Add your feature"`.
5. Push: `git push origin feature/your-feature`.
6. Open a pull request.

## License

This project is licensed under the MIT License. See LICENSE for details.

## Contact

For questions or feedback, contact \[rathodyashajay01@gmail.com\] or open an issue on GitHub.