# E-Commerce Database Design

A complete and well-structured **database design** for an e-commerce platform.  
This repository focuses on modeling the core entities, relationships, and constraints needed to support real-world online shopping workflows.

---

## Technology Stack

- **Database:** MySQL

---

## Entities

### Category
Represents the grouping or classification of products, such as Electronics or Clothing.

### Product
Represents an item available for sale, including details like name, description, price, and stock level.

### Customer
Represents a registered user who can place orders on the e-commerce website.

### Orders
Represents a purchase transaction made by a customer.

### Order_Details
Represents an individual line item within an order, linking a specific product to that order.

---

## Relationships Between Entities

| Relationship             | Cardinality | Participation   |
|--------------------------|------------|----------------|
| Product → Category       | N–1        | Total–Partial  |
| Orders → Customer         | N–1        | Total–Partial  |
| Order_Details → Order    | N–1        | Total–Total    |
| Order_Details → Product  | N–1        | Total–Partial  |

---

## Schema Creation Scripts

```sql
-- CATEGORY TABLE
CREATE TABLE CATEGORY (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL
);

-- PRODUCT TABLE
CREATE TABLE PRODUCT (
    product_id INT PRIMARY KEY,
    category_id INT,
    name VARCHAR(50) NOT NULL,
    description VARCHAR(255),
    price DECIMAL(10,2),
    stock_quantity INT,
    FOREIGN KEY (category_id) REFERENCES CATEGORY(category_id)
);

-- CUSTOMER TABLE
CREATE TABLE CUSTOMER (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL
);

-- ORDERS TABLE
CREATE TABLE ORDERS (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES CUSTOMER(customer_id)
);

-- ORDER_DETAILS TABLE
CREATE TABLE ORDER_DETAILS (
    order_detail_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES ORDERS(order_id),
    FOREIGN KEY (product_id) REFERENCES PRODUCT(product_id)
);
```

## ERD Diagram 
```mermaid
erDiagram
    CATEGORY {
        INT category_id PK
        VARCHAR category_name
    }

    PRODUCT {
        INT product_id PK
        INT category_id FK
        VARCHAR name
        VARCHAR description
        DECIMAL price
        INT stock_quantity
    }

    CUSTOMER {
        INT customer_id PK
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR email
        VARCHAR password
    }

    ORDERS {
        INT order_id PK
        INT customer_id FK
        DATE order_date
        DECIMAL total_amount
    }

    ORDER_DETAILS {
        INT order_detail_id PK
        INT order_id FK
        INT product_id FK
        INT quantity
        DECIMAL unit_price
    }

    %% Relationships

    PRODUCT ||--o{ CATEGORY : "N-1, Total-Partial"
    ORDERS ||--o{ CUSTOMER : "N-1, Total-Partial"
    ORDER_DETAILS ||--|| ORDERS : "N-1, Total-Total"
    ORDER_DETAILS ||--o{ PRODUCT : "N-1, Total-Partial"

```

## The following is the most imprtant Query needed 

### SQL query to generate a daily report of the total revenue for a specific date.

``` sql
SELECT 
    o.order_date,SUM(od.quantity * od.unit_price) AS total_revenue
FROM 
    ORDERS o JOIN ORDER_DETAILS od ON o.order_id = od.order_id
WHERE 
    o.order_date = 'Specific Date'
GROUP BY 
    o.order_date;

```

### SQL query to generate a monthly report of the top-selling products in a given month.

``` sql
SELECT 
    p.name,SUM(od.quantity) AS total_sold
FROM 
    ORDER_DETAILS AS od JOIN  ORDERS AS o ON od.order_id = o.order_id
    JOIN PRODUCT AS p ON od.product_id = p.product_id
WHERE 
    MONTH(o.order_date) = 'desired month'  
GROUP BY 
    p.name
ORDER BY 
    total_sold DESC
LIMIT 3;  --  top 3 products
```

### SQL query to  retrieve a list of customers who have placed orders totaling more than $500 in the past month. Include customer names and their total order amounts.

``` sql
SELECT
    c.customer_id, c.first_name, c.last_name, SUM(o.total_amount) AS total_spent
FROM 
    CUSTOMER AS c
JOIN 
    ORDERS AS o ON c.customer_id = o.customer_id
WHERE 
    o.order_date >= DATE_FORMAT(DATE_SUB(CURDATE(), INTERVAL 1 MONTH), '%Y-%m-01') AND o.order_date < DATE_FORMAT(CURDATE(), '%Y-%m-01')
GROUP BY 
    c.customer_id, c.first_name, c.last_name
HAVING 
    SUM(o.total_amount) > 500;
```

### SQL Query to search for all products with the word "camera" in either the product name or description
```sql
SELECT p.product_id, p.name
FROM Products P
WHERE P.name like '%camera%' OR P.description like '%camera%'
```

### SQL Query to suggest popular products in the same category for the same customer, excluding the Purchsed product from the recommendations
```sql
WITH Customer_Product AS (
    SELECT DISTINCT P.product_id
    FROM Products P 
    INNER JOIN OrderDetails OD ON P.product_id = OD.product_id
    INNER JOIN Orders O ON O.order_id = OD.order_id
    WHERE O.customer_id = :customer_id 
      AND P.category_id = :category_id
)
SELECT P.category_id, P.product_id, P.name, SUM(OD.quantity) AS sold_quantity
FROM Products P 
INNER JOIN OrderDetails OD ON P.product_id = OD.product_id
LEFT JOIN Customer_Product CP ON P.product_id = CP.product_id 
WHERE P.category_id = :category_id
  AND CP.product_id IS NULL  
GROUP BY P.category_id, P.product_id, P.name
ORDER BY sold_quantity DESC
LIMIT 10;
```
## Denormalization mechanism on customer and orders entities

