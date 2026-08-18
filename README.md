# 🚚 Fleet Performance & Logistics Delivery Efficiency Dashboard (Power BI)

An interactive Power BI business intelligence dashboard designed to monitor logistics fleet operations, analyze on-time delivery rates across destinations, track maintenance expenditures, and uncover key drivers impacting delivery performance.

---

## 📌 Project Overview

Optimizing logistics performance requires end-to-end visibility into fleet operational costs, fuel efficiency, vehicle maintenance, and route delays. This Power BI report enables operations managers and supply chain leads to:
- **Track On-Time Delivery (OTD)**: Evaluate delivery performance across major destinations (Delhi, Pune, Bangalore, Kolkata, Mumbai, Chennai).
- **Control Operational Costs**: Benchmark average cost per kilometer and maintenance expenses across vehicle classes (Truck, Mini-Truck, Van).
- **Monitor Fuel Efficiency**: Track daily fuel efficiency variations across January and February.
- **AI-Powered Root Cause Analysis**: Leverage Power BI’s **Key Influencers** visual to determine key factors driving on-time versus late deliveries.

---

## 🛠️ Tech Stack & Key Features

* **Tool**: Microsoft Power BI Desktop & Power BI Service
* **Data Transformations**: Power Query (ETL, Type Conversions, Data Cleaning)
* **Data Modeling & Calculations**:
  * Relational Modeling (Star Schema)
  * Custom **DAX Measures** (Average Maintenance Cost, Cost per KM, On-Time Delivery %, Distance Aggregations)
* **Key Visuals & Analytics**:
  * **KPI Summary Cards**: Average Delivery Distance (1.06K km), Average Cost per KM (26.43).
  * **Destination Performance Bar Chart**: On-time delivery breakdown by destination city.
  * **Cost & Maintenance Breakdown**: Donut / Clustered Bar charts comparing Trucks, Mini-Trucks, and Vans.
  * **Time-Series Analysis**: Dual-month line charts tracking fuel efficiency by date.
  * **AI Key Influencers Visual**: Identifying driver IDs, vehicle types, and distance ranges that maximize on-time delivery probability.
  * **Interactive Slicers**: Multi-dimensional filtering by Vehicle Type, Month (Jan/Feb), and Delivery Status (On-Time / Late).

---

## 📊 Key Business Insights & Findings

1. **Destination Delivery Performance**:
   - **Delhi** and **Pune** achieved the highest On-Time Delivery rate at **87.50%**.
   - **Bangalore** followed at **62.50%**, while **Hyderabad** and **Kolkata** registered **50.00%**.
   - **Mumbai** recorded the highest delay frequency with an on-time rate of only **33.33%**, indicating route/dispatch bottlenecks.

2. **Fleet Cost Breakdown**:
   - **Vans** incurred the highest maintenance cost share (~**14.19K**), followed by **Mini-Trucks** (~**9.03K**) and **Trucks** (~**8.13K**).
   - Cost per kilometer varied significantly by vehicle class, with heavy vehicles requiring tighter route-to-cost optimization.

3. **Fuel Efficiency Trends**:
   - Observed notable mid-January efficiency spikes (reaching ~20 km/unit on Jan 17) alongside seasonal variance between January and February.

4. **Performance Influencers**:
   - Specific driver assignments (e.g., Driver D03) and shorter route segments significantly increased the likelihood of on-time delivery.

---

## 📸 Dashboard Preview

![Fleet Performance Dashboard](dashboard_preview.png)

---

## 🚀 How to Access and View the Project

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/ashilbrayan/Fleet-Performance-Delivery-Efficiency-PowerBI.git](https://github.com/ashilbrayan/Fleet-Performance-Delivery-Efficiency-PowerBI.git)
