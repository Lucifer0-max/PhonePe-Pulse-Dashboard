# PhonePe-Pulse-Dashboard
PhonePe transaction Data Analysis using Power BI
# PhonePe Pulse Dashboard (2018-2022)

**Interactive geo-visual analytics of digital payment transactions and user trends across India, built in Power BI.**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-5F259F)
![Domain](https://img.shields.io/badge/Domain-FinTech-8A3FFC)
![Period](https://img.shields.io/badge/Period-2018--2022-00D2C4)

---

## Table of Contents

- [Overview](#overview)
- [Dashboard Preview](#dashboard-preview)
- [Key Features](#key-features)
- [KPIs Tracked](#kpis-tracked)
- [Visuals Included](#visuals-included)
- [Filters and Slicers](#filters-and-slicers)
- [Data Model](#data-model)
- [Design and Theme](#design-and-theme)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [How to Use the Dashboard](#how-to-use-the-dashboard)
- [Data Source](#data-source)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)
- [Disclaimer](#disclaimer)

---

## Overview

This project is a single-page, interactive **Power BI dashboard** that explores the growth of digital payments in India using PhonePe Pulse data from **2018 to 2022**.

It lets you slice the data by year, quarter, state, district, transaction type and phone brand to answer questions such as:

- How has the total transaction value and volume grown year over year?
- Which states lead in transaction value and in registered users?
- Which transaction categories (for example peer-to-peer or merchant payments) drive the most value?
- Which phone brands account for the largest share of PhonePe users?

The dashboard is designed with a dark, PhonePe-inspired purple theme and a 16:9 canvas (1280 x 720) so it works well for presentations, portfolio review and exploratory analysis.

---

## Dashboard Preview

>https://1drv.ms/f/c/2b07c3d228f4020a/IgCBFxTt8PyNR56zUBEBXbYVAcyrorgElDCdYSJKJRwXDDU?e=7u8Dh3

```markdown
![Dashboard Preview](assets/dashboard-preview.png)
```

---

## Key Features

- **Geo-visual analysis** - filled map showing total transaction value by state.
- **Five headline KPI cards** - transaction value, transaction volume, average transaction value, total users and year-over-year growth.
- **Ten slicers** for fast, multi-dimensional filtering.
- **Trend analysis** - ribbon chart for category trends and a line chart for YoY growth.
- **User analysis** - registered users by state and users by phone brand.
- **Cross-filtering** - every visual responds to slicer selections and to clicks on other visuals.
- **Custom dark theme** built for the PhonePe brand palette.
- **Refresh and export controls** in the report header.

---

## KPIs Tracked

| KPI | Description |
|-----|-------------|
| **Total Tx Value** | Total value of transactions for the current selection |
| **Total Tx Volume** | Total number of transactions for the current selection |
| **Avg Tx Value** | Average value per transaction |
| **Total Users** | Total registered users for the current selection |
| **Tx Value YoY %** | Year-over-year growth in transaction value |

---

## Visuals Included

| Visual | Type | Purpose |
|--------|------|---------|
| Total Transaction Value by States | Map | Geographic distribution of transaction value |
| Total Transaction by Transaction Type | Donut chart | Share of each transaction category |
| Transaction Value Trend by Category (2018-2022) | Ribbon chart | How category rankings and values change over time |
| Top States by Registered Users | Clustered bar chart | States with the largest registered user base |
| Top States by Transaction Value | Clustered bar chart | States with the highest transaction value |
| Total Users by Brand | Clustered column chart | User distribution across phone brands |
| YoY Transaction Growth Rate % (2019-2022) | Line chart | Year-over-year growth trend |

---

## Filters and Slicers

The dashboard includes ten slicers across the top of the page:

| Slicer | Source Table |
|--------|--------------|
| Year | `aggregated_transaction` |
| State | `aggregated_transaction` |
| Quarter | `aggregated_user` |
| Transaction Type | `aggregated_transaction` |
| Phone Brand | `aggregated_user` |
| District | `map_transaction` |
| Transaction Amount | `top_transaction` |
| Registered User Count | `top_user` |
| Percentage (brand share) | `aggregated_user` |
| Transaction Count | `top_transaction` |

---

## Data Model

The Power BI model contains nine tables:

| Table | Role |
|-------|------|
| `aggregated_transaction` | Transaction counts and amounts aggregated by state, year, quarter and transaction type |
| `aggregated_user` | User counts and brand-level share aggregated by state, year and quarter |
| `map_transaction` | District-level transaction data |
| `map_user` | District-level user data |
| `top_transaction` | Top-ranked states, districts and pincodes by transactions |
| `top_user` | Top-ranked states, districts and pincodes by registered users |
| `Dim_State` | State dimension table |
| `Dim_Year` | Year dimension table used for trend axes |
| `Metric option` | Helper table for metric selection |

The aggregated, map and top tables follow the structure of the PhonePe Pulse dataset (aggregated, map and top views, each split into transaction and user data).

---

## Design and Theme

- **Canvas:** 1280 x 720 (16:9), single page
- **Theme:** custom "Phone Pay Dark Theme" (JSON theme embedded in the report)
- **Palette:** deep purple backgrounds with violet, teal and magenta accents

| Colour | Hex |
|--------|-----|
| Violet | `#8A3FFC` |
| Teal | `#00D2C4` |
| Magenta | `#E02480` |
| PhonePe Purple | `#5F259F` |
| Card Background | `#2A134A` |
| Page Background | `#1F0B38` |

---

## Tech Stack

- **Power BI Desktop** - report authoring and data modelling
- **DAX** - calculated measures (totals, averages, YoY growth)
- **Power Query** - data loading and transformation
- **PhonePe Pulse open data** - underlying dataset

---

## Repository Structure

```
.
├── PhonePe_Pulse_Dashboard_2018_2022_.pbix   # Power BI report file
├── README.md                                 # Project documentation
└── assets/
    └── dashboard-preview.png                 # Dashboard screenshot (add yours)
```

---

## Getting Started

### Prerequisites

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows)

### Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `PhonePe_Pulse_Dashboard_2018_2022_.pbix` in Power BI Desktop.
3. If prompted, click **Refresh** to reload the data.
4. Explore the report using the slicers and visuals.

> **Note:** If Power BI asks for a data source location, point it to your local copy of the PhonePe Pulse data (see [Data Source](#data-source)).

---

## How to Use the Dashboard

1. **Start with the KPI cards** at the top for a quick snapshot of value, volume, users and growth.
2. **Apply slicers** (year, state, quarter, transaction type, brand, district) to narrow the view. All visuals update together.
3. **Click a state** on the map or in a bar chart to cross-filter every other visual.
4. **Study the trend charts** (ribbon and line) to see how categories and growth rates changed between 2018 and 2022.
5. **Use Refresh Data / Export Report** in the header to update the data or share the report.

---

## Data Source

The data comes from **[PhonePe Pulse](https://www.phonepe.com/pulse/)**, which PhonePe has published as open data. The raw files are available in the official repository: [PhonePe/pulse](https://github.com/PhonePe/pulse).

All data remains the property of its original publisher. Please review the source license before reusing or redistributing the data.

---

## Future Improvements

- Add 2023 and later data once available
- Add a drill-through page for district-level detail
- Add forecasting for transaction value and user growth
- Add bookmarks for guided navigation between views
- Publish to Power BI Service and embed a live link here

---

## Author

**Piyush Shandilya**

---

## License

This project is licensed under the [MIT License](LICENSE). Replace this with the license of your choice.

---

## Disclaimer

This is an independent educational and portfolio project. It is **not affiliated with, endorsed by, or sponsored by PhonePe**. PhonePe and related marks belong to their respective owners.

