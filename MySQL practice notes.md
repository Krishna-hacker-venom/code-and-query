# MySQL practice sheet

Dec 30, 2026 · @Krishna

## Setup: sample database

Every question in this sheet runs on one sample database, `practice_db`. Run the script below once in MySQL 8.0 or later, then start practicing.

**Quick idea:** A database is a set of tables. Each table works like a register: every row is one record, and every column is one field (name, salary, date).

**How to use this sheet:**

1. Install MySQL 8.0 or newer (MySQL Workbench or the command line both work).
2. Copy the script below and run it once.
3. Write each answer yourself first, then open the **Answer** toggle to check.
4. Broke something? Run the script again to reset the database.
5. Level tags: **[E]** easy, **[M]** medium, **[H]** hard.

**Tables in the database:**

- `departments`: 5 departments. Marketing has no employees and a NULL location.
- `employees`: 12 employees. `manager_id` points to another row’s `emp_id` in the same table (self reference).
- `customers`: 6 customers. Deepak has never placed an order.
- `products`: 8 products. Monitor has never been ordered.
- `orders`: 10 orders from January to May 2024.
- `order_items`: which products are in each order, and how many.

Some NULLs are intentional: Arjun’s email, Suresh’s salary and department, and Karan’s phone.

```sql
DROP DATABASE IF EXISTS practice_db;
CREATE DATABASE practice_db;
USE practice_db;

CREATE TABLE departments (
  dept_id   INT PRIMARY KEY,
  dept_name VARCHAR(50) NOT NULL UNIQUE,
  location  VARCHAR(50)
);

CREATE TABLE employees (
  emp_id     INT PRIMARY KEY AUTO_INCREMENT,
  first_name VARCHAR(50) NOT NULL,
  last_name  VARCHAR(50),
  email      VARCHAR(100) UNIQUE,
  gender     CHAR(1),
  hire_date  DATE,
  salary     DECIMAL(10,2),
  dept_id    INT,
  manager_id INT,
  FOREIGN KEY (dept_id)    REFERENCES departments(dept_id),
  FOREIGN KEY (manager_id) REFERENCES employees(emp_id)
);

CREATE TABLE customers (
  customer_id INT PRIMARY KEY AUTO_INCREMENT,
  name        VARCHAR(100) NOT NULL,
  city        VARCHAR(50),
  phone       VARCHAR(15),
  signup_date DATE
);

CREATE TABLE products (
  product_id   INT PRIMARY KEY AUTO_INCREMENT,
  product_name VARCHAR(100) NOT NULL,
  category     VARCHAR(50),
  price        DECIMAL(10,2) CHECK (price >= 0),
  stock        INT DEFAULT 0
);

CREATE TABLE orders (
  order_id    INT PRIMARY KEY AUTO_INCREMENT,
  customer_id INT,
  order_date  DATE,
  status      VARCHAR(20) DEFAULT 'Pending',
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
  order_id   INT,
  product_id INT,
  quantity   INT NOT NULL,
  unit_price DECIMAL(10,2),
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id)   REFERENCES orders(order_id),
  FOREIGN KEY (product_id) REFERENCES products(product_id)
);

INSERT INTO departments VALUES
(1,'HR','Mumbai'), (2,'IT','Bengaluru'), (3,'Sales','Delhi'),
(4,'Finance','Mumbai'), (5,'Marketing',NULL);

INSERT INTO employees VALUES
(1,'Rajesh','Sharma','rajesh@corp.com','M','2015-03-10',150000,2,NULL),
(2,'Priya','Verma','priya@corp.com','F','2017-06-15',90000,1,1),
(3,'Amit','Patel','amit@corp.com','M','2018-01-20',85000,2,1),
(4,'Sneha','Iyer','sneha@corp.com','F','2019-11-05',72000,2,3),
(5,'Vikram','Singh','vikram@corp.com','M','2016-08-25',95000,3,1),
(6,'Neha','Gupta','neha@corp.com','F','2020-02-14',60000,3,5),
(7,'Arjun','Reddy',NULL,'M','2021-07-01',55000,3,5),
(8,'Kavya','Nair','kavya@corp.com','F','2019-04-18',72000,4,1),
(9,'Rohan','Mehta','rohan@corp.com','M','2022-09-12',48000,4,8),
(10,'Anjali','Desai','anjali@corp.com','F','2023-01-09',45000,1,2),
(11,'Suresh','Kumar','suresh@corp.com','M','2020-10-30',NULL,NULL,1),
(12,'Pooja','Joshi','pooja@corp.com','F','2021-12-01',85000,2,3);

INSERT INTO customers VALUES
(1,'Ravi Kumar','Mumbai','9876500001','2023-01-15'),
(2,'Meena Shah','Delhi','9876500002','2023-02-20'),
(3,'Karan Malhotra','Bengaluru',NULL,'2023-03-05'),
(4,'Fatima Khan','Mumbai','9876500004','2023-05-11'),
(5,'Ananya Rao','Pune','9876500005','2023-07-22'),
(6,'Deepak Yadav','Delhi','9876500006','2024-01-03');

INSERT INTO products VALUES
(1,'Laptop','Electronics',55000,10), (2,'Mouse','Electronics',500,200),
(3,'Keyboard','Electronics',1500,150), (4,'Office Chair','Furniture',7000,25),
(5,'Desk','Furniture',12000,8), (6,'Notebook','Stationery',50,1000),
(7,'Pen','Stationery',20,5000), (8,'Monitor','Electronics',9000,0);

INSERT INTO orders VALUES
(101,1,'2024-01-10','Delivered'), (102,2,'2024-01-15','Delivered'),
(103,1,'2024-02-05','Shipped'),   (104,3,'2024-02-20','Delivered'),
(105,4,'2024-03-01','Cancelled'), (106,2,'2024-03-12','Delivered'),
(107,5,'2024-03-25','Pending'),   (108,3,'2024-04-02','Shipped'),
(109,1,'2024-04-18','Delivered'), (110,4,'2024-05-05','Pending');

INSERT INTO order_items VALUES
(101,1,1,55000), (101,2,2,500),  (102,4,1,7000),  (102,6,10,50),
(103,3,1,1500),  (103,7,20,20),  (104,1,1,55000), (104,5,1,12000),
(105,2,1,500),   (106,6,5,50),   (106,7,10,20),   (107,4,2,7000),
(108,3,2,1500),  (108,2,1,500),  (109,5,1,12000), (110,1,1,55000);
```

## 1. Basics: SELECT, aliases, DISTINCT, ORDER BY, LIMIT

`SELECT` picks the columns you want, `ORDER BY` sorts the rows, and `LIMIT` caps how many rows come back.

- `SELECT col1, col2 FROM table;` reads columns from a table. `*` means all columns.
- `AS` gives a column a temporary name (alias). Use backticks if the alias has a space.
- `DISTINCT` removes duplicate rows from the result.
- `ORDER BY col ASC | DESC` sorts. ASC is the default. In MySQL, NULLs come first in ASC order.
- `LIMIT n OFFSET m` skips m rows, then returns n rows. `LIMIT m, n` is the same thing.

**Q1. [E]** Show every row and every column of the `employees` table.

<details><summary>Answer</summary>

```sql
SELECT * FROM employees;
```

</details>

**Q2. [E]** Show each employee’s first name, last name and salary.

<details><summary>Answer</summary>

```sql
SELECT first_name, last_name, salary
FROM employees;
```

</details>

**Q3. [E]** Show `first_name` as “Name” and `salary` as “Monthly Pay”.

<details><summary>Answer</summary>

```sql
SELECT first_name AS Name,
       salary     AS `Monthly Pay`
FROM employees;
```

Backticks are needed because the alias contains a space.

</details>

**Q4. [E]** List the cities your customers come from, each city only once.

<details><summary>Answer</summary>

```sql
SELECT DISTINCT city FROM customers;
```

Result: Mumbai, Delhi, Bengaluru, Pune (4 rows).

</details>

**Q5. [E]** List products from most expensive to cheapest.

<details><summary>Answer</summary>

```sql
SELECT product_name, price
FROM products
ORDER BY price DESC;
```

</details>

**Q6. [M]** Sort employees by `dept_id` (smallest first), and inside each department by salary (highest first).

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary
FROM employees
ORDER BY dept_id ASC, salary DESC;
```

The second column only breaks ties in the first.

</details>

**Q7. [E]** Show the 3 highest-paid employees.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

Result: Rajesh 150000, Vikram 95000, Priya 90000.

</details>

**Q8. [M]** Pagination: show the 4th, 5th and 6th highest-paid employees.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 3;   -- same as LIMIT 3, 3
```

</details>

**Q9. [E]** Show each product’s price and its price with 18% GST added.

<details><summary>Answer</summary>

```sql
SELECT product_name,
       price,
       price * 1.18 AS price_with_gst
FROM products;
```

</details>

**Q10. [E]** Show each employee’s full name in one column, like “Rajesh Sharma”.

<details><summary>Answer</summary>

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM employees;
```

</details>

**Q11. [E]** Use SELECT without a table to show 10 + 5 and today’s date.

<details><summary>Answer</summary>

```sql
SELECT 10 + 5 AS total, CURDATE() AS today;
```

</details>

**Q12. [M]** Show every unique (dept\_id, gender) combination.

<details><summary>Answer</summary>

```sql
SELECT DISTINCT dept_id, gender
FROM employees;
```

`DISTINCT` applies to the whole row, not just the first column.

</details>

**Q13. [M]** Sort employees by salary, lowest first, but put NULL salaries at the end.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
ORDER BY salary IS NULL, salary;
```

`salary IS NULL` is 0 for real values and 1 for NULL, so NULL rows sort last.

</details>

## 2. Filtering: WHERE, operators, LIKE, IN, BETWEEN, NULL

`WHERE` keeps only the rows that pass a condition. It runs before `SELECT`, so you cannot use a SELECT alias inside it.

- Comparison: `=`, `!=` or `<>`, `<`, `>`, `<=`, `>=`.
- Logical: `AND`, `OR`, `NOT`. AND is evaluated before OR, so use brackets.
- `BETWEEN a AND b` includes both ends.
- `IN (a, b, c)` is a short way to write several ORs.
- `LIKE` patterns: `%` matches any number of characters, `_` matches exactly one. With MySQL’s default collation, LIKE is case-insensitive.
- NULL means “unknown”. `= NULL` never matches. Use `IS NULL`, `IS NOT NULL`, or the null-safe `<=>`.

**Q1. [E]** Show employees earning more than 80,000.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
WHERE salary > 80000;
```

Result: Rajesh, Priya, Amit, Vikram, Pooja (5 rows).

</details>

**Q2. [E]** Show employees in the IT department (`dept_id = 2`).

<details><summary>Answer</summary>

```sql
SELECT * FROM employees WHERE dept_id = 2;
```

</details>

**Q3. [E]** Show female employees who work in IT.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE gender = 'F' AND dept_id = 2;
```

Result: Sneha, Pooja.

</details>

**Q4. [M]** Show employees in HR (1) or Finance (4) who earn more than 50,000. Why do the brackets matter?

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary
FROM employees
WHERE (dept_id = 1 OR dept_id = 4)
  AND salary > 50000;
```

Result: Priya, Kavya. Without brackets MySQL reads `dept_id = 1 OR (dept_id = 4 AND salary > 50000)`, which wrongly adds Anjali (HR, 45000).

</details>

**Q5. [E]** Show products priced from 1,000 to 10,000 (both ends included).

<details><summary>Answer</summary>

```sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 1000 AND 10000;
```

Result: Keyboard, Office Chair, Monitor.

</details>

**Q6. [E]** Show customers from Mumbai, Delhi or Pune using `IN`.

<details><summary>Answer</summary>

```sql
SELECT name, city
FROM customers
WHERE city IN ('Mumbai', 'Delhi', 'Pune');
```

</details>

**Q7. [E]** Show products that are not in the Electronics category.

<details><summary>Answer</summary>

```sql
SELECT product_name, category
FROM products
WHERE category <> 'Electronics';
```

</details>

**Q8. [E]** Show employees whose first name starts with “A”.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE first_name LIKE 'A%';
```

Result: Amit, Arjun, Anjali.

</details>

**Q9. [M]** Show customers whose name contains “an” anywhere.

<details><summary>Answer</summary>

```sql
SELECT name
FROM customers
WHERE name LIKE '%an%';
```

Result: Karan Malhotra, Fatima Khan, Ananya Rao. “Ananya” matches even with a capital A, because LIKE is case-insensitive by default.

</details>

**Q10. [M]** Show employees whose first name has exactly 4 letters.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE first_name LIKE '____';   -- 4 underscores
-- or: WHERE CHAR_LENGTH(first_name) = 4
```

Result: Amit, Neha.

</details>

**Q11. [E]** Show employees who have no email.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE email IS NULL;
```

Result: Arjun.

</details>

**Q12. [M]** Why does `WHERE salary = NULL` return no rows, even for Suresh?

<details><summary>Answer</summary>

Any comparison with NULL gives NULL (unknown), not TRUE, and WHERE only keeps TRUE rows. Use one of these:

```sql
SELECT first_name FROM employees WHERE salary IS NULL;
SELECT first_name FROM employees WHERE salary <=> NULL;  -- null-safe equal
```

</details>

**Q13. [M]** Show employees hired in 2020 or later who earn less than 60,000.

<details><summary>Answer</summary>

```sql
SELECT first_name, hire_date, salary
FROM employees
WHERE hire_date >= '2020-01-01'
  AND salary < 60000;
```

Result: Arjun, Rohan, Anjali. Suresh is left out because his salary is NULL.

</details>

**Q14. [M]** Show employees hired in 2019 without using `YEAR()`.

<details><summary>Answer</summary>

```sql
SELECT first_name, hire_date
FROM employees
WHERE hire_date >= '2019-01-01'
  AND hire_date <  '2020-01-01';
```

Result: Sneha, Kavya. `YEAR(hire_date) = 2019` also works, but wrapping a column in a function stops MySQL from using an index on it.

</details>

**Q15. [M]** Show employees whose salary is NOT between 50,000 and 90,000.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
WHERE salary NOT BETWEEN 50000 AND 90000;
```

Result: Rajesh, Vikram, Rohan, Anjali. NULL salaries are excluded by both BETWEEN and NOT BETWEEN.

</details>

**Q16. [M]** Show orders that are Pending or Shipped and were placed on or after 1 March 2024.

<details><summary>Answer</summary>

```sql
SELECT order_id, status, order_date
FROM orders
WHERE status IN ('Pending', 'Shipped')
  AND order_date >= '2024-03-01';
```

Result: 107, 108, 110.

</details>

**Q17. [H]** How do you search for a literal `_` or `%` with LIKE, for example emails that contain an underscore?

<details><summary>Answer</summary>

```sql
SELECT email FROM employees WHERE email LIKE '%\_%';
-- or pick your own escape character:
SELECT email FROM employees WHERE email LIKE '%!_%' ESCAPE '!';
```

The backslash (or the ESCAPE character) makes `_` a normal character instead of a wildcard. Our data has no such email, so both return 0 rows.

</details>

## 3. Built-in functions: string, number, date, CASE, IF, COALESCE

Functions change how a value looks in the result. They never change the data stored in the table.

- String: `CONCAT`, `CONCAT_WS`, `UPPER`, `LOWER`, `CHAR_LENGTH`, `LENGTH`, `SUBSTRING`, `LEFT`, `RIGHT`, `TRIM`, `REPLACE`, `LPAD`, `RPAD`, `LOCATE`, `SUBSTRING_INDEX`, `REVERSE`.
- Number: `ROUND`, `CEIL`, `FLOOR`, `TRUNCATE`, `ABS`, `MOD`, `POWER`, `SQRT`.
- Date: `NOW`, `CURDATE`, `YEAR`, `MONTH`, `MONTHNAME`, `DAYNAME`, `QUARTER`, `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_ADD`, `DATE_SUB`, `DATE_FORMAT`, `LAST_DAY`.
- Conditional: `CASE`, `IF`, `IFNULL`, `COALESCE`, `NULLIF`.
- Conversion: `CAST`, `CONVERT`.

**Q1. [E]** Show first names in uppercase and emails in lowercase.

<details><summary>Answer</summary>

```sql
SELECT UPPER(first_name), LOWER(email)
FROM employees;
```

</details>

**Q2. [E]** Show the first 3 letters of each product name.

<details><summary>Answer</summary>

```sql
SELECT product_name, LEFT(product_name, 3) AS short_name
FROM products;
-- or SUBSTRING(product_name, 1, 3)
```

SQL counts string positions from 1, not 0.

</details>

**Q3. [E]** Show how many characters are in each customer’s name.

<details><summary>Answer</summary>

```sql
SELECT name, CHAR_LENGTH(name) AS letters
FROM customers;
```

`CHAR_LENGTH` counts characters. `LENGTH` counts bytes, which differ for Hindi text or emoji.

</details>

**Q4. [M]** Pull the domain (the part after `@`) out of each employee’s email.

<details><summary>Answer</summary>

```sql
SELECT email, SUBSTRING_INDEX(email, '@', -1) AS domain
FROM employees;
-- or SUBSTRING(email, LOCATE('@', email) + 1)
```

`-1` means “take everything after the last `@`”.

</details>

**Q5. [M]** Mask customer phone numbers so only the last 4 digits show, like `XXXXXX0001`.

<details><summary>Answer</summary>

```sql
SELECT name,
       CONCAT(REPEAT('X', CHAR_LENGTH(phone) - 4), RIGHT(phone, 4)) AS masked
