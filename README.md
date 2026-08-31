# Prism Insurance - Sales & Claims Data Analysis Dashboard

## 📌 Project Overview
This project presents an interactive **Power BI Dashboard** created for **Prism Insurance Pvt. Ltd.** to analyze policy performance, customer demographics, and claim resolution distributions. The objective is to transform raw insurance data into actionable business intelligence that helps stakeholders track revenue, optimize risk assessment, and monitor claim settlement efficiency.

---

## 📊 Key Insights & Summary Metrics

- 💵 **Financial Overview:**
  - **Total Premium Generated:** `$5.98M`
  - **Total Coverage Amount:** `$600.55M`
  - **Total Claims Amount:** `$16.91M`

- 📋 **Policy Performance by Premium Revenue:**
  1. **Travel Insurance:** `$2.5M` (Leading revenue contributor)
  2. **Health Insurance:** `$1.2M`
  3. **Auto Insurance:** `$1.0M`
  4. **Life Insurance:** `$0.7M`
  5. **Home Insurance:** `$0.6M`

- 👥 **Demographic Insights:**
  - **Age Group Breakdown:** Highest claim amounts are concentrated among **Adults ($8.8M)** and **Elders ($6.4M)**, followed by **Young Adults ($1.7M)**.
  - **Gender Split:** Balanced distribution with **50.01% Male** vs **49.99% Female** policyholders.

- 📈 **Claim Settlement Breakdown:**
  - **Auto:** `$1,058,322.67` (Pending) | `$1,666,024.45` (Settled) | Total: `$2,724,347.12`
  - **Health:** `$1,434,634.01` (Pending) | `$1,997,685.01` (Settled) | Total: `$3,432,319.02`
  - **Home:** `$624,844.16` (Pending) | `$970,918.49` (Settled) | Total: `$1,595,762.65`
  - **Life:** `$875,430.45` (Pending) | `$1,187,574.15` (Settled) | Total: `$2,063,004.60`
  - **Travel:** `$2,814,011.25` (Pending) | `$4,282,858.09` (Settled) | Total: `$7,096,869.34`
  - **Total Claim Volume:** `$6,807,242.54` (Pending) | `$10,105,060.19` (Settled) | Overall Total: `$16,912,302.73`

---

## 🛠️ Data Model & Tech Stack

- **Tool:** Power BI Desktop
- **Data Source:** Insurance Policy & Claims Records (CSV / Excel)
- **Data Modeling & DAX:** Custom calculations for dynamic aggregation of Premium Amount, Coverage Amount, and Claim Breakdown across status and policy types.
- **Key Visualizations Used:**
  - **KPI Cards:** Top-level total values for Premiums, Coverage, and Claims.
  - **Donut Charts:** Gender breakdown and Active vs. Inactive policy status distribution.
  - **Horizontal Bar Chart:** Premium Amount by Policy Type.
  - **Area / Line Charts:** Claim Amount distribution by Age Group and Claim Status counts.
  - **Matrix Table:** Dynamic drill-down of pending vs. settled claims per policy type.
  - **Interactive Slicers:** Dynamic filtering by `PolicyNumber`, `ClaimNumber`, and `CustomerID`.

---

## 📁 Repository Structure
