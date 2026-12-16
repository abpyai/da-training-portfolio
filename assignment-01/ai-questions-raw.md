
| Analytical question |	SQL tables|	Key metrics |
|---|---|---|
|Which channels acquire the most customers?|	Customers|	New customers by acquisition channel|	
|Which channels generate the most first orders?|	Customers, Orders|	First orders by acquisition channel|	
|Which channels generate the highest customer revenue?|	Customers, Orders, Order Items|	Revenue per customer|	
|Which channels attract customers with the highest profit?|	Customers, Orders, Order Items, Products|	Gross profit per customer|	
|Which channels produce the highest repeat purchase rate?	|Customers, Orders	|Repeat customer rate by acquisition channel|	

|Analytical question|	SQL complexity|
|---|---|
|What is the monthly revenue trend?|	Intermediate|
|What are the top 10 products by revenue?|	Basic|
|Which product categories generate the highest profit?|	Intermediate|
|Which sales channels generate the most revenue?|	Intermediate|
|Who are the top 10 customers by lifetime spending?|	Intermediate|
|What percentage of customers are repeat purchasers?|	Intermediate|
|How many new customers are acquired each month?|	Intermediate|
|Which acquisition channels generate the highest customer revenue?|	Intermediate|
|What is the late delivery percentage by zone?|	Intermediate|
|Which fulfilment method has the fastest delivery time?|	Intermediate|


While using AI gave me a good starting point, with the analytical questions to be answered and SQL tables to be used  I realised that AI can sometimes be confidently wrong. For example, suggesting revenue calculations without fully considering discounts, cancelled orders, or delivery fees could lead to misleading results for Sweet Layer Shop. Also, there was no need for AI to make it a SQL specific analytics project and then provide the SQL complexity for the analytical question (See table above). Similarly, analysing customer reviews by joining multiple tables could accidentally duplicate ratings. These suggestions may sound correct, but they still need to be checked against the actual business data and relationships.
The decisions that must stay with me are deciding which business questions matter most to Sweet Layer Shop, defining the correct KPIs, and interpreting what the results mean for the business. For example, I need to decide whether the priority is increasing sales, identifying the most profitable products, improving customer retention, or reducing delivery delays. AI suggested analytical question to be asked for all the business questions however in this particular instance the customer wants to increase profit and plan to spend the money in correct marketing channels.

Overall, I see AI as a useful assistant that helps me get started and explore ideas, but not as a replacement for my own judgement. I am responsible for validating the SQL tables to be used, SQL queries, checking the accuracy of the results, and turning the data into meaningful recommendations based on the customer's request and requirements for Sweet Layer Shop.
