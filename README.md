# AI Screening Accuracy & Recruitment Funnel Intelligence Dashboard (Power BI)
### Page 1: Executive Hiring Overview
![Executive Hiring Overview](Code_Generated_Image.png)

### Page 2: AI Screening Calibration & Accuracy
![AI Screening Calibration](Code_Generated_Image%20(1).png)

### Page 3: Client SLA Bottlenecks & Channel ROI
![Client SLA and Channel ROI](Code_Generated_Image%20(2).png)
## Project Overview
Built an end-to-end recruitment analytics model for an AI-powered Applicant Tracking System (ATS) using 820+ multi-client hiring records across Jan–Dec 2026. The report evaluates hiring funnel efficiency, client SLAs, sourcing channel ROI, and how closely AI screening scores align with real human hiring outcomes.

## Tools & Skills Used
- **Power Query:** Text standardization, data type enforcement, conditional score banding (`AI_Score_Band`)
- **Data Modeling:** Star Schema (`Fact_Hiring_Funnel`, `Dim_Clients`, `Dim_Jobs`, `Dim_Sources`, DAX `Dim_Date`)
- **DAX Measures:** `CALCULATE`, `DIVIDE`, `SUMX`, `RELATED`, `RANKX`, `DATEADD` (14+ KPIs)
- **Visualizations:** Funnel Chart, Scatter Plot with Trend Line, SLA Matrix with Conditional Formatting, Custom Tooltips

## Key Business Insights
1. **AI Calibration Opportunity (Sales & CS):** While AI screening aligns closely with human reviewers on Tech & Data roles, 62% of *Moderate Fit* Sales & CS candidates were still shortlisted by recruiters—indicating a need to recalibrate communication/soft-skill weights.
2. **Client Hiring Bottleneck:** Enterprise client *FinEdge Solutions* averaged 33.8 days to hire (vs. 18–20 days for other clients) due to slow initial screening, driving higher offer declines.
3. **Sourcing ROI:** Employee Referrals delivered the highest Offer Acceptance Rate (~85%) and lowest Cost per Hire.
