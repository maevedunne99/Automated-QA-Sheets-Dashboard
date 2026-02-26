# Automated QA Dashboard Pipeline

## Overview
This notebook automates the extraction, analysis, and visualization of quality review data directly within Google Sheets. It takes raw, row-level analyst performance data and transforms it into a fully formatted, interactive dashboard tab — all via Python and the Google Sheets API.

## The Process
This pipeline executes the following workflow:

1. **Authentication & Data Ingestion:** Connects securely to Google Drive (optimized for Google Colab) and pulls raw task review data using `gspread`.
2. **Data Transformation & KPI Calculation:** 
   * Pivots the data to compare "Approved" vs. "Revised" statuses across Level 1 and Level 2 reviews.
   * Calculates critical metrics including **L1 Coverage %**, **Final Quality %**, and **Revised Delta** (identifying missed errors).
3. **Team Aggregation:** Rolls up individual analyst metrics into team-wide totals and flags "Quality Regression Signals."
4. **Data Export:** Automatically creates (or overwrites) summary tabs (`Analyst_Summary` and `Team_Summary`) in the target Google Sheet.
5. **Automated Dashboard Generation:** 
   * Generates a fresh `Dashboard` tab with formatted KPI tiles.
   * Injects four automated charts: Workload Distribution, Level 2 Quality, Level 1 Coverage, and L1 vs L2 Quality Regression.
   * Applies conditional formatting, resizes rows, hides gridlines, and stamps the dashboard with a localized "Last Updated" timestamp.

## Setup Instructions for GitHub Users
If you are cloning this repository to run yourself:
* Ensure you are running this in **Google Colab** to easily utilize the `google.colab.auth` library.
* Update the `spreadsheet_key` in the ingestion cell to point to your own Google Sheet.
* Your source sheet must contain the following columns: `Analyst`, `Review_Result`, `Review_Level_1`, and `Review_Level_2`.

## 📌 Note on the QA Model
> The model reflects a real-world QA process where work is reviewed across escalating tiers, and higher-tier reviews override earlier evaluations.
