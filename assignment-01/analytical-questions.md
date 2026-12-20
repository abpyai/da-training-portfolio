Rewrite the customer complaint as 5–7 specific analytical questions. Each question must name a metric, a time window, and a comparison.
For each question, list the data you would need (table and columns) and the lifecycle stage you would be in when you answer it. O(Obtain),S(Scrub), E(Explore), M(Model), N(iNterpret).
Mark which questions are descriptive (what happened), diagnostic (why), predictive (what will happen), and prescriptive (what to do).

1. Which order channels are most used by the customer in the given period from January 2025 to June 2026? After the launch how did the app perform? What number of orders were made using the app after it's launch?
Data Needed: Table( orders table, row: customer_id, order_id, column: channel(website, phone, app)), Lifecycle Stage: Obtain, Descriptive Question

2. Which are the most popular products from the catalogue? Did the products change in the catalogue between January 2025 to June 2026? What was added? What was removed?
Data Needed: product table, (Catalogue with the changes (addition or removal of products)), Lifecycle Stage: Scrub. Descriptive Question.

3. What is the seasonal performance? Which season saw the peak in sales? 
Data Needed: orders table (Sales history), define time duration of a season (for ex: week of Thanksgiving, month of february etc.), Lifecycle Stage: Explore. Descriptive Question.

4. What is the average time for the courier company to deliver cakes? What shipping charges/delivery charges are used? 
Data Needed: orders table (rows: delivery_ts, promised_at_ts, order_ts, columns: order_id, zones(north, south, east, west), distance from the store), Lifecycle Stage: Obtain. Descriptive Question.

5. What are the common issues in the negative reviews? Product specific, delivery time, etc.
Data Needed: reviews table, Customer reviews collected through the website, app, and word of mouth. Lifecycle Stage: Explore. Diagnostic Question, Prescriptive Question.

Questions for custoemr:
1) Are there any price changes in the raw material? Is there any difference in how the inventory is stocked up? Is there any change in the supplier or store used for the raw material?
Data Needed: Inventory, Raw Material List, Supplier Details, Supplies Costs.

2) What was last year's marketing budget? Where was money spent? 
Data Needed: Previous year's marketing budget.

3) How are order taken in-person stored? They don't fall in the web, app, or phone channel.

4) Between January 2025 to June 2026 was there any change in the delivery partner?
