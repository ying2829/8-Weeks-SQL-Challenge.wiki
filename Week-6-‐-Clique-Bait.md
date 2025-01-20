Welcome to Week-6---Clique Bait

### A. Enterprise Relationship Diagram

First of all, you will notice that all the tables can be related to each other directly except the **campaign_identifier**. So, we need to work specifically to observe and create the relationship. 

And then, I found the number in `products` column of **campaign_identifier** is according to the `product_id` in **page_heriarchy**. Instead of splitting the column in **campaign_identifier**, creating a the campaign_id for a new table based on the **page_heriarchy**would be easier, and this is the query:

```Mysql
CREATE TABLE page_hierarchy_campaign 
SELECT page_id,page_name,product_category,product_id,
CASE WHEN product_id IN (1,2,3) THEN 1
WHEN product_id IN (4,5) THEN 2
WHEN product_id IN(6,7,8) THEN 3
END AS campaign_id
FROM page_hierarchy
```

Also, for the **events** table, there is no unique figure to create the primary key. So, I create the `event_id` in order to generate the primary key.
```Mysql
ALTER TABLE events
ADD column event_id INT;
SET @order=0;
UPDATE events SET event_id=(@order:=@order+1) 
```

![image](https://github.com/user-attachments/assets/08b1cab4-87ea-4a32-9ac8-405b4f100def)



### B. Digital Analysis

1. How many users are there?
```Mysql
SELECT COUNT(DISTINCT(user_id)) AS total_users
FROM users
```
![image](https://github.com/user-attachments/assets/85e98463-a33d-47f2-b863-4d5fa0ac486b)

2. How many cookies does each user have on average?
```Mysql
SELECT ROUND(COUNT(cookie_id)/COUNT(DISTINCT(user_id)),2) AS avg_cookie
FROM users
```
![image](https://github.com/user-attachments/assets/03382265-ad87-4e0c-8dc0-026402a844a4)

3. What is the unique number of visits by all users per month?
```Mysql
SELECT MONTH(event_time) AS event_month, COUNT(DISTINCT(visit_id)) AS total_visitors
FROM events
GROUP BY MONTH(event_time)
```
![image](https://github.com/user-attachments/assets/2dde898d-7782-43d3-8c2a-5299c296fbb6)

4. What is the number of events for each event type?
```Mysql
SELECT event_type,event_name,COUNT(event_type) AS total_event_type
FROM events
JOIN event_identifier USING (event_type)
GROUP BY event_type,event_name
```
![image](https://github.com/user-attachments/assets/40636d45-778c-43cf-a6ea-d534c898b6fb)

5. What is the percentage of visits which have a purchase event?
```Mysql
SELECT e.event_type, ei.event_name, COUNT(e.event_type) AS total_event_type, CONCAT(ROUND(COUNT(e.event_type) / total.total_count * 100, 2), "%") AS percentage_event_type
FROM events e
JOIN event_identifier ei USING (event_type)
JOIN (SELECT COUNT(event_type) AS total_count FROM events) total ON 1=1
WHERE ei.event_name = "Purchase"
GROUP BY e.event_type, ei.event_name, total.total_count;
```
![image](https://github.com/user-attachments/assets/d64d408f-c6b0-4be4-b9d6-956d8e45f9d9)

6. What is the percentage of visits which view the checkout page but do not have a purchase event?
```Mysql
SELECT e.event_type, ei.event_name, COUNT(e.event_type) AS total_event_type, CONCAT(ROUND(COUNT(e.event_type) / total.total_count * 100, 2), "%") AS percentage_event_type
FROM events e
JOIN event_identifier ei USING (event_type)
JOIN (SELECT COUNT(event_type) AS total_count FROM events) total ON 1=1
WHERE e.event_type=1 AND e.event_type!=3
GROUP BY e.event_type, ei.event_name, total.total_count;
```
![image](https://github.com/user-attachments/assets/b3c576c7-903c-43f2-ba56-fa773b9c37a0)

7. What are the top 3 pages by number of views?
```Mysql
SELECT ph.page_name, COUNT(e.page_id) AS total_view_page
FROM events e
JOIN page_hierarchy ph USING (page_id)
GROUP BY ph.page_name
ORDER BY total_view_page DESC
LIMIT 3
```
![image](https://github.com/user-attachments/assets/73a458e8-d0e6-4438-9db7-9bcbd2028836)

8. What is the number of views and cart adds for each product category?
```Mysql
SELECT ei.event_name,ph.product_category,COUNT(e.visit_id) AS total_view
FROM (SELECT * FROM events WHERE event_type=2) e
JOIN page_hierarchy ph USING (page_id)
JOIN event_identifier ei USING (event_type)
GROUP BY ei.event_name,ph.product_category
```
![image](https://github.com/user-attachments/assets/2a91c5da-c6c3-461f-ac09-0815536caa53)

9. What are the top 3 products by purchases?
