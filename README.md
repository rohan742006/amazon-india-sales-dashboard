# Amazon India Sales Dashboard

**Student:** Rohan Maruti Kolwale | **Tool used:** Excel (pivot tables,pivot charts,slicers and formulas)

## 1. Project overview

An Amazon India seller needs a single view of how the business is performing:how much it sells,how much of that turns into profit,which products and regions drive it,and how much revenue is lost to returned and cancelled orders.I built a four-page Excel dashboard on 10,000 orders to answer those questions. It is meant for a sales or category manager who wants to spot what to push, what to fix and where money is leaking.

## 2. Dataset

- **Size:** 10,000 orders (rows) and 20 columns in the working table. 13 columns came with the data (Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status, Ship_State) and 7 are fields I added.
- **Date range:** 1 Jan 2024 to 30 Aug 2026 (12 months of 2024, 12 months of 2025 and 8 months of 2026).
- **Coverage:** 5 categories, 25 products (5 per category), 10 ship-to states, 5 payment methods, 3 fulfilment types and 4 order statuses.
- **What the brief asked for, and where it sits on the dashboard:**
  - Overall performance with a monthly trend: *Overview* page
  - Categories and top products: *Category & Product* page
  - Order status with return and cancellation rates: *Orders & Returns* page
  - Payment, fulfilment and state performance: *Payment & Region* page

## 3. Data preparation

- **Checks done:**
  - Missing values: only one blank, `Unit_Price_INR` for order IN-AMD-100002. Its `Total_Sales_INR` and `Profit_INR` are present, so no KPI is affected and I left it as it is.
  - Duplicates: none. All 10,000 Order_IDs are unique and no full row is repeated.
  - Data types: `Order_Date` arrives as text in `YYYY-MM-DD` form. I kept it exactly as received (first date 2024-01-01, last date 2026-08-30) and built Year and Month from it with formulas.
  - Totals reconcile: Total Sales is the same ₹15.58 Cr whether I sum the source column or any pivot (category, payment, state, month).
- **Fields I created:** `Year`, `Month` (Mmm-YY, used for the trend), `Return_Flag`, `Cancel_Flag`, `Is_Returned` (1/0), `Is_Cancelled` (1/0) and `Sales_Lost`.
- **How I treated cancelled and returned orders:** I kept them in the headline totals, so Total Sales is gross order value, and I tracked them separately so the loss stays visible. `Sales_Lost` equals the order value for any returned or cancelled order and 0 otherwise. In the data, these orders already carry ₹0 profit, so profit is not overstated. I chose this because removing them would hide the problem. Instead, the dashboard shows the leak (₹1.56 Cr, 10.04% of sales) next to the totals. Shipped orders (868) are still in transit and are counted as normal sales.

## 4. KPI definitions

- **Total Sales** = `SUM(Total_Sales_INR)` = ₹15.58 Cr
- **Total Profit** = `SUM(Profit_INR)` = ₹3.32 Cr
- **Total Orders** = count of Order_IDs (header excluded) = 10,000
- **Total Units Sold** = `SUM(Quantity)` = 24,926
- **Average Order Value** = Total Sales / Total Orders = ₹15,579
- **Profit Margin %** = Total Profit / Total Sales = 21.29%
- **Return Rate %** = Returned orders / Total orders = 485 / 10,000 = 4.85%
- **Cancellation Rate %** = Cancelled orders / Total orders = 500 / 10,000 = 5.00%
- **Sales Lost** = sum of `Total_Sales_INR` where the order is Returned or Cancelled = ₹1.56 Cr
- **Net Sales (used in the findings)** = Total Sales − Sales Lost = ₹14.01 Cr

## 5. Dashboard preview

overview.png,
category.png,
orders.png,
payment.png

## 6. Key findings