- Since the Orders table rarely changes per customer, data redundancy is not a major concern. For reporting purposes, we can combine the Customer and Orders tables into a single CUSTOMER_ORDERS table, reducing join operations and improving query performance. A trigger is created to automatically insert new order data into this table, ensuring it stays up-to-date.

### Customer_Orders Schema 

``` sql
CREATE TABLE CUSTOMER_ORDERS (
    customer_id INT NOT NULL,
    order_id INT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (order_id)
);
```
### Trigger Definition

```sql 
DELIMITER $$

CREATE TRIGGER after_order_insert
AFTER INSERT ON ORDERS
FOR EACH ROW
BEGIN
    INSERT INTO CUSTOMER_ORDERS (
        customer_id,
        order_id,
        first_name,
        last_name,
        email,
        order_date,
        total_amount
    )
    SELECT 
        c.customer_id, 
        NEW.order_id, 
        c.first_name, 
        c.last_name, 
        c.email, 
        NEW.order_date, 
        NEW.total_amount
    FROM CUSTOMER c
    WHERE c.customer_id = NEW.customer_id;
END$$

DELIMITER ;


```

##  Query Optimization (MySQL – InnoDB)

This document summarizes multiple query optimization experiments executed on large datasets using **MySQL InnoDB**.

###  Index Visibility (Testing Technique)

InnoDB automatically creates indexes on foreign keys.  
To accurately measure index impact, **Invisible Indexes** were used instead of dropping indexes:

```sql
ALTER TABLE tbl_name ALTER INDEX idx_name INVISIBLE;
ALTER TABLE tbl_name ALTER INDEX idx_name VISIBLE;
```
###  Dataset Size

| Table         | Rows        |
|--------------|-------------|
| CATEGORY      | 100,000     |
| CUSTOMER      | 5,000,000   |
| PRODUCT       | 5,000,000   |
| ORDERS        | 20,000,000  |
| ORDER_DETAILS | 50,000,000  |



| #  | Query                                                                                                                                                                                                                                                                                                                      | Execution Time (Before) | Optimization Technique                                                | Query Rewrite | Execution Time (After) |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | --------------------------------------------------------------------- | ------------- | ---------------------- |
| 1  | <code>SELECT c.category_id, COUNT(p.product_id)<br>FROM CATEGORY c<br>JOIN PRODUCT p<br>ON c.category_id = p.category_id<br>GROUP BY c.category_id;</code>                                                                                                                                                                 | 2281 ms                 | Add index on FK <code>PRODUCT(category_id)</code>                     | N/A           | **661 ms**             |
| 2  | <code>SELECT CONCAT(c.first_name,'_',c.last_name), c.customer_id, a.total_spending<br>FROM CUSTOMER c<br>JOIN (<br>  SELECT customer_id, SUM(total_amount) AS total_spending<br>  FROM ORDERS<br>  GROUP BY customer_id<br>  ORDER BY total_spending DESC<br>  LIMIT 10<br>) a<br>ON a.customer_id = c.customer_id;</code> | 20850 ms                | Add index on FK <code>ORDERS(customer_id)</code>                      | N/A           | **17777 ms**           |
| 3  | <code>SELECT c.customer_id, CONCAT(c.first_name,'_',c.last_name), c.email, r.order_date<br>FROM CUSTOMER c<br>JOIN (<br>  SELECT customer_id, order_date<br>  FROM ORDERS<br>  ORDER BY order_date<br>  LIMIT 10000<br>) r<br>ON c.customer_id = r.customer_id;</code>                                                     | 2067 ms                 | Index on <code>ORDERS(order_date)</code>                              | N/A           | **30 ms**              |
| 4  | <code>SELECT product_id, stock_quantity<br>FROM PRODUCT<br>WHERE stock_quantity < 10;</code>                                                                                                                                                                                                                               | 526 ms                  | Index on <code>PRODUCT(stock_quantity)</code>                         | N/A           | **27 ms**              |
| 5  |<code>SELECT p.category_id, SUM(od.quantity * od.unit_price) AS revenue<br>FROM ORDER_DETAILS od<br>JOIN PRODUCT p<br>ON p.product_id = od.product_id<br>GROUP BY p.category_id;</code>                                                   | 82573 ms                | Index on <code>PRODUCT(category_id)</code> + reduce intermediate rows |  <code>SELECT p.category_id, SUM(agg.revenue)<br>FROM PRODUCT p<br>JOIN (<br>  SELECT product_id, SUM(quantity * unit_price) AS revenue<br>  FROM ORDER_DETAILS<br>  GROUP BY product_id<br>) agg<br>ON p.product_id = agg.product_id<br>GROUP BY p.category_id;</code>           | **55307 ms**           |


### Key Observations

- **Indexes significantly improve `GROUP BY` performance**  
  Indexes on grouping columns reduce full table scans and allow MySQL to perform grouping using indexed access paths, especially when the index matches the `GROUP BY` order.

- **Invisible indexes are ideal for controlled performance testing**  
  They allow testing query plans with and without specific indexes **without dropping them**, enabling safe experimentation in production-like environments.

- **Query rewrites often deliver greater performance gains than indexing alone**  
  Restructuring queries (e.g., removing unnecessary subqueries, reducing intermediate result sets) can outperform indexing by lowering logical work and memory usage.

- **Early aggregation dramatically reduces join cost on large datasets**  
  Aggregating data before joining large tables minimizes the number of rows participating in joins, which significantly reduces CPU, memory, and temporary table usage.

- **Always validate optimizations using `EXPLAIN ANALYZE`**  
  Execution time alone is insufficient. `EXPLAIN ANALYZE` reveals actual row counts, join strategies, and execution paths, helping confirm whether an optimization is truly effective.
