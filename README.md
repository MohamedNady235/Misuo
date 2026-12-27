# 📊 MISUO – Sales Analysis Dashboard (Excel)

An Excel data-analysis project for **MISUO**, a furniture retailer. Raw order data is cleaned and restructured, summarised with pivot tables, and presented as a one-page sales dashboard.

![MISUO sales dashboard](images/dashboard.png)

## 📌 Project Overview

The workbook takes a raw order export and turns it into a decision-ready report inside Excel: the data is cleaned and extended with calculated columns, the numbers are summarised with pivot tables, and the results are presented on a single dashboard page with KPI cards, charts and slicers.

Everything is built with native Excel features (pivot tables, pivot charts, slicers, conditional formatting) — no add-ins and no macros, so the file opens and works anywhere Excel does.

## 🧩 Workbook Structure

| Sheet | What it contains |
|---|---|
| `البيانات` | Raw order export — 126 order rows across 21 columns (customer, address, mobile, sales platform, item, size, colours, product, selling price, payment method, order date, expected and actual delivery dates, delivery owner, status). |
| `البيانات (2)` | The cleaned working table (82 rows, 23 columns). Adds the columns the analysis needs: customer type (individual / company), item category, brand, quantity, expected vs. actual delivery duration, an on-time-delivery flag, and the delivery region each order falls into. |
| `Sheet4` | The pivot tables behind the dashboard: total sales, order count, average selling price, sales by platform, orders by area, individuals vs. companies, delivery status, on-time deliveries. |
| `Dashboard` | The one-page dashboard: three KPI cards, three charts and interactive slicers. |
| `الارشادات` | The brief the workbook was built against: the objective and the list of KPIs the dashboard had to cover. |

## 📈 The Dashboard

KPI cards shown on the dashboard, over the 82-row cleaned table:

| KPI | Value |
|---|---:|
| Total Sales | 882,709 |
| Total Orders | 82 |
| Average Selling Price | 10,765 |

The workbook, its pivot tables and the screenshot above are all built on that 82-row table, so the KPI cards, the charts and the pivot tables show the same figures.

Charts:

- **Sales by Platform** — order volume per sales platform (Homezmart, Oscar Rent, El-Sweis, Kemet, Facebook and others).
- **Orders by Area** — every one of the 82 orders grouped into a delivery region: Greater Cairo (20), New Cairo and the new cities (19), 6th of October and Sheikh Zayed (16), the company warehouses (9), unknown area (5), Suez (4), Alexandria (3), the North Coast and Ain Sokhna (3), the Red Sea (2) and Upper Egypt (1).
- **Total Numbers of Persons and Companies** — the split between individual customers and corporate accounts.

Two slicers sit on the dashboard, customer type (`نوع العميل`) and payment method (`طريقه الدفع`), so the sales, average-price and individuals-vs-companies figures can be filtered without touching the pivot tables.

## 🎯 Questions the Analysis Answers

- Which sales platform brings in the most orders?
- Which areas and cities order the most?
- How do individual customers compare with corporate accounts?
- Which products, categories and colours sell best?
- How many orders were delivered on time, how many are still in manufacturing, and how many were cancelled?
- What is the average selling price, and how does it move across platforms?

## ▶️ How to Open

1. Download [`MISUO_Data_Analysis.xlsx`](MISUO_Data_Analysis.xlsx).
2. Open it in Microsoft Excel (2016 or later, or Microsoft 365). Slicers need Excel 2010 or later.
3. Go to the `Dashboard` sheet and use the slicers to filter the page.
4. LibreOffice Calc and Google Sheets open the file, but they render Excel slicers as placeholder boxes — use Excel to see the dashboard as designed.

## ⚠️ Notes on the Data

- The workbook is in Arabic (right-to-left), including the sheet names and column headers.
- Some cells read `غير معرف` ("unknown") for brand or size, and `غير محدد` ("not set") for expected or actual delivery dates. Those rows are kept and counted rather than dropped, so the pivot totals include them.
- Dates were entered in more than one format in the raw sheet (for example `27\7\2024` and `7/27/2024`); the cleaned sheet normalises them to real Excel dates.

## 👨‍💻 Author

**Mohamed Nady Mousa**

[GitHub](https://github.com/MohamedNady235) | [LinkedIn](https://www.linkedin.com/in/mohamed-nady-36449b381/)

## 📄 License

MIT — see [LICENSE](LICENSE).
