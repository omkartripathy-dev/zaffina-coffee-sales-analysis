ZAFFINA COFFEE SALES ANALYSIS — PRACTICE DATASET
=================================================

Business: Zaffina (fictional café brand)
Currency: INR (₹)
Period: 1 Jan 2025 – 31 Dec 2025

FILES
-----
Orders.csv
  One row per order. Exactly 1,000 orders.
  Primary key: Order_ID
  Foreign keys: Store_ID -> Stores.csv; Customer_ID -> Customers.csv

Order_Details.csv
  One row per product line within an order (multiple rows per order).
  Composite key: Order_ID + Line_ID
  Foreign keys: Order_ID -> Orders.csv; Product_ID -> Products.csv

Products.csv
  Product catalogue with category, selling price, and unit cost.
  Primary key: Product_ID

Stores.csv
  Three fictional Zaffina branches in Bhubaneswar.
  Primary key: Store_ID

Customers.csv
  Fictional customer dimension table.
  Primary key: Customer_ID

POWER BI RELATIONSHIPS
----------------------
Orders[Order_ID] 1 -> * Order_Details[Order_ID]
Products[Product_ID] 1 -> * Order_Details[Product_ID]
Stores[Store_ID] 1 -> * Orders[Store_ID]
Customers[Customer_ID] 1 -> * Orders[Customer_ID]

NOTES / ASSUMPTIONS
-------------------
- All names, transactions, and branches are synthetic; no real customer data.
- Orders include a small number of Cancelled transactions. Exclude cancelled
  orders from revenue/profit measures.
- Tax is a simplified 5% practice assumption, not a statement of actual GST
  treatment for café products.
- Gross_Sales_INR is before discount; Net_Sales_INR is after discount and
  before tax; Total_Amount_INR includes the simplified tax.
- In Order_Details, Line_Net_Sales_INR is after discount and before tax.
- Estimated product cost is provided so you can calculate gross profit.
- This is a learning dataset, not audited business data.
