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

