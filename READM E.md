# Sales-project
Multi-page Power BI sales &amp; profit dashboard (Persian/Shamsi calendar): profit by year, product, category and city, top-N analysis, map, tooltips, bookmarks, and targets vs. actuals.

# Sales & Profit Dashboard (Power BI)

[فارسی](README.fa.md)

This is a multi-page Power BI report I built to practice sales and profit analysis. It shows profit by year, month, product, category, province and city, and also compares the top products and cities.

> **About the data:** the data is made up (synthetic) and was used for a Power BI training project. The numbers are only examples and do not belong to a real company. Values are in **Rial**. The data covers the Shamsi years 1399–1406 (2020–2027), so it includes some future dates.
> The dashboard itself is in **Persian (right-to-left)** and uses the **Shamsi calendar**.

![Dashboard preview](https://github.com/reyhane12387-ship-it/powerbi-sales-profit-dashboard/blob/main/Screenshot%202026-12-07%20090322_090834.png)

## What I wanted to find out

- How does profit change over the years and months?
- Which products, categories, provinces and cities make the most profit?
- Which 5 products are the best by sales value, number sold and profit?
- Which 8 cities are the most profitable?
- How many invoices are there, and how many have a waybill?

## Report pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | Menu | Landing page with buttons to the main pages |
| 2 | Profit analysis (dataset 1) | Profit by year, category, product and province/city, with cards and month/year filters |
| 3 | Profit analysis (dataset 2) | The same analysis using the second profit table |
| 4 | Table report | Profit by product, year, category and month in tables |
| 5 | Matrix report | Profit by month and year in one matrix |
| 6 | Top products and cities | Top 5 products and top 8 cities, with a button to switch between bar and pie charts |
| 7 | Profit map | Profit by city on a map |
| 8 | Waybills and targets | Invoices with and without waybill, and actual profit compared with targets |

![Total profit and top months](https://github.com/reyhane12387-ship-it/powerbi-sales-profit-dashboard/blob/main/Screenshot%202026-12-07%20090132_090832.png)

## What I found

These numbers come from the dataset 2 pages, in Rial. Some values are read from charts, so they are approximate.

- **Total profit:** 3,358,031,552 Rial from 442 invoices.
- **Best year:** 1401 (929,554,101 Rial). **Weakest year:** 1405 (168,647,352 Rial).
- **Best month:** Tir (656,890,655 Rial). Mehr is the only month with a negative total (-6,477,902 Rial).
- **Categories:** Apparel makes the most profit (about 2.9 billion Rial). Home appliances and sports lose money.
- **Products:** Handbags make the most profit (about 2.2 billion Rial). Televisions make the least (about -1.1 billion Rial).
- **Something to note:** the two profit tables give different totals (3.20 billion vs. 3.36 billion Rial), so some yearly results differ between page 2 and page 3.

## What I used in Power BI

- A Shamsi (Jalali) calendar for year and month analysis
- Top 5 and Top 8 filters
- Slicers, cards, charts, tables, a matrix and a map
- A tooltip page that shows a small chart when you hover
- Bookmarks and buttons (switching between bar and pie charts, show all)
- Page navigation and back buttons
- A comparison of actual profit and yearly targets

## How to open it

1. Download `sales-project.pbix` from this repository.
2. Open it with the free **Power BI Desktop** (Windows only).
3. Start from the Menu page and use the buttons to move between pages.

## What I would improve next

- Make the two profit tables give one single total
- Clean the data further
- Add more measures, like yearly growth and profit margin

## About me

**Reyhaneh Sadeghian Zamani**
Cell and Molecular Biology graduate, learning data analysis with SQL, Excel and Power BI.
· [GitHub](https://github.com/reyhane12387-ship-it)
