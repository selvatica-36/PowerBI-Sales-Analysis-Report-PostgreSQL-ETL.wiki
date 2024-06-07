It is very common to encounter clients who don't have access to specialised visualisation tools like Power BI. Here, I use SQL queries as an additional tool of my data analysis toolkit.

## Exploring the Database

First, I queried the database to obtain a list of all table names (/database-info/table-list.csv).

Then, I created another query to extract all column names from a specified table into a csv file. The file can then be extracted into .csv using the SQLTools user interface (button just below query output).

As there were many tables in the dataset, I decided to automate the column list query using python's psycopg2 package (see next page). This library allows us to connect to the database using our credentials and perform sql queries on it.

## Querying the Database

All queries and answers are stored in `SQL-queries` folder: [Check out the SQL file containing all queries in the project](https://github.com/selvatica-36/PowerBI-Sales-Analysis-Report-PostgreSQL-ETL/blob/main/SQL-queries/all-SQL-queries.sql).

The questions we have answered here are:
 - ***Question 1***: How many staff are there in all of the UK stores? 

 - ***Question 2***: Which month in 2022 has had the highest revenue?

 - ***Question 3***: Which German store type had the highest revenue for 2022? 

 - ***Question 4***: Create a view where the rows are the store types and the columns are the total sales, percentage of total sales and the count of orders. 

 - ***Question 5***: Which product category generated the most profit for the "Wiltshire, UK" region in 2021?

 - ***Question 6***: Which are the top 10 products with most loyal customers (repeated sales)?

As an example, the query for question 5 is:
```
SELECT 
    SUM(o.product_quantity * (dp.sale_price - dp.cost_price)) AS "Profit", 
    dp.category AS "Product Category"
FROM orders o
INNER JOIN dim_product dp ON dp.product_code = o.product_code
INNER JOIN dim_store ds ON ds.store_code = o.store_code
INNER JOIN dim_date dd ON dd.date = o.order_date
WHERE dd.year = '2021' AND ds.full_region = 'Wiltshire, UK'
GROUP BY "Product Category"
ORDER BY "Profit" DESC
LIMIT 1;
```