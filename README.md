# Layoffs-SQL-Project
Data Cleaning and Exploratory Data Analysis on Global Layoffs dataset using MySQL.

# Global Layoffs Data Cleaning & Exploratory Data Analysis (MySQL)

## 📌 Project Overview
This project focuses on cleaning raw global layoffs data (`layoffs.csv`) and performing Exploratory Data Analysis (EDA) using **MySQL**. The goal is to transform messy, raw corporate layoff records into a structured, reliable dataset and uncover key workforce reduction trends across companies, industries, countries, and years.

---

## 📂 Repository Structure
* **`layoffs.csv`** – Raw dataset containing global company layoff records.
* **`1_data_cleaning.sql`** – SQL script for creating staging tables, removing duplicates, standardizing text/dates, handling null values, and dropping unnecessary columns.
* **`2_exploratory_data_analysis.sql`** – SQL queries exploring total layoffs, rolling monthly totals, company-wise rankings, and industry/country impact.

---

## 🧹 Part 1: Data Cleaning (`1_data_cleaning.sql`)
To preserve the integrity of the original dataset, all cleaning operations were performed on staging tables (`layoffs_staging` and `layoffs_staging2`):
1. **Duplicate Removal:** Used `ROW_NUMBER()` with `PARTITION BY` across all key columns to identify and delete exact duplicate entries.
2. **Data Standardization:**
   * Trimmed extra whitespace from company names using `TRIM()`.
   * Standardized inconsistent industry labels (e.g., grouping variations of `Crypto` into a single standard category).
   * Cleaned trailing punctuation in country names (e.g., `United States.` → `United States`).
   * Converted text-formatted dates into standard MySQL `DATE` format using `STR_TO_DATE()`.
3. **Handling Null & Blank Values:** Populated missing `industry` values using self-joins on matching company and location records, and removed rows where both `total_laid_off` and `percentage_laid_off` were null.
4. **Column Cleanup:** Dropped temporary helper columns (`row_num`) to finalize the production-ready table.

---

## 📊 Part 2: Exploratory Data Analysis (`2_exploratory_data_analysis.sql`)
Using the cleaned dataset, SQL queries were executed to analyze:
* **Scale of Layoffs:** Maximum single-day layoffs and companies with 100% workforce layoffs (`percentage_laid_off = 1`).
* **Top Impacted Entities:** Total layoffs grouped by company, industry, country, and funding stage.
* **Time-Series & Rolling Totals:** Year-over-year layoff trends and month-by-month cumulative rolling totals using CTEs and window functions (`SUM() OVER()`).
* **Top Companies per Year:** Ranked the top 5 companies with the highest layoffs each year using `DENSE_RANK()`.

---

## 🛠️ Tools & SQL Concepts Used
* **Database:** MySQL
* **Key Techniques:** Common Table Expressions (CTEs), Window Functions (`ROW_NUMBER`, `DENSE_RANK`, `SUM() OVER`), Self-Joins, Aggregate Functions, Date Formatting (`STR_TO_DATE`), and String Manipulation (`TRIM`, `TRAILING`).
