# Bike Store — SQL Analysis

This is a personal project where I explored a bike store database from Kaggle and wrote SQL queries to answer business questions. Started with simple stuff like filtering and joins, then worked up to CTEs and window functions.

The database has 9 tables covering everything from customers and orders to staff, inventory and product catalog — so there was a lot to dig into.

---

## Database Schema

![ER Diagram](bike_store_er_diagram.png)

The database is split into two sections — **Sales** (customers, orders, staff, stores) and **Production** (products, brands, categories, inventory). Most of the interesting queries need you to join across both sides.

---

## Tools

- MySQL Workbench
- Dataset: [Kaggle — Bike Store Relational Database](https://www.kaggle.com/datasets/dillonmyrick/bike-store-sample-database)

---

## What I worked on

I wrote 15 queries in total, split across three difficulty levels.

---

### Basic

**1. Products with brand and category name**
A simple 3-table join to get a clean product list.

```sql
SELECT p.product_name, b.brand_name, c.category_name
FROM products p
JOIN brands b ON b.brand_id = p.brand_id
JOIN categories c ON c.category_id = p.category_id
LIMIT 10;
```
Output :
+---------------------------------------+------------+---------------------+
| product_name                          | brand_name | category_name       |
+---------------------------------------+------------+---------------------+
| Trek 820 - 2016                       | Trek       | Mountain Bikes      |
| Ritchey Timberwolf Frameset - 2016    | Ritchey    | Mountain Bikes      |
| Surly Wednesday Frameset - 2016       | Surly      | Mountain Bikes      |
| Trek Fuel EX 8 29 - 2016              | Trek       | Mountain Bikes      |
| Heller Shagamaw Frame - 2016          | Heller     | Mountain Bikes      |
| Surly Ice Cream Truck Frameset - 2016 | Surly      | Mountain Bikes      |
| Trek Slash 8 27.5 - 2016              | Trek       | Mountain Bikes      |
| Trek Remedy 29 Carbon Frameset - 2016 | Trek       | Mountain Bikes      |
| Trek Conduit+ - 2016                  | Trek       | Electric Bikes      |
| Surly Straggler - 2016                | Surly      | Cyclocross Bicycles |
+---------------------------------------+------------+---------------------+


---

**2. Customers from New York**

```sql
SELECT first_name, last_name, city, state
FROM customers
WHERE state = 'NY'
LIMIT 10;
```
Output :
+------------+-----------+-----------------+-------+
| first_name | last_name | city            | state |
+------------+-----------+-----------------+-------+
| Debra      | Burks     | Orchard Park    | NY    |
| Daryl      | Spence    | Uniondale       | NY    |
| Lyndsey    | Bean      | Fairport        | NY    |
| Latasha    | Hays      | Buffalo         | NY    |
| Jacquline  | Duncan    | Jackson Heights | NY    |
| Genoveva   | Baldwin   | Port Washington | NY    |
| Pamelia    | Newman    | Monroe          | NY    |
| Deshawn    | Mendoza   | Monsey          | NY    |
| Robby      | Sykes     | Hempstead       | NY    |
| Linnie     | Branch    | Plattsburgh     | NY    |
+------------+-----------+-----------------+-------+


---

**3. Orders by status**
The status column stores numbers (1–4), so used CASE WHEN to make it readable.

```sql
SELECT
    CASE
        WHEN order_status = 1 THEN 'Pending'
        WHEN order_status = 2 THEN 'Processing'
        WHEN order_status = 3 THEN 'Rejected'
        WHEN order_status = 4 THEN 'Completed'
    END AS order_status,
    COUNT(order_id) AS total_orders
FROM orders
GROUP BY order_status
ORDER BY order_status;
```
Output :
```
+--------------+--------------+
| order_status | total_orders |
+--------------+--------------+
| Completed    |         1445 |
| Pending      |           62 |
| Processing   |           63 |
| Rejected     |           45 |
+--------------+--------------+
```

---

**4. Staff and their stores**

```sql
SELECT s.first_name, s.last_name, s.email, st.store_name
FROM staffs s
JOIN stores st ON s.store_id = st.store_id;
```
Output :
+------------+-----------+-------------------------------+----------+------------------+
| first_name | last_name | email                         | store_id | store_name       |
+------------+-----------+-------------------------------+----------+------------------+
| Fabiola    | Jackson   | fabiola.jackson@bikes.shop    |        1 | Santa Cruz Bikes |
| Mireya     | Copeland  | mireya.copeland@bikes.shop    |        1 | Santa Cruz Bikes |
| Genna      | Serrano   | genna.serrano@bikes.shop      |        1 | Santa Cruz Bikes |
| Virgie     | Wiggins   | virgie.wiggins@bikes.shop     |        1 | Santa Cruz Bikes |
| Jannette   | David     | jannette.david@bikes.shop     |        2 | Baldwin Bikes    |
| Marcelene  | Boyer     | marcelene.boyer@bikes.shop    |        2 | Baldwin Bikes    |
| Venita     | Daniel    | venita.daniel@bikes.shop      |        2 | Baldwin Bikes    |
| Kali       | Vargas    | kali.vargas@bikes.shop        |        3 | Rowlett Bikes    |
| Layla      | Terrell   | layla.terrell@bikes.shop      |        3 | Rowlett Bikes    |
| Bernardine | Houston   | bernardine.houston@bikes.shop |        3 | Rowlett Bikes    |
+------------+-----------+-------------------------------+----------+------------------+

---

**5. Products over $1000**

```sql
SELECT * FROM products
WHERE list_price > 1000
ORDER BY list_price DESC
LIMIT 10;
```
Output :
+------------+----------------------------------------+----------+-------------+------------+------------+
| product_id | product_name                           | brand_id | category_id | model_year | list_price |
+------------+----------------------------------------+----------+-------------+------------+------------+
|        155 | Trek Domane SLR 9 Disc - 2018          |        9 |           7 |       2018 |   11999.99 |
|        149 | Trek Domane SLR 8 Disc - 2018          |        9 |           7 |       2018 |    7499.99 |
|         51 | Trek Silque SLR 8 Women's - 2017       |        9 |           7 |       2017 |    6499.99 |
|        169 | Trek Emonda SLR 8 - 2018               |        9 |           7 |       2018 |    6499.99 |
|        156 | Trek Domane SL Frameset - 2018         |        9 |           7 |       2018 |    6499.99 |
|        157 | Trek Domane SL Frameset Women's - 2018 |        9 |           7 |       2018 |    6499.99 |
|         50 | Trek Silque SLR 7 Women's - 2017       |        9 |           7 |       2017 |    5999.99 |
|        148 | Trek Domane SL 8 Disc - 2018           |        9 |           7 |       2018 |    5499.99 |
|         56 | Trek Domane SLR 6 Disc - 2017          |        9 |           7 |       2017 |    5499.99 |
|        177 | Trek Domane SLR 6 Disc - 2018          |        9 |           7 |       2018 |    5499.99 |
+------------+----------------------------------------+----------+-------------+------------+------------+


Most of the top results were Trek Road Bikes — the most expensive one was the Trek Domane SLR 9 Disc at $11,999.

---

### Intermediate

**6. Total units sold per category**

```sql
SELECT c.category_name, SUM(oi.quantity) AS total_units_sold
FROM categories c
JOIN products p ON p.category_id = c.category_id
JOIN order_items oi ON oi.product_id = p.product_id
GROUP BY c.category_name
ORDER BY total_units_sold DESC;
```

```
+---------------------+-----------------+
| category_name       | total_units_sold|
+---------------------+-----------------+
| Cruisers Bicycles   |            2063 |
| Mountain Bikes      |            1755 |
| Children Bicycles   |            1179 |
| Comfort Bicycles    |             813 |
| Road Bikes          |             559 |
| Cyclocross Bicycles |             394 |
| Electric Bikes      |             315 |
+---------------------+-----------------+
```

---

**7. Customers with more than 2 orders**
Used HAVING here since the filter is on an aggregate.

```sql
SELECT CONCAT(c.first_name, ' ', c.last_name) AS full_name,
       COUNT(o.order_id) AS order_count
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING COUNT(o.order_id) > 2
LIMIT 5;
```
Output : 
+------------------+-------------+
| Full_Name        | order_count |
+------------------+-------------+
| Cleotilde Booth  |           3 |
| Genoveva Baldwin |           3 |
| Latasha Hays     |           3 |
| Robby Sykes      |           3 |
| Monika Berg      |           3 |
+------------------+-------------+

---

**8. Stores ranked by units sold**
Only 3 stores in the dataset. Baldwin Bikes is way ahead of the other two.

```sql
SELECT s.store_name, SUM(oi.quantity) AS total_units_sold
FROM stores s
JOIN orders o ON o.store_id = s.store_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY s.store_name
ORDER BY total_units_sold DESC;
```

```
+------------------+-----------------+
| store_name       | total_units_sold|
+------------------+-----------------+
| Baldwin Bikes    |            4779 |
| Santa Cruz Bikes |            1516 |
| Rowlett Bikes    |             783 |
+------------------+-----------------+
```

---

**9. Stock levels across all stores**

```sql
SELECT p.product_name, s.store_name, sto.quantity
FROM products p
JOIN stocks sto ON sto.product_id = p.product_id
JOIN stores s ON s.store_id = sto.store_id
ORDER BY p.product_name, s.store_name
LIMIT 10;
```
Output :
+--------------------------------------------------+------------------+----------+
| product_name                                     | store_name       | quantity |
+--------------------------------------------------+------------------+----------+
| Electra Amsterdam Fashion 3i Ladies' - 2017/2018 | Baldwin Bikes    |        5 |
| Electra Amsterdam Fashion 3i Ladies' - 2017/2018 | Rowlett Bikes    |       25 |
| Electra Amsterdam Fashion 3i Ladies' - 2017/2018 | Santa Cruz Bikes |       17 |
| Electra Amsterdam Fashion 7i Ladies' - 2017      | Baldwin Bikes    |       19 |
| Electra Amsterdam Fashion 7i Ladies' - 2017      | Rowlett Bikes    |       18 |
| Electra Amsterdam Fashion 7i Ladies' - 2017      | Santa Cruz Bikes |       25 |
| Electra Amsterdam Original 3i - 2015/2017        | Baldwin Bikes    |        6 |
| Electra Amsterdam Original 3i - 2015/2017        | Rowlett Bikes    |        2 |
| Electra Amsterdam Original 3i - 2015/2017        | Santa Cruz Bikes |        3 |
| Electra Amsterdam Original 3i Ladies' - 2017     | Baldwin Bikes    |        4 |
+--------------------------------------------------+------------------+----------+

---

**10. Products with zero stock**

```sql
SELECT p.product_name, s.store_name, sto.quantity
FROM products p
JOIN stocks sto ON sto.product_id = p.product_id
JOIN stores s ON s.store_id = sto.store_id
WHERE sto.quantity = 0
ORDER BY s.store_name
LIMIT 10;
```
Output :
+-----------------------------------------------+---------------+----------+
| product_name                                  | store_name    | quantity |
+-----------------------------------------------+---------------+----------+
| Electra Girl's Hawaii 1 (16-inch) - 2015/2016 | Baldwin Bikes |        0 |
| Trek Remedy 9.8 - 2017                        | Baldwin Bikes |        0 |
| Trek Precaliber 24 (21-Speed) - Girls - 2017  | Baldwin Bikes |        0 |
| Trek CrossRip 1 - 2018                        | Baldwin Bikes |        0 |
| Trek Domane SLR Frameset - 2018               | Baldwin Bikes |        0 |
| Trek Domane SL 6 Disc - 2018                  | Baldwin Bikes |        0 |
| Electra Townie Go! 8i - 2017/2018             | Baldwin Bikes |        0 |
| Electra Townie Commute Go! - 2018             | Baldwin Bikes |        0 |
| Electra Townie Commute Go! - 2018             | Baldwin Bikes |        0 |
| Electra Townie Original 21D - 2018            | Baldwin Bikes |        0 |
+-----------------------------------------------+---------------+----------+

---

### Advanced

**11. Top 3 products by revenue within each category**
First time using RANK() with PARTITION BY. The CTE is needed because you can't filter on a window function result directly in WHERE.

```sql
WITH product_revenue AS (
    SELECT
        c.category_name,
        p.product_name,
        SUM(oi.quantity * oi.list_price * (1 - oi.discount)) AS revenue,
        RANK() OVER (
            PARTITION BY c.category_name
            ORDER BY SUM(oi.quantity * oi.list_price * (1 - oi.discount)) DESC
        ) AS rnk
    FROM categories c
    JOIN products p     ON p.category_id = c.category_id
    JOIN order_items oi ON oi.product_id  = p.product_id
    GROUP BY c.category_name, p.product_name
)
SELECT category_name, product_name, revenue, rnk
FROM product_revenue
WHERE rnk <= 3
ORDER BY category_name, rnk;
```
Output :
+---------------------+------------------------------------------------+--------------------+-----+
| category_name       | product_name                                   | revenue            | rnk |
+---------------------+------------------------------------------------+--------------------+-----+
| Children Bicycles   | Electra Girl's Hawaii 1 (20-inch) - 2015/2016  |  41011.63289999999 |   1 |
| Children Bicycles   | Electra Girl's Hawaii 1 (16-inch) - 2015/2016  |  34728.81370000002 |   2 |
| Children Bicycles   | Electra Cruiser 1 (24-Inch) - 2016             |  34078.13780000002 |   3 |
| Comfort Bicycles    | Electra Townie Original 7D EQ - 2016           |  72424.79289999996 |   1 |
| Comfort Bicycles    | Electra Townie Original 21D - 2016             |  67621.27050000004 |   2 |
| Comfort Bicycles    | Electra Townie Original 7D - 2015/2016         |  66568.66859999999 |   3 |
| Cruisers Bicycles   | Electra Townie Original 7D EQ - 2016           |  82744.62089999994 |   1 |
| Cruisers Bicycles   | Electra Townie Original 21D - 2016             |         75772.1223 |   2 |
| Cruisers Bicycles   | Electra Townie Original 7D EQ - Women's - 2016 |  66508.89149999997 |   3 |
| Cyclocross Bicycles | Surly Straggler 650b - 2016                    |  226765.5509999999 |   1 |
| Cyclocross Bicycles | Surly Straggler - 2016                         | 203507.62000000026 |   2 |
| Cyclocross Bicycles | Trek Boone 7 - 2017                            |        127609.6354 |   3 |
| Electric Bikes      | Trek Conduit+ - 2016                           |  389248.7025000002 |   1 |
| Electric Bikes      | Trek Powerfly 8 FS Plus - 2017                 | 188249.62349999996 |   2 |
| Electric Bikes      | Sun Bicycles ElectroLite - 2017                |  47049.29840000001 |   3 |
| Mountain Bikes      | Trek Slash 8 27.5 - 2016                       |        555558.6111 |   1 |
| Mountain Bikes      | Trek Fuel EX 8 29 - 2016                       | 368472.72939999995 |   2 |
| Mountain Bikes      | Trek Remedy 29 Carbon Frameset - 2016          | 203380.87009999997 |   3 |
| Road Bikes          | Trek Domane SLR 6 Disc - 2017                  | 211584.61529999998 |   1 |
| Road Bikes          | Trek Madone 9.2 - 2017                         | 175899.64819999994 |   2 |
| Road Bikes          | Trek Silque SLR 8 Women's - 2017               | 174524.73150000002 |   3 |
+---------------------+------------------------------------------------+--------------------+-----+

---

**12. Most valuable customers**
Looked at this two ways — average order value and total spend. They give pretty different results.

```sql
-- By total spend
SELECT CONCAT(c.first_name, ' ', c.last_name) AS full_name, c.state,
       ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS total_spent
FROM order_items oi
JOIN orders o    ON o.order_id    = oi.order_id
JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.state
ORDER BY total_spent DESC
LIMIT 5;
```

```
+-----------------+-------+-------------+
| full_name       | state | total_spent |
+-----------------+-------+-------------+
| Sharyn Hopkins  | NY    |    34807.94 |
| Pamelia Newman  | NY    |    33634.26 |
| Abby Gamble     | NY    |    32803.01 |
| Lyndsey Bean    | NY    |    32675.07 |
| Emmitt Sanchez  | NY    |    31925.89 |
+-----------------+-------+-------------+
```
-- By avg spend :
SELECT CONCAT(c.first_name," ",c.last_name) as full_name,c.state,
ROUND(
AVG(oi.quantity * oi.list_price * (1-oi.discount)),2) as Avg_price
FROM order_items oi
JOIN orders o on o.order_id = oi.order_id
JOIN customers c on c.customer_id = o.customer_id
GROUP BY c.first_name,c.last_name,c.state
ORDER BY avg_price desc
Limit 10;
````
Output :
+-----------------+-------+-----------+
| full_name       | state | Avg_price |
+-----------------+-------+-----------+
| Hae Ramirez     | NY    |  12089.98 |
| Marilyn Frank   | NY    |   9499.98 |
| Ester Acevedo   | CA    |   7999.98 |
| Lorrie Pollard  | NY    |   7439.98 |
| Rona Rojas      | CA    |   7439.98 |
| Dorothea Chang  | NY    |   6910.77 |
| Marlo Jefferson | NY    |   6621.48 |
| Collene Knox    | TX    |   6270.88 |
| Shena Carter    | NY    |   6222.66 |
| Shae Hickman    | NY    |   6093.82 |
+-----------------+-------+-----------+


NY customers dominate the top 10 — worth looking into why.

---

**13. Customers who only ever bought from one brand**

```sql
WITH customer_brands AS (
    SELECT c.customer_id,
           COUNT(DISTINCT p.brand_id) AS brand_count
    FROM customers c
    JOIN orders      o  ON o.customer_id  = c.customer_id
    JOIN order_items oi ON oi.order_id    = o.order_id
    JOIN products    p  ON p.product_id   = oi.product_id
    GROUP BY c.customer_id
)
SELECT CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
       b.brand_name
FROM customer_brands cb
JOIN customers   c  ON c.customer_id = cb.customer_id
JOIN orders      o  ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products    p  ON p.product_id  = oi.product_id
JOIN brands      b  ON b.brand_id    = p.brand_id
WHERE cb.brand_count = 1
GROUP BY c.customer_id, customer_name, b.brand_name;
```
Output :
+------------------+--------------+
| customer_name    | brand_name   |
+------------------+--------------+
| Georgeann Waller | Trek         |
| Louanne Martin   | Electra      |
| Kellie Franco    | Trek         |
| Rey Lindsay      | Trek         |
| Dacia William    | Electra      |
| Wes Stanton      | Electra      |
| Shonta Mercer    | Sun Bicycles |
| Ramiro Byers     | Sun Bicycles |
| Nicholas Vazquez | Trek         |
| Hans Price       | Electra      |
+------------------+--------------+
---

**14. Top earning staff per store per year**

```sql
WITH staff_sales AS (
    SELECT
        s.store_name,
        CONCAT(st.first_name, ' ', st.last_name) AS staff_name,
        YEAR(o.order_date) AS yr,
        ROUND(SUM(oi.quantity * oi.list_price * (1 - oi.discount)), 2) AS revenue
    FROM staffs st
    JOIN stores      s  ON s.store_id  = st.store_id
    JOIN orders      o  ON o.staff_id  = st.staff_id
    JOIN order_items oi ON oi.order_id = o.order_id
    GROUP BY s.store_name, staff_name, yr
),
ranked AS (
    SELECT *,
        RANK() OVER (PARTITION BY store_name ORDER BY revenue DESC) AS rnk
    FROM staff_sales
)
SELECT store_name, staff_name, yr, revenue
FROM ranked
WHERE rnk = 1
ORDER BY store_name, yr;
```

```
+------------------+-----------------+------+------------+
| store_name       | staff_name      | yr   | revenue    |
+------------------+-----------------+------+------------+
| Baldwin Bikes    | Marcelene Boyer | 2017 | 1370320.07 |
| Rowlett Bikes    | Layla Terrell   | 2017 |  222740.03 |
| Santa Cruz Bikes | Genna Serrano   | 2016 |  320341.98 |
+------------------+-----------------+------+------------+
```

---

**15. Low stock products with last order date**
Helps figure out what needs restocking urgently — sorted by quantity so the most critical ones show first.

```sql
WITH low_stock AS (
    SELECT p.product_id, p.product_name, s.store_name, sto.quantity
    FROM products p
    JOIN stocks sto ON sto.product_id = p.product_id
    JOIN stores  s  ON s.store_id     = sto.store_id
    WHERE sto.quantity < 5
),
last_ordered AS (
    SELECT p.product_id, MAX(o.order_date) AS last_order_date
    FROM products    p
    JOIN order_items oi ON oi.product_id = p.product_id
    JOIN orders      o  ON o.order_id    = oi.order_id
    GROUP BY p.product_id
)
SELECT ls.product_name, ls.store_name, ls.quantity, lo.last_order_date
FROM low_stock    ls
JOIN last_ordered lo ON lo.product_id = ls.product_id
ORDER BY ls.quantity ASC
LIMIT 20;
```
Output :
+-----------------------------------------------+------------------+----------+-----------------+
| product_name                                  | store_name       | quantity | last_order_date |
+-----------------------------------------------+------------------+----------+-----------------+
| Surly Wednesday Frameset - 2016               | Rowlett Bikes    |        0 | 2018-01-13      |
| Electra Townie Original 3i EQ Ladies' - 2018  | Santa Cruz Bikes |        0 | 2018-04-27      |
| Trek Emonda SLR 6 - 2018                      | Santa Cruz Bikes |        0 | 2018-04-03      |
| Electra Townie Commute Go! - 2018             | Baldwin Bikes    |        0 | 2018-04-18      |
| Surly Ice Cream Truck Frameset - 2016         | Santa Cruz Bikes |        0 | 2018-04-15      |
| Trek Remedy 9.8 - 2017                        | Baldwin Bikes    |        0 | 2018-02-14      |
| Trek Remedy 29 Carbon Frameset - 2016         | Santa Cruz Bikes |        0 | 2018-01-29      |
| Electra Amsterdam Royal 8i Ladies - 2018      | Rowlett Bikes    |        0 | 2018-04-11      |
| Electra Townie Original 21D - 2018            | Baldwin Bikes    |        0 | 2018-03-19      |
| Electra Townie Original 1 - 2018              | Santa Cruz Bikes |        0 | 2018-04-07      |
| Trek CrossRip 1 - 2018                        | Baldwin Bikes    |        0 | 2018-04-17      |
| Electra Townie Commute Go! - 2018             | Baldwin Bikes    |        0 | 2018-04-22      |
| Trek Domane SLR Frameset - 2018               | Baldwin Bikes    |        0 | 2018-04-27      |
| Trek Precaliber 24 (21-Speed) - Girls - 2017  | Baldwin Bikes    |        0 | 2018-04-28      |
| Electra Townie Go! 8i - 2017/2018             | Baldwin Bikes    |        0 | 2018-01-19      |
| Electra Girl's Hawaii 1 (16-inch) - 2015/2016 | Baldwin Bikes    |        0 | 2018-04-26      |
| Haro Shredder 20 - 2017                       | Santa Cruz Bikes |        0 | 2018-04-23      |
| Trek Domane S 5 Disc - 2017                   | Rowlett Bikes    |        0 | 2018-04-28      |
| Trek Farley Alloy Frameset - 2017             | Santa Cruz Bikes |        0 | 2018-04-17      |
| Surly Straggler - 2018                        | Santa Cruz Bikes |        0 | 2018-04-12      |
+-----------------------------------------------+------------------+----------+-----------------+


Several products have been at zero stock since early 2018 and still showing recent order dates — meaning customers are ordering things that aren't available.

---

## A few things I noticed

- Baldwin Bikes outsells the other two stores combined
- Cruiser Bicycles is the top selling category but Electric Bikes had the lowest volume — possibly worth investigating pricing
- The top spenders are almost all from New York despite customers being spread across multiple states
- A good chunk of zero-stock products still had orders placed against them in 2018

---

## How to run this yourself

1. Download the CSV files from Kaggle
2. Create a database in MySQL Workbench and import the tables
3. Run the queries from `bike_store_queries.sql`

---

**[Harsh]**  
[LinkedIn](https://www.linkedin.com/in/harsh-chilwal-677a5b176 ) · [Email](h4rshchilwal@gmail.com)