FROM customers;
```

Karan’s phone is NULL, so his masked value is NULL too.

</details>

**Q6. [E]** Show product names with “Office” replaced by “Work”.

<details><summary>Answer</summary>

```sql
SELECT REPLACE(product_name, 'Office', 'Work')
FROM products;
```

</details>

**Q7. [E]** Remove the spaces around `'   hello   '`, then only on the left, then only on the right.

<details><summary>Answer</summary>

```sql
SELECT TRIM('   hello   '), LTRIM('   hello   '), RTRIM('   hello   ');
```

</details>

**Q8. [M]** Build a label like `Rajesh Sharma - rajesh@corp.com`. Why is Arjun’s label NULL with `CONCAT`, and how do you fix it?

<details><summary>Answer</summary>

```sql
SELECT CONCAT(first_name, ' ', last_name, ' - ', email) FROM employees;
-- fix:
SELECT CONCAT_WS(' - ', CONCAT(first_name, ' ', last_name), email) FROM employees;
```

`CONCAT` returns NULL if any part is NULL, and Arjun’s email is NULL. `CONCAT_WS` (with separator) skips NULL parts.

</details>

**Q9. [E]** What do these return? `ROUND(1234.567, 1)`, `CEIL(4.1)`, `FLOOR(4.9)`, `TRUNCATE(4.567, 1)`, `MOD(10, 3)`, `ABS(-7)`, `POWER(2, 10)`.

<details><summary>Answer</summary>

```sql
SELECT ROUND(1234.567, 1), CEIL(4.1), FLOOR(4.9),
       TRUNCATE(4.567, 1), MOD(10, 3), ABS(-7), POWER(2, 10);
```

Result: 1234.6, 5, 4, 4.5, 1, 7, 1024. ROUND rounds, TRUNCATE just cuts.

</details>

**Q10. [E]** Show a 12.5% bonus on each salary, rounded to a whole number.

<details><summary>Answer</summary>

```sql
SELECT first_name, ROUND(salary * 0.125) AS bonus
FROM employees;
```

</details>

**Q11. [E]** Show the year and the month name each employee joined.

<details><summary>Answer</summary>

```sql
SELECT first_name, YEAR(hire_date) AS yr, MONTHNAME(hire_date) AS mon
FROM employees;
```

</details>

**Q12. [M]** Show how many days ago each order was placed, and how many full years each employee has worked.

<details><summary>Answer</summary>

```sql
SELECT order_id, DATEDIFF(CURDATE(), order_date) AS days_ago
FROM orders;

SELECT first_name, TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years_worked
FROM employees;
```

`DATEDIFF` only counts days. `TIMESTAMPDIFF` takes a unit: DAY, MONTH, YEAR and so on.

</details>

**Q13. [M]** Show each order’s expected delivery date: 7 days after the order date.

<details><summary>Answer</summary>

```sql
SELECT order_id, order_date,
       DATE_ADD(order_date, INTERVAL 7 DAY) AS expected_delivery
FROM orders;
-- also valid: order_date + INTERVAL 7 DAY
```

</details>

**Q14. [M]** Show `hire_date` in the format `10-Mar-2015`.

<details><summary>Answer</summary>

```sql
SELECT first_name, DATE_FORMAT(hire_date, '%d-%b-%Y') AS joined
FROM employees;
```

`%d` day, `%b` short month, `%M` full month, `%Y` 4-digit year, `%W` weekday name.

</details>

**Q15. [M]** Show employees who joined in January, February or March of any year.

<details><summary>Answer</summary>

```sql
SELECT first_name, hire_date
FROM employees
WHERE QUARTER(hire_date) = 1;
-- or MONTH(hire_date) IN (1, 2, 3)
```

Result: Rajesh, Amit, Neha, Anjali.

</details>

**Q16. [M]** Label each salary: 90,000 and above “High”, 60,000 and above “Medium”, anything lower “Low”, and NULL “Not set”.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       CASE
         WHEN salary IS NULL THEN 'Not set'
         WHEN salary >= 90000 THEN 'High'
         WHEN salary >= 60000 THEN 'Medium'
         ELSE 'Low'
       END AS band
FROM employees;
```

CASE stops at the first true branch, so order matters. Without the NULL check, Suresh would land in ELSE and show “Low”.

</details>

**Q17. [E]** Show “In stock” or “Out of stock” for each product using `IF`.

<details><summary>Answer</summary>

```sql
SELECT product_name,
       IF(stock > 0, 'In stock', 'Out of stock') AS availability
FROM products;
```

</details>

**Q18. [M]** Rewrite order status with the short CASE form: Delivered → “Done”, Cancelled → “Closed”, anything else → “Open”.

<details><summary>Answer</summary>

```sql
SELECT order_id,
       CASE status
         WHEN 'Delivered' THEN 'Done'
         WHEN 'Cancelled' THEN 'Closed'
         ELSE 'Open'
       END AS state
FROM orders;
```

</details>

**Q19. [E]** Show each employee’s email, or the text “no email” when it is NULL.

<details><summary>Answer</summary>

```sql
SELECT first_name, IFNULL(email, 'no email') AS email
FROM employees;
-- COALESCE(email, 'no email') gives the same result
```

`IFNULL` takes exactly 2 values. `COALESCE` takes any number and returns the first non-NULL one, and it is standard SQL.

</details>

**Q20. [M]** Divide each product’s price by its stock without risking a divide-by-zero.

<details><summary>Answer</summary>

```sql
SELECT product_name, price / NULLIF(stock, 0) AS price_per_unit
FROM products;
```

`NULLIF(a, b)` returns NULL when a = b. Monitor has stock 0, so it shows NULL instead of an error or warning.

</details>

**Q21. [M]** Convert product prices to whole numbers, and turn the text `'150'` into a number and add 10.

<details><summary>Answer</summary>

```sql
SELECT product_name, CAST(price AS SIGNED) AS price_int
FROM products;

SELECT CAST('150' AS UNSIGNED) + 10;   -- 160
```

Other CAST targets: `CHAR`, `DATE`, `DATETIME`, `DECIMAL(10,2)`.

</details>

## 4. Aggregation: COUNT, SUM, AVG, GROUP BY, HAVING, ROLLUP

Aggregate functions squeeze many rows into one value. `GROUP BY` makes one such value per group, and `HAVING` filters those groups.

- `COUNT(*)` counts rows. `COUNT(col)` counts non-NULL values. `COUNT(DISTINCT col)` counts unique non-NULL values.
- `SUM`, `AVG`, `MIN`, `MAX` all ignore NULLs.
- Every SELECT column must be either in `GROUP BY` or inside an aggregate function (MySQL 8 enforces this with `ONLY_FULL_GROUP_BY`).
- `WHERE` filters rows before grouping. `HAVING` filters groups after grouping.
- `WITH ROLLUP` adds subtotal and grand-total rows. `GROUP_CONCAT` joins a group’s values into one string.

**Q1. [E]** How many employees are there?

<details><summary>Answer</summary>

```sql
SELECT COUNT(*) AS total_employees FROM employees;
```

Result: 12.

</details>

**Q2. [M]** Compare `COUNT(*)`, `COUNT(salary)` and `COUNT(DISTINCT dept_id)` on employees. Why do they differ?

<details><summary>Answer</summary>

```sql
SELECT COUNT(*), COUNT(salary), COUNT(DISTINCT dept_id)
FROM employees;
```

Result: 12, 11, 4. Suresh’s salary and dept\_id are NULL, so he is skipped by the last two.

</details>

**Q3. [E]** Show the total, average, highest and lowest salary.

<details><summary>Answer</summary>

```sql
SELECT SUM(salary), ROUND(AVG(salary), 2), MAX(salary), MIN(salary)
FROM employees;
```

Result: 857000, 77909.09, 150000, 45000. AVG divides by 11, not 12, because the NULL salary is ignored.

</details>

**Q4. [E]** Count the employees in each department.

<details><summary>Answer</summary>

```sql
SELECT dept_id, COUNT(*) AS emp_count
FROM employees
GROUP BY dept_id;
```

Result: NULL → 1, 1 → 2, 2 → 4, 3 → 3, 4 → 2. NULL values form their own group.

</details>

**Q5. [E]** Show the average salary in each department.

<details><summary>Answer</summary>

```sql
SELECT dept_id, ROUND(AVG(salary)) AS avg_salary
FROM employees
GROUP BY dept_id;
```

Result: HR (1) 67500, IT (2) 98000, Sales (3) 70000, Finance (4) 60000, NULL group NULL.

</details>

**Q6. [E]** Show the number of products and the average price in each category.

<details><summary>Answer</summary>

```sql
SELECT category, COUNT(*) AS products, AVG(price) AS avg_price
FROM products
GROUP BY category;
```

Result: Electronics 4 / 16500, Furniture 2 / 9500, Stationery 2 / 35.

</details>

**Q7. [M]** Show departments that have more than 2 employees.

<details><summary>Answer</summary>

```sql
SELECT dept_id, COUNT(*) AS emp_count
FROM employees
GROUP BY dept_id
HAVING COUNT(*) > 2;
```

Result: dept 2 (4 employees), dept 3 (3 employees).

</details>

**Q8. [M]** For each department, count employees earning more than 60,000. Show only departments with at least 2 such employees.

<details><summary>Answer</summary>

```sql
SELECT dept_id, COUNT(*) AS high_earners
FROM employees
WHERE salary > 60000        -- filters rows first
GROUP BY dept_id
HAVING COUNT(*) >= 2;       -- then filters groups
```

Result: dept 2 with 4.

</details>

**Q9. [E]** Count orders by status, most common first.

<details><summary>Answer</summary>

```sql
SELECT status, COUNT(*) AS orders
FROM orders
GROUP BY status
ORDER BY orders DESC;
```

Result: Delivered 5, Shipped 2, Pending 2, Cancelled 1.

</details>

**Q10. [M]** Show the total value of each order, highest first.

<details><summary>Answer</summary>

```sql
SELECT order_id, SUM(quantity * unit_price) AS order_total
FROM order_items
GROUP BY order_id
ORDER BY order_total DESC;
```

Result starts: 104 → 67000, 101 → 56000, 110 → 55000. Smallest is 106 → 450.

</details>

**Q11. [M]** Show orders whose total value is more than 10,000.

<details><summary>Answer</summary>

```sql
SELECT order_id, SUM(quantity * unit_price) AS order_total
FROM order_items
GROUP BY order_id
HAVING order_total > 10000;
```

Result: 101, 104, 107, 109, 110. MySQL allows a SELECT alias inside HAVING; many other databases do not.

</details>

**Q12. [M]** Show total quantity sold per product, best seller first.

<details><summary>Answer</summary>

```sql
SELECT product_id, SUM(quantity) AS units_sold
FROM order_items
GROUP BY product_id
ORDER BY units_sold DESC;
```

Result starts: product 7 (Pen) 30, product 6 (Notebook) 15, product 2 (Mouse) 4.

</details>

**Q13. [E]** Count how many employees were hired each year.

<details><summary>Answer</summary>

```sql
SELECT YEAR(hire_date) AS yr, COUNT(*) AS hires
FROM employees
GROUP BY yr
ORDER BY yr;
```

2019, 2020 and 2021 have 2 hires each. Every other year has 1.

</details>

**Q14. [M]** Count orders per month, shown as `2024-01`, `2024-02` and so on.

<details><summary>Answer</summary>

```sql
SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, COUNT(*) AS orders
FROM orders
GROUP BY month
ORDER BY month;
```

Result: Jan 2, Feb 2, Mar 3, Apr 2, May 1.

</details>

**Q15. [M]** Pivot: show male and female counts side by side for each department.

<details><summary>Answer</summary>

```sql
SELECT dept_id,
       SUM(gender = 'M') AS male,
       SUM(gender = 'F') AS female
FROM employees
GROUP BY dept_id;
-- portable version: SUM(CASE WHEN gender = 'M' THEN 1 ELSE 0 END)
```

In MySQL a comparison returns 1 or 0, so SUM counts the matches. This trick is called conditional aggregation.

</details>

**Q16. [M]** List each department’s employee names in one comma-separated string.

<details><summary>Answer</summary>

```sql
SELECT dept_id,
       GROUP_CONCAT(first_name ORDER BY first_name SEPARATOR ', ') AS team
FROM employees
GROUP BY dept_id;
```

Dept 2 shows `Amit, Pooja, Rajesh, Sneha`.

</details>

**Q17. [H]** Show total stock per category plus a grand-total row labelled “All categories”.

<details><summary>Answer</summary>

```sql
SELECT IF(GROUPING(category), 'All categories', category) AS category,
       SUM(stock) AS total_stock
FROM products
GROUP BY category WITH ROLLUP;
```

Result: Electronics 360, Furniture 33, Stationery 6000, All categories 6393. `GROUPING()` returns 1 on the row ROLLUP added.

</details>

**Q18. [M]** Why does this query fail in MySQL 8, and how do you fix it? `SELECT dept_id, first_name, COUNT(*) FROM employees GROUP BY dept_id;`

<details><summary>Answer</summary>

Each department has many first names, so MySQL cannot pick one. `ONLY_FULL_GROUP_BY` rejects it. Fixes:

```sql
-- 1. aggregate it
SELECT dept_id, MIN(first_name), COUNT(*) FROM employees GROUP BY dept_id;
-- 2. group by it too
SELECT dept_id, first_name, COUNT(*) FROM employees GROUP BY dept_id, first_name;
-- 3. say any value is fine
SELECT dept_id, ANY_VALUE(first_name), COUNT(*) FROM employees GROUP BY dept_id;
```

</details>

**Q19. [E]** Which customers have placed more than one order?

<details><summary>Answer</summary>

```sql
SELECT customer_id, COUNT(*) AS order_count
FROM orders
GROUP BY customer_id
HAVING order_count > 1;
```

Result: customers 1 (3 orders), 2, 3 and 4 (2 orders each).

</details>

## 5. Joins: INNER, LEFT, RIGHT, SELF, CROSS, FULL OUTER

A join puts columns from two tables side by side by matching a key. The join type decides what happens to rows that have no match.

- `INNER JOIN`: only rows that match in both tables.
- `LEFT JOIN`: every row from the left table, plus matches from the right (NULL when there is none).
- `RIGHT JOIN`: the mirror of LEFT JOIN.
- `FULL OUTER JOIN`: MySQL does not have it. Combine a LEFT and a RIGHT join with `UNION`.
- `CROSS JOIN`: every row paired with every row (rows × rows).
- Self join: a table joined to itself using two aliases.
- Anti-join: `LEFT JOIN ... WHERE right_key IS NULL` finds rows with no match.

**Q1. [E]** Show each employee’s first name with their department name.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;
```

Result: 11 rows. Suresh is missing because his dept\_id is NULL.

</details>

**Q2. [E]** Show all 12 employees with their department name, even if they have no department.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id;
```

Suresh appears with `dept_name` NULL.

</details>

**Q3. [E]** Show every department with its employees, including departments that have none.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name, e.first_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id;
-- same result: FROM employees e RIGHT JOIN departments d ON ...
```

Marketing appears once with `first_name` NULL.

</details>

**Q4. [M]** Find departments that have no employees.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;
```

Result: Marketing.

</details>

**Q5. [M]** Find customers who have never placed an order.

<details><summary>Answer</summary>

```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

Result: Deepak Yadav.

</details>

**Q6. [M]** Find products that have never been ordered.

<details><summary>Answer</summary>

```sql
SELECT p.product_name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.order_id IS NULL;
```

Result: Monitor.

</details>

**Q7. [M]** Show each employee next to their manager’s name.

<details><summary>Answer</summary>

```sql
SELECT e.first_name AS employee, m.first_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

The same table is used twice with aliases `e` and `m`. LEFT JOIN keeps Rajesh, who has no manager.

</details>

