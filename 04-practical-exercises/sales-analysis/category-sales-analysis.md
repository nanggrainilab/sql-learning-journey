# Category Sales Above Average Analysis

**Category:** Sales Analysis  
**Difficulty:** Advanced  
**Learning Source:** NgulikData  
**SQL Concepts:** CTE, JOIN, Aggregate Functions, AVG(), SUM()

## 1. Business Scenario

The sales team needs a report to identify product categories with total sales exceeding the average sales across all categories.

The objective is to make the reporting query more readable and easier to maintain using Common Table Expressions (CTEs).

## 2. Business Question

Which product categories generate total sales above the average sales across all categories?

## 3. Requirements

Display the following columns:
- `kategori`
- `total_penjualan`

Use CTE to organize the query into separate analytical steps.

## 4. SQL Approach

1. Join product and order detail tables using `id_produk`.
2. Calculate total sales for each product category.
3. Calculate the average total sales across all categories.
4. Filter categories with sales above the calculated average.

## 5. SQL Query

```sql
with penjualan as (
  
  select p.kategori, sum(d.subtotal) as total_penjualan
  from produk p join detail_pesanan d
  on p.id_produk = d.id_produk GROUP by p.kategori
),
rata_rata as(
  select avg(total_penjualan) as avg_penjualan
  from penjualan
)
select p.kategori, p.total_penjualan 
  from penjualan p, rata_rata r
  where p.total_penjualan > r.avg_penjualan;
```
## Query Execution

As shown in the screenshot below, the query uses CTEs to separate the sales aggregation and average calculation into distinct steps.

![Category Sales CTE Query](../../assets/screenshots/category-sales-cte.png)

## 6. Key Takeaways

- CTE helps organize complex queries into smaller logical steps.
- Multiple CTEs can be used within a single query.
- Aggregation can be performed before applying further analytical comparisons.
- `CROSS JOIN` allows the average value to be compared against each category.

## 7. Reflection

This exercise helped me understand how CTEs can simplify multi-step analytical queries. Separating the sales aggregation and average calculation makes the query easier to read and maintain.

## 8. Skills Practiced

`CTE` · `JOIN` · `SUM()` · `AVG()` · `GROUP BY` · `CROSS JOIN` · `WHERE`
