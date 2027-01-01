# Sales Analytics Dashboard

An end-to-end data analytics project: messy sales data cleaned with SQL (SQLite), analysed with SQL queries, and visualised in a Power BI dashboard.

## Dataset
- 503 raw sales orders with real-world problems: duplicate orders, inconsistent city names (e.g. "Mohali" vs "mohali "), missing customer names, and an invalid negative-quantity row.
- After cleaning: **500 orders across 7 cities**.

## Tools
- **SQLite (DB Browser)** — data cleaning and analysis
- **Power BI Desktop** — dashboard (DAX revenue column, card/bar/line/table visuals, Top N filter)

## Cleaning steps (SQL)
- Found duplicates with `GROUP BY order_id HAVING COUNT(*) > 1` (ORD0011, ORD0026) and removed them.
- Standardised city names with `UPDATE ... WHERE TRIM(LOWER(city)) = 'mohali'`.
- Removed the invalid row with `DELETE ... WHERE quantity <= 0`.
- Checked missing values: 48 orders had no customer name.

## Key findings
- **Total revenue:** ₹1,00,65,745 (~₹1.01 crore)
- **Top product:** Laptop
- **Top city:** Delhi, followed by Mohali
- **Best month:** January 2026
- **Top customer:** Meera
- **Discount insight:** Higher discounts do not increase the quantity customers buy (avg 1.68 units at 0% discount vs 1.43 at 20%) — discounting only reduces revenue.

## Dashboard
The Power BI dashboard (`sales-dashboard.pbix`) shows total revenue, revenue by product, revenue by city, monthly revenue trend, and the top 5 customers, with the discount insight highlighted.
