# Amazon India Sales Dashboard
**Student:** Vikramaditya Mailapalli | **Tool used:** Microsoft Excel

## 1. Project overview
This dashboard is a one-page view of an Amazon India order dataset. It follows the Sapphire IQ brief: Manoj presents it to his manager Ravi, who does not have a technical background. It answers how the business is doing, what sells, how many orders are lost, and which payment methods, fulfillment methods and states matter most.

## 2. Dataset
- **Size:** 10,000 rows and 13 columns, one row per order
- **Date range:** 1 January 2024 to 30 August 2026
- **Contents:** 5 categories, 25 products, 10 states, 5 payment methods, 3 fulfillment methods, 4 order statuses

| Brief section | What the dashboard shows |
|---|---|
| Overall performance | Sales, profit, orders, units, average order value, margin, monthly trend |
| Category and product | Sales, profit and units by category; top 10 products |
| Order status | Delivered, shipped, returned, cancelled, both loss rates, losses by category |
| Payment, fulfillment, geography | Sales and profit by payment and fulfillment; state sales, profit and orders |

## 3. Data preparation
- **Missing values:** none in any column
- **Duplicates:** no duplicate rows or Order IDs
- **Dates:** stored as text in the source; converted to real dates in the working sheet (`Clean_Data`)
- **Numbers:** no negative profit; `Total_Sales_INR` matches Quantity × Unit price × (1 − Discount) to within ₹0.01
- **Fields created:** Year, Month_Year, a 0/1 flag for each status, Returned_Value, Cancelled_Value, and sales and profit in crore and lakh
- **Original data:** `data/` holds the file exactly as received

**Returned and cancelled orders:** Total Sales, Orders, Units Sold and Average Order Value include all statuses. The source records ₹0 profit for every returned and cancelled order. Their order value is shown separately. It is not a refund amount, because the data has no refund information.

## 4. KPI definitions
| KPI | Definition |
|---|---|
| Total Sales | SUM(Total_Sales_INR) |
| Total Profit | SUM(Profit_INR) |
| Total Orders | Count of Order_ID (equal to the distinct count, as IDs are unique) |
| Units Sold | SUM(Quantity) |
| Average Order Value | Total Sales ÷ Total Orders |
| Profit Margin % | Total Profit ÷ Total Sales |
| Return Rate % | Returned orders ÷ Total orders |
| Cancellation Rate % | Cancelled orders ÷ Total orders |

The cards read from a PivotTable with `GETPIVOTDATA`. The `Reconciliation` sheet checks each unfiltered KPI against a direct SUM or COUNTIF on the data.

| Sales | Profit | Orders | Units | AOV | Margin |
|---|---|---|---|---|---|
| ₹15.58 Cr | ₹3.32 Cr | 10,000 | 24,926 | ₹15,579 | 21.29% |

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **One category carries the business.** Electronics & Mobiles gives 79.3% of sales (₹12.36 Cr). All of the top five products are in it. A supply or demand problem there would hit the whole business.
2. **About one order in ten is lost.** 485 orders were returned (4.85%) and 500 cancelled (5.00%). Together they are worth ₹1.56 Cr, or 10.0% of sales, and earned no profit. Electronics accounts for 79.4% of that value.
3. **2026 is running ahead, but August slowed.** January to August 2026 sales were ₹4.14 Cr, 7.5% above the same months of 2025. Full-year 2025 was only 0.7% above 2024. July 2026 was the best month (₹64.4 lakh) and August was 21.4% lower.
4. **Sales are concentrated in a few channels and states.** UPI accounts for 50.4% of sales and Amazon FBA for 69.0%. Maharashtra, Karnataka and Delhi together account for 49.0%.
5. **Seller Flex cancels more often.** Its cancellation rate is 6.31%, against 5.61% for Merchant (FBM) and 4.55% for Amazon FBA.

## 7. Recommendations
1. **Review Seller Flex cancellations first.** Record the reason for each one and check stock accuracy and dispatch delays. Reaching the FBA rate would mean about 35 fewer cancellations over a period like this one, or roughly ₹5.5 lakh of order value. This is an estimate, and the data does not show why orders are cancelled.
2. **Cut losses on the five main electronics products.** Capture return and cancellation reasons, then check listing details, packaging and delivery promises. Small rate changes here matter most because of the order values.
3. **Reduce dependence on electronics.** Test promotions for Home & Kitchen, the second-largest category (11.5% of sales), and track its sales and margin month by month before spending more.

## 8. How to use the dashboard
Open `dashboard/Amazon_India_Dashboard.xlsx` in desktop Excel and enable editing. Use the slicers for Year, Category, State, Payment Method, Fulfillment and Order Status. Cards and charts update together. Click the clear-filter icon on a slicer to reset it.

Choosing a single Order Status changes what the rates mean. For example, selecting only Returned shows a 100% return rate. The written takeaways describe the full dataset and do not change with filters.

## 9. Limitations
- 2026 covers January to August only, so do not compare its total with full years.
- Shipped orders are still in transit and may later be delivered, returned or cancelled.
- There is no data on refunds, return reasons, customers, marketing or stock.
- Some prices look unusual (a laptop backpack averages about ₹16,000 per unit sold), so the data may be illustrative.
- Differences between groups do not show what caused them.
