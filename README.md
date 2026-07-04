# Ride-Booking-POWER-BI-Dashboard
A comprehensive **Power BI Business Intelligence Dashboard** built to analyze ride booking operations, revenue, customer behavior, and cancellation trends using an Uber ride booking dataset.

This project demonstrates end-to-end data analytics skills, including **data cleaning with Power Query**, **DAX measure creation**, **interactive dashboard development**, and **business insight generation**.
---
# 📌 Project Overview

The objective of this project is to analyze ride booking data and answer key business questions such as:

- How many rides were booked?
- How much revenue was generated?
- Which vehicle type generates the highest revenue?
- What are the busiest booking hours?
- Why are rides cancelled?
- Which payment methods are most preferred?
- How satisfied are customers and drivers?

The project was built using **Microsoft Power BI** and follows industry best practices for dashboard design.
---
# 🎯 Objectives

- Clean and transform raw ride booking data
- Create meaningful KPIs using DAX
- Build interactive dashboards
- Analyze customer behavior
- Identify operational bottlenecks
- Discover cancellation patterns
- Generate actionable business insights
---
# 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel

---

# 📂 Dataset

This project uses the **Uber Ride Analytics Dashboard** dataset available on Kaggle.

**Dataset Name**
Uber Ride Analytics Dashboard

**Source**
https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard

The dataset contains approximately **148,770 ride booking records** including:

- Booking Date
- Booking Status
- Vehicle Type
- Pickup Location
- Drop Location
- Ride Distance
- Booking Value
- Payment Method
- Customer Rating
- Driver Rating
- Customer Cancellation Reason
- Driver Cancellation Reason
- Vehicle Arrival Time
- Customer Wait Time

---

# 🧹 Data Cleaning (Power Query)

The dataset was cleaned and transformed using Power Query.

Performed the following operations:

- Corrected data types
- Removed duplicate records
- Trimmed and cleaned text values
- Preserved meaningful NULL values
- Standardized categorical values
- Validated business rules
- Checked missing values
- Verified rating ranges
- Removed inconsistent formatting
- Created additional analytical columns

Examples of custom columns:

- Ride Success
- Cancellation Type

---

# 📊 DAX Measures

Created reusable DAX measures for dashboard KPIs.

Examples include:

```DAX
Total Bookings =
COUNT('Ride_Bookings'[Booking ID])
```

```DAX
Total Revenue =
SUM('Ride_Bookings'[Booking Value])
```

```DAX
Completed Rides =
CALCULATE(
COUNTROWS('Ride_Bookings'),
'Ride_Bookings'[Booking Status]="Completed"
)
```

```DAX
Completion Rate =
DIVIDE(
[Completed Rides],
[Total Bookings],
0
)
```

```DAX
Average Booking Value =
AVERAGE('Ride_Bookings'[Booking Value])
```

```DAX
Average Customer Rating =
AVERAGE('Ride_Bookings'[Customer Rating])
```

---

# 📈 Dashboard Pages

## 1️⃣ Executive Overview

Provides an overall summary of business performance.

Includes:

- Total Bookings
- Total Revenue
- Completed Rides
- Average Booking Value
- Customer Rating
- Revenue Trend
- Revenue by Vehicle Type
- Booking Status Distribution
- Payment Method Distribution

---

## 2️⃣ Operations Analysis

Analyzes operational efficiency.

Includes:

- Peak Booking Hours
- Average Ride Distance
- Average Vehicle Arrival Time
- Average Customer Wait Time
- Top Pickup Locations
- Top Drop Locations

## 3️⃣ Cancellation Analysis

Analyzes ride cancellations and their causes.

Includes:

- Ride Success
- Cancellation Breakdown
- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Vehicle-wise Booking Status

# 💡 Key Business Insights

Some insights obtained from the dashboard include:

- Auto generated the highest revenue among all vehicle categories.
- Peak booking demand occurred during evening hours.
- UPI was the most frequently used payment method.
- Approximately 62% of rides were completed successfully.
- Driver movement issues were among the leading customer cancellation reasons.
- Auto recorded the highest booking volume.
- Customer and driver ratings remained consistently above 4.

---

# 📁 Repository Structure

```
Ride-Booking-Analytics/
│
├── Dashboard/
│   └── Ride Booking Analytics.pbix
│
├── Dataset/
│   └── Ride_Booking_Data.xlsx
│
├── Images/
│   ├── Executive_Overview.png
│   ├── Operations_Dashboard.png
│   └── Cancellation_Dashboard.png
│
├── README.md
│
└── LICENSE
```
---

# 🚀 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Power Query
- DAX
- Data Visualization
- Dashboard Design
- KPI Development
- Business Intelligence
- Data Analytics
- Problem Solving

---

# 📌 Future Improvements

Potential enhancements include:

- Star Schema implementation
- Drill-through pages
- Dynamic report tooltips
- Forecasting using Power BI
- Row-Level Security (RLS)
- Power BI Service deployment
- Mobile report optimization
