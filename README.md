# Description
This file contains SQL queries written for the `salesDB` database. The queries demonstrate how to retrieve, filter, sort, and limit results across multiple tables such as `payments`, `orders`, `employees`, `offices`, and `products`.

## Queries
1. Retrieve payment details
USE salesDB;

SELECT 
    checkNumber, 
    paymentDate, 
    amount
FROM 
    payments;
This query fetches the check number, payment date, and amount from the `payments` table.

2. Orders currently in process
SELECT 
    orderDate, 
    requiredDate, 
    status
FROM 
    orders
WHERE 
    status = 'In Process'
ORDER BY 
    orderDate DESC;

This query retrieves `orders` that are "In Process" and sorts them by order date in descending order.

3. Sales representatives
SELECT 
    firstName, 
    lastName, 
    email
FROM 
    employees
WHERE 
    jobTitle = 'Sales Rep'
ORDER BY 
    employeeNumber DESC;
This query displays the first name, last name, and email of `employees` whose job title is "Sales Rep", ordered by employee number in descending order.

4. Office information
SELECT 
    *
FROM
    offices;
This query retrieves all columns and all records from the `offices` table.

5. Products with lowest buy price
SELECT 
    productName, 
    quantityInStock
FROM 
    products
ORDER BY 
    buyPrice ASC
LIMIT 5;

This query fetches `product` names and their quantities in stock, sorted by buy price in ascending order, and limits the results to the 5 cheapest products.
