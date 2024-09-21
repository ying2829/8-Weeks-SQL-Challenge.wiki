Welcome to the Week-5---Data Mart

### A. Data Cleansing Steps

In a single query, perform the following operations and generate a new table in the data_mart schema named clean_weekly_sales:

* Convert the week_date to a DATE format

* Add a week_number as the second column for each week_date value, for example any value from the 1st of January to 7th of January will be 1, 8th to 14th will be 2 etc

* Add a month_number with the calendar month for each week_date value as the 3rd column

* Add a calendar_year column as the 4th column containing either 2018, 2019 or 2020 values

* Add a new column called age_band after the original segment column using the following mapping on the number inside the segment value

* Add a new demographic column using the following mapping for the first letter in the segment values:

* Ensure all null string values with an "unknown" string value in the original segment column as well as the new age_band and demographic columns

* Generate a new avg_transaction column as the sales value divided by transactions rounded to 2 decimal places for each record

```Mysql
WITH cte AS (SELECT STR_TO_DATE(week_date,'%d/%m/%y') AS week_date,region,platform,segment,customer_type,transactions,sales
FROM weekly_sales)
SELECT week_date,WEEK(week_date) AS week_number, MONTH(week_date) AS month_number, YEAR(week_date) AS calender_year,
region,platform,segment,
CASE WHEN segment REGEXP 1 THEN 'Young Adults'
WHEN segment REGEXP 2 THEN 'Middle Aged'
WHEN segment REGEXP '3|4' THEN 'Retirees'
ELSE 'unknown'
END AS age_band,
CASE WHEN segment REGEXP 'C' THEN 'Couples'
WHEN segment REGEXP 'F' THEN 'Families'
ELSE 'unknown'
END AS 'demographic',
customer_type,transactions,sales,
ROUND(sales/transactions,2) AS avg_transaction 
FROM cte
```

![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/3ef1f26c-3831-4660-8ca3-c2c669f40f30)


### B. Data Exploration

1. What day of the week is used for each week_date value?

```Mysql
USE data_mart;
WITH cte AS (SELECT week_number,DAYNAME(week_date) AS weekday
FROM clean_date
ORDER BY week_number)
SELECT weekday,COUNT(DISTINCT(week_number))
FROM cte
GROUP BY weekday
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/8a836eab-de99-4b6c-ba3d-ab725c274fc0)


2. What range of week numbers are missing from the dataset?

First of all, I want to know how many years the data contain, so I calculate it like below:
```Mysql
SELECT calender_year, COUNT(DISTINCT(calender_year))
FROM clean_date
GROUP BY calender_year
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/07bf1f24-1c02-482d-ac5d-658de9533d26)

Then I will create a temporary table as a filter that can help me understand the missing data.

```Mysql
CREATE TEMPORARY TABLE IF NOT EXISTS filter_weeknum
(calender_year INT NOT NULL, week_number INT);
WITH RECURSIVE cte AS (
    SELECT 2018 AS calendar_year, 1 AS week_number
    UNION ALL
    SELECT 
        CASE WHEN week_number < 52 THEN calendar_year ELSE calendar_year + 1 END,
        CASE WHEN week_number < 52 THEN week_number + 1 ELSE 1 END
    FROM cte
    WHERE week_number < 52 OR (week_number = 52 AND calendar_year < 2018 + 1) OR (week_number = 52 AND calendar_year < 2018 + 2)
)
SELECT *
FROM cte
LIMIT 156
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/9ff0318f-5f84-4158-8a1f-762d3fcba004)

Then, I used JOIN to filter the current data and fetch the data range it missed.


3. How many total transactions were there for each year in the dataset?

```MySQL
USE data_mart;
SELECT calender_year, COUNT(transactions) AS total_transactions
FROM clean_date
GROUP BY calender_year
ORDER BY calender_year
```

![image](https://github.com/user-attachments/assets/31beeb46-713d-4cab-b4f2-672165982eb0)

4. What is the total sales for each region for each month?

For this question, I just realized that I accidentally set the sales into the Integer, so I need to change it to the decimal.Then, it would be really easy to calculate.

```MySQL
USE data_mart;
SELECT  region, month_number,SUM(sales) AS total_sales
FROM clean_date
GROUP BY region, month_number
ORDER BY region, month_number
```
![image](https://github.com/user-attachments/assets/8618392b-2ccf-40f2-b191-174fbcce0f5c)


5. What is the total count of transactions for each platform?

```MySQL
USE data_mart;
SELECT  platform, COUNT(transactions)AS total_transactions
FROM clean_date
GROUP BY platform
```
![image](https://github.com/user-attachments/assets/03849090-9a08-48bd-993c-1adb54c191ea)

6. What is the percentage of sales for Retail vs Shopify for each month?

```MySQL
WITH cte AS (
SELECT  platform, month_number,SUM(sales) AS total_sales, (SELECT SUM(sales)
FROM clean_date) AS total_sales_overall
FROM clean_date 
GROUP BY platform,month_number)
SELECT platform, month_number,CONCAT(total_sales/total_sales_overall*100,"%") AS percentage_of_sales
FROM cte
GROUP BY platform,month_number
ORDER BY platform,month_number
```
![image](https://github.com/user-attachments/assets/cd0018a8-dd1d-4618-bba8-39017fb43e8f)

7. What is the percentage of sales by demographic for each year in the dataset?

```MySQL
WITH cte AS (
SELECT  demographic, calender_year,SUM(sales) AS total_sales, (SELECT SUM(sales)
FROM clean_date) AS total_sales_overall
FROM clean_date 
GROUP BY demographic,calender_year)
SELECT demographic,calender_year,CONCAT(total_sales/total_sales_overall*100,"%") AS percentage_of_sales
FROM cte
GROUP BY demographic,calender_year
ORDER BY demographic,calender_year
```
![image](https://github.com/user-attachments/assets/066359b2-4576-4818-b4bb-40300cabcaa6)

8. Which age_band and demographic values contribute the most to Retail sales?

To answer this question, there is one thing worth mentioning. If we used the regular calculation method, the result should be unknown. But, I excluded this result because I don't think this can help the business. However, I will still provide this additional information when I presented the result.
```MySQL
SELECT platform,age_band,demographic, SUM(sales) AS total_sales
FROM clean_date
GROUP BY platform,age_band,demographic
HAVING platform="Retail" AND age_band != "unknown"
ORDER BY SUM(sales) DESC
LIMIT 1
```
![image](https://github.com/user-attachments/assets/265dde43-981b-49f9-b7b0-110cf8e684a5)

9. Can we use the avg_transaction column to find the average transaction size for each year for Retail vs Shopify? If not - how would you calculate it instead?

Fortunately, we can. But we need to distinguish it in two different ways:

So, as you can see, I named the two different calculations differently. For the avg_transaction_row, which is also to answer the question. If we used the result of the row, it means that we calculate the result based on each row. However, from my understanding of the question, I think 

```MySQL
USE data_mart;
SELECT platform,calender_year,ROUND(AVG(avg_transaction),0) AS avg_transaction_row,
ROUND(SUM(sales)/SUM(transactions),0) AS avg_transaction_row
FROM clean_date
GROUP BY platform,calender_year
```
![image](https://github.com/user-attachments/assets/519e969b-dd16-46a1-8866-f9fc4452cc8d)

