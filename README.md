# SFA-MIS-Executive-Dashboard# 📊 SFA (Sales Force Automation) MIS Reporting & Geo-Tag Audit Dashboard

An automated **MS Excel MIS Reporting & Field Sales Audit Dashboard** designed to track daily sales representative activity, beat plan compliance, outlet coverage, and geo-tag verification across territories.

---

## 🎯 Project Objective
To streamline raw daily SFA field logs into an executive-level MIS dashboard that enables Sales Operations and Management to:
- Monitor **Planned vs. Actual Beat Coverage** and **Productive Calls**.
- Identify **Geo-Tag Mismatches** (Fake/Off-location check-ins) for field compliance auditing.
- Track **Order Value, SKU Volume, and Territory-wise Sales Performance** dynamically.

---

## 📂 Workbook Structure (4 Sheets)
1. **`Outlet_Master`**: Master database of retail outlets containing Outlet ID, Outlet Name, Channel Type, Territory, and Verified GPS Coordinates.
2. **`Beat_Plan`**: Weekly/Daily route schedule mapping Sales Executives to assigned beats and target outlets.
3. **`Daily_SFA_Log`**: Raw transactional log of daily check-ins, order bookings, visit status, and captured GPS coordinates.
4. **`MIS_Dashboard`**: Interactive executive summary featuring KPI cards, Pivot Tables, dynamic charts, and slicers.

---

## 🛠️ Key Excel Skills & Formulas Used
- **Data Lookup & Mapping:** `VLOOKUP` / `INDEX-MATCH` (Mapping outlet details and beat plans to daily logs).
- **Conditional Aggregations:** `COUNTIFS` & `SUMIFS` (Calculating productive calls, zero-order visits, and territory revenue).
- **Compliance & Audit Logic:** `IF`, `AND`, `OR` nested formulas (Flagging Geo-Tag deviations and unscheduled visits).
- **Dynamic Reporting:** Pivot Tables, Pivot Charts, Slicers (Territory, Date, Sales Rep), and Conditional Formatting (RAG status indicators).

---

## 📈 Key KPIs Tracked
- **Total Scheduled Visits vs. Actual Visits** (Beat Adherence %)
- **Productive Call Ratio** (Total Orders / Total Visits)
- **Geo-Tag Compliance Rate** (Verified vs. Mismatched Check-ins)
- **Total Order Value & Average Order Value (AOV)**

---

## 🖼️ Dashboard Preview
[SFA MIS Dashboard Preview]

<img width="1920" height="1080" alt="Screenshot 2026-12-19 014620" src="https://github.com/user-attachments/assets/b8c82c21-eca0-4f69-b257-bed04d6b33ff" />

## 🚀 How to Use This Project
1. Download the **`SFA_MIS_Executive_Project.xlsx`** file from this repository.
2. Open it in **Microsoft Excel (2016 or later)** and click **Enable Content** if prompted.
3. Navigate to the **`MIS_Dashboard`** tab and use the **Slicers** on the left/top to filter data by Territory, Sales Rep, or Date.
4. Alternatively, view the **`SFA_MIS_Executive_Project.pdf`** file directly in your browser for a quick static walkthrough.
