<p align="center">
  <img src="./Dannys_Diner.png" alt="Danny's Diner" width="400" />
</p>


-- 1. What is the total amount each customer spent at the restaurant?

```sql
SELECT
    s.customer_id,
    SUM(price) AS Total_Amount
FROM dannys_diner.sales AS s
    LEFT JOIN dannys_diner.members AS m
        ON s.customer_id = m.customer_id
    LEFT JOIN dannys_diner.menu AS u
        ON s.product_id = u.product_id
GROUP BY s.customer_id
ORDER BY s.customer_id;
```


-- 2. How many days has each customer visited the restaurant?
SELECT
    s.customer_id,
    COUNT(order_date) AS number_days
FROM dannys_diner.sales AS s
GROUP BY s.customer_id
ORDER BY s.customer_id;

-- 3. What was the first item from the menu purchased by each customer?
-- Hur ser rankniningskolumnen ut
WITH ranked_sales AS (
    SELECT
        s.customer_id,
        s.order_date,
        u.product_name,
        DENSE_RANK() OVER (
            PARTITION BY s.customer_id
            ORDER BY s.order_date ASC
        ) as ranked_purchase
    FROM dannys_diner.sales AS s
        LEFT JOIN dannys_diner.menu AS u
            ON s.product_id = u.product_id
)
SELECT *
FROM ranked_sales

-- Fortsättning
WITH ranked_sales AS (
    SELECT
        s.customer_id,
        s.order_date,
        u.product_name,
        DENSE_RANK() OVER (
            PARTITION BY s.customer_id
            ORDER BY s.order_date ASC
        ) as ranked_purchase
    FROM dannys_diner.sales AS s
        LEFT JOIN dannys_diner.menu AS u
            ON s.product_id = u.product_id
)
SELECT DISTINCT
    customer_id,
    order_date,
    product_name
FROM ranked_sales
WHERE ranked_purchase = 1
ORDER BY customer_id;

-- 4. What is the most purchased item on the menu and how many times was it purchased by all customers?
SELECT
    product_name,
    COUNT(product_name) AS total_purchase
FROM dannys_diner.sales AS s
LEFT JOIN dannys_diner.menu AS u
    ON s.product_id = u.product_id
GROUP BY product_name
ORDER BY total_purchase DESC
LIMIT 1

-- 5. Which item was the most popular for each customer?
WITH count_product AS (
    SELECT
        s.customer_id,
        u.product_name,
        COUNT(*) AS order_count
    FROM dannys_diner.sales AS s
    LEFT JOIN dannys_diner.menu AS u
        ON s.product_id = u.product_id
    GROUP BY s.customer_id, u.product_name
),
ranked_products AS (
    SELECT
        customer_id,
        product_name,
        order_count,
        DENSE_RANK() OVER(
            PARTITION BY customer_id
            ORDER BY order_count DESC
        ) AS product_rank
    FROM count_product
)
SELECT 
    customer_id,
    product_name,
    order_count
FROM ranked_products
WHERE product_rank = 1;


