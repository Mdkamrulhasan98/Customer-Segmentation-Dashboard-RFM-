# Customer Segmentation Dashboard (RFM Analysis)

## Project Overview
This interactive **Customer Segmentation Dashboard** is built in **Power BI** using **RFM (Recency, Frequency, Monetary)** modeling to analyze purchasing behavior across **397 customers** generating **15.07M** in total monetary value. By categorizing customers into five distinct segments—**Loyal**, **Potential Loyalist**, **At Risk**, **New**, and **Lost**—and enabling regional filtering across major cities (**Dhaka, Chattogram, Khulna, Rajshahi, and Sylhet**), this report provides actionable insights for customer retention, targeted marketing, and revenue growth.

---

## Executive KPI Summary (Overall)
- **Total Customers:** 397
- **Total Monetary Value:** 15.07M
- **Average Purchase Frequency:** 5.28
- **Average Recency:** 123.52 days
- **Average Monetary per Customer:** 37,966.68

---

## Key Insights by Customer Segment
1. **Potential Loyalists (90 Customers | 22.67%):** The largest customer group by headcount, showing healthy repeat engagement (Avg. Frequency: **4.26**, Avg. Monetary: **24,758.67**, Avg. Recency: **73.88 days**). Prime target for loyalty rewards to convert them into Loyal customers.
2. **Lost Customers (85 Customers | 21.41%):** Second-largest segment with the longest inactivity period (Avg. Recency: **297.85 days**, Avg. Frequency: **1.99**, Avg. Monetary: **10,661.41**), generating **906.22K** in historical revenue.
3. **New Customers (78 Customers | 19.65%):** Recent first-time buyers (Avg. Recency: **28.41 days**, Avg. Frequency: **1.00**, Avg. Monetary: **5,970.64**), particularly active in October–November, requiring strong onboarding campaigns.
4. **Loyal Customers (75 Customers | 18.89%):** The highest revenue-driving segment with the lowest recency (**19.84 days**), highest purchase frequency (**13.64**), and highest average spend (**111,344.80**).
5. **At Risk Customers (69 Customers | 17.38%):** High-value past buyers contributing **3.12M** in total monetary value (Avg. Frequency: **6.43**, Avg. Monetary: **45,242.03**) who haven't purchased in **193.72 days** on average—requiring immediate win-back campaigns.

---

## Dashboard Visuals & Features
- **Interactive Slicers:** Filter dynamically by **City** (*Chattogram, Dhaka, Khulna, Rajshahi, Sylhet*) and **RFM Segment** (*At Risk, Lost, Loyal, New, Potential Loyalist*).
- **KPI Summary Cards:** Track real-time Customer Count, Sum of Monetary, and Average Frequency based on active filters.
- **Count of CustomerID by Segment (Donut Chart):** Displays customer volume and percentage share per segment.
- **Sum of Monetary by Segment (Bar Chart):** Compares total revenue contribution across customer segments.
- **Segment, Frequency and Monetary (Scatter Plot):** Highlights spending and purchase frequency clusters across segments.
- **RFM Summary Table:** Detailed breakdown of Average Recency, Frequency, and Monetary metrics by segment.
- **Monthly Revenue Trend (Line Chart):** Tracks `Sum of Total` across months by segment to identify seasonal spikes and drop-offs.