1. **Electronics drives the business.** Electronics & Mobiles brings in ₹12.36 Cr, or 79.3% of sales, from only 30.5% of orders. Its average order is about ₹40,600 against ₹1,500 to ₹9,500 in the other four categories. The top five products by sales (Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds and Smartwatch, each ₹2.33 to 2.65 Cr) are all electronics-type items and together make up 79.3% of sales. Pantry & Groceries adds only 1.0%.
2. **Sales are steady, with a recent lift.** Yearly sales were ₹5.70 Cr in 2024 and ₹5.74 Cr in 2025, almost flat (+0.7%). In 2026 the monthly average rose to ₹51.7 lakh from ₹47.9 lakh in 2025 (+8%), peaking at ₹64.4 lakh in Jul-26. Orders stay around 300 a month and margin stays between 19% and 23%, so growth comes from larger baskets, not more orders.
3. **About 1 in 10 rupees of sales is lost to returns and cancellations.** 485 returns (4.85%) and 500 cancellations (5.00%) remove ₹1.56 Cr, which is 10.04% of sales. Because electronics has the highest return rate (5.39%) and the highest prices, it accounts for ₹1.24 Cr, or 79% of the lost value. Net Banking has the highest return rate (6.05%) and Seller Flex the highest cancellation rate (6.31%).
4. **Payment and fulfilment mix.** UPI delivers 50.4% of sales and cards 19.9%. COD is 14.8% of sales and has the lowest return rate (3.64%). Amazon FBA fulfils 69.0% of sales. Merchant (FBM) is the weakest method, with the lowest margin (20.3%) and the highest loss to returns and cancellations (11.9% of its sales, against 9.7% for FBA).
5. **Three states give half the sales.** Maharashtra (19.0%), Karnataka (15.7%) and Delhi (14.4%) together make up 49.0% of sales. Rajasthan and Kerala are smallest at about 4.2% each. Rajasthan also loses the most to returns and cancellations (13.2% of its sales) and has the highest cancellation rate (5.9%).

Profit margin is almost the same in every category (20.9% to 21.6%), so profit follows sales volume and no category is much more or less profitable per rupee.

## 7. Recommendations

1. **Protect the electronics range first.** It is 79% of sales and 79% of the value lost to returns. Keep the five best sellers well stocked, and investigate why returns are highest there (product quality, listing accuracy, delivery damage). Bringing the electronics return rate from 5.39% down to the 4.85% overall average would save about 16 returned orders, worth roughly ₹7 lakh of sales over the 32 months in the data. Do not put promotion budget behind Pantry & Groceries, which gives 1% of sales; treat it as a small add-on category.
2. **Cut the 10% revenue leak with targeted fixes.** Move more volume from Merchant (FBM) to Amazon FBA, where losses are lower (9.7% vs 11.9%) and margin is higher (21.3% vs 20.3%). Tackle Seller Flex cancellations (6.31%) with stock and dispatch checks, and review Net Banking returns (6.05%) with payment and refund-flow checks. Since cancellations are 5.00% of orders, an earlier stock check at order time should reduce them.
3. **Grow where the base is thin, not only where it is strong.** The top three states are already half of sales. Rajasthan, Kerala and Gujarat each give about 4 to 6% of sales, so a modest regional push there (faster delivery, local offers) can add volume. Fix Rajasthan's cancellations (5.9%) first, otherwise extra orders will be lost. Keep UPI as the default checkout since it is half of sales.

## 8. How to use the dashboard

- The workbook has four dashboard pages, selected by the tabs at the bottom: **Overview**, **Category & Product**, **Orders & Returns** and **Payment & Region**. The **Pivots** sheet holds every pivot table behind the 19 charts, and **Sheet1** holds the order data as a table.
- Each page has **slicers for Year, Category and Order Status**. Click one or more values to filter the pivot-based charts on that page, and click the slicer's clear-filter icon to reset.
- The KPI cards at the top of each page are formulas on the full order data. See Limitations below.
- Money is shown in rupees, and charts have axis and data labels.

## 9. Limitations

- The KPI cards are formulas over the whole data table (for example `=SUM(Sheet1!H:H)`), so they show all-period totals and do not change when a slicer is used. Only the pivot-based charts respond to the slicers.
- The "Top Category", "Top Product", "Top Payment Method", "Top Fulfillment" and "Top State" cards are typed text, taken from the pivot tables, and will not update if the data changes.
- Return and cancellation rates are measured on order counts, not the value of orders.
- 2026 covers 8 months only (to 30 Aug), so yearly totals are not like-for-like. Use monthly averages to compare years.
- The data has no customer, cost-of-goods, delivery-time or return-reason fields, so the dashboard cannot explain why orders are returned or cancelled, or measure repeat buying.
- Shipped orders (868) are counted as sales although they are not yet delivered, and some may still be returned or cancelled.
