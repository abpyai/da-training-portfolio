Using pandas (Colab) or DuckDB:
convert clean/orders.csv to JSON (records) and to Parquet. With DuckDB: COPY (SELECT * FROM 'orders.csv') TO 'orders.parquet' (FORMAT parquet);
record the file size of each, and how long a monthly order count takes on each;
open the JSON and show how one order with its items could be stored as a single nested document. This is a document-store / NoSQL shape. Hand-write it for one order_id.
write ½ page on when you would choose CSV, JSON, Parquet or Excel, and what each one loses. For example, CSV has no types, so dates and leading zeros break.
