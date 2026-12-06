# Retail Sales & Profitability Analysis Dashboard (Excel)

**Tools:** Excel · Power Query · PivotTables · Slicers · PivotCharts · Dashboard Design
**Domain:** Sports retail (Decathlon-style) · **Role focus:** Data Analyst

![Sales Dashboard](dashboard_sales.png)

---

## 1. Business Problem

A sports retailer sells fitness, cycling, camping, cricket, yoga, swimming and badminton products through **5 stores, a website and a mobile app**. Leadership has three years of order data but no single view of performance, so it cannot easily answer:

> **Where are we making money, where are we losing it, and what should we do about it?**

### Business questions

1. How much do we sell and earn, and how is it trending over time?
2. Which categories, products, stores and channels drive revenue and profit?
3. How much revenue do **returns** and **discounts** cost the business?
4. Is the business balanced across channels and stores, or too dependent on a few?

---

## 2. Dataset

| Item | Detail |
|---|---|
| Source | `Decathlon_Synthetic_Data_30000.xlsx` (synthetic retail data) |
| Size | 30,000 orders, 39 columns |
| Period | January 2024 – December 2026 |
| Grain | One row per order |

**Column groups**

| Group | Columns |
|---|---|
| Order | Order_ID, Order_Date, Order_Time, Quarter, Month, Year |
| Customer | Customer_ID, Name, Gender, Age, Age_Group, City, State, Membership_Type, Customer_Segment |
| Product | Product_ID, Product_Name, Product_Category, Brand, Sport_Type |
| Financial | Quantity, Unit_Price, Discount_Percent, Discount_Amount, Sales_Amount, Final_Amount, Cost_Price, Profit |
| Operations | Store_ID, Store_Name, Sales_Channel, Payment_Method, Salesperson, Delivery_Type, Delivery_Days |
| Feedback | Customer_Rating, Return_Status, Return_Reason, Promotion_Campaign |

---

## 3. Approach

### Step 1: Data cleaning (Power Query)
- Checked the data and fixed data types (dates, numbers, text).
- Removed duplicate rows and blank rows.
- Loaded the cleaned table into Excel as the single source for all pivots.

### Step 2: Feature engineering (helper columns)
Returned orders still carry profit in the raw data, which would overstate performance. I added columns to correct this:

| Column | Logic | Purpose |
|---|---|---|
| `Net_Revenue` | 0 if returned, else `Final_Amount` | Revenue the company actually kept |
| `Net_Profit` | 0 if returned, else `Profit` | Profit on kept orders only |
| `Return_Flag` | 1 if returned, else 0 | Counting returns |
| `Discount_Band` | No Discount / 1–10% / 11–20% / 20%+ | Discount analysis |
| `Delivery_Band` | Same day / 1–3 / 4–7 / 7+ days | Delivery analysis |
| `Month_Num` | Month number | Correct month ordering |

### Step 3: KPI definitions

| KPI | Definition |
|---|---|
| Total Sales | Sum of `Final_Amount` (billed value after discounts, including later returns) |
| Net Sales | Sum of `Net_Revenue` (excludes returned orders) |
| Net Profit | Sum of `Net_Profit` |
| Total Orders | Count of `Order_ID` |
| Returned Orders | Sum of `Return_Flag` |
| Total Discount | Sum of `Discount_Amount` |

### Step 4: Dashboard
- **6 KPI cards**, formatted in ₹ Cr / L / K with custom number formats.
- **4 slicers** (Membership Type, Sales Channel, Year, Store City) connected to every pivot.
- **6 charts:** monthly net sales trend, category performance, store performance, channel split, sales by sport type, net profit by product.
- Custom-designed background built for a one-screen executive view.

---

## 4. Key Results

| KPI | Value |
|---|---|
| Total Sales | **₹36.7 Cr** |
| Net Sales | **₹33.7 Cr** |
| Net Profit | **₹10.3 Cr** (30.7% margin on Net Sales) |
| Total Orders | **30,000** (avg order value about ₹12,236) |
| Returned Orders | **2,416** (8.05% of orders) |
| Total Discount | **₹5.4 Cr** (12.7% of gross sales) |

---

## 5. Insights & Recommendations

**1. Returns removed about ₹3 Cr of revenue over the period.**
8.05% of orders were returned, which removed ₹2.99 Cr (8.2%) of Total Sales. As a rough guide, cutting the return rate by 1 percentage point would keep about ₹0.37 Cr of sales.
*Action:* investigate return reasons by category and store, and fix the top causes (product quality, wrong item, delivery issues).

**2. Cycling is the largest category and depends on one product.**
Cycling brings **22%** of Net Sales (₹7.4 Cr) and **22.6%** of Net Profit (₹2.3 Cr). Nearly all of it is the Mountain Bike, which alone earns about 22.6% of total profit. Camping is second with about 11.5% of profit.
*Action:* protect Mountain Bike availability and pricing, and grow a second high-value line to reduce concentration risk.

**3. Margins are almost identical across categories (about 30–32%).**
Every category earns roughly the same margin, with Cycling slightly highest (31.6%). Revenue differences come from volume and product mix, not pricing power.
*Action:* focus growth on volume and basket size, and use discounts carefully because there is no high-margin category to offset them.

**4. Discounts are large relative to profit.**
₹5.4 Cr of discounts were given (12.7% of gross sales), roughly half the size of Net Profit.
*Action:* analyse margin by discount band and campaign (next step) before expanding promotions.

**5. Sales are flat from 2024 to 2025, then drop sharply in 2026.**
Net Sales grew only about 1.1% (₹11.9 Cr in 2024 to ₹12.1 Cr in 2025). In 2026, monthly Net Sales averaged about ₹0.97 Cr in Jan–Jun and about ₹0.65 Cr in Jul–Dec, around **32% lower**.
*Action:* check whether this reflects a real decline or incomplete data, then review pricing, stock and campaign activity for the second half.

**6. Channels and stores are very evenly balanced.**
Mobile App (₹11.2 Cr), Store (₹11.2 Cr) and Website (₹11.2 Cr) each contribute about one third of Net Sales. Stores range from ₹6.5 Cr (Bengaluru) to ₹7.0 Cr (Mumbai), a gap of about 8.6%.
*Action:* no weak channel needs rescuing. Use Mumbai as the benchmark and look at what drives its higher sales.

---

## 6. Data Quality & Limitations

- The data is **synthetic**, so some patterns look uniform (near-equal channels, stores, and an average rating of about 3.0). I treat these as limitations, not business conclusions.
- Some records have a gender that does not match the customer's first name, so **no gender-based conclusions** are drawn.
- Some promotion names do not match the order date (for example a festival offer in an unrelated month).
- Returned orders keep their original profit in the raw data. This is corrected with `Net_Revenue` and `Net_Profit`.
- The data runs through December 2026. The sharp drop from mid-2026 should be verified before acting on it.

---

## 7. Skills Demonstrated

Data cleaning with Power Query · PivotTables and PivotCharts · KPI design · Slicers and interactivity · Custom number formatting · Business storytelling · Data quality checks

---

## 8. Project Files

```
├── README.md
├── dashboard_sales.png
└── Decathlon_Synthetic_Data_30000.xlsx   (data, Power Query, pivots, dashboard)
```
