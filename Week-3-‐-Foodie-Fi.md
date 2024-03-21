Welcome to the Week-3---Foodie-Fi 

### A. Customer Journey

Question 1 :Based off the 8 sample customers provided in the sample from the subscriptions table, write a brief description about each customer’s onboarding journey.Try to keep it as short as possible - you may also want to run some sort of join to make your explanations a bit easier!

Create Raw data to analyse the following questions:
1. customer changing plan journey, how many routes happened within these 8 customers?
2. How long does each customer take to swift to another plan?
3. How much does each customer spend?

`CREATE OR REPLACE VIEW customer_journey AS
SELECT customer_id,GROUP_CONCAT(plan_name SEPARATOR' - ') AS customer_map, 
GROUP_CONCAT(start_date SEPARATOR',') AS time_diff,
SUM(price) AS total_paid
FROM subscriptions 
JOIN plans USING (plan_id)
GROUP BY customer_id
HAVING customer_id<=8;`


