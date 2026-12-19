The row count and columns of each file, and what one row represents (its grain)

Customer Table\
Row Count: 3404\
Grain: Customer information (including PII)\
Columns:
|customer_id|	first_name|	last_name|	email|	phone|	zone|	signup_date|	acquisition_channel|
|--|--|--|--|--|--|--|--|


Order Items Table\
Row Count: 10,071\
Grain: Order History with quantity and price\
Columns:
|order_item_id|	order_id|	product_id|	qty|	unit_price|
|--|--|--|--|--|


Orders Table\
Row Count: 6075\
Grain: Linking order information with customer along with delivery information\
Columns:
|order_id|	customer_id|	order_ts|	channel|	fulfilment|	zone|	promo_code|	discount_amount|	delivery_fee|	status|	promised_at|	delivered_at|
|--|--|--|--|--|--|--|--|--|--|--|--|


Products Table\
Row Count: 19\
Grain: All information related to the product\
Columns: 
|product_id|	product_name|	category|	list_price|	unit_cost|
|--|--|--|--|--|


Reviews Table\
Row Count: 1561\
Grain: Customer reviews with rating\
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
Please refer to the Sweet_Layer_Project - Pivot Table.



Two things in the data that surprised you or that you do not yet understand. \
Many orders do not have the time of delivery mentioned; this can be an issue if the customer is not happy about the delayed delivery. 





