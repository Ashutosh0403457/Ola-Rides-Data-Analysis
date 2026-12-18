# 🚖 Ola Rides Data Analysis Dashboard

An end-to-end data analytics project focused on analysing ride-booking performance, revenue trends, vehicle performance, cancellations, and customer ratings using SQL, Excel, and Power BI.

The project analyses **100K+ ride bookings from July 2024** to identify business trends, understand booking behaviour, and uncover operational challenges affecting ride completion and customer experience.

---

## 📌 Project Overview

Ride-hailing businesses generate large volumes of booking data every day. Understanding this data is essential for improving operational efficiency, reducing cancellations, and increasing revenue.

This project explores Ola ride-booking data to answer important business questions:

- How many bookings are successfully completed?
- What percentage of bookings are cancelled, and who cancels them?
- Which vehicle types contribute most to ride bookings?
- What are the major reasons behind ride cancellations?
- Which payment methods generate the most revenue?
- How do booking patterns change across weekdays?
- What is the relationship between customer ratings and ride performance?

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data exploration, querying, and analysis |
| Excel | Data inspection and preliminary analysis |
| Power BI | Interactive dashboard development and visualisation |
| DAX | Calculated measures and business KPIs |

## 📊 Dashboard Overview

The Power BI dashboard consists of five interactive pages, each designed to analyse a different aspect of ride-booking performance.

### 1. Overall Ride Performance
- Total bookings and completed rides.
- Booking status distribution.
- Overall cancellation rate.
- Ride completion performance.

### 2. Vehicle Type Analysis
- Booking distribution across vehicle categories.
- Vehicle-wise ride performance.
- Comparison of booking patterns across vehicle types.

### 3. Revenue Analysis
- Revenue generated across different payment methods.
- Payment method contribution.
- Revenue-related performance indicators.

### 4. Cancellation Analysis
- Driver-side and customer-side cancellations.
- Cancellation reasons.
- Bookings where no driver was assigned.
- Operational issues affecting successful ride completion.

### 5. Ratings Analysis
- Customer and driver rating trends.
- Rating distribution.
- Comparison of ratings across ride categories.

## 🔍 Key Business Insights

The analysis revealed several important findings:

**1. Booking Completion and Cancellations**
- Approximately 28% of bookings were cancelled.
- Driver cancellations accounted for 18%.
- Customer cancellations accounted for 10%.
- Around 10% of bookings had no driver assigned.
- Only 62% of total bookings were successfully completed.

**2. Cancellation Patterns**
- Driver personal and vehicle-related issues were among the identified cancellation reasons.
- Customers also cancelled bookings when drivers were not moving towards the pickup location.
- These findings highlight opportunities to improve driver reliability and pickup coordination.

**3. Payment Behaviour**
- Cash and UPI together accounted for approximately 95% of total revenue.
- This indicates a strong preference for these two payment methods among the analysed bookings.

**4. Weekly Demand Trends**
- Monday to Wednesday recorded approximately 25% higher demand compared with the rest of the week.
- This highlights the importance of understanding weekday demand patterns for operational planning.

## 📈 DAX Measures

Developed calculated measures in Power BI to support interactive analysis and KPI reporting.

Examples of measures implemented:

- Total Bookings
- Completed Bookings
- Cancellation Rate
- Booking Status Analysis

Interactive date slicers were also implemented to allow users to explore performance across different time periods.

## 💡 Business Recommendations

Based on the findings, the following opportunities can be explored:

- **Reduce driver cancellations:** Investigate personal and vehicle-related cancellation patterns.
- **Improve driver allocation:** Address bookings where no driver is assigned.
- **Improve pickup coordination:** Monitor driver movement towards pickup locations to reduce customer cancellations.
- **Optimise driver availability:** Align driver availability with higher-demand weekdays.
- **Prioritise popular payment methods:** Maintain a smooth payment experience for UPI and cash users.

## 🎯 Project Learnings

Through this project, I gained practical experience in:

- Analysing large-scale ride-booking datasets using SQL.
- Performing exploratory data analysis and identifying business trends.
- Developing interactive, multi-page Power BI dashboards.
- Creating DAX measures for business KPIs.
- Converting raw data into meaningful insights and actionable recommendations.

## 👨‍💻 Author

**Ashutosh Endait**

Computer Engineering Graduate | Aspiring Data Analyst

**Skills:** SQL | Excel | Power BI | DAX | Data Analysis

---

*This project was developed as a practical data analytics portfolio project to demonstrate SQL-based analysis, business intelligence reporting, and data-driven decision-making.*
