# Web Scraping & Data Engineering | Assignments 3 and 4

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/BeautifulSoup-Web%20Scraping-green" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter" />
</p>

## Overview

This repository contains my **Web Scraping and Data Engineering Assignments (Assignment 3 & 4)**, developed using Python.

The project focuses on extracting real-world information from multiple websites, transforming raw web data into structured datasets, performing data cleaning and preprocessing, and storing the processed information in CSV files and PostgreSQL databases through Supabase.

It demonstrates practical applications of web scraping, data manipulation, data validation, and database integration using Python-based tools.

## Project Objectives

- Extract structured information from different websites.
- Understand HTML elements and web page structures.
- Automate data collection using Python.
- Clean and preprocess raw datasets.
- Handle missing values and duplicate records.
- Convert data into appropriate numerical and categorical formats.
- Export cleaned datasets into CSV files.
- Integrate structured data with PostgreSQL using Supabase.
- Validate database operations through SQL queries.

## Assignments & Tasks

### Assignment 3

| Task | Dataset / Domain |
|---|---|
| 01 | Used Cars |
| 02 | Watches for Men |
| 03 | Smart Televisions |
| 04 | Hotels in Chennai |
| 05 | Bike Rentals |
| 06 | 5G Mobile Phones |
| 07 | Second-Hand Furniture |
| 08 | Best-Selling Books |

### Assignment 4

The assignment further develops the web scraping and data engineering workflow across the following domains:

- Used Cars
- Watches for Men
- Smart TVs Under ₹30,000
- Hotels in Chennai
- Bike Rentals
- 5G Mobile Phones
- Smart Televisions
- Best-Selling Books

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Requests | Sending HTTP requests |
| BeautifulSoup | HTML parsing and web scraping |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| SQLAlchemy | Database connectivity |
| PostgreSQL | Relational database |
| Supabase | Cloud database platform |
| Jupyter Notebook | Development and execution environment |

## Data Engineering Workflow

The project follows a structured data processing pipeline:

1. **Data Extraction:** Retrieve website content using HTTP requests.
2. **HTML Parsing:** Extract relevant information using BeautifulSoup.
3. **Data Collection:** Organize extracted records into Python lists and Pandas DataFrames.
4. **Data Cleaning:** Identify and handle missing values and duplicate records.
5. **Data Transformation:** Convert columns into appropriate data types and standardize column names.
6. **Data Storage:** Export processed datasets into CSV files.
7. **Database Loading:** Load structured datasets into PostgreSQL using SQLAlchemy and Supabase.
8. **Data Validation:** Verify stored records using SQL queries.

## Project Structure

```text
Web-Scraping-and-Data-Engineering-Assignments/
│
├── Assignment-3.ipynb
├── Assignment-4.ipynb
│
├── datasets/
│   ├── task_data.csv
│   ├── flipkart_tvs.csv
│   ├── flipkart_books.csv
│   ├── flipkart_mobiles.csv
│   └── bikes.csv
│
├── README.md
└── requirements.txt
```

*Note: The datasets folder contains exported CSV files when generated and added to the repository.*

## Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/USERNAME/REPOSITORY-NAME.git
```

**2. Navigate to the project directory**

```bash
cd REPOSITORY-NAME
```

**3. Install the required libraries**

```bash
pip install requests beautifulsoup4 pandas matplotlib sqlalchemy psycopg2-binary
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the required assignment notebook and execute the cells.

## Database Integration

The project uses PostgreSQL through Supabase for cloud-based data storage.

SQLAlchemy is used to establish database connections and load processed Pandas DataFrames into database tables.

Database operations include:

- Creating database tables.
- Inserting structured datasets.
- Retrieving stored records.
- Checking the number of records.
- Validating successful data loading.

**Security:** Database credentials should be provided securely through environment variables or password prompts. Never publish passwords, API keys, or database credentials in the repository.

## Key Learning Outcomes

Through these assignments, I gained practical experience in:

- Python-based web scraping.
- HTML structure analysis and parsing.
- Data extraction from multiple websites.
- Data cleaning and preprocessing.
- Pandas DataFrame operations.
- CSV file handling.
- SQL and PostgreSQL integration.
- Cloud database connectivity using Supabase.
- Building an end-to-end data extraction and storage workflow.

## Important Note

Website structures and scraping permissions may change over time. Scraping should respect each website's terms of service, robots.txt policies, and applicable data protection requirements.

## Author

**Indra Reddy**

B.Tech | Computer Science

**Project:** Web Scraping & Data Engineering

**Assignments:** 03 & 04

---

<p align="center">
  <b>Built with Python | Learning through Practical Data Engineering</b>
</p>
