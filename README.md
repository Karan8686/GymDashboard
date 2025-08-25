Power BI Fitness Dashboard

Overview
An interactive Power BI dashboard for gym and fitness analytics. It tracks clients, trainers, memberships, and finances, and includes a built‑in BMI/BMR/TDEE calories calculator. Designed for portfolio showcasing and hands‑on analytics practice.

Key Features

Memberships: Active vs expired across Platinum, Gold, and Silver tiers; members per month trend.

Finance KPIs: Revenue, expenses, and profit with monthly bar/line trends.

Client Table: Status, total days, and remaining days with quick active/expired toggles.

Health Calculator: BMI gauge plus BMR/TDEE outputs with weight, height, and age sliders.

UX: Dark theme, clear cards, and interactive slicers for quick insights.

Use Cases

Track gym performance and member retention.

Monitor monthly financial health and profitability.

Analyze client engagement and plan renewals.

Demonstrate Power BI modeling and visualization skills.

Data Model (example)

Tables: Clients, Memberships, Payments, Calendar.

Relationships: Clients 1–* Memberships; Memberships 1–* Payments; Calendar 1–* Payments/Memberships.

Typical columns: start_date, end_date, membership_tier, status, amount, join_month.

Sample DAX (illustrative)

Revenue = SUM(Payments[amount])

Expenses = SUM(Payments[expense])

Profit = [Revenue] - [Expenses]

Active Members = CALCULATE(DISTINCTCOUNT(Memberships[client_id]), Memberships[status] = "Active")

Members per Month = DISTINCTCOUNT(Memberships[client_id])

How to Use

Open the .pbix file in Power BI Desktop.

Replace sample data with your own tables or connect to your data source.

Refresh to populate visuals; adjust slicers for time ranges and tiers.

Customize colors, fonts, or metrics as needed.

Project Structure

/assets: screenshots (dashboard and calculator views)

/data: sample CSV files (optional)

/pbix: Power BI file

README.md: documentation

Requirements

Power BI Desktop (latest)

Data files or data source connection (CSV/Excel/SQL)

Customization Ideas

Add churn rate, ARPU, and cohort retention visuals.

Introduce trainer performance KPIs and session utilization.

Enable What‑If parameters for pricing or discount scenarios.

Add RLS for manager vs trainer views.

Screenshots

Dashboard overview: finances, memberships, client table.

Calculator view: BMI gauge and calories breakdown.