**Q8. [M]** Find employees who earn at least as much as their manager.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, e.salary, m.first_name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary >= m.salary;
```

Result: Pooja (85000), whose manager Amit also earns 85000.

</details>

**Q9. [M]** Show order id, customer name, product name and quantity for every order line.

<details><summary>Answer</summary>

```sql
SELECT o.order_id, c.name, p.product_name, oi.quantity
FROM orders o
JOIN customers   c  ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products    p  ON p.product_id  = oi.product_id
ORDER BY o.order_id;
```

Result: 16 rows, one per order line.

</details>

**Q10. [M]** Show how much each customer has spent, ignoring cancelled orders, highest first.

<details><summary>Answer</summary>

```sql
SELECT c.name, SUM(oi.quantity * oi.unit_price) AS total_spent
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
WHERE o.status <> 'Cancelled'
GROUP BY c.customer_id, c.name
ORDER BY total_spent DESC;
```

Result: Karan 70500, Ravi 69900, Fatima 55000, Ananya 14000, Meena 7950.

</details>

**Q11. [M]** Show total revenue per month.

<details><summary>Answer</summary>

```sql
SELECT DATE_FORMAT(o.order_date, '%Y-%m') AS month,
       SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY month
ORDER BY month;
```

Result: Jan 63500, Feb 68900, Mar 14950, Apr 15500, May 55000.

</details>

**Q12. [M]** Show total revenue per product category.

<details><summary>Answer</summary>

```sql
SELECT p.category, SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
GROUP BY p.category
ORDER BY revenue DESC;
```

Result: Electronics 171500, Furniture 45000, Stationery 1350.

</details>

**Q13. [M]** Show the headcount of every department, with 0 for empty ones.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS headcount
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name;
```

Result: HR 2, IT 4, Sales 3, Finance 2, Marketing 0. `COUNT(*)` would wrongly give Marketing 1, because the LEFT JOIN still makes one row for it.

</details>

**Q14. [H]** Show every customer with their number of Delivered orders, including customers with 0.

<details><summary>Answer</summary>

```sql
SELECT c.name, COUNT(o.order_id) AS delivered_orders
FROM customers c
LEFT JOIN orders o
       ON o.customer_id = c.customer_id
      AND o.status = 'Delivered'      -- filter goes in ON
GROUP BY c.customer_id, c.name;
```

Result: Ravi 2, Meena 2, Karan 1, Fatima 0, Ananya 0, Deepak 0. If `status = 'Delivered'` goes in WHERE instead, the 0 rows disappear and the LEFT JOIN acts like an INNER JOIN.

</details>

**Q15. [E]** Build every possible (customer, product) pair for a recommendations list.

<details><summary>Answer</summary>

```sql
SELECT c.name, p.product_name
FROM customers c
CROSS JOIN products p;
```

Result: 6 × 8 = 48 rows. A CROSS JOIN needs no ON condition.

</details>

**Q16. [H]** MySQL has no FULL OUTER JOIN. Show all employees and all departments, matched where possible.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, d.dept_name
FROM employees e LEFT JOIN departments d ON e.dept_id = d.dept_id
UNION
SELECT e.first_name, d.dept_name
FROM employees e RIGHT JOIN departments d ON e.dept_id = d.dept_id;
```

Result: 13 rows: 11 matched pairs, Suresh with no department, and Marketing with no employee. `UNION` removes the matched rows that both halves return.

</details>

**Q17. [E]** Rewrite Q1 with `USING`. What is the risk of `NATURAL JOIN`?

<details><summary>Answer</summary>

```sql
SELECT e.first_name, d.dept_name
FROM employees e
JOIN departments d USING (dept_id);
```

`USING` works when both columns have the same name. `NATURAL JOIN` silently joins on every column with a matching name, so adding a column later can break the query.

</details>

**Q18. [H]** Find pairs of employees who have exactly the same salary, each pair listed once.

<details><summary>Answer</summary>

```sql
SELECT a.first_name, b.first_name, a.salary
FROM employees a
JOIN employees b
  ON a.salary = b.salary
 AND a.emp_id < b.emp_id;
```

Result: (Amit, Pooja) 85000 and (Sneha, Kavya) 72000. `a.emp_id < b.emp_id` stops a row pairing with itself and stops the mirror pair (Pooja, Amit).

</details>

**Q19. [E]** Show employees who work in departments located in Mumbai.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, d.dept_name
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
WHERE d.location = 'Mumbai';
```

Result: Priya, Anjali (HR), Kavya, Rohan (Finance).

</details>

## 6. Subqueries: scalar, IN, EXISTS, ANY/ALL, correlated, derived tables

A subquery is a query inside another query, in brackets. The inner query’s answer feeds the outer one.

- Scalar subquery: returns one value. Use it wherever a single value fits.
- `IN (subquery)`: returns a list of values.
- `EXISTS (subquery)`: true if the subquery returns at least one row.
- `> ALL (...)` means bigger than every value. `> ANY (...)` means bigger than at least one.
- Correlated subquery: the inner query uses a column from the outer query, so it runs once per outer row.
- Derived table: a subquery in `FROM`. It must have an alias.

**Q1. [E]** Show employees who earn more than the company’s average salary.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

Result: Rajesh, Priya, Amit, Vikram, Pooja. You cannot write `WHERE salary > AVG(salary)`: aggregates are not allowed in WHERE.

</details>

**Q2. [E]** Show the name of the highest-paid employee.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

Result: Rajesh, 150000. Unlike `ORDER BY ... LIMIT 1`, this also returns ties.

</details>

**Q3. [M]** Find the second-highest salary.

<details><summary>Answer</summary>

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

Result: 95000.

</details>

**Q4. [E]** Use `IN` with a subquery to show employees whose department is in Mumbai.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Mumbai');
```

Result: Priya, Kavya, Rohan, Anjali.

</details>

**Q5. [M]** Use `EXISTS` to show customers who have placed at least one order.

<details><summary>Answer</summary>

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

Result: everyone except Deepak. `SELECT 1` is a habit: EXISTS only checks whether a row exists, not what it holds.

</details>

**Q6. [M]** Use `NOT EXISTS` to show customers who have never ordered.

<details><summary>Answer</summary>

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

Result: Deepak Yadav.

</details>

**Q7. [H]** Find employees who are not anyone’s manager. Why does this return 0 rows, and how do you fix it? `SELECT first_name FROM employees WHERE emp_id NOT IN (SELECT manager_id FROM employees);`

<details><summary>Answer</summary>

Rajesh’s `manager_id` is NULL, so the list holds a NULL. `x NOT IN (1, 2, NULL)` is never TRUE, so every row is dropped. Fixes:

```sql
-- remove NULLs from the list
SELECT first_name FROM employees
WHERE emp_id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL);

-- or use NOT EXISTS, which handles NULL safely
SELECT e.first_name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM employees x WHERE x.manager_id = e.emp_id);
```

Result: Sneha, Neha, Arjun, Rohan, Anjali, Suresh, Pooja (7 rows).

</details>

**Q8. [M]** Show employees who earn more than the average salary of their own department.

<details><summary>Answer</summary>

```sql
SELECT e.first_name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (
  SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id
);
```

Result: Rajesh, Priya, Vikram, Kavya. This is correlated: the inner query uses `e.dept_id` from the outer row.

</details>

**Q9. [M]** Show each employee’s salary and how far it is from the company average.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       ROUND(salary - (SELECT AVG(salary) FROM employees), 2) AS diff_from_avg
FROM employees;
```

A scalar subquery can sit in the SELECT list.

</details>

**Q10. [M]** Find the average order value. Why can’t you write `AVG(SUM(quantity * unit_price))`?

<details><summary>Answer</summary>

```sql
SELECT AVG(order_total) AS avg_order_value
FROM (
  SELECT order_id, SUM(quantity * unit_price) AS order_total
  FROM order_items
  GROUP BY order_id
) AS t;
```

Result: 21785. Aggregates cannot be nested, so first make one row per order in a derived table, then average it. The alias `AS t` is required.

</details>

**Q11. [M]** Show employees who earn more than every Sales employee (dept 3).

<details><summary>Answer</summary>

```sql
SELECT first_name, salary
FROM employees
WHERE salary > ALL (SELECT salary FROM employees WHERE dept_id = 3);
```

Result: Rajesh. `> ALL` works like `> MAX(...)`, and `> ANY` works like `> MIN(...)`.

</details>

**Q12. [M]** Show products priced above the average price of their own category.

<details><summary>Answer</summary>

```sql
SELECT p.product_name, p.category, p.price
FROM products p
WHERE p.price > (
  SELECT AVG(x.price) FROM products x WHERE x.category = p.category
);
```

Result: Laptop, Desk, Notebook.

</details>

**Q13. [H]** Show the most recent order of each customer.

<details><summary>Answer</summary>

```sql
SELECT o.customer_id, o.order_id, o.order_date
FROM orders o
WHERE o.order_date = (
  SELECT MAX(o2.order_date) FROM orders o2 WHERE o2.customer_id = o.customer_id
);
```

Result: customer 1 → 109, 2 → 106, 3 → 108, 4 → 110, 5 → 107. Section 10 solves this with a window function.

</details>

**Q14. [M]** Find employees with the same department and the same salary as Amit, excluding Amit.

<details><summary>Answer</summary>

```sql
SELECT first_name
FROM employees
WHERE (dept_id, salary) = (SELECT dept_id, salary FROM employees WHERE first_name = 'Amit')
  AND first_name <> 'Amit';
```

Result: Pooja. This is a row subquery: it compares two columns at once.

</details>

**Q15. [M]** Show customers who bought a Laptop, using nested subqueries only (no joins).

<details><summary>Answer</summary>

```sql
SELECT name FROM customers
WHERE customer_id IN (
  SELECT customer_id FROM orders
  WHERE order_id IN (
    SELECT order_id FROM order_items
    WHERE product_id = (SELECT product_id FROM products WHERE product_name = 'Laptop')
  )
);
```

Result: Ravi Kumar, Karan Malhotra, Fatima Khan.

</details>

**Q16. [H]** Give a 5% raise to employees earning below the company average. Why does the obvious query fail with error 1093?

<details><summary>Answer</summary>

```sql
-- fails: MySQL won't read from the table it is updating
UPDATE employees SET salary = salary * 1.05
WHERE salary < (SELECT AVG(salary) FROM employees);

-- works: the derived table is computed first, as a temporary result
UPDATE employees SET salary = salary * 1.05
WHERE salary < (SELECT avg_sal FROM (SELECT AVG(salary) AS avg_sal FROM employees) AS t);
```

This changes data. Re-run the setup script afterwards to reset it.

</details>

**Q17. [M]** When should you pick IN, EXISTS or a JOIN?

<details><summary>Answer</summary>

- `IN`: a short, fixed list, or a subquery that returns a small set with no NULLs.
- `EXISTS` / `NOT EXISTS`: checking whether related rows exist. It is NULL-safe and stops at the first match.
- `JOIN`: when you also need columns from the other table.

MySQL 8 often rewrites IN and EXISTS into the same plan, so check with `EXPLAIN` when speed matters.

</details>

## 7. Set operations: UNION, UNION ALL, INTERSECT, EXCEPT

Set operations stack the results of two queries on top of each other. Joins put columns side by side; set operations add rows.

- `UNION` combines rows and removes duplicates. `UNION ALL` keeps duplicates and is faster.
- `INTERSECT` keeps rows found in both results. `EXCEPT` keeps rows in the first result but not the second. Both need MySQL 8.0.31 or later.
- Both queries must return the same number of columns, with compatible types. Column names come from the first query.
- One `ORDER BY` at the very end sorts the combined result.

**Q1. [E]** Make one list of every city that appears in `customers.city` or `departments.location`, with no duplicates.

<details><summary>Answer</summary>

```sql
SELECT city FROM customers
UNION
SELECT location FROM departments;
```

Result: Mumbai, Delhi, Bengaluru, Pune, NULL (5 rows). The NULL comes from Marketing’s location.

</details>

**Q2. [E]** Do the same with `UNION ALL`. How many rows come back?

<details><summary>Answer</summary>

```sql
SELECT city FROM customers
UNION ALL
SELECT location FROM departments;
```

Result: 11 rows (6 + 5), duplicates kept.

</details>

**Q3. [M]** Find cities that have both a customer and a department.

<details><summary>Answer</summary>

```sql
SELECT city FROM customers
INTERSECT
SELECT location FROM departments;

-- before MySQL 8.0.31:
SELECT DISTINCT city FROM customers
WHERE city IN (SELECT location FROM departments);
```

Result: Mumbai, Delhi, Bengaluru.

</details>

**Q4. [M]** Find customer cities that have no department. Why does a plain `NOT IN` version return nothing?

<details><summary>Answer</summary>

```sql
SELECT city FROM customers
EXCEPT
SELECT location FROM departments;

-- NOT IN version: the NULL location must be removed first
SELECT DISTINCT city FROM customers
WHERE city NOT IN (SELECT location FROM departments WHERE location IS NOT NULL);
```

Result: Pune. Without `IS NOT NULL`, Marketing’s NULL location makes every NOT IN check unknown, so no rows return.

</details>

**Q5. [M]** Build one contact list of all employees and customers with a “type” column, sorted by name.

<details><summary>Answer</summary>

```sql
SELECT CONCAT(first_name, ' ', last_name) AS name, 'Employee' AS type
FROM employees
UNION ALL
SELECT name, 'Customer'
FROM customers
ORDER BY name;
```

Result: 18 rows. The column names `name` and `type` come from the first query.

</details>

**Q6. [E]** Why does this fail? `SELECT first_name, salary FROM employees UNION SELECT name FROM customers;`

<details><summary>Answer</summary>

The first query returns 2 columns and the second returns 1. Both sides of a UNION must return the same number of columns. Fix it by adding a placeholder:

```sql
SELECT first_name, salary FROM employees
UNION
SELECT name, NULL FROM customers;
```

</details>

**Q7. [M]** List employees who work in IT or earn more than 90,000, each name once, using UNION.

<details><summary>Answer</summary>

```sql
SELECT first_name FROM employees WHERE dept_id = 2
UNION
SELECT first_name FROM employees WHERE salary > 90000;
```

Result: Rajesh, Amit, Sneha, Pooja, Vikram. Rajesh is in both halves but appears once. On one table, `WHERE dept_id = 2 OR salary > 90000` does the same job. UNION is most useful when the rows come from different tables.

</details>

## 8. DDL: CREATE, ALTER, DROP, TRUNCATE, data types, constraints

DDL (Data Definition Language) builds and changes the structure of tables. This section works on new practice tables (`students`, `courses`, `enrollments`), so the main sample data stays safe.

