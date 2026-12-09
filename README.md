# 💳 UPI Transactions Analysis Dashboard (Excel)

An interactive, end-to-end **Microsoft Excel Dashboard** analysing **5,02,887 UPI transactions** worth **₹44.25 Crore**. Designed as a single-screen executive overview, this dashboard enables dynamic slicing across cities, UPI apps, customer demographics, and merchants to uncover payment trends, bank performance, peak transaction windows, and fraud patterns.

![UPI Transactions Dashboard](upi_dashboard.png)

---

## 🎯 Project Objectives
- Track core UPI performance metrics—transaction volume, total value (INR), cashback distributed, success rate, and suspected fraud cases—in one unified view.
- Identify market share across major UPI platforms (PhonePe, Google Pay, Paytm, Amazon Pay, BHIM, Cred Pay, and WhatsApp Pay).
- Analyse state-wise, bank-wise, and transaction-type spending behaviour.
- Pinpoint peak transaction hours and high-activity days of the week using time-series and heatmap analysis.

---

## 📂 Dataset Overview
- **Size:** 5,02,887 rows × 22 columns (1-month sample dataset — May 2026)
- **Key Fields:**
  - **Transaction Details:** `Transaction_ID`, `Transaction_Date`, `Transaction_Time`, `Transaction_Type`, `Payment_Mode`, `Status`, `Failure_Reason`
  - **Financial Metrics:** `Amount (INR)`, `Cashback (INR)`, `Transaction_Fee`
  - **Platform & Banking:** `UPI_App`, `Bank_Name`, `Device`
  - **Customer & Merchant:** `Customer_ID`, `Age_Group`, `Gender`, `State`, `City`, `Merchant_Name`, `Merchant_Category`
  - **Risk & Fraud:** `Risk_Score`, `Is_Suspected_Fraud`

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Transactions** | `5,02,887` |
| **Total Amount (INR)** | `₹ 44.25 Cr` |
| **Total Cashback (INR)** | `₹ 34.63 L` |
| **Success Rate** | `91.00%` |
| **Suspected Fraud** | `17,089` |

---

## 📈 Dashboard Features & Visualizations
- **Interactive Filter Panel:** Multi-column slicers for **City**, **UPI App**, **Gender**, and **Merchant Name**, linked across all Pivot Tables via Report Connections.
- **Transactions Amount Over Time (Daily):** Area + Line combo chart tracking daily spend fluctuations from Day 1 to Day 31.
- **Transactions by UPI App:** Donut chart paired with a dynamic percentage breakdown table.
- **Transactions by Status:** Donut chart monitoring Success, Failed, Pending, and Refunded transaction splits.
- **Transactions Amount by State:** Filled India Map paired with a conditionally formatted state-wise ranking table.
- **Transactions Amount by Bank:** Horizontal bar chart comparing transaction value across leading Indian banks.
- **Transactions Amount by Transaction Type:** Breakdown across P2M, P2P, Bill Payment, Online Shopping, Recharge, Subscription, and Wallet Transfer.
- **Transactions Amount by Hour:** Column chart highlighting hourly transaction volume across the 24-hour cycle.
- **Transactions Amount by Hour & Day (Heatmap):** Conditional-formatting matrix mapping spend intensity across all 7 days and 24 hours.

---

## 🔍 Key Insights
- **UPI App Dominance:** **PhonePe** leads the market with **49.8%** of transactions, followed by **Google Pay (21.3%)** and **Paytm (14.3%)**—together accounting for over **85%** of total volume.
- **Transaction Types:** **Person-to-Merchant (P2M)** payments dominate at **₹18.88 Cr** (~43% of total value), more than double **P2P transfers (₹8.77 Cr)**, followed by **Bill Payments (₹6.17 Cr)**.
- **Top States:** **Maharashtra (₹4.54 Cr)**, **Karnataka (₹4.51 Cr)**, and **Delhi (₹4.48 Cr)** record the highest transaction values, while **Kerala (₹0.14 Cr)** is significantly lower in this sample.
- **Leading Banks:** **HDFC Bank (₹5.89 Cr)** and **SBI (₹5.84 Cr)** lead bank-wise transaction value, closely followed by **Kotak Mahindra Bank (₹5.58 Cr)** and **Canara Bank (₹5.52 Cr)**.
- **Peak Activity Windows:** Spend builds steadily from **09:00**, sees a midday lift around **12:00**, and peaks sharply during evening hours (**17:00–20:00**), with the highest intensity at **19:00**—especially on **Fridays and Saturdays**.
- **Reliability & Fraud:** While **91.00%** of transactions succeed (**7.0%** failed, **2.0%** pending), **17,089 transactions (~3.4%)** are flagged as suspected fraud, highlighting an area for targeted risk-score monitoring.

---

## 🛠️ Tools & Excel Techniques Used
- **Microsoft Excel**
- **Excel Tables (`Ctrl + T`)** for dynamic range management
- **Pivot Tables & Pivot Charts** with multi-slicer **Report Connections**
- **Feature Engineering:** Extracted `Day` names (`TEXT(date, "dddd")`) and day numbers (`DAY()`) for time-series and heatmap analysis
- **Indian Currency Formatting:** Custom number scaling and formatting (`₹ #,##0.00 "Cr"` and `₹ #,##0.00 "L"`)
- **Dynamic Linked Pictures (`image_matrix` sheet):** Used for aligned percentage tables, state rankings, and the day-hour heatmap
- **Conditional Formatting:** 3-colour scales and custom `;;;` formatting to hide raw numbers inside the heatmap

---

## 🗂️ Workbook Structure
- `dashboard` — Final interactive single-screen dashboard
- `raw_data_upi` — Cleaned dataset converted to an Excel Table with derived date columns
- `pivot_tables` — Backend Pivot Tables and helper tables driving all KPIs and charts
- `image_matrix` — Formatted dynamic tables linked as live pictures on the dashboard

---

## 🚀 How to Use
1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** (Excel 2019 / Office 365 recommended for Filled Map support).
3. Use the **Filter Panel** on the left to slice the dashboard by City, UPI App, Gender, or Merchant Name.
4. Click the clear-filter icon on any slicer to reset the view.

---
