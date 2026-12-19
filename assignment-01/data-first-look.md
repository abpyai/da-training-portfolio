The row count and columns of each file, and what one row represents (its grain)

Customer Table\
Row Count: 3404\
Grain: customer information one row per customer\
Columns:
|customer_id|	first_name|	last_name|	email|	phone|	zone|	signup_date|	acquisition_channel|
|--|--|--|--|--|--|--|--|


Order Items Table\
Row Count: 10,071\
Grain: one row per product line within an order with quantity and price\
Columns:
|order_item_id|	order_id|	product_id|	qty|	unit_price|
|--|--|--|--|--|


Orders Table\
Row Count: 6075\
Grain: one row per order \
Columns:
|order_id|	customer_id|	order_ts|	channel|	fulfilment|	zone|	promo_code|	discount_amount|	delivery_fee|	status|	promised_at|	delivered_at|
|--|--|--|--|--|--|--|--|--|--|--|--|


Products Table\
Row Count: 19\
Grain: one row per product
Columns: 
|product_id|	product_name|	category|	list_price|	unit_cost|
|--|--|--|--|--|


Reviews Table\
Row Count: 1561\
Grain: one row per review\
Columns:
|review_id|	order_id|	review_date|	rating|	comment|
|--|--|--|--|--|


The first and last order date in orders.csv\
First Date: 01/01/2025\
Last Date: 06/30/2026\
Format: MM/DD/YY (as displayed in the sheets)
YYYY-MM-DD HH:MM


A pivot table of orders per month. How many months does the data cover, and which month has the most orders?
The data covers 18 months and the busiest is December 2025 (596 orders)
Please refer to the Sweet_Layer_Project - Pivot Table below.

<img width="532" height="364" alt="image" src="https://github.com/user-attachments/assets/d4763bea-d4b4-44a4-a2d5-9af95591c811" />



Two things in the data that surprised you or that you do not yet understand. 
1) Exactly 800 orders have no delivered_at, and all 800 are cancelled, so no delivered order is missing its time. Meanwhile the 1098 pickup orders that weren't cancelled do have a delivered_at."What does delivered_at mean for a pickup order: when the customer collected the order?"
2) The delivery charges are 6.99 for completed orders except for 1606 completed orders, how are the delivery charges calculated? Does it depend on the distance of the customer location from the shop? 