- `CREATE TABLE`, `ALTER TABLE` (ADD, MODIFY, CHANGE, RENAME COLUMN, DROP COLUMN), `DROP TABLE`, `TRUNCATE TABLE`, `RENAME TABLE`.
- Common types: `INT`, `BIGINT`, `TINYINT`, `DECIMAL(p,s)` for money, `FLOAT`/`DOUBLE` (approximate), `CHAR(n)` fixed length, `VARCHAR(n)` variable length, `TEXT`, `DATE`, `DATETIME`, `TIMESTAMP`, `BOOLEAN`, `ENUM`, `JSON`.
- Constraints: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK` (enforced since MySQL 8.0.16), `AUTO_INCREMENT`.
- DDL statements auto-commit. You cannot roll them back.

**Q1. [E]** Create a `students` table: auto-increment primary key, a required name, a unique email, an age that must be at least 16, a city that defaults to Mumbai, and a created-at timestamp that fills itself.

<details><summary>Answer</summary>

```sql
CREATE TABLE students (
  student_id INT AUTO_INCREMENT PRIMARY KEY,
  name       VARCHAR(100) NOT NULL,
  email      VARCHAR(100) UNIQUE,
  age        TINYINT CHECK (age >= 16),
  city       VARCHAR(50) DEFAULT 'Mumbai',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

</details>

**Q2. [M]** Create `courses` and an `enrollments` table that links students to courses. Use a composite primary key and named foreign keys. Deleting a student should delete their enrollments; deleting a course that has enrollments should be blocked.

<details><summary>Answer</summary>

```sql
CREATE TABLE courses (
  course_id INT PRIMARY KEY,
  title     VARCHAR(100) NOT NULL,
  fee       DECIMAL(8,2) NOT NULL DEFAULT 0
);

CREATE TABLE enrollments (
  student_id  INT,
  course_id   INT,
  enrolled_on DATE,
  PRIMARY KEY (student_id, course_id),
  CONSTRAINT fk_enr_student FOREIGN KEY (student_id)
    REFERENCES students(student_id) ON DELETE CASCADE,
  CONSTRAINT fk_enr_course FOREIGN KEY (course_id)
    REFERENCES courses(course_id) ON DELETE RESTRICT
);
```

`CASCADE` deletes child rows too. `RESTRICT` (the default) blocks the delete. `SET NULL` sets the child column to NULL instead.

</details>

**Q3. [E]** Add a `phone` column to `students`, placed right after `email`.

<details><summary>Answer</summary>

```sql
ALTER TABLE students ADD COLUMN phone VARCHAR(15) AFTER email;
```

Use `FIRST` instead of `AFTER col` to put it at the start.

</details>

**Q4. [M]** Make `students.name` hold up to 150 characters. What do you lose if you forget `NOT NULL`?

<details><summary>Answer</summary>

```sql
ALTER TABLE students MODIFY name VARCHAR(150) NOT NULL;
```

`MODIFY` replaces the whole column definition. Leave out `NOT NULL` and the column quietly becomes nullable.

</details>

**Q5. [E]** Rename the column `city` to `home_city`.

<details><summary>Answer</summary>

```sql
ALTER TABLE students RENAME COLUMN city TO home_city;
-- older way, which can also change the type:
-- ALTER TABLE students CHANGE city home_city VARCHAR(50) DEFAULT 'Mumbai';
```

</details>

**Q6. [E]** Remove the `phone` column.

<details><summary>Answer</summary>

```sql
ALTER TABLE students DROP COLUMN phone;
```

</details>

**Q7. [M]** Add a named unique constraint on `courses.title` and a named check that `fee` is not negative.

<details><summary>Answer</summary>

```sql
ALTER TABLE courses
  ADD CONSTRAINT uq_course_title UNIQUE (title),
  ADD CONSTRAINT chk_fee CHECK (fee >= 0);
```

Naming constraints makes error messages clearer and dropping them easier.

</details>

**Q8. [M]** Drop the foreign key `fk_enr_course`, the check `chk_fee` and the unique constraint `uq_course_title`.

<details><summary>Answer</summary>

```sql
ALTER TABLE enrollments DROP FOREIGN KEY fk_enr_course;
ALTER TABLE courses DROP CHECK chk_fee;
ALTER TABLE courses DROP INDEX uq_course_title;   -- UNIQUE is stored as an index
```

</details>

**Q9. [E]** Show the list of tables, the columns of `students`, and the full `CREATE` statement for it.

<details><summary>Answer</summary>

```sql
SHOW TABLES;
DESCRIBE students;            -- or SHOW COLUMNS FROM students;
SHOW CREATE TABLE students;
```

</details>

**Q10. [E]** Rename `courses` to `subjects`, then rename it back.

<details><summary>Answer</summary>

```sql
RENAME TABLE courses TO subjects;
RENAME TABLE subjects TO courses;
-- also valid: ALTER TABLE courses RENAME TO subjects;
```

</details>

**Q11. [M]** Make a full copy of `products` with its data, and an empty copy with only its structure.

<details><summary>Answer</summary>

```sql
CREATE TABLE products_backup AS SELECT * FROM products;  -- data, but no keys or indexes
CREATE TABLE products_empty LIKE products;               -- structure and indexes, no data
```

</details>

**Q12. [M]** What is the difference between `DELETE FROM t`, `TRUNCATE TABLE t` and `DROP TABLE t`?

<details><summary>Answer</summary>

- `DELETE`: DML. Removes rows one by one, can use WHERE, can be rolled back, fires triggers, keeps the AUTO\_INCREMENT counter.
- `TRUNCATE`: DDL. Empties the whole table fast, resets AUTO\_INCREMENT, cannot be rolled back, fires no triggers, and fails if another table’s foreign key points to it.
- `DROP`: DDL. Deletes the table itself, structure and data.

</details>

**Q13. [M]** Pick the best data type for: a price, a phone number, a yes/no flag, a 2-letter country code, an order status from a fixed list, a blog post body, and an exact meeting time.

<details><summary>Answer</summary>

- Price: `DECIMAL(10,2)`. FLOAT stores approximations, so money totals drift.
- Phone: `VARCHAR(15)`. Numbers lose leading zeros and the `+` sign.
- Yes/no: `BOOLEAN` (MySQL stores it as `TINYINT(1)`).
- Country code: `CHAR(2)`, since it is always 2 characters.
- Status: `ENUM('Pending','Shipped','Delivered','Cancelled')`, or a small lookup table.
- Blog body: `TEXT`.
- Meeting time: `DATETIME`. `TIMESTAMP` converts to UTC and only reaches the year 2038.

</details>

**Q14. [E]** Prove the CHECK constraint works: try to insert a 12-year-old student.

<details><summary>Answer</summary>

```sql
INSERT INTO students (name, age) VALUES ('Test', 12);
-- ERROR 3819: Check constraint 'students_chk_1' is violated.
```

</details>

**Q15. [E]** Add a `level` column to `courses` that only allows Beginner, Intermediate or Advanced, defaulting to Beginner.

<details><summary>Answer</summary>

```sql
ALTER TABLE courses
  ADD COLUMN level ENUM('Beginner', 'Intermediate', 'Advanced') DEFAULT 'Beginner';
```

</details>

**Q16. [H]** Add a generated column `line_total` to `order_items` that always equals `quantity * unit_price`.

<details><summary>Answer</summary>

```sql
ALTER TABLE order_items
  ADD COLUMN line_total DECIMAL(12,2)
  GENERATED ALWAYS AS (quantity * unit_price) STORED;
```

`STORED` saves the value on disk. `VIRTUAL` computes it on every read. You cannot insert into a generated column.

</details>

**Q17. [M]** Create a temporary table holding employees who earn more than 80,000. Who can see it, and when does it disappear?

<details><summary>Answer</summary>

```sql
CREATE TEMPORARY TABLE high_earners AS
SELECT emp_id, first_name, salary FROM employees WHERE salary > 80000;

SELECT * FROM high_earners;
```

Only your current connection can see it, and MySQL drops it when you disconnect.

</details>

**Q18. [E]** Drop the three practice tables. Why does the order matter?

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS enrollments;   -- child first
DROP TABLE IF EXISTS students, courses;
```

`enrollments` has foreign keys pointing at the other two. Dropping a parent first fails while a child still references it.

</details>

## 9. DML: INSERT, UPDATE, DELETE, upsert, REPLACE

DML (Data Manipulation Language) changes the rows inside tables. These questions change the sample data, so re-run the setup script when you finish this section.

- `INSERT INTO t (cols) VALUES (...), (...);` adds rows. `INSERT INTO t SELECT ...` copies rows from a query.
- `UPDATE t SET col = value WHERE ...;` changes rows. Without WHERE, every row changes.
- `DELETE FROM t WHERE ...;` removes rows. Without WHERE, every row goes.
- Upsert: `INSERT ... ON DUPLICATE KEY UPDATE` inserts, or updates the existing row if the key already exists.
- `REPLACE` deletes the old row and inserts a new one. `INSERT IGNORE` skips rows that would cause an error.
- Tip: run the WHERE as a `SELECT` first to see which rows will change.

**Q1. [E]** Add a new department: id 6, “Legal”, located in Pune.

<details><summary>Answer</summary>

```sql
INSERT INTO departments (dept_id, dept_name, location)
VALUES (6, 'Legal', 'Pune');
```

Listing the columns is safer than relying on their order.

</details>

**Q2. [E]** Add employee Riya Kapoor (riya@corp.com, hired today, salary 50,000, dept 6, manager 1) and let MySQL pick her id. Then show the id it picked.

<details><summary>Answer</summary>

```sql
INSERT INTO employees (first_name, last_name, email, gender, hire_date, salary, dept_id, manager_id)
VALUES ('Riya', 'Kapoor', 'riya@corp.com', 'F', CURDATE(), 50000, 6, 1);

SELECT LAST_INSERT_ID();   -- 13
```

</details>

**Q3. [E]** Insert three products in one statement: Tablet (Electronics, 25000, stock 15), Bookshelf (Furniture, 8000, stock 5), Marker (Stationery, 30, stock 500).

<details><summary>Answer</summary>

```sql
INSERT INTO products (product_name, category, price, stock) VALUES
('Tablet',    'Electronics', 25000, 15),
('Bookshelf', 'Furniture',    8000,  5),
('Marker',    'Stationery',     30, 500);
```

They get ids 9, 10 and 11. One multi-row INSERT is much faster than three separate ones.

</details>

**Q4. [E]** Raise the price of every Stationery product by 10%.

<details><summary>Answer</summary>

```sql
UPDATE products
SET price = price * 1.10
WHERE category = 'Stationery';
```

</details>

**Q5. [E]** Move Suresh (emp\_id 11) to HR and set his salary to 50,000.

<details><summary>Answer</summary>

```sql
UPDATE employees
SET dept_id = 1, salary = 50000
WHERE emp_id = 11;
```

Filter by the primary key so exactly one row changes.

</details>

**Q6. [M]** What does `UPDATE employees SET salary = 0;` do, and how does safe update mode protect you?

<details><summary>Answer</summary>

It sets every employee’s salary to 0. With safe updates on (MySQL Workbench turns it on by default), MySQL refuses UPDATE and DELETE statements that have no key column in WHERE and no LIMIT, with error 1175.

```sql
SET SQL_SAFE_UPDATES = 1;   -- turn on
SET SQL_SAFE_UPDATES = 0;   -- turn off (careful)
```

</details>

**Q7. [M]** Mark orders placed before 1 March 2024 that are still “Shipped” as “Delivered”.

<details><summary>Answer</summary>

```sql
UPDATE orders
SET status = 'Delivered'
WHERE status = 'Shipped'
  AND order_date < '2024-03-01';
```

One row changes: order 103.

</details>

**Q8. [M]** Reduce each product’s stock by the quantity ordered in order 110 (an UPDATE with a JOIN).

<details><summary>Answer</summary>

```sql
UPDATE products p
JOIN order_items oi ON oi.product_id = p.product_id
SET p.stock = p.stock - oi.quantity
WHERE oi.order_id = 110;
```

Laptop stock goes from 10 to 9.

</details>

**Q9. [M]** Delete all cancelled orders. Why does `DELETE FROM orders WHERE status = 'Cancelled';` fail?

<details><summary>Answer</summary>

Order 105 still has a row in `order_items`, and its foreign key blocks the delete (error 1451). Delete the children first, ideally inside a transaction:

```sql
START TRANSACTION;
DELETE FROM order_items
WHERE order_id IN (SELECT order_id FROM orders WHERE status = 'Cancelled');
DELETE FROM orders WHERE status = 'Cancelled';
COMMIT;
```

</details>

**Q10. [M]** Copy every Delivered order into a new `orders_archive` table.

<details><summary>Answer</summary>

```sql
CREATE TABLE orders_archive LIKE orders;

INSERT INTO orders_archive
SELECT * FROM orders WHERE status = 'Delivered';
```

</details>

**Q11. [M]** Upsert: insert product 2 (Mouse) with stock 50. If product 2 already exists, add 50 to its stock instead.

<details><summary>Answer</summary>

```sql
INSERT INTO products (product_id, product_name, category, price, stock)
VALUES (2, 'Mouse', 'Electronics', 500, 50) AS new
ON DUPLICATE KEY UPDATE stock = stock + new.stock;
```

Mouse stock goes from 200 to 250. The `AS new` alias needs MySQL 8.0.19+. Older versions write `stock = stock + VALUES(stock)`, which is now deprecated.

</details>

**Q12. [M]** Compare `REPLACE INTO`, `INSERT IGNORE` and `ON DUPLICATE KEY UPDATE` when the key already exists.

<details><summary>Answer</summary>

- `ON DUPLICATE KEY UPDATE`: keeps the row and changes only the columns you name.
- `REPLACE INTO`: deletes the old row, then inserts the new one. Columns you leave out reset to their defaults, and delete rules on child rows still apply.
- `INSERT IGNORE`: skips the duplicate row with a warning and keeps the old row unchanged. It also hides other errors, so use it with care.

</details>

**Q13. [M]** Delete the Legal department (dept 6). Why does it fail, and what are your options?

<details><summary>Answer</summary>

Riya still belongs to dept 6, so the foreign key blocks it. Move or remove her first:

```sql
UPDATE employees SET dept_id = NULL WHERE dept_id = 6;
DELETE FROM departments WHERE dept_id = 6;
```

Other options are deleting her row, or defining the foreign key with `ON DELETE SET NULL` or `ON DELETE CASCADE`.

</details>

**Q14. [E]** Delete the 2 oldest orders from `orders_archive`.

<details><summary>Answer</summary>

```sql
DELETE FROM orders_archive
ORDER BY order_date
LIMIT 2;
```

MySQL allows ORDER BY and LIMIT on a single-table DELETE or UPDATE.

</details>

**Q15. [H]** Give raises by department in one statement: IT 10%, Sales 8%, everyone else 5%.

<details><summary>Answer</summary>

```sql
UPDATE employees
SET salary = salary * CASE dept_id
                        WHEN 2 THEN 1.10
                        WHEN 3 THEN 1.08
                        ELSE 1.05
                      END
WHERE emp_id > 0;
```

`WHERE emp_id > 0` uses the key column, so safe update mode allows it. NULL salaries stay NULL.

</details>

## 10. Window functions: ROW\_NUMBER, RANK, LAG/LEAD, running totals

A window function calculates across a set of related rows but, unlike GROUP BY, keeps every row in the result. Needs MySQL 8.0+.

- Syntax: `function() OVER (PARTITION BY col ORDER BY col frame)`.
- `PARTITION BY` splits rows into groups (like GROUP BY, without collapsing them). `ORDER BY` sets the order inside each group.
- Ranking: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `PERCENT_RANK`, `CUME_DIST`.
- Value: `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`.
- Aggregates work as windows too: `SUM(...) OVER (...)`, `AVG(...) OVER (...)`.
- Frame: `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` limits which rows the function sees.
- Window functions run after WHERE, GROUP BY and HAVING, so to filter on one, wrap the query in a subquery or CTE.

**Q1. [E]** Number every employee from highest to lowest salary.

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
FROM employees;
```

Suresh (NULL salary) comes last: in MySQL, NULL sorts lowest.

</details>

**Q2. [M]** Show `ROW_NUMBER`, `RANK` and `DENSE_RANK` by salary side by side. What happens at the ties?

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM employees;
```

Amit and Pooja (85000) both get RANK 4 and DENSE\_RANK 4. Next, Sneha and Kavya (72000) get RANK 6 (rank 5 is skipped) but DENSE\_RANK 5 (no gap). ROW\_NUMBER never ties.

</details>

**Q3. [M]** Rank employees by salary inside each department.

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary,
       RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
FROM employees;
```

In IT: Rajesh 1, Amit 2, Pooja 2, Sneha 4. Ranking restarts at 1 in each department.

</details>

**Q4. [H]** Show the top 2 salary levels in each department (ties included).

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary
FROM (
  SELECT first_name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dr
  FROM employees
  WHERE dept_id IS NOT NULL
) AS t
WHERE dr <= 2;
```

Result: 9 rows. IT returns 3 (Rajesh, Amit, Pooja) because Amit and Pooja tie. `WHERE dr <= 2` cannot go in the inner query, because the window is not computed yet at that point.

</details>

**Q5. [M]** Show each employee’s salary next to the average salary of their department, keeping every row.

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary,
       ROUND(AVG(salary) OVER (PARTITION BY dept_id)) AS dept_avg
FROM employees;
```

GROUP BY would give one row per department. The window keeps all 12 rows.

</details>

**Q6. [M]** Show what percentage of their department’s total salary each employee earns.

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary,
       ROUND(100 * salary / SUM(salary) OVER (PARTITION BY dept_id), 1) AS pct_of_dept
FROM employees;
```

Rajesh earns 38.3% of IT’s 392000.

</details>

**Q7. [M]** Show each order’s total and a running total of revenue by order date.

<details><summary>Answer</summary>

```sql
WITH totals AS (
  SELECT o.order_id, o.order_date, SUM(oi.quantity * oi.unit_price) AS total
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.order_id
  GROUP BY o.order_id, o.order_date
)
SELECT order_id, order_date, total,
       SUM(total) OVER (ORDER BY order_date) AS running_total
FROM totals;
```

Running total: 56000, 63500, 65400, 132400 … ending at 217850. (`WITH` is covered in section 11.)

</details>

**Q8. [M]** For each order, show how many days have passed since the same customer’s previous order.

<details><summary>Answer</summary>

```sql
SELECT customer_id, order_id, order_date,
       LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_order,
       DATEDIFF(order_date,
                LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date)) AS gap_days
FROM orders;
```

Ravi’s gaps: NULL, 26, 73 days. A customer’s first order has no previous row, so LAG gives NULL.

</details>

**Q9. [M]** Show revenue per month and the change from the previous month.

<details><summary>Answer</summary>

```sql
WITH monthly AS (
  SELECT DATE_FORMAT(o.order_date, '%Y-%m') AS month,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.order_id
  GROUP BY month
)
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change_vs_prev
FROM monthly;
```

Changes: NULL, +5400, −53950, +550, +39500. `LEAD` looks at the next row instead of the previous one.

</details>

**Q10. [M]** Split employees with a salary into 4 salary bands (quartiles).

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       NTILE(4) OVER (ORDER BY salary DESC) AS quartile
FROM employees
WHERE salary IS NOT NULL;
```

