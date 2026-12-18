Classify every column
Give each column:
structure: structured / semi-structured / unstructured. Hint: reviews.comment is free text inside a structured table.
level of measurement: nominal / ordinal / interval / ratio. Is rating (1–5) ordinal or interval? Argue it, and say which summary statistic that allows.
storage type: integer / decimal / text / date / timestamp / boolean, and whether nulls are allowed;
PII?: yes / no / quasi-identifier.

1) Customer.csv

|Column|  Structure |  Level of measurement|  Storage type|   PII|
|---|---|---|---|---|
|customer_id|Structured|Nominal|Integer|Quasi Identifier|
|first_name|Structured|Nominal|Text|Yes|
|last_name|Structured|Nominal|Text|Yes|
|email|Structured|Nominal|Text|Yes|
|phone|Structured|Nominal|Text|Yes|
|zone|Structured|Nominal|Text|No|
|signup_date|Structured|Interval|Date|No|
|acquisition_channel|Structured|Nominal|Text|No|

Nulls are allowed for everything except customer_id

2) Order_items.csv

|Column|  Structure |  Level of measurement|  Storage type|   PII|
|---|---|---|---|---|
|order_item_id|Structured|Nominal|Integer|No|
|order_id|Structured|Nominal|Integer|No|
|product_id|Structured|Nominal|Integer|No|
|qty|Structured|Ratio|Integer|No|
|unit_price|Structured|Ratio|Integer|No|

Nulls are allowed in qty (for ex. for cancelled orders)

3) Orders.csv

|Column|  Structure |  Level of measurement|  Storage type|   PII|
|---|---|---|---|---|
|order_id|Structured|Nominal|Integer|No
|customer_id|Structured|Nominal|Integer|Quasi Identifier
|order_ts|Structured|Interval|Timestamp|No
|channel|Structured|Nominal|Text|No
|fulfilment|Structured|Nominal|Text|No
|zone|Structured|Nominal|Text|No
|promo_code|Structured|Nominal|Text|No
|discount_amount|Structured|Ratio|Decimal|No
|delivery_fee|Structured|Nominal|Decimal|No
|status|Structured|Nominal|Text|No
|promised_at|Structured|Interval|Timestamp|No
|delivered_at|Structured|Interval|Timestamp|No

Nulls are allowed for channel, fulfilment, zone, promo_code, discount_amount, delivery_fee, promised_at, delivered_at

4) Products.csv

|Column|  Structure |  Level of measurement|  Storage type|   PII|
|---|---|---|---|---|   
product_id|Structured|Nominal|Integer|No
product_name|Structured|Nominal|Text|No
category|Structured|Nominal|Text|No
list_price|Structured|Nominal|Decimal|No
unit_cost|Structured|Nominal|Decimal|No

Nulls are allowed for category, list_price, unit_cost

5) Reviews.csv

|Column|  Structure |  Level of measurement|  Storage type|   PII|
|---|---|---|---|---|
review_id|Structured|Nominal|Integer|No
order_id|Structured|Nominal|Integer|No
review_date|Structured|Nominal|Date|No
rating|Structured|Ordinal|Integer|Quasi Identifier
comment|Structured|Nominal|Text|Quasi Identifier

Nulls are allowed for rating, comment
