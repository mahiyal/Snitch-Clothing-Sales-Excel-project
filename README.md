# Snitch-Clothing-Sales-Excel-project
Cleaning and analyzing messy fashion sales data in Excel, with an interactive dashboard

A data cleaning and analysis project in Excel. I took a messy fashion sales dataset (2,500 orders), cleaned it, checked my work, and built an interactive dashboard to answer eight business questions.

DATASET
Name: Snitch Clothing Sales (uncleaned version
Source: https://www.kaggle.com/datasets/nayakganesh007/snitch-clothing-sales
Author: Kaggle user nayakganesh007
Size: 2,500 rows, 12 columns
Currency: not stated in the data, so no currency symbol is used.

TOOLS
Excel: Power Query, Find and Replace, formulas (IF, AND, COUNTIF, SUMIF, TEXT, DATE), Tables, PivotTables, PivotCharts, slicers, conditional formatting.

DATA PROBLEMS AND WHAT I DID
- Repeated Order_IDs (153 rows): kept, because the rows differ in customer, product and date, so they are different orders.
- City spelled several ways (696 rows): merged 9 values into 6 cities.
- Titles and suffixes in customer names (103 rows): removed.
- Dates in 3 formats, and Excel misread day and month for about 235 rows: re-imported the CSV with dates as text and rebuilt real dates with a formula. 1,894 orders have a date, from 23 Jul 2023 to 22 Jul 2025.
- Negative or zero units (412 rows): not valid, so I made a Units_Clean column with values 1 to 6 only.
- Discount above 100% (189 rows): not possible, so I made a Discount_Clean column with values 0 to 1 only.
- Blank Segment (821 rows): labelled Unknown so the rows stay in the analysis.
- Blank price, units, discount and date (1,210 / 1,306 / 1,651 / 606 rows): left blank, because filling them would mean inventing data.
- Sales_Amount is 0 (2,321 rows): rebuilt as Units x Price x (1 - Discount) only where all three inputs are valid (100 rows). The formula matched the original in all 100 rows.
Every change is recorded in the Changes Log sheet.

QUESTIONS AND FINDINGS
1. Which category makes the most profit?
Dresses (451,573). Jackets make the least (387,717). Gap about 16%. Based on all 2,500 rows.
2. Which city makes the most profit?
Mumbai (458,368), about 10% above Hyderabad and 24% above Delhi, the lowest (369,017). All 2,500 rows.
3. Is B2B or B2C more profitable?
B2B (869,594 total, 1,030 per order) edges B2C (814,991 total, 976 per order). The difference is small. 821 orders have an Unknown segment. All 2,500 rows.
4. Top and bottom 5 products?
Top: Wrap Dress (132,992), Belts, Maxi Dress, Watches, Loafers. Bottom: Slip-ons (76,681), Caps, Bodycon, Sunglasses, Puffer Coat. All 2,500 rows.
5. How does profit change month by month?
Low and flat from Jul 2023 to Jun 2024, a jump in Jul and Aug 2024, then high until Jul 2025. Peak: May 2025 (154,179). Based on 1,894 rows. Months before Aug 2024 have far fewer dated orders, so the low early months may reflect fewer recorded orders.
6. How many units does an order usually have?
About 3.5, similar across categories. Based on 782 orders with valid units.
7. Do bigger discounts go with lower profit?
No clear relationship (correlation about 0.03). Based on 660 orders with a valid discount.
8. What share of orders make a loss?
25.4% (636 of 2,500). Jackets (27.0%) and Hyderabad (28.9%) are highest. The worst combination is Jeans in Bengaluru (33.8%). Losses are spread widely. All 2,500 rows.

DASHBOARD
Slicers: City, Product Category and Segment. KPI cards: total profit, units sold, average discount, loss share, total orders. The monthly chart shows all orders and does not change with the slicers.

LIMITATIONS
- 606 orders (24%) have no date, so the monthly analysis uses 1,894 of 2,500 rows. Months before Aug 2024 have only 16 to 36 dated orders against over 100 later, so I make no claim about the trend before then.
- Only 782 orders have valid units and 660 have a valid discount, so findings 6 and 7 rest on smaller samples.
- Only 100 orders have valid units, price and discount together. That is too few to rebuild revenue for the whole dataset, so I used profit, which is complete, as the main measure.
- 821 orders (33%) have an Unknown segment, which weakens the B2B and B2C comparison.
- I set impossible values aside (negative units, discounts above 100%) instead of correcting them, because there was no data owner to ask. The negative units did not behave like returns, which is why I treated them as errors, but I cannot prove it.
- The currency is not stated, and the data looks synthetic (units spread evenly from 1 to 6, no link between discount and profit). The results describe this dataset, not a real business.

WHAT I LEARNED
- Power Query. I re-imported the raw CSV with the date column kept as text, so Excel could not guess day and month wrongly, then rebuilt the real dates with a formula.
- Reconciliation. I checked my monthly totals against an independent calculation from the raw file. That is how I found that about 235 dates had been misread, which a matching grand total had hidden.
- An interactive dashboard. PivotCharts and a KPI table connected to City, Category and Segment slicers through Report Connections, so one click filters every chart and card.
- Conditional formatting on a PivotTable. A loss share heat map built from a 0 or 1 flag column, so hot spots across category and city show at a glance.


Mahiyal Samad
www.linkedin.com/in/mahiyal-samad-0754b5373