11 rows split into groups of 3, 3, 3 and 2.

</details>

**Q11. [H]** Show each employee with the highest-paid and the lowest-paid person in their department. Why does `LAST_VALUE` need a frame?

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary,
       FIRST_VALUE(first_name) OVER w AS top_earner,
       LAST_VALUE(first_name)  OVER w AS lowest_earner
FROM employees
WHERE dept_id IS NOT NULL
WINDOW w AS (PARTITION BY dept_id ORDER BY salary DESC
             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING);
```

With ORDER BY, the default frame ends at the current row, so LAST\_VALUE would just return the current row. The full frame lets it see the whole department. `WINDOW w AS (...)` names a window so you can reuse it.

</details>

**Q12. [H]** Show a 3-order moving average of order totals (the current order and the 2 before it).

<details><summary>Answer</summary>

```sql
WITH totals AS (
  SELECT order_id, SUM(quantity * unit_price) AS total
  FROM order_items
  GROUP BY order_id
)
SELECT order_id, total,
       ROUND(AVG(total) OVER (ORDER BY order_id
                              ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)) AS moving_avg_3
FROM totals;
```

The first two rows average over fewer than 3 orders, because no earlier rows exist.

</details>

**Q13. [H]** Show the most recent order of each customer using `ROW_NUMBER`.

<details><summary>Answer</summary>

```sql
SELECT customer_id, order_id, order_date
FROM (
  SELECT customer_id, order_id, order_date,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders
) AS t
WHERE rn = 1;
```

Same answer as section 6, Q13, and this pattern (“top N per group”) is one of the most asked interview questions.

</details>

**Q14. [M]** What do `PERCENT_RANK()` and `CUME_DIST()` show?

<details><summary>Answer</summary>

```sql
SELECT first_name, salary,
       ROUND(PERCENT_RANK() OVER (ORDER BY salary), 2) AS pct_rank,
       ROUND(CUME_DIST()    OVER (ORDER BY salary), 2) AS cume_dist
FROM employees
WHERE salary IS NOT NULL;
```

`PERCENT_RANK` runs from 0 (lowest) to 1 (highest). `CUME_DIST` is the share of rows at or below the current value, so the top row is 1.

</details>

## 11. CTEs: WITH and recursive CTEs

A CTE (Common Table Expression) is a named temporary result that exists only for one query. It makes long queries readable, top to bottom. Needs MySQL 8.0+.

- `WITH name AS (query) SELECT ... FROM name;`
- Several CTEs: `WITH a AS (...), b AS (...)`. A later CTE can use an earlier one.
- `WITH RECURSIVE` lets a CTE refer to itself: an anchor query, then `UNION ALL`, then a recursive query with a stop condition.
- Recursion stops at 1000 levels by default (`cte_max_recursion_depth`).

**Q1. [E]** Use a CTE to show employees who earn more than the average salary.

<details><summary>Answer</summary>

```sql
WITH avg_sal AS (
  SELECT AVG(salary) AS a FROM employees
)
SELECT e.first_name, e.salary
FROM employees e
CROSS JOIN avg_sal
WHERE e.salary > avg_sal.a;
```

Result: same 5 people as section 6, Q1.

</details>

**Q2. [M]** Using two CTEs, find departments whose total salary is above the average department total.

<details><summary>Answer</summary>

```sql
WITH dept_totals AS (
  SELECT dept_id, SUM(salary) AS total
  FROM employees
  WHERE dept_id IS NOT NULL
  GROUP BY dept_id
),
avg_total AS (
  SELECT AVG(total) AS avg_t FROM dept_totals   -- uses the first CTE
)
SELECT d.dept_name, t.total
FROM dept_totals t
JOIN avg_total a   ON t.total > a.avg_t
JOIN departments d ON d.dept_id = t.dept_id;
```

Result: IT (392000). The average department total is 214250, so Sales (210000) just misses.

</details>

**Q3. [M]** Put every customer in a tier by spend (ignoring cancelled orders): 50,000+ Gold, 10,000+ Silver, otherwise Bronze. Include customers who never ordered.

<details><summary>Answer</summary>

```sql
WITH spend AS (
  SELECT o.customer_id, SUM(oi.quantity * oi.unit_price) AS total
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status <> 'Cancelled'
  GROUP BY o.customer_id
)
SELECT c.name,
       COALESCE(s.total, 0) AS total_spent,
       CASE
         WHEN COALESCE(s.total, 0) >= 50000 THEN 'Gold'
         WHEN COALESCE(s.total, 0) >= 10000 THEN 'Silver'
         ELSE 'Bronze'
       END AS tier
FROM customers c
LEFT JOIN spend s ON s.customer_id = c.customer_id;
```

Result: Ravi, Karan, Fatima Gold. Ananya Silver. Meena and Deepak Bronze.

</details>

**Q4. [E]** Use a recursive CTE to list the numbers 1 to 10.

<details><summary>Answer</summary>

```sql
WITH RECURSIVE nums AS (
  SELECT 1 AS n               -- anchor: the starting row
  UNION ALL
  SELECT n + 1 FROM nums      -- recursive step
  WHERE n < 10                -- stop condition
)
SELECT n FROM nums;
```

</details>

**Q5. [M]** Show every day of January 2024 with its number of orders, including days with 0 orders.

<details><summary>Answer</summary>

```sql
WITH RECURSIVE cal AS (
  SELECT DATE('2024-01-01') AS d
  UNION ALL
  SELECT d + INTERVAL 1 DAY FROM cal WHERE d < '2024-01-31'
)
SELECT cal.d, COUNT(o.order_id) AS orders
FROM cal
LEFT JOIN orders o ON o.order_date = cal.d
GROUP BY cal.d
ORDER BY cal.d;
```

Result: 31 rows. Only 10 Jan and 15 Jan show 1. Generating a calendar like this is the standard way to fill gaps in reports.

</details>

**Q6. [H]** Build the org chart: every employee with their level (Rajesh = 1) and their reporting path, such as `Rajesh > Amit > Pooja`.

<details><summary>Answer</summary>

```sql
WITH RECURSIVE org AS (
  SELECT emp_id, first_name, 1 AS level,
         CAST(first_name AS CHAR(200)) AS path
  FROM employees
  WHERE manager_id IS NULL                       -- start at the top
  UNION ALL
  SELECT e.emp_id, e.first_name, org.level + 1,
         CONCAT(org.path, ' > ', e.first_name)
  FROM employees e
  JOIN org ON e.manager_id = org.emp_id          -- go one level down
)
SELECT level, path FROM org ORDER BY path;
```

Level 2: Priya, Amit, Vikram, Kavya, Suresh. Level 3: everyone else. The anchor sets the column type, so `CAST(... AS CHAR(200))` makes room for long paths.

</details>

**Q7. [H]** Walk up the chain: list Rohan, his manager, his manager’s manager, and so on to the top.

<details><summary>Answer</summary>

```sql
WITH RECURSIVE chain AS (
  SELECT emp_id, first_name, manager_id
  FROM employees WHERE first_name = 'Rohan'
  UNION ALL
  SELECT e.emp_id, e.first_name, e.manager_id
  FROM employees e
  JOIN chain c ON e.emp_id = c.manager_id        -- go one level up
)
SELECT first_name FROM chain;
```

Result: Rohan, Kavya, Rajesh.

</details>

**Q8. [M]** When would you use a CTE instead of a subquery, a view or a temporary table? What happens if a recursive CTE never stops?

<details><summary>Answer</summary>

- CTE: one query, better readability, can be used several times in that query, and supports recursion.
- Subquery: small, one-off logic.
- View: the same logic reused by many queries or users.
- Temporary table: a large intermediate result you query many times in one session.

A runaway recursive CTE stops with error 3636 after 1000 levels. Raise the limit only if you need it: `SET SESSION cte_max_recursion_depth = 5000;`

</details>

## 12. Views, indexes and EXPLAIN

A view is a saved query you can use like a table. An index is a sorted lookup structure that lets MySQL find rows without reading the whole table. `EXPLAIN` shows how MySQL plans to run a query.

- `CREATE VIEW v AS SELECT ...;` stores the query, not the data. Every read runs it fresh.
- Views hide complex joins and limit which columns a user can see.
- `CREATE INDEX idx ON t (col);` speeds up WHERE, JOIN and ORDER BY on that column, but slows down INSERT, UPDATE and DELETE a little.
- Primary keys and UNIQUE columns get an index automatically. In MySQL, foreign keys do too.
- A composite index `(a, b)` helps filters on `a`, or on `a` and `b`, but not on `b` alone (the leftmost-prefix rule).
- In `EXPLAIN`, `type = ALL` means a full table scan. `ref`, `range` or `const` mean an index is used.

**Q1. [E]** Create a view `emp_details` with each employee’s full name, department name and salary.

<details><summary>Answer</summary>

```sql
CREATE VIEW emp_details AS
SELECT e.emp_id,
       CONCAT(e.first_name, ' ', e.last_name) AS full_name,
       d.dept_name,
       e.salary
FROM employees e
LEFT JOIN departments d ON d.dept_id = e.dept_id;

SELECT * FROM emp_details WHERE dept_name = 'IT';
```

</details>

**Q2. [M]** Create a view `order_summary` with one row per order: order id, customer name, status and order total.

<details><summary>Answer</summary>

```sql
CREATE VIEW order_summary AS
SELECT o.order_id, c.name AS customer, o.status,
       SUM(oi.quantity * oi.unit_price) AS order_total
FROM orders o
JOIN customers c    ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
GROUP BY o.order_id, c.name, o.status;

SELECT * FROM order_summary ORDER BY order_total DESC;
```

</details>

**Q3. [M]** Change `emp_details` so it also shows the hire date. Then drop the view.

<details><summary>Answer</summary>

```sql
CREATE OR REPLACE VIEW emp_details AS
SELECT e.emp_id,
       CONCAT(e.first_name, ' ', e.last_name) AS full_name,
       d.dept_name, e.salary, e.hire_date
FROM employees e
LEFT JOIN departments d ON d.dept_id = e.dept_id;

DROP VIEW IF EXISTS emp_details;
```

</details>

**Q4. [H]** Can you UPDATE through a view? What does `WITH CHECK OPTION` do?

<details><summary>Answer</summary>

A view is updatable when it reads from one table with no GROUP BY, DISTINCT, aggregates or UNION. `WITH CHECK OPTION` blocks changes that would make the row disappear from the view.

```sql
CREATE VIEW it_staff AS
SELECT emp_id, first_name, salary, dept_id
FROM employees WHERE dept_id = 2
WITH CHECK OPTION;

UPDATE it_staff SET salary = 90000 WHERE emp_id = 4;   -- works
UPDATE it_staff SET dept_id = 3 WHERE emp_id = 4;      -- ERROR 1369: CHECK OPTION failed
```

`order_summary` from Q2 is not updatable, because it uses GROUP BY.

</details>

**Q5. [E]** Create an index on `employees.last_name`, list the table’s indexes, and then drop it.

<details><summary>Answer</summary>

```sql
CREATE INDEX idx_emp_last_name ON employees (last_name);
SHOW INDEX FROM employees;
DROP INDEX idx_emp_last_name ON employees;
```

`SHOW INDEX` also lists the indexes MySQL created for the primary key, the UNIQUE email and both foreign keys.

</details>

**Q6. [M]** Run `EXPLAIN` on a search by `hire_date`, add an index on that column, and compare the plan.

<details><summary>Answer</summary>

```sql
EXPLAIN SELECT * FROM employees WHERE hire_date >= '2021-01-01';
-- type: ALL (full scan)

CREATE INDEX idx_hire_date ON employees (hire_date);

EXPLAIN SELECT * FROM employees WHERE hire_date >= '2021-01-01';
-- type: range, key: idx_hire_date (MySQL may still scan, since a 12-row table is tiny)
```

`EXPLAIN ANALYZE` actually runs the query and shows real timings.

</details>

**Q7. [M]** You often run `WHERE dept_id = ? AND salary > ?`. Design one index for it. Which of these queries can use it: filter on dept\_id only, on dept\_id and salary, on salary only?

<details><summary>Answer</summary>

```sql
CREATE INDEX idx_dept_salary ON employees (dept_id, salary);
```

It helps the first two. A filter on salary alone cannot use it, because salary is not the leftmost column. Put the equality column (`dept_id`) first and the range column (`salary`) second.

</details>

**Q8. [M]** Why can’t these filters use an index on `hire_date` or `email`? `WHERE YEAR(hire_date) = 2021` and `WHERE email LIKE '%@corp.com'`.

<details><summary>Answer</summary>

- Wrapping a column in a function hides its sorted values from the index. Rewrite as a range: `hire_date >= '2021-01-01' AND hire_date < '2022-01-01'`.
- A pattern starting with `%` has no fixed start to search from. `LIKE 'raj%'` can use an index; `LIKE '%raj'` cannot.

</details>

**Q9. [M]** Add a unique index so two customers can never share a phone number. What happens to the existing NULL phone?

<details><summary>Answer</summary>

```sql
CREATE UNIQUE INDEX uq_customer_phone ON customers (phone);
```

It is created without error. A UNIQUE index allows many NULLs, because NULL is never equal to another NULL.

</details>

**Q10. [M]** When should you not add an index?

<details><summary>Answer</summary>

- Very small tables, which MySQL scans quickly anyway.
- Columns with few distinct values, like `gender`, where an index barely narrows the search.
- Tables with heavy writes and few reads, since every index slows down each INSERT, UPDATE and DELETE.
- Columns no query filters, joins or sorts on.

</details>

## 13. Transactions: ACID, COMMIT, ROLLBACK, isolation levels, locks

A transaction is a group of statements that succeed or fail together: either all changes are saved, or none are. MySQL’s default engine, InnoDB, supports transactions.

- `START TRANSACTION` (or `BEGIN`) opens one. `COMMIT` saves it. `ROLLBACK` undoes it.
- `SAVEPOINT s1` marks a point. `ROLLBACK TO s1` undoes only the work after it.
- `autocommit` is ON by default, so every single statement is its own transaction unless you start one.
- DDL statements (CREATE, ALTER, DROP, TRUNCATE) commit automatically and cannot be rolled back.
- Isolation levels decide how much one transaction can see of another’s unfinished work. MySQL’s default is `REPEATABLE READ`.

Setup for this section (a small bank table):

```sql
CREATE TABLE accounts (
  acc_id  INT PRIMARY KEY,
  holder  VARCHAR(50),
  balance DECIMAL(10,2) CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1, 'Ravi', 5000), (2, 'Meena', 3000);
```

**Q1. [E]** Explain ACID using a bank transfer.

<details><summary>Answer</summary>

- **Atomicity**: the debit and the credit both happen, or neither does.
- **Consistency**: rules such as `balance >= 0` hold before and after.
- **Isolation**: two transfers running at the same time do not see each other’s half-finished work.
- **Durability**: once committed, the transfer survives a crash or power cut.

</details>

**Q2. [E]** Transfer 1,000 from Ravi to Meena safely.

<details><summary>Answer</summary>

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE acc_id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE acc_id = 2;
COMMIT;
```

Balances become Ravi 4000, Meena 4000.

</details>

**Q3. [E]** Inside a transaction, delete every row of `order_items`, count the rows, roll back, and count again.

<details><summary>Answer</summary>

```sql
START TRANSACTION;
DELETE FROM order_items;
SELECT COUNT(*) FROM order_items;   -- 0
ROLLBACK;
SELECT COUNT(*) FROM order_items;   -- 16 again
```

</details>

**Q4. [M]** Insert two products, but use a savepoint so only the first one is kept.

<details><summary>Answer</summary>

```sql
START TRANSACTION;
INSERT INTO products (product_name, category, price, stock) VALUES ('Webcam', 'Electronics', 3000, 20);
SAVEPOINT after_webcam;
INSERT INTO products (product_name, category, price, stock) VALUES ('Lamp', 'Furniture', 1200, 30);
ROLLBACK TO after_webcam;   -- undoes only the Lamp
COMMIT;                      -- saves the Webcam
```

</details>

**Q5. [H]** Transfer 6,000 from Ravi (who now has 4,000) to Meena, crediting Meena first. The debit fails the CHECK. What is the danger if you then run COMMIT?

