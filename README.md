# Coca-Cola Sales Analysis (2021) – Excel Project

DA-201 Mini Project 1. An end-to-end Excel analysis of Coca-Cola beverage sales across American retailers and regions in 2021: data cleaning, formulas, PivotTables, an interactive dashboard with slicers, and written business insights.

## Dashboard preview
![Dashboard](screenshots/dashboard.png)
![Dashboard – West region selected](screenshots/dashboard_west.png)

---

## 1. Problem statement
Coca-Cola wants to know **which retailers, regions and brands drive sales and profit, when demand peaks, and whether price changes relate to volume**.
Stakeholders: sales, pricing and supply-planning teams. The analysis supports decisions on pricing, promotions and inventory.

## 2. What data exists?
- **Source:** one Excel dataset of 2021 sales transactions (invoice level).
- **Columns:** Retailer, Retailer ID, Invoice Date, Region, State, City, Beverage Brand, Price per Unit, Units Sold, Total Sales, Operating Profit, Operating Margin.
- **Size:** 3,888 raw rows → **3,886 valid records** after cleaning.
- **Limitations:** Operating margin is supplied in the source, not derived from cost records; each retailer sells in only 1–3 regions, so retailer and region effects overlap.

## 3. Metrics and preparation
**KPIs:** Total Sales, Operating Profit, Operating Margin %, Units Sold (overall and by brand, retailer, region, month).

**Cleaning:**
- Removed title rows, standardized headers, converted to the `SalesData` table.
- Checked blanks, duplicates and invalid values (none found apart from the item below).
- Excluded 2 Fanta rows with 0 units sold (kept in the original `Data` sheet).
- Added Month No / Month (`MONTH`, `TEXT`) and Sales Check / Margin Check validation columns.

| Overall (2021) | Value |
|---|---|
| Total sales | ~$8.68M |
| Operating profit | ~$3.17M |
| Operating margin | 36.5% |
| Units sold | ~17.1M |

## 4. Analysis and visualization
**Workbook (`data/Coca-Cola_Sales_Analysis.xlsx`)**

| Sheet | Contents |
|---|---|
| `Data` | Original raw dataset |
| `Clean_Data` | Cleaned table `SalesData` |
| `Analysis` | Formulas and 15 PivotTables |
| `Dashboard` | 4 KPI cards, 11 charts, region × brand heatmap, Region / Retailer / Beverage Brand slicers |
| `Insights` | Findings, recommendations, data checks, assumptions |

**Excel skills used:** `SUM`, `SUMIFS`, `COUNTBLANK`, `MIN`, `MAX`, `RANK`, `INDEX`, `MATCH`, `CORREL`, `MONTH`, `TEXT`, Tables, PivotTables, slicers, conditional-formatting heatmap, charts.

**Note:** the four KPI cards show overall figures; the PivotTables and charts respond to the slicers.

## 5. Insights and next steps
**Findings**
- **Retailers:** Sodapop leads sales (~$4.40M, 50.7%); BevCo has the highest margin (~42%).
- **Brands:** Coca-Cola is #1 (~$2.02M, 39.3% margin); Diet Coke has the lowest margin (33.4%).
- **Regions:** West has the highest sales (~$2.84M) but the lowest margin (32.6%); South has the highest margin (~42%).
- **West:** FizzySip supplies ~91% of West sales at a ~32.3% margin; Dasani earns ~26.6% there.
- **Seasonality:** May (+36%) and June (+34%) jump; December is the peak (~$1.05M); margin is stable at 35.8–37%. May–Aug and Dec hold ~53% of sales.
- **Price vs volume:** correlation ≈ +0.25 (weak). Average price rose ~62% Jan→Dec while units rose ~24%. Correlation is not causation.

**Recommended actions**
1. Investigate pricing and cost for Dasani in West and for FizzySip overall.
2. Review Diet Coke pricing and promotions.
3. Plan inventory and promotions around May–August and December.
4. Test whether the year-end price rise held volume (like-for-like by brand and retailer) before raising prices further.
5. Study BevCo's practices behind its higher margin.

**Follow-up analysis:** margin drivers by state/city, like-for-like price elasticity, and cost data to validate the provided margins.

## Repository contents
```
├── README.md
├── data/Coca-Cola_Sales_Analysis.xlsx
├── docs/
│   ├── Video_Presentation_Script.pdf
│   └── Dashboard_Build_Steps.docx
└── screenshots/   (add dashboard.png and dashboard_west.png)
```

## How to use
Download the `.xlsx` and open it in desktop Microsoft Excel (PivotTables and slicers do not render in GitHub's preview).

## Author
Janani
