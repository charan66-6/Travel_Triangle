# ✈️ TravelTriangle Web Scraping & Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on collecting travel package information from **TravelTriangle** using web scraping and performing Exploratory Data Analysis (EDA) to understand travel package pricing, destination popularity, discounts, hotel ratings, and trip durations.

The project uses Python libraries such as Requests, BeautifulSoup, Pandas, NumPy, Matplotlib, Seaborn, and SciPy to extract, clean, analyze, and visualize travel package data.

## 🎯 Business Objectives

- Identify destinations with the highest number of available travel packages.
- Analyze average travel package prices across destinations.
- Identify destinations offering the best value for money.
- Understand the relationship between trip duration and package prices.
- Analyze the impact of hotel ratings on package prices.
- Identify destinations offering the highest discounts.
- Perform statistical tests to validate business observations.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Requests** – Sending HTTP requests to retrieve webpage content
- **BeautifulSoup** – Extracting travel package information from HTML
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **SciPy** – Statistical analysis and hypothesis testing
- **Jupyter Notebook** – Development environment

## 📊 Project Workflow

### 1. Web Scraping
- Scraped travel package information from TravelTriangle.
- Collected information from up to 60 listing pages.
- Extracted package names, destinations, trip duration, current prices, old prices, discounts, hotel ratings, and cities covered.
- Stored the scraped data in a CSV file.

### 2. Data Understanding
- Checked dataset dimensions and structure.
- Inspected data types and column information.
- Identified numerical and categorical variables.
- Generated descriptive statistics.

### 3. Data Cleaning
- Identified missing values.
- Handled missing values using median imputation for selected numerical columns.
- Checked duplicate records.
- Standardized destination, city, and package names.

### 4. Feature Engineering

Created additional features to support business analysis:

| Feature | Description |
|---|---|
| Price Difference | Difference between old and current prices |
| Price Per Day