<details><summary>Answer</summary>

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance + 6000 WHERE acc_id = 2;  -- succeeds
UPDATE accounts SET balance = balance - 6000 WHERE acc_id = 1;  -- ERROR 3819, CHECK failed
ROLLBACK;   -- required
```

MySQL undoes only the failed statement, not the whole transaction. A COMMIT here would save Meena’s +6000 with no matching debit, creating money from nothing. Your code must ROLLBACK when any step fails.

</details>

**Q6. [M]** Check whether autocommit is on, turn it off, and explain what changes.

<details><summary>Answer</summary>

```sql
SELECT @@autocommit;   -- 1 = on
SET autocommit = 0;
```

With autocommit off, your changes stay uncommitted until you run COMMIT. If you disconnect first, they are rolled back. Other sessions cannot see them until then.

</details>

**Q7. [M]** In this script, is the DELETE rolled back? `START TRANSACTION; DELETE FROM accounts WHERE acc_id = 2; CREATE TABLE temp_x (id INT); ROLLBACK;`

<details><summary>Answer</summary>

No. `CREATE TABLE` causes an implicit commit, which saves the DELETE before the ROLLBACK runs. The same happens with ALTER, DROP, TRUNCATE, RENAME, CREATE USER, GRANT and LOCK TABLES.

</details>

**Q8. [M]** Name the 4 isolation levels and the read problems each one prevents.

<details><summary>Answer</summary>

The problems first:
- **Dirty read**: you see another transaction’s change before it commits.
- **Non-repeatable read**: you read the same row twice and get different values.
- **Phantom read**: you run the same filter twice and new rows appear.

The levels, from weakest to strongest:
- `READ UNCOMMITTED`: prevents none of them.
- `READ COMMITTED`: prevents dirty reads.
- `REPEATABLE READ` (MySQL default): prevents dirty and non-repeatable reads. InnoDB also blocks most phantoms.
- `SERIALIZABLE`: prevents all three, but is the slowest.

</details>

**Q9. [E]** Show the current isolation level and change it for your session.

<details><summary>Answer</summary>

```sql
SELECT @@transaction_isolation;   -- REPEATABLE-READ
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

</details>

**Q10. [H]** Use two MySQL windows to see REPEATABLE READ in action.

<details><summary>Answer</summary>

```sql
-- Window A
START TRANSACTION;
SELECT balance FROM accounts WHERE acc_id = 1;   -- 4000

-- Window B (autocommit on)
UPDATE accounts SET balance = 9999 WHERE acc_id = 1;

-- Window A again
SELECT balance FROM accounts WHERE acc_id = 1;   -- still 4000
COMMIT;
SELECT balance FROM accounts WHERE acc_id = 1;   -- now 9999
```

Under REPEATABLE READ, A keeps reading the snapshot taken at its first read. Under READ COMMITTED, A’s second read would show 9999.

</details>

**Q11. [H]** Two customers try to buy the last Laptop at the same moment. Use locking so only one succeeds.

<details><summary>Answer</summary>

```sql
START TRANSACTION;
SELECT stock FROM products WHERE product_id = 1 FOR UPDATE;   -- locks the row
UPDATE products SET stock = stock - 1 WHERE product_id = 1 AND stock > 0;
COMMIT;
```

The second buyer’s `FOR UPDATE` waits until the first commits, then sees the new stock. `FOR SHARE` allows other reads but blocks writes.

</details>

**Q12. [H]** What is a deadlock, how does MySQL handle it, and how do you avoid it?

<details><summary>Answer</summary>

Transaction A locks row 1 and waits for row 2. Transaction B locks row 2 and waits for row 1. Neither can continue. InnoDB detects this and rolls back one of them with error 1213, and the application should retry it.

To avoid deadlocks, lock rows in the same order everywhere, keep transactions short, and index the columns in your WHERE so fewer rows get locked. `SHOW ENGINE INNODB STATUS` shows the latest deadlock.

</details>

## 14. Stored programs: variables, procedures, functions, cursors, triggers, events

Stored programs are blocks of SQL saved inside the database. Procedures run with `CALL`, functions return one value inside a query, triggers fire automatically on INSERT/UPDATE/DELETE, and events run on a schedule.

- `@name` is a user variable that lives for your session. `DECLARE name type` makes a local variable inside a program.
- Bodies with several statements need a different delimiter in the client: `DELIMITER //` before, `DELIMITER ;` after.
- Parameters: `IN` (input), `OUT` (output), `INOUT` (both).
- Control flow: `IF ... ELSEIF ... END IF`, `CASE`, `WHILE`, `REPEAT`, `LOOP` with `LEAVE` and `ITERATE`.
- Errors: `DECLARE ... HANDLER` catches them, `SIGNAL SQLSTATE '45000'` raises your own.
- Inside a trigger, `NEW.col` is the incoming value and `OLD.col` is the previous value.

**Q1. [E]** Save the highest salary in a user variable, then use it to find who earns it.

<details><summary>Answer</summary>

```sql
SELECT MAX(salary) INTO @max_sal FROM employees;
SELECT first_name FROM employees WHERE salary = @max_sal;   -- Rajesh
```

</details>

**Q2. [E]** Create a procedure `out_of_stock()` that lists products with zero stock, and call it.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE PROCEDURE out_of_stock()
BEGIN
  SELECT product_name FROM products WHERE stock = 0;
END //
DELIMITER ;

CALL out_of_stock();   -- Monitor
```

</details>

**Q3. [M]** Create `get_dept_employees(IN p_dept INT)` that lists the employees of one department.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE PROCEDURE get_dept_employees(IN p_dept INT)
BEGIN
  SELECT first_name, salary FROM employees WHERE dept_id = p_dept;
END //
DELIMITER ;

CALL get_dept_employees(2);
```

</details>

**Q4. [M]** Create `count_dept(IN p_dept INT, OUT p_count INT)` and read its output.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE PROCEDURE count_dept(IN p_dept INT, OUT p_count INT)
BEGIN
  SELECT COUNT(*) INTO p_count FROM employees WHERE dept_id = p_dept;
END //
DELIMITER ;

CALL count_dept(3, @n);
SELECT @n;   -- 3
```

</details>

**Q5. [E]** Create `double_it(INOUT x INT)` and use it on 21.

<details><summary>Answer</summary>

```sql
CREATE PROCEDURE double_it(INOUT x INT) SET x = x * 2;

