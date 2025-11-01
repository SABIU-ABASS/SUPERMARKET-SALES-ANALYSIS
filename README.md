# SUPERMARKET-SALES-ANALYSIS
### Overview
This project aims to analyse the sales, profit and profit margin of a supermarket in the United states over a period of four years and gives insights to factors affecting their sales and how they can best optimize their profit.
### CONTENTS
- [INTRODUCTION](#introduction)

- [DATA CLEANING](#data-cleaning)

- [DATA PROCESSING](#data-processing)

- [INSIGHTS](#insights)

- [CONCLUSION](#conclusion)

### INTRODUCTION
This dataset comprises of information of a supermarket in United States, which includes the product id, quantity of product order, the year of the order, the customer id, the year of the order, the price of the unit order, the tax on each product and so on.
The datasets has 1,105 rows and 26 columns, all which are arranged with no particular pattern.

In this project, we are going to use the SQL (structured Querry Language) to clean, analyse and draw valuable insights from the dataset that will enhance good decision and policy making among concerned stakeholders, which can be the company heads, customers and even researchers. We are going to check which year and month do we have the largest sales and which year and month do we have the lowest sales, we are going to check the trajectory of the company if it has more sales than the previous year or not, and also give recommendation on how to further improve sales and increase performance and trajectory.

Lastly in this project, we are going to forecast key performance of the business, which is order and sales for the next ten years and give recommendation that could help the company's growth.

### DATA CLEANING
Data cleaning is the process of identifying and correcting errors, inconsistencies and inaccuracies in data to ensure its accurate, complete, and reliable for analysis and decision making.
```sql
SELECT count(ProductKey)
FROM stonepappy.pappystone; -- This is to count the number of rows in the dataset.

SELECT * 
FROM stonepappy.pappystone; -- This is to have a view of the dataset.

create table pappystone_copy
like pappystone; -- This is to create like the dataset.

insert pappystone_copy
select *
from stonepappy.pappystone; -- This is to copy all the dataset in the newly created table.

SELECT * 
FROM stonepappy.pappystone_copy; -- This is to view the new dataset

SELECT *,
row_number()over(partition by ProductKey, OrderDateKey, DueDateKey, ShipDateKey, CustomerKey, PromotionKey, CurrencyKey, SalesTerritoryKey, SalesOrderNumber, SalesOrderLineNumber, RevisionNumber, OrderQuantity, UnitPrice, ExtendedAmount, UnitPriceDiscountPct, DiscountAmount, ProductStandardCost, TotalProductCost, SalesAmount, TaxAmt, Freight, CarrierTrackingNumber, CustomerPONumber, OrderDate, DueDate, ShipDate)
FROM stonepappy.pappystone_copy; -- This is to partition the dataset.

with duplicate_cte as
(
SELECT *,
row_number()over(partition by ProductKey, OrderDateKey, DueDateKey, ShipDateKey, CustomerKey, PromotionKey, CurrencyKey, SalesTerritoryKey, SalesOrderNumber, SalesOrderLineNumber, RevisionNumber, OrderQuantity, UnitPrice, ExtendedAmount, UnitPriceDiscountPct, DiscountAmount, ProductStandardCost, TotalProductCost, SalesAmount, TaxAmt, Freight, CarrierTrackingNumber, CustomerPONumber, OrderDate, DueDate, ShipDate) as row_num
FROM stonepappy.pappystone_copy
) 
select *
from duplicate_cte
where row_num > 1; -- congratulations, there are no duplicate in the dataset.
```
Moreso, we check the columns one after the other to check for null values and we remove nulls using the isnull function and we make trims where necessary.

### DATA PROCESSING
Data processing  is the process of converting raw data into meaningful information through a series of actions to extract insights and support decision making.

In this project, we are going to answer the following questions in order to properly analyse the dataset;

- How many order do we have in the year 2005, 2006, 2007 and 2008?
```sql
-- How many orders do we have in the year 2005
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDateKey like "2005%";

-- How many orders do we have in the year 2006
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDateKey like "2006%";

-- How many orders do we have in the year 2007
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDateKey like "2007%";

-- How many orders do we have in the year 2008
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDateKey like "2008%";

-- 2008 has the largest order(337,392), followed by 2007(255,715) and the least is 2005(10,400)
```

- How much sales do we have in the year 2005, 2006, 2007 and 2008?
```sql
-- How much do we make in the year 2005
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDateKey like "2005%";

-- How much do we make in the year 2006
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDateKey like "2006%";

-- How much do we make in the year 2007
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDateKey like "2007%";

-- How much do we make in the year 2008
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDateKey like "2008%";

-- We have the largest sales in 2008, followed by 2007, then least sales were made in 2005
```

- How much order and sales do we have from january to december?
```sql
-- How many orders do we have in january
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Jan%";

-- How much do we make in january
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Jan%";

-- How many orders do we have in February
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Feb%";

-- How much do we make in february
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Feb%";

-- How many orders do we have in march
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Mar%";

-- How much do we make in march
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Mar%";

-- How many orders do we have in april
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Apr%";

-- How much do we make in april
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Apr%";

-- How many orders do we have in may
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%May%";

-- How much do we make in may
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%May%";

-- How many orders do we have in june
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Jun%";

-- How much do we make in june
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Jun%";

-- How many orders do we have in july
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Jul%";

-- How much do we make in july
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Jul%";

-- How many orders do we have in august
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Aug%";

-- How much do we make in august
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Aug%";

-- How many orders do we have in september
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Sep%";

-- How much do we make in september
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Sep%";

-- How many orders do we have in october
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Oct%";

-- How much do we make in october
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Oct%";

-- How many orders do we have in november
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Nov%";

-- How much do we make in november
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Nov%";

-- How many orders do we have in december
SELECT sum(OrderQuantity)
FROM stonepappy.pappystone_new
where OrderDate like "%Dec%";

-- How much do we make in december
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Dec%";
```
- How much sales do we have in each quarters of the year?
```sql
-- How much do we make in the first quarter of the year
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Jan%" or OrderDate like "%Feb%" or OrderDate like "%Mar%" or OrderDate like "%Apr%";

-- How much do we make in the second quarter of the year
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%May%" or OrderDate like "%Jun%" or OrderDate like "%Jul%" or OrderDate like "%Aug%";

-- How much do we make in the third quarter of the year
SELECT sum(UnitPrice)
FROM stonepappy.pappystone_new
where OrderDate like "%Sep%" or OrderDate like "%Oct%" or OrderDate like "%Nov%" or OrderDate like "%Dec%";

-- We have more sales in the first quarter of the year, followed by the second quarter, then the least is the third quarter
```
- How much profit do we make in the year 2005, 2006, 2007 and 2008?
```sql
-- How much profit do we make in the year 2005
SELECT sum(SalesAmount)-(sum(TaxAmt)+sum(TotalProductCost)+sum(Freight))
FROM stonepappy.pappystone_new
where OrderDateKey like "2005%";

-- How much profit do we make in the year 2006
SELECT sum(SalesAmount)-(sum(TaxAmt)+sum(TotalProductCost)+sum(Freight))
FROM stonepappy.pappystone_new
where OrderDateKey like "2006%";

-- How much profit do we make in the year 2007
SELECT sum(SalesAmount)-(sum(TaxAmt)+sum(TotalProductCost)+sum(Freight))
FROM stonepappy.pappystone_new
where OrderDateKey like "2007%";

-- How much profit do we make in the year 2008
SELECT sum(SalesAmount)-(sum(TaxAmt)+sum(TotalProductCost)+sum(Freight))
FROM stonepappy.pappystone_new
where OrderDateKey like "2008%";

-- More profit were made in 2007, followed by 2008 and the least is 2005.
```

### INSIGHTS
After thorough querrying and analysis of the dataset, the following insights is drawn;

1. Increasing order trend: The company has seen a steady increase in orders from 2005 to 2008, with 2008 having the largest number orders. This suggests a positive growth trend.

2. Quarterly sales pattern: The company experience more sales and orders in the first quarter of the year, followed by the second quarter. This could be due to various factors such as new year sales promotions, post holiday season demand e.t.c.

3. Profitability peak: Although 2008 had largest number of orders and sales, the company made more profit in 2007. This suggest that the company may have increases its sales volume in 2008 but at a lower profit margins, there might be increased cost of production and tax or competition in 2008 that affected profitability.

The following are the actionable recommendation:

1. Optimize sales strategies: Focus on maintaining the momentum in the first quarter of the year by enhancing marketing campaigns, offering targeted promotions and ensuring adequate inventory levels.

2. Analyze profitability: Investigate the reasons behind the decline in profitability in 2008 compared to 2007. This could involve reviewing the price of goods, reducing cost of production and assessing the impact of competition or market changes.

By acting on these insights, the company can further optimize its sales and profit margins.

### CONCLUSION
In conclusion, this project uncovered key insights into the sales dataset. Despite challenges faced such as data quality issues, the findings provide valuable recommendations for decision makers. Future work can build upon these results to further improve their research.
