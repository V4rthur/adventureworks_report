Excited to share a Power BI project I've been building: a customer analytics dashboard on the AdventureWorks dataset, focused on surfacing who a business's most valuable customers actually are — not just another table of numbers.

A few things I focused on:

📊 KPI cards for unique customers (17.4K) and revenue per customer ($1,431), driven straight off the semantic model

🍩 Two donut charts breaking down orders by income level and by occupation — deliberately colored *differently*: a single-hue ramp for income level since it's an ordinal scale (Low → Average → High), and distinct hues for occupation since those categories have no natural order

📋 A ranked "Top 100 Customers" table with data bars on order counts and revenue-based highlighting, sorted dynamically by total revenue

🏆 A "Top Customer" callout built with DAX variables and TOPN logic that recalculates live — whatever filters or date range are applied, it always finds and displays whoever currently ranks #1 by revenue, along with their order count and revenue

🎨 A full custom color system built around a black-and-white base, using color with intent rather than decoration — growth metrics (revenue, orders, profit) stay in grayscale, while returns-related metrics get their own accent, so the palette itself communicates meaning at a glance

The most useful part of this project wasn't the DAX or the visuals on their own — it was connecting *why* a given chart type, color choice, or filter logic fit the shape of the underlying data.