SET @v = 21;
CALL double_it(@v);
SELECT @v;   -- 42
```

A one-statement body needs no BEGIN/END and no DELIMITER change.

</details>

**Q6. [M]** Create a function `with_gst(p)` that returns a price plus 18% GST, and use it in a SELECT.

<details><summary>Answer</summary>

```sql
CREATE FUNCTION with_gst(p DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
RETURN ROUND(p * 1.18, 2);

SELECT product_name, price, with_gst(price) FROM products;
```

If you get error 1418, MySQL wants you to declare the function `DETERMINISTIC`, `NO SQL` or `READS SQL DATA`.

</details>

**Q7. [M]** Create a function `experience_level(hire_date)` that returns Senior (8+ years), Mid (3+ years) or Junior.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE FUNCTION experience_level(p_hire DATE)
RETURNS VARCHAR(10)
NOT DETERMINISTIC NO SQL
BEGIN
  DECLARE yrs INT;
  SET yrs = TIMESTAMPDIFF(YEAR, p_hire, CURDATE());
  IF yrs >= 8 THEN RETURN 'Senior';
  ELSEIF yrs >= 3 THEN RETURN 'Mid';
  ELSE RETURN 'Junior';
  END IF;
END //
DELIMITER ;

SELECT first_name, experience_level(hire_date) FROM employees;
```

It is `NOT DETERMINISTIC` because the answer changes as `CURDATE()` moves on.

</details>

**Q8. [M]** Write a procedure `fill_numbers(IN p_max INT)` that inserts 1 to p\_max into a table `nums_tbl` using a WHILE loop.

<details><summary>Answer</summary>

```sql
CREATE TABLE nums_tbl (n INT);

DELIMITER //
CREATE PROCEDURE fill_numbers(IN p_max INT)
BEGIN
  DECLARE i INT DEFAULT 1;
  WHILE i <= p_max DO
    INSERT INTO nums_tbl VALUES (i);
    SET i = i + 1;
  END WHILE;
END //
DELIMITER ;

CALL fill_numbers(5);
SELECT * FROM nums_tbl;   -- 1 to 5
```

</details>

**Q9. [H]** Write `reduce_stock(p_product, p_qty)`: inside a transaction, raise an error if stock is too low, otherwise reduce it. Roll back on any error.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE PROCEDURE reduce_stock(IN p_product INT, IN p_qty INT)
BEGIN
  DECLARE v_stock INT;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    ROLLBACK;
    RESIGNAL;            -- pass the error on to the caller
  END;

  START TRANSACTION;
  SELECT stock INTO v_stock FROM products WHERE product_id = p_product FOR UPDATE;
  IF v_stock IS NULL OR v_stock < p_qty THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Not enough stock';
  END IF;
  UPDATE products SET stock = stock - p_qty WHERE product_id = p_product;
  COMMIT;
END //
DELIMITER ;

CALL reduce_stock(2, 5);   -- Mouse: 200 → 195
CALL reduce_stock(8, 1);   -- ERROR 1644: Not enough stock (Monitor has 0)
```

</details>

**Q10. [H]** Use a cursor to build a comma-separated list of the names in a department. Why does the declaration order matter?

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE PROCEDURE dept_names(IN p_dept INT, OUT p_list TEXT)
BEGIN
  DECLARE done INT DEFAULT 0;                       -- 1. variables
  DECLARE v_name VARCHAR(50);
  DECLARE cur CURSOR FOR                            -- 2. cursors
    SELECT first_name FROM employees WHERE dept_id = p_dept ORDER BY first_name;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;   -- 3. handlers

  SET p_list = '';
  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO v_name;
    IF done THEN LEAVE read_loop; END IF;
    SET p_list = CONCAT(p_list, IF(p_list = '', '', ', '), v_name);
  END LOOP;
  CLOSE cur;
END //
DELIMITER ;

CALL dept_names(2, @list);
SELECT @list;   -- Amit, Pooja, Rajesh, Sneha
```

MySQL requires variables first, then cursors, then handlers. The NOT FOUND handler sets `done` when FETCH runs out of rows. In real work, `GROUP_CONCAT` does this in one line; cursors are for row-by-row logic that SQL cannot express.

</details>

**Q11. [M]** Create a trigger that always saves new employee emails in lowercase.

<details><summary>Answer</summary>

```sql
CREATE TRIGGER trg_emp_email_lower
BEFORE INSERT ON employees
FOR EACH ROW
SET NEW.email = LOWER(NEW.email);
```

A BEFORE trigger can change `NEW` values before they are stored. An AFTER trigger cannot.

</details>

**Q12. [M]** Create a trigger that blocks any update that lowers an employee’s salary.

<details><summary>Answer</summary>

```sql
DELIMITER //
CREATE TRIGGER trg_no_salary_cut
BEFORE UPDATE ON employees
FOR EACH ROW
BEGIN
  IF NEW.salary < OLD.salary THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary cannot be reduced';
  END IF;
END //
DELIMITER ;
```

</details>

**Q13. [H]** Keep an audit log: every time a salary changes, record the employee, old salary, new salary, who changed it and when.

<details><summary>Answer</summary>

```sql
CREATE TABLE salary_audit (
  audit_id   INT AUTO_INCREMENT PRIMARY KEY,
  emp_id     INT,
  old_salary DECIMAL(10,2),
  new_salary DECIMAL(10,2),
  changed_by VARCHAR(100),
  changed_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

DELIMITER //
CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
  IF NOT (NEW.salary <=> OLD.salary) THEN
    INSERT INTO salary_audit (emp_id, old_salary, new_salary, changed_by)
    VALUES (OLD.emp_id, OLD.salary, NEW.salary, CURRENT_USER());
  END IF;
END //
DELIMITER ;

UPDATE employees SET salary = 50000 WHERE emp_id = 11;
SELECT * FROM salary_audit;   -- one row: NULL → 50000
```

`<=>` is used so a change from NULL to a value is also logged.

</details>

**Q14. [M]** Create a trigger that reduces product stock whenever a new order line is inserted.

<details><summary>Answer</summary>

```sql
CREATE TRIGGER trg_reduce_stock
AFTER INSERT ON order_items
FOR EACH ROW
UPDATE products
SET stock = stock - NEW.quantity
WHERE product_id = NEW.product_id;
```

</details>

**Q15. [E]** List your procedures, functions and triggers, show one’s code, and drop them.

<details><summary>Answer</summary>

```sql
SHOW PROCEDURE STATUS WHERE Db = 'practice_db';
SHOW FUNCTION STATUS  WHERE Db = 'practice_db';
SHOW TRIGGERS;
SHOW CREATE PROCEDURE reduce_stock;

DROP PROCEDURE IF EXISTS out_of_stock;
DROP FUNCTION  IF EXISTS with_gst;
DROP TRIGGER   IF EXISTS trg_reduce_stock;
```

</details>

**Q16. [M]** Create an event that runs every day and cancels orders that have been Pending for more than 30 days.

<details><summary>Answer</summary>

```sql
SET GLOBAL event_scheduler = ON;   -- needs admin rights

CREATE EVENT ev_cancel_old_pending
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_DATE + INTERVAL 1 DAY
DO
  UPDATE orders
  SET status = 'Cancelled'
  WHERE status = 'Pending'
    AND order_date < CURDATE() - INTERVAL 30 DAY;

SHOW EVENTS;
```

</details>

**Q17. [M]** What is the difference between a stored procedure and a stored function?

<details><summary>Answer</summary>

- A function returns exactly one value and is used inside a query, like `SELECT with_gst(price)`. It cannot return result sets or run COMMIT/ROLLBACK.
- A procedure is run with `CALL`. It can return several result sets, pass values back through OUT parameters, and manage transactions.

</details>

## 15. DCL: users, GRANT, REVOKE, roles

DCL (Data Control Language) decides who can connect and what each account may do. Run these as root or another admin account. The passwords below are examples only; choose your own strong ones.

- A MySQL account is `'user'@'host'`. `'%'` means any host, `'localhost'` means the same machine only.
- `GRANT privilege ON scope TO account;` and `REVOKE privilege ON scope FROM account;`
- Scopes: `*.*` (everything), `db.*` (one database), `db.table`, specific columns, or one routine.
- Common privileges: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `DROP`, `ALTER`, `INDEX`, `EXECUTE`, `ALL PRIVILEGES`.
- Roles (MySQL 8) bundle privileges, so you grant a role instead of a long list.
- Rule of least privilege: give each account only what it needs.

**Q1. [E]** Create an account `analyst` that can only connect from the local machine.

<details><summary>Answer</summary>

```sql
CREATE USER 'analyst'@'localhost' IDENTIFIED BY 'Example#Pass123';
```

</details>

**Q2. [E]** Give `analyst` read-only access to every table in `practice_db`.

<details><summary>Answer</summary>

```sql
GRANT SELECT ON practice_db.* TO 'analyst'@'localhost';
```

</details>

**Q3. [M]** Create `hr_intern`, who may see employee names and departments but not salaries or emails.

<details><summary>Answer</summary>

```sql
CREATE USER 'hr_intern'@'localhost' IDENTIFIED BY 'Example#Pass456';
GRANT SELECT (emp_id, first_name, last_name, dept_id)
  ON practice_db.employees TO 'hr_intern'@'localhost';
```

If hr\_intern runs `SELECT salary FROM employees`, MySQL returns error 1143 (column access denied). A view with only the allowed columns is another way to do this.

</details>

**Q4. [E]** Show the privileges of `analyst`.

<details><summary>Answer</summary>

```sql
SHOW GRANTS FOR 'analyst'@'localhost';
```

</details>

**Q5. [M]** Create a `shop_app` account for the website that can read, add and change orders and order lines, and nothing else.

<details><summary>Answer</summary>

```sql
CREATE USER 'shop_app'@'%' IDENTIFIED BY 'Example#Pass789';
GRANT SELECT, INSERT, UPDATE ON practice_db.orders      TO 'shop_app'@'%';
GRANT SELECT, INSERT, UPDATE ON practice_db.order_items TO 'shop_app'@'%';
```

No DELETE and no DROP: the app never needs them, so an attacker who takes over the app cannot use them either.

</details>

**Q6. [E]** Take INSERT on `orders` back from `shop_app`.

<details><summary>Answer</summary>

```sql
REVOKE INSERT ON practice_db.orders FROM 'shop_app'@'%';
```

</details>

**Q7. [M]** Create a role `read_only` with SELECT on `practice_db`, give it to `analyst`, and make it active at login.

<details><summary>Answer</summary>

```sql
CREATE ROLE 'read_only';
GRANT SELECT ON practice_db.* TO 'read_only';
GRANT 'read_only' TO 'analyst'@'localhost';
SET DEFAULT ROLE 'read_only' TO 'analyst'@'localhost';
```

A granted role stays inactive until it is a default role or the user runs `SET ROLE 'read_only';`.

</details>

**Q8. [M]** Let `shop_app` run the `reduce_stock` procedure from section 14 without direct UPDATE rights on `products`.

<details><summary>Answer</summary>

```sql
GRANT EXECUTE ON PROCEDURE practice_db.reduce_stock TO 'shop_app'@'%';
```

By default a procedure runs with its creator’s rights (`SQL SECURITY DEFINER`), so the app can change stock only through this checked path.

</details>

**Q9. [M]** Change `analyst`’s password, force a password change at next login, then lock the account.

<details><summary>Answer</summary>

```sql
ALTER USER 'analyst'@'localhost' IDENTIFIED BY 'Example#NewPass1';
ALTER USER 'analyst'@'localhost' PASSWORD EXPIRE;
ALTER USER 'analyst'@'localhost' ACCOUNT LOCK;     -- ACCOUNT UNLOCK reverses it
```

</details>

**Q10. [E]** Show who you are logged in as, and list all accounts on the server.

<details><summary>Answer</summary>

```sql
SELECT USER(), CURRENT_USER();
SELECT user, host FROM mysql.user;
```

`USER()` is who you said you were when connecting. `CURRENT_USER()` is the account MySQL actually matched you to.

</details>

**Q11. [E]** Delete the `hr_intern` account.

<details><summary>Answer</summary>

```sql
DROP USER IF EXISTS 'hr_intern'@'localhost';
```

</details>

**Q12. [M]** Attacker’s view: why is `GRANT ALL ON *.* TO 'shop_app'@'%' WITH GRANT OPTION` dangerous?

<details><summary>Answer</summary>

If an attacker finds SQL injection in the website, every query they inject runs with the app account’s rights. With ALL on `*.*` they can:
- read every database, including password hashes in `mysql.user`,
- drop or change any table,
- use the FILE privilege to read server files (`LOAD_FILE`) or write files (`SELECT ... INTO OUTFILE`),
- create new admin accounts for themselves, because of `WITH GRANT OPTION`.

With the narrow grants from Q5, the same injection can only touch orders. Least privilege limits how far a break-in spreads.

</details>

## 16. Security: SQL injection from an attacker’s view, and prepared statements

SQL injection happens when an app glues user input into a SQL string, so the input changes what the query means. The fix is to send input separately from the query, as parameters. Practise only on your own setup or on systems you have written permission to test.

- Attackers look for any input that ends up inside a query: login forms, search boxes, URL ids, cookies, headers.
- Main types: in-band (results or errors shown on the page, including UNION-based), blind (boolean or time-based), and second-order (stored now, triggered later).
- Defences: parameterized queries or prepared statements, least-privilege accounts (section 15), allowlist validation, and generic error pages.

Setup for this section (a demo login table):

```sql
CREATE TABLE app_users (
  user_id       INT AUTO_INCREMENT PRIMARY KEY,
  username      VARCHAR(50) UNIQUE,
  password_hash CHAR(64),
  role          VARCHAR(20)
);
INSERT INTO app_users (username, password_hash, role) VALUES
('admin', SHA2('Adm!n2024', 256), 'admin'),
('ravi',  SHA2('ravi@123', 256),  'user');
```

`SHA2` keeps the demo simple. Real apps should hash passwords with bcrypt or Argon2 in application code.

**Q1. [E]** In one or two sentences, what is SQL injection and why does it work?

<details><summary>Answer</summary>

The app builds a query by joining strings, so the database cannot tell the developer’s SQL from the user’s text. If the text contains a quote or SQL keywords, it becomes part of the command.

</details>

**Q2. [M]** A login page builds this string: `"SELECT * FROM app_users WHERE username = '" + u + "' AND password_hash = SHA2('" + p + "', 256)"`. What query runs if the attacker types ` admin' --  ` (with a space at the end) as the username and anything as the password?

<details><summary>Answer</summary>

```sql
SELECT * FROM app_users
WHERE username = 'admin' -- ' AND password_hash = SHA2('anything', 256)
```

The quote closes the username string early, and ` --  ` turns the rest of the line into a comment. The password check disappears, so the attacker is logged in as admin. In MySQL, `#` also starts a comment, and `--` needs a space after it.

</details>

**Q3. [M]** Same login page. What happens with the username ` ' OR 1=1 --  `?

<details><summary>Answer</summary>

```sql
SELECT * FROM app_users
WHERE username = '' OR 1=1 -- ' AND password_hash = ...
```

`1=1` is always true, so every user is returned. Many apps simply log in as the first row, which is often the admin.

</details>

**Q4. [H]** A search page runs `"SELECT product_name, price FROM products WHERE product_name LIKE '%" + term + "%'"`. What does the search term ` %' UNION SELECT username, password_hash FROM app_users --  ` do?

<details><summary>Answer</summary>

```sql
SELECT product_name, price FROM products WHERE product_name LIKE '%%'
UNION SELECT username, password_hash FROM app_users -- %'
```

The page now lists every product followed by every username and password hash. It works because UNION only needs the same number of columns (section 7). Attackers find that number by trying `ORDER BY 1`, `ORDER BY 2` and so on until an error appears.

</details>

**Q5. [M]** The page shows no data and no errors. How can an attacker still learn things (blind injection)?

<details><summary>Answer</summary>

- **Boolean-based**: compare ` ... AND 1=1 --  ` with ` ... AND 1=2 --  `. If the page looks different, they can ask yes/no questions, such as “is the first letter of the admin hash greater than ‘m’?”
- **Time-based**: ` ... AND SLEEP(5) --  `. If the page takes 5 seconds longer, the injection works, and `IF(condition, SLEEP(5), 0)` answers yes/no questions through timing.
- **Error-based**: making the database put data inside an error message that the page shows.

</details>

**Q6. [M]** `information_schema` is a built-in database that describes all others. Write queries that list the tables in the current database and the columns of `app_users`. Why do attackers care about it?

<details><summary>Answer</summary>

```sql
SELECT VERSION(), DATABASE(), USER();

SELECT table_name FROM information_schema.tables
WHERE table_schema = DATABASE();

SELECT column_name, data_type FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'app_users';
```

DBAs use these every day. After an injection, an attacker uses the same queries to map the database before pulling data out, so a least-privilege account sees as little as possible.

</details>

**Q7. [E]** Fix the login with a MySQL server-side prepared statement, and show that ` admin' --  ` no longer works.

<details><summary>Answer</summary>

```sql
PREPARE login FROM
  'SELECT user_id, role FROM app_users WHERE username = ? AND password_hash = SHA2(?, 256)';

SET @u = 'admin'' -- ', @p = 'anything';
EXECUTE login USING @u, @p;   -- 0 rows

SET @u = 'admin', @p = 'Adm!n2024';
EXECUTE login USING @u, @p;   -- 1 row: the real login

DEALLOCATE PREPARE login;
```

The `?` placeholders are filled as plain values after the query is parsed, so a quote in the input is just a character.

</details>

**Q8. [M]** Show the unsafe and the safe way to run the login query from Python (`mysql-connector-python`).

<details><summary>Answer</summary>

```python
# UNSAFE: input is glued into the SQL text
cur.execute(f"SELECT user_id FROM app_users WHERE username = '{username}'")

# SAFE: input is sent separately as parameters
cur.execute(
    "SELECT user_id, role FROM app_users WHERE username = %s AND password_hash = SHA2(%s, 256)",
    (username, password),
)
```

`%s` here is a placeholder handled by the driver, not Python string formatting. Never build it with `%` or f-strings yourself.

</details>

**Q9. [H]** A procedure sorts products by a column the user picks. Why can’t `?` protect a column name, and how do you make it safe?

<details><summary>Answer</summary>

Placeholders can only stand for values, not for identifiers such as column or table names. Check the input against an allowlist before building the SQL:

```sql
DELIMITER //
CREATE PROCEDURE sort_products(IN p_col VARCHAR(20))
BEGIN
  IF p_col NOT IN ('price', 'stock', 'product_name') THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Invalid sort column';
  END IF;
  SET @sql = CONCAT('SELECT product_name, price, stock FROM products ORDER BY ', p_col);
  PREPARE s FROM @sql;
  EXECUTE s;
  DEALLOCATE PREPARE s;
END //
DELIMITER ;

CALL sort_products('price');
CALL sort_products('price; DROP TABLE products');   -- rejected
```

</details>

**Q10. [M]** Why are escaping quotes or blocking words like `OR` and `UNION` not enough?

<details><summary>Answer</summary>

- Numeric inputs need no quotes at all: `WHERE id = 5 OR 1=1`.
- Blocklists are bypassed with mixed case, comments (`UN/**/ION`), encodings and functions such as `CHAR()`.
- Escaping depends on the character set and is easy to forget in one place out of hundreds.

Parameterized queries remove the problem at its root. Escaping and filtering are only extra layers.

</details>

**Q11. [H]** What is second-order SQL injection?

<details><summary>Answer</summary>

The attacker registers with a username such as ` admin' --  `. The sign-up form uses a safe query, so it is stored as plain text. Later, a “change password” feature reads that stored username and glues it into a new query, and the injection fires then, changing the admin’s password. The lesson: parameterize every query, even ones that use data from your own database.

</details>

## 17. Database design: keys, relationships, normalization

Good design stores each fact once, in the right table, linked by keys. Normalization is the step-by-step method for getting there.

- **Primary key**: uniquely identifies a row; never NULL. **Composite key**: a primary key made of 2+ columns.
- **Candidate key**: any column set that could be the primary key. The ones not chosen are **alternate keys**.
- **Foreign key**: a column that points to another table’s primary key.
- **Surrogate key**: a made-up id such as AUTO\_INCREMENT. **Natural key**: a real-world value such as an email or PAN.
- Relationships: one-to-one, one-to-many, many-to-many (needs a junction table).
- **1NF**: every cell holds one value; no repeating groups.
- **2NF**: 1NF, and no column depends on only part of a composite key.
- **3NF**: 2NF, and no non-key column depends on another non-key column.
- **BCNF**: every column that determines another is a candidate key.

**Q1. [E]** In `employees`, name the primary key, the foreign keys, and a column that could act as an alternate key.

<details><summary>Answer</summary>

- Primary key: `emp_id`.
- Foreign keys: `dept_id` → `departments`, and `manager_id` → `employees` (a self reference).
- Alternate key: `email` is UNIQUE, but it allows NULL (Arjun), so it could not be the primary key as it stands.

</details>

**Q2. [E]** Name the type of each relationship in the sample database, and give one example of a one-to-one relationship.

<details><summary>Answer</summary>

- departments → employees: one-to-many.
- employees → employees (manager): one-to-many, self-referencing.
- customers → orders: one-to-many.
- orders ↔ products: many-to-many, through the junction table `order_items`.
- One-to-one example: `employees` and an `employee_bank_details` table that holds `emp_id` as both its primary key and its foreign key. Sensitive data is often split out like this.

</details>

**Q3. [M]** Why does `order_items` use the composite primary key `(order_id, product_id)`?

<details><summary>Answer</summary>

Each pair is one order line, so the same product cannot appear twice in one order (you raise the quantity instead). The table is a junction table: it turns one many-to-many relationship into two one-to-many ones.

</details>

**Q4. [M]** `products` already has `price`. Why does `order_items` store `unit_price` too? Is that bad design?

<details><summary>Answer</summary>

It is correct design. Prices change, but an old order must show what the customer actually paid. `unit_price` is a different fact (the price at the time of sale), not a duplicate.

</details>

**Q5. [M]** This table breaks 1NF. Fix it. `student_courses(student_id, name, courses)` with rows like `(1, 'Asha', 'Math, Physics')`.

<details><summary>Answer</summary>

The `courses` cell holds a list. Give each value its own row in a separate table:

```sql
CREATE TABLE students        (student_id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE student_courses (student_id INT, course VARCHAR(50),
                              PRIMARY KEY (student_id, course),
                              FOREIGN KEY (student_id) REFERENCES students(student_id));
-- rows: (1, 'Math'), (1, 'Physics')
```

</details>

**Q6. [M]** This table breaks 2NF. Fix it. `enrollments(student_id, course_id, student_name, course_title, grade)` with the primary key `(student_id, course_id)`.

<details><summary>Answer</summary>

`student_name` depends only on `student_id`, and `course_title` depends only on `course_id`. Each depends on part of the key (a partial dependency). Split them out:
- `students(student_id PK, student_name)`
- `courses(course_id PK, course_title)`
- `enrollments(student_id, course_id, grade)` with the composite key

</details>

**Q7. [M]** This table breaks 3NF. Fix it. `employees(emp_id, name, dept_id, dept_name, dept_location)`.

<details><summary>Answer</summary>

`dept_name` and `dept_location` depend on `dept_id`, not on `emp_id`. That is a transitive dependency: emp\_id → dept\_id → dept\_name. Move them to a `departments` table and keep only `dept_id` in `employees`, which is exactly how the sample database is built.

</details>

**Q8. [M]** In the unnormalized table from Q7, give an example of an update, an insert and a delete anomaly.

<details><summary>Answer</summary>

- **Update anomaly**: renaming Sales means changing many rows; miss one and the data contradicts itself.
- **Insert anomaly**: you cannot add the Marketing department until it has an employee.
- **Delete anomaly**: deleting the last Finance employee also deletes the fact that Finance is in Mumbai.

</details>

**Q9. [H]** `classes(student, subject, teacher)`: each teacher teaches one subject, and a student takes each subject from one teacher. The key is `(student, subject)`. Which normal form does it break, and how do you fix it?

<details><summary>Answer</summary>

It is in 3NF but breaks BCNF: `teacher → subject`, yet `teacher` is not a candidate key. Split it into `teacher_subject(teacher PK, subject)` and `student_teacher(student, teacher)` with the key `(student, teacher)`.

</details>

**Q10. [M]** Design tables for a small library: books, members and loans (who borrowed what, when it is due, when it came back).

<details><summary>Answer</summary>

```sql
CREATE TABLE books (
  book_id INT AUTO_INCREMENT PRIMARY KEY,
  title   VARCHAR(200) NOT NULL,
  author  VARCHAR(100),
  isbn    CHAR(13) UNIQUE
);

CREATE TABLE members (
  member_id INT AUTO_INCREMENT PRIMARY KEY,
  name      VARCHAR(100) NOT NULL,
  email     VARCHAR(100) UNIQUE
);

CREATE TABLE loans (
  loan_id     INT AUTO_INCREMENT PRIMARY KEY,
  book_id     INT NOT NULL,
  member_id   INT NOT NULL,
  loan_date   DATE NOT NULL,
  due_date    DATE NOT NULL,
  return_date DATE,                   -- NULL while the book is still out
  FOREIGN KEY (book_id)   REFERENCES books(book_id),
  FOREIGN KEY (member_id) REFERENCES members(member_id),
  CHECK (due_date >= loan_date)
);
```

`loans` uses its own id instead of `(book_id, member_id)`, because the same member can borrow the same book more than once.

</details>

**Q11. [M]** Surrogate key or natural key: what are the trade-offs?

<details><summary>Answer</summary>

- Surrogate (`id INT AUTO_INCREMENT`): small, fast to join, never changes. It has no meaning, so add a UNIQUE constraint on the real-world value too.
- Natural (email, PAN, ISBN): meaningful and already unique, but it can change (people change email), can be long, and may hold personal data you then copy into every foreign key.

</details>

**Q12. [M]** What is denormalization, and when is it worth it?

<details><summary>Answer</summary>

Denormalization deliberately stores a fact twice to make reads faster. An example is adding `orders.total_amount` so reports skip summing `order_items` every time. It suits read-heavy reports and dashboards. The cost is keeping the copies in sync, usually with a trigger, a scheduled job or application code.

</details>

## 18. JSON, REGEXP, full-text search and other MySQL 8 features

MySQL can store and query JSON documents, match text with regular expressions, and search words with full-text indexes.

- JSON: the `JSON` column type, `->` (returns JSON) and `->>` (returns plain text), `JSON_OBJECT`, `JSON_ARRAY`, `JSON_SET`, `JSON_CONTAINS`, `JSON_ARRAYAGG`, `JSON_TABLE`.
- Paths: `$` is the whole document, `$.brand` a key, `$.ports[0]` the first array item, `$.ports[*]` every item.
- Regex: `REGEXP` (or `REGEXP_LIKE`), `REGEXP_REPLACE`, `REGEXP_SUBSTR`. `^` start, `$` end, `[0-9]` a digit, `{10}` exactly 10 times.
- Full-text: a `FULLTEXT` index plus `MATCH(...) AGAINST(...)`, in natural-language or boolean mode.

**Q1. [E]** Add a JSON column `specs` to `products` and fill it for the Laptop, Mouse and Monitor.

<details><summary>Answer</summary>

```sql
ALTER TABLE products ADD COLUMN specs JSON;

UPDATE products SET specs = '{"brand": "Dell", "ram_gb": 16, "ports": ["USB-C", "HDMI"]}' WHERE product_id = 1;
UPDATE products SET specs = '{"brand": "Logitech", "wireless": true}'                    WHERE product_id = 2;
UPDATE products SET specs = JSON_OBJECT('brand', 'Dell', 'size_inch', 24)                  WHERE product_id = 8;
```

MySQL checks that the text is valid JSON and rejects it otherwise.

</details>

**Q2. [E]** Show each product’s brand from `specs`. What is the difference between `->` and `->>`?

<details><summary>Answer</summary>

```sql
SELECT product_name,
       specs->'$.brand'  AS brand_json,   -- "Dell" (with quotes)
       specs->>'$.brand' AS brand         -- Dell
FROM products;
```

`->>` is short for `JSON_UNQUOTE(JSON_EXTRACT(...))`. Products without specs show NULL.

</details>

**Q3. [E]** Find all Dell products.

<details><summary>Answer</summary>

```sql
SELECT product_name FROM products WHERE specs->>'$.brand' = 'Dell';
```

Result: Laptop, Monitor.

</details>

**Q4. [M]** Change the Laptop’s RAM to 32 and add a `warranty_years` key of 2, in one statement.

<details><summary>Answer</summary>

```sql
UPDATE products
SET specs = JSON_SET(specs, '$.ram_gb', 32, '$.warranty_years', 2)
WHERE product_id = 1;
```

`JSON_SET` replaces or adds. `JSON_INSERT` only adds new keys, `JSON_REPLACE` only changes existing ones, and `JSON_REMOVE` deletes a key.

</details>

**Q5. [M]** Find products whose `ports` array includes “HDMI”.

<details><summary>Answer</summary>

```sql
SELECT product_name FROM products
WHERE JSON_CONTAINS(specs->'$.ports', '"HDMI"');
-- MySQL 8.0.17+: WHERE 'HDMI' MEMBER OF (specs->'$.ports')
```

Result: Laptop. The second argument of `JSON_CONTAINS` must itself be JSON, so the string needs inner double quotes.

</details>

**Q6. [M]** Return each department with its employees as a JSON array of objects.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name,
       JSON_ARRAYAGG(JSON_OBJECT('id', e.emp_id, 'name', e.first_name)) AS team
FROM departments d
JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_name;
```

HR returns something like `[{"id": 2, "name": "Priya"}, {"id": 10, "name": "Anjali"}]`. This is handy when an API wants JSON straight from the database.

</details>

**Q7. [H]** Turn the Laptop’s `ports` array into one row per port.

<details><summary>Answer</summary>

```sql
SELECT p.product_name, jt.port
FROM products p,
     JSON_TABLE(p.specs, '$.ports[*]' COLUMNS (port VARCHAR(20) PATH '$')) AS jt;
```

Result: (Laptop, USB-C), (Laptop, HDMI). `JSON_TABLE` turns JSON into a normal table you can join and filter.

</details>

**Q8. [E]** Find customers whose name starts with a vowel.

<details><summary>Answer</summary>

```sql
SELECT name FROM customers WHERE name REGEXP '^[AEIOU]';
```

Result: Ananya Rao. With the default collation REGEXP ignores case, so `^[aeiou]` matches too.

</details>

**Q9. [M]** Find customer phone numbers that are not exactly 10 digits.

<details><summary>Answer</summary>

```sql
SELECT name, phone FROM customers
WHERE phone NOT REGEXP '^[0-9]{10}$';
```

Result: 0 rows. Every stored phone is valid, and Karan’s NULL phone is skipped, because NULL never matches. Add `OR phone IS NULL` to list missing ones too.

</details>

**Q10. [M]** Remove everything except digits from `'+91 98765-00001'`, and pull the number out of `'Order #108 shipped'`.

<details><summary>Answer</summary>

```sql
SELECT REGEXP_REPLACE('+91 98765-00001', '[^0-9]', '');   -- 919876500001
SELECT REGEXP_SUBSTR('Order #108 shipped', '[0-9]+');      -- 108
```

`[^0-9]` means any character that is not a digit.

</details>

**Q11. [M]** Add a full-text index on product names and categories, then search for “chair”. How does boolean mode differ?

<details><summary>Answer</summary>

```sql
ALTER TABLE products ADD FULLTEXT INDEX ft_product (product_name, category);

SELECT product_name FROM products
WHERE MATCH(product_name, category) AGAINST ('chair' IN NATURAL LANGUAGE MODE);
-- Office Chair

SELECT product_name FROM products
WHERE MATCH(product_name, category) AGAINST ('+furniture -desk' IN BOOLEAN MODE);
-- Office Chair (must contain furniture, must not contain desk)
```

The MATCH columns must be exactly the columns of one FULLTEXT index. Full-text search is much faster than `LIKE '%word%'` on big text, and it ranks results by relevance.

</details>

**Q12. [H]** Use a LATERAL derived table to show the top earner of every department, keeping departments with no employees.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name, t.first_name, t.salary
FROM departments d
LEFT JOIN LATERAL (
  SELECT first_name, salary
  FROM employees e
  WHERE e.dept_id = d.dept_id      -- can see d, because of LATERAL
  ORDER BY salary DESC
  LIMIT 1
) AS t ON TRUE;
```

Result: HR Priya, IT Rajesh, Sales Vikram, Finance Kavya, Marketing NULL. Needs MySQL 8.0.14+.

</details>

**Q13. [E]** What do these MySQL 8 shortcuts do? `TABLE products;`, `VALUES ROW(1, 'a'), ROW(2, 'b');` and `ALTER TABLE employees ALTER INDEX idx_hire_date INVISIBLE;`

<details><summary>Answer</summary>

- `TABLE products;` is the same as `SELECT * FROM products;`.
- `VALUES ROW(...)` builds rows on the fly, with no table needed.
- An invisible index is kept up to date but ignored by the optimizer, so you can test what happens without it before dropping it. `VISIBLE` turns it back on. (It needs the index from section 12, Q6.)

</details>

## 19. Interview challenge set

These mix several concepts per question, the way interviews do. Use a fresh database (re-run the setup script), so the results match.

**Q1. [M]** Find the 3rd-highest distinct salary, in two different ways.

<details><summary>Answer</summary>

```sql
-- 1. LIMIT with OFFSET
SELECT DISTINCT salary FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;

-- 2. DENSE_RANK (easy to change to any N)
SELECT DISTINCT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS dr
  FROM employees
) AS t
WHERE dr = 3;
```

Result: 90000. DISTINCT matters: without it, a tie would push the wrong value into 3rd place.

</details>

**Q2. [E]** Find salaries that more than one employee earns, and how many share each.

<details><summary>Answer</summary>

```sql
SELECT salary, COUNT(*) AS how_many
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

Result: 85000 (2), 72000 (2).

</details>

**Q3. [H]** Delete duplicate emails from this table, keeping the row with the lowest id.

```sql
CREATE TABLE contacts (id INT AUTO_INCREMENT PRIMARY KEY, email VARCHAR(100));
INSERT INTO contacts (email) VALUES
('a@x.com'), ('b@x.com'), ('a@x.com'), ('c@x.com'), ('b@x.com');
```

<details><summary>Answer</summary>

```sql
DELETE c1
FROM contacts c1
JOIN contacts c2
  ON c1.email = c2.email
 AND c1.id > c2.id;
```

Ids 3 and 5 are deleted; 1, 2 and 4 stay. Each row is deleted if a row with the same email and a smaller id exists.

</details>

**Q4. [E]** Which department has the highest total salary? Show its name.

<details><summary>Answer</summary>

```sql
SELECT d.dept_name, SUM(e.salary) AS total
FROM employees e
JOIN departments d ON d.dept_id = e.dept_id
GROUP BY d.dept_id, d.dept_name
ORDER BY total DESC
LIMIT 1;
```

Result: IT, 392000.

</details>

**Q5. [M]** List managers with at least 2 direct reports, and how many each has.

<details><summary>Answer</summary>

```sql
SELECT m.first_name AS manager, COUNT(*) AS reports
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
GROUP BY m.emp_id, m.first_name
HAVING COUNT(*) >= 2
ORDER BY reports DESC;
```

Result: Rajesh 5, Amit 2, Vikram 2.

</details>

**Q6. [H]** Find customers who have bought from both the Electronics and the Furniture categories.

<details><summary>Answer</summary>

```sql
SELECT c.name
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
WHERE p.category IN ('Electronics', 'Furniture')
GROUP BY c.customer_id, c.name
HAVING COUNT(DISTINCT p.category) = 2;
```

Result: Ravi Kumar, Karan Malhotra.

</details>

**Q7. [H]** Show the best-selling product by revenue in each category.

<details><summary>Answer</summary>

```sql
WITH product_rev AS (
  SELECT p.category, p.product_name,
         SUM(oi.quantity * oi.unit_price) AS revenue,
         RANK() OVER (PARTITION BY p.category
                      ORDER BY SUM(oi.quantity * oi.unit_price) DESC) AS rnk
  FROM products p
  JOIN order_items oi ON oi.product_id = p.product_id
  GROUP BY p.category, p.product_name
)
SELECT category, product_name, revenue
FROM product_rev
WHERE rnk = 1;
```

Result: Electronics → Laptop 165000, Furniture → Desk 24000, Stationery → Notebook 750. A window function can rank an aggregate, because windows run after GROUP BY.

</details>

**Q8. [M]** Show each customer’s second most recent order.

<details><summary>Answer</summary>

```sql
SELECT customer_id, order_id, order_date
FROM (
  SELECT customer_id, order_id, order_date,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
  FROM orders
) AS t
WHERE rn = 2;
```

Result: customer 1 → 103, 2 → 102, 3 → 104, 4 → 105. Ananya has only one order, so she is not listed.

</details>

**Q9. [H]** List products that no customer from Mumbai has ever ordered.

<details><summary>Answer</summary>

```sql
SELECT p.product_name
FROM products p
WHERE NOT EXISTS (
  SELECT 1
  FROM order_items oi
  JOIN orders o    ON o.order_id    = oi.order_id
  JOIN customers c ON c.customer_id = o.customer_id
  WHERE oi.product_id = p.product_id
    AND c.city = 'Mumbai'
);
```

Result: Office Chair, Notebook, Monitor.

</details>

**Q10. [H]** MySQL has no MEDIAN function. Find the median salary.

<details><summary>Answer</summary>

```sql
WITH s AS (
  SELECT salary,
         ROW_NUMBER() OVER (ORDER BY salary) AS rn,
         COUNT(*)     OVER ()                AS cnt
  FROM employees
  WHERE salary IS NOT NULL
)
SELECT AVG(salary) AS median
FROM s
WHERE rn IN (FLOOR((cnt + 1) / 2), CEIL((cnt + 1) / 2));
```

Result: 72000. With 11 salaries both positions are 6, the middle row. With an even count, it averages the two middle rows.

</details>

**Q11. [M]** Find customers whose total spend (excluding cancelled orders) is above the average customer’s spend.

<details><summary>Answer</summary>

```sql
WITH spend AS (
  SELECT o.customer_id, SUM(oi.quantity * oi.unit_price) AS total
  FROM orders o
  JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status <> 'Cancelled'
  GROUP BY o.customer_id
)
SELECT c.name, s.total
FROM spend s
JOIN customers c ON c.customer_id = s.customer_id
WHERE s.total > (SELECT AVG(total) FROM spend);
```

The average is 43470, so the result is Ravi, Karan and Fatima.

</details>

**Q12. [M]** Show hires per year and the total headcount up to that year.

<details><summary>Answer</summary>

```sql
SELECT YEAR(hire_date) AS yr,
       COUNT(*) AS hires,
       SUM(COUNT(*)) OVER (ORDER BY YEAR(hire_date)) AS headcount
FROM employees
GROUP BY YEAR(hire_date);
```

Headcount climbs 1, 2, 3, 4, 6, 8, 10, 11, 12 from 2015 to 2023. `SUM(COUNT(*)) OVER` is a running sum of the grouped counts.

</details>

**Q13. [E]** Swap every M to F and every F to M in one UPDATE, with no temporary table.

<details><summary>Answer</summary>

```sql
UPDATE employees
SET gender = CASE gender WHEN 'M' THEN 'F' WHEN 'F' THEN 'M' END
WHERE emp_id > 0;
```

Run it twice to swap back.

</details>

**Q14. [H]** Pivot: show revenue with one row per category and one column per month (January to May 2024).

<details><summary>Answer</summary>

```sql
SELECT p.category,
       SUM(CASE WHEN MONTH(o.order_date) = 1 THEN oi.quantity * oi.unit_price ELSE 0 END) AS jan,
       SUM(CASE WHEN MONTH(o.order_date) = 2 THEN oi.quantity * oi.unit_price ELSE 0 END) AS feb,
       SUM(CASE WHEN MONTH(o.order_date) = 3 THEN oi.quantity * oi.unit_price ELSE 0 END) AS mar,
       SUM(CASE WHEN MONTH(o.order_date) = 4 THEN oi.quantity * oi.unit_price ELSE 0 END) AS apr,
       SUM(CASE WHEN MONTH(o.order_date) = 5 THEN oi.quantity * oi.unit_price ELSE 0 END) AS may
FROM orders o
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
GROUP BY p.category;
```

Electronics row: 56000, 56500, 500, 3500, 55000. MySQL has no PIVOT keyword, so conditional aggregation does the job.

</details>

**Q15. [M]** Show the highest-paid employee(s) of each department using a window function, keeping ties.

<details><summary>Answer</summary>

```sql
SELECT first_name, dept_id, salary
FROM (
  SELECT first_name, dept_id, salary,
         MAX(salary) OVER (PARTITION BY dept_id) AS dept_max
  FROM employees
  WHERE dept_id IS NOT NULL
) AS t
WHERE salary = dept_max;
```

Result: Priya (HR), Rajesh (IT), Vikram (Sales), Kavya (Finance).

</details>

## 20. Quick revision: execution order and cheat sheet

MySQL runs a SELECT in a different order from the way you write it. That order explains most alias and filtering errors.

**Logical order of a SELECT:**

1. `FROM` and `JOIN`: build the combined rows.
2. `WHERE`: filter rows.
3. `GROUP BY`: form groups.
4. `HAVING`: filter groups.
5. Window functions: `OVER (...)`.
6. `SELECT`: pick columns and create aliases.
7. `DISTINCT`: remove duplicate rows.
8. `ORDER BY`: sort (aliases work here).
9. `LIMIT` / `OFFSET`: cut the result.

This is why a SELECT alias fails in WHERE, why aggregates belong in HAVING and not WHERE, and why filtering on a window function needs an outer query.

**SQL command families:**

| Family | Commands | What it does |
| --- | --- | --- |
| DQL | `SELECT` | Reads data |
| DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Builds and changes structure; auto-commits |
| DML | `INSERT`, `UPDATE`, `DELETE`, `REPLACE` | Changes rows |
| DCL | `GRANT`, `REVOKE` | Controls access |
| TCL | `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Groups changes into transactions |

**Join types at a glance:**

- `INNER JOIN`: matches only.
- `LEFT JOIN`: all left rows + matches. `LEFT JOIN ... WHERE right.id IS NULL` finds rows with no match.
- `RIGHT JOIN`: all right rows + matches.
- Full outer: `LEFT JOIN ... UNION ... RIGHT JOIN`.
- `CROSS JOIN`: every combination.

**Gotchas that cost marks in interviews:**

- `= NULL` never matches; use `IS NULL`. `NOT IN` against a list containing NULL returns no rows; use `NOT EXISTS`.
- `COUNT(*)` counts rows; `COUNT(col)` skips NULLs. After a LEFT JOIN, count a column from the right table.
- A filter on the right table of a LEFT JOIN belongs in `ON`, or the LEFT JOIN becomes an INNER JOIN.
- `UPDATE` or `DELETE` without WHERE changes every row. Run the WHERE as a SELECT first.
- Money goes in `DECIMAL`, never `FLOAT`.
- `WHERE YEAR(col) = 2024` and `LIKE '%text'` cannot use an index.
- DDL auto-commits, so ROLLBACK cannot undo a CREATE, ALTER, DROP or TRUNCATE.
- `RANK` leaves gaps after ties, `DENSE_RANK` does not, `ROW_NUMBER` never ties.
- Never build SQL by joining strings with user input. Use parameters.

**Version notes:** window functions, CTEs, roles and CHECK enforcement need MySQL 8.0+. `INTERSECT` and `EXCEPT` need 8.0.31+. Check yours with `SELECT VERSION();`.
