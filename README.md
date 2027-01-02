# AI Screening & Recruitment Funnel Analytics — Power BI Dashboard

An end-to-end, 3-page Power BI Desktop analytics solution built on a simulated multi-client ATS recruitment dataset. This project models an AI-driven hiring pipeline using a Star Schema and DAX measures to track executive funnel conversion, AI vs. human interview calibration, client SLA compliance, and channel Cost Per Hire (ROI).

---

## Key Business Metrics (Verified)
* **Total Applications:** 820
* **Total Shortlisted:** 384
* **Total Offers:** 268
* **Total Hires:** 224 *(27.3% overall funnel conversion)*
* **Offer Acceptance Rate:** 83.58%
* **Avg Time to Hire:** 19.7 Days
* **Cost Per Hire:** ₹1.00K

---

## Data Model (Star Schema)
* **Fact Table:** `Fact_Hiring_Funnel`
* **Dimension Tables:** `Dim_Clients`, `Dim_Jobs`, `Dim_Sources`, `Dim_Date` *(DAX calculated table)*
* **Relationships:** Many-to-One (`*:1`), single-direction filtering from all 4 dimension tables to `Fact_Hiring_Funnel`.
* **Data Cleaning (Power Query):** Promoted headers on dimension tables and trimmed `Final_Outcome` text values to eliminate duplicate categories.

---

## Dashboard Previews

### Page 1: Executive Overview
![Executive Overview](PowerBI_Page1_Clean_v2.png)

### Page 2: AI Calibration & Shortlist Performance
![AI Calibration](PowerBI_Page2_Clean_v2.png)

### Page 3: Client SLA Compliance & Channel ROI
![Client SLA & ROI](PowerBI_Page3_Clean_v2.png)

---

## Key Insights
* **Top Shortlist Conversion by Role:** Sales & CS leads at **57.9%**, followed by Data & Analytics (**45.7%**) and Engineering (**45.6%**), while Product is lowest at **38.9%**.
* **Client SLA Bottleneck:** FinEdge Solutions has the longest Avg Time to Hire at **33.8 days**, nearly double EduSpark Labs (**17.7 days**).
* **Channel ROI:** Company Career Page (**₹195**) and Employee Referral (**₹370**) deliver the lowest Cost Per Hire, whereas Naukri (**₹2,010**) and LinkedIn (**₹1,507**) are the most expensive channels.

---

## Repository Contents
* `SphinxHire_PowerBI_Dashboard.pbix` — Native Power BI Desktop report file
* `DAX_Measures.txt` — Calculated Date table and all 8 verified DAX measures
* `PowerBI_Page1_Clean_v2.png` — Executive Overview screenshot
* `PowerBI_Page2_Clean_v2.png` — AI Calibration screenshot
* `PowerBI_Page3_Clean_v2.png` — Client SLA & ROI screenshot
