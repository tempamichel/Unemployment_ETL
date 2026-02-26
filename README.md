# Unemployment Analytics ETL Pipeline

Project Overview

This project demonstrates an end-to-end ETL pipeline built using SQL Server Integration Services (SSIS) to transform raw unemployment data into a structured SQL Server star schema ready for analytics and Power BI reporting.

The pipeline loads raw CSV data into a staging table, processes dimension tables, and populates a fact table.



# Architecture

CSV File  
⬇  
SSIS Data Flow (Clean + Convert)  
⬇  
SQL Server Staging Table  
⬇  
Dimension Tables (Date, Geography, Demographics, Industry)  
⬇  
Fact Table (Unemployment Statistics)  
⬇  
Analytical Views (Optional)  
⬇  
Power BI Reporting Layer  



# Technologies Used

- SQL Server
- SSIS (SQL Server Integration Services)
- Star Schema Modeling
- Git / GitHub
- Power BI (planned reporting layer)


# Database Schema

 Dimensions
- dim_date
- dim_geography
- dim_demographics
- dim_industry

 Fact Table
- unemployment_statistics



# ETL Process Flow

1. Truncate staging table
2. Load CSV into staging
3. Insert missing dimension records
4. Insert fact records using foreign key relationships
5. Maintain referential integrity



# How to Run

1. Open solution in Visual Studio
2. Ensure SQL Server connection is configured
3. Execute SSIS package
4. Verify staging and dimension/fact loads
5. Connect Power BI to SQL Server



# Future Improvements
- Deploy to Azure Data Factory
- Add Power BI dashboard

## SSIS Package Execution

![Package Execution Success](package_execution_success.png)


# Author

Michel Tempa  
Business Intelligence Portfolio Project
