Welcome to the Week-4---Data Bank

### A. Customer Nodes Exploration

1. How many unique nodes are there on the Data Bank system?

```Mysql
SELECT COUNT(DISTINCT node_id) AS number_of_node
FROM customer_nodes
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/3c705edb-97b7-4f66-979f-a882e83bd9e4)


2. What is the number of nodes per region?

```Mysql
SELECT region_name, COUNT(DISTINCT node_id) AS number_of_node
FROM customer_nodes
JOIN regions USING (region_id)
GROUP BY region_name;
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/65cd0fc2-aff9-4619-9677-8c0986fe4440)


3. How many customers are allocated to each region?

```Mysql
SELECT region_name, COUNT(DISTINCT customer_id) AS number_of_customer
FROM customer_nodes
JOIN regions USING (region_id)
GROUP BY region_name;
```

![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/46c524d1-4415-4f9d-8f0d-170161b80889)

4. How many days on average are customers reallocated to a different node?

First of all, we should extract the date the customer changed the node, so I used the LAG function to pick up the last date the customer changed the node. And, I created the CTE to reduce the view creating. Plus, in this part, I don't recommend creating a view cause this is not a basic view and is not beneficial for the following analysis.

```Mysql
SELECT customer_id, node_id, start_date,end_date,
LAG(start_date,1) OVER (PARTITION BY customer_id ORDER BY start_date,node_id) AS last_date
FROM customer_nodes;
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/35a3bc02-ced6-4ac6-a849-c684b693abad)

```Mysql
WITH change_date AS (SELECT customer_id, node_id, start_date,end_date,
LAG(start_date,1) OVER (PARTITION BY customer_id ORDER BY start_date,node_id) AS last_date
FROM customer_nodes)
SELECT AVG( DATEDIFF(start_date,last_date)) AS avg_change_date
FROM change_date
```
![image](https://github.com/ying2829/8-Weeks-SQL-Challenge/assets/162821565/0223dfa8-e151-4afa-975b-1d9307b4fa30)


5. What is the median, 80th and 95th percentile for this same reallocation days metric for each region?


