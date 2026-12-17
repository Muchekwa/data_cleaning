# Data Cleaning with SQL

## Overview
This project demonstrates data management using SQL (Structured Query Language), the standard language for querying and managing data in relational databases. It focuses on cleaning a dataset collected from various sources so that it is accurate, consistent and ready for analysis and machine learning model training.

## Why Data Cleaning Matters
Data collected from different sources is rarely perfect. It is often:
- **Inaccurate:** typos, inconsistent spellings and wrong formats
- **Incomplete:** missing or null values
- **Duplicated:** the same record appearing more than once

Training a model on data like this leads to biased, unreliable results. Cleaning the data first helps ensure the model learns from accurate, representative information, so its predictions can be trusted.

## ETL vs ELT
Before data can be cleaned, it has to be collected and loaded. There are two common approaches:

| | ETL (Extract, Transform, Load) | ELT (Extract, Load, Transform) |
|---|---|---|
| **Order** | Data is extracted, cleaned and transformed, then loaded into the destination | Data is extracted and loaded raw into the destination, then transformed there |
| **Where transformation happens** | In a separate processing tool or server | Inside the database or data warehouse itself |
| **Best for** | Smaller datasets and strict data quality rules before storage | Large datasets and modern cloud warehouses |

This project follows an **ELT-style approach**: the raw data is loaded into MySQL first, and SQL is then used to clean and transform it inside the database. A staging table keeps the original raw data untouched.

## Cleaning Steps
1. **Created a staging table** to work on a copy and keep the raw data safe
2. **Removed duplicates** by identifying repeated records
3. **Standardized the data** by fixing inconsistent text, spacing and formats
4. **Handled null and blank values** by converting empty strings and text "NULL" values to real nulls and dealing with missing data
5. **Removed unnecessary rows and columns** that were not useful for analysis

## Tools Used
- MySQL
- SQL (CTEs, window functions, joins, string functions)
- Git and GitHub for version control

## Project Structure
```
data_cleaning/
├── 01_create_staging.sql
├── 02_remove_duplicates.sql
├── 03_standardize_data.sql
├── 04_handle_nulls.sql
└── README.md
```

## Key Takeaways
- Always work on a copy of the raw data
- Clean data leads to more accurate and fairer model results
- SQL is a powerful tool for preparing data before analysis or machine learning

## Author
Nemudivhiso Mutshekwa | nemudivhisomuche@gmail.com
