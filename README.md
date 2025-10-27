# 📊 MRC Commission Tracker

**Processes and analyzes recurring commission data to identify payment trends, forecast due dates, and support revenue tracking.**

---

## 🧩 Overview

This project automates the review of **Monthly Recurring Charge (MRC)** CSV files to determine which customer accounts must make their next payment within a given month to ensure the company receives **full commission**.

The script consolidates multiple monthly CSVs, filters active accounts, calculates upcoming MRC payment milestones, and exports results to a single Excel workbook for easy review and reporting.

---

## ⚙️ Features

- 🔄 **Automated Data Loading:** Reads and processes all MRC CSV files in the working directory.  
- 🧼 **Data Cleaning:** Standardizes brand names and removes deactivated or zero-commission accounts.  
- 📅 **Payment Forecasting:** Calculates 2nd, 3rd, and 4th MRC payment dates based on the initial payment date.  
- 📈 **Commission Tracking:** Identifies accounts due for payment within the current or target month.  
- 📊 **Excel Export:** Creates a consolidated workbook (`combined_mrc_sheets.xlsx`) with separate sheets for each stage and month.  

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python 3.x |
| Data Processing | `pandas`, `numpy`, `re`, `calendar` |
| Visualization / Reporting | `xlsxwriter`, `matplotlib` |
| Machine Learning (planned extension) | `sklearn` (`MLPClassifier`) |
| Environment | Google Colab or local Python runtime |

---

## 🧠 Workflow Summary

```mermaid
flowchart TD
A[Read CSV files from directory] --> B[Filter active, commission-eligible accounts]
B --> C[Calculate next MRC payment milestones]
C --> D[Flag accounts due for current month]
D --> E[Export processed dataframes to Excel workbook]
E --> F[Review dashboard-ready outputs]
