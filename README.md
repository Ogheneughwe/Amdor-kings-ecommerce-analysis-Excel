<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# King's E-Commerce Report (Excel)

### Where the sales come from, which products make the profit, and what discounts cost

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Pivot tables](https://img.shields.io/badge/PivotTables-Slicers%20and%20Timeline-0E7490?style=for-the-badge)
![Sales analytics](https://img.shields.io/badge/Domain-Sales%20Analytics-63A537?style=for-the-badge)

**AMDOR Analytics Data Science Programme &nbsp;·&nbsp; Excel project**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**What stands out**](#what-stands-out) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

King's sells through an online store. **Which regions, segments and categories drive sales and profit, and where does discounting hurt?**

## Key results

| Measure | Value |
|---|---|
| Order lines | 9,994, from 5,060 distinct orders |
| Customers | 793 (the dashboard card shows 794) |
| Sales | **£2,297,194** |
| Profit | **£286,397** (a margin of 12.5%) |
| Products | 1,862 (the dashboard card shows 1,863) |
| Units sold | 37,873 |

## The dashboard

Headline cards with sparklines, sales and profit maps by state, the top ten customers, yearly sales, a monthly trend, charts by segment and category, and a discount-versus-profit scatter. Slicers filter by ship mode, category and city, and a timeline filters by order date.

<div align="center">
<img src="assets/kings_ecommerce_dashboard.png" alt="King's e-commerce report dashboard built in Excel" width="860">
</div>

## What stands out

Recalculated from the raw data in `data/`.

- **Technology earns the profit.** It is 36% of sales but 51% of profit. Furniture is 32% of sales but only 6% of profit. Office Supplies is 31% of sales and 43% of profit.
- **Sales are growing.** Yearly sales were £484,240 (2011), £470,533 (2012), £608,474 (2013) and £733,947 (2014). From 2012 to 2014 that is growth of about 29% and then 21%.
- **Consumers are the largest segment:** £1.16M of sales and £134K of profit, ahead of Corporate (£706K, £92K) and Home Office (£430K, £60K).
- **Discounts above 20% lose money.** Orders with no discount made £321K profit and those up to 20% made £101K. Orders discounted 20% to 40% lost £36K and those above 40% lost £100K.
- **A few customers matter.** The top customer, Sean Miller, bought £25,043, then Tamara Chand at £19,052.

## Limits

- **The yearly tiles leave out 2011.** The 2012 to 2014 tiles add up to £1,812,954. The £484,240 gap to the £2,297,194 headline is exactly 2011 sales, so the headline covers four years and the tiles three.
- **"Total ordered" counts order lines,** not orders. There are 9,994 lines in 5,060 orders.
- **Off-by-one on two cards.** The customer and product cards each show one more than the data (794 and 1,863), probably from a blank row in the data range.
- **Currency.** The dashboard labels money in pounds, but the data is United States retail (country is "United States" on every row) and the brief does not state a currency. Confirm before quoting.
- The monthly trend runs May to September and the data ends in 2014, so it is not a full-year comparison.
- Charts show association. Discounting loses money in this data, but that does not show that cutting discounts would raise profit, since discounted orders may be different products or customers.

## Files

| File | Purpose |
|---|---|
| `data/Kings_Ecommerce_Sales_Data.csv` | Sales data used for the dashboard (9,994 order lines) |
| `assets/kings_ecommerce_dashboard.png` | Screenshot of the Excel dashboard |
| `assets/amdor_logo.png` | Logo |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
