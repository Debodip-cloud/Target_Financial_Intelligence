# PAT Financial Intelligence

### Retail Financial Performance & Strategic Benchmarking

**Target Corporation (TGT) · Walmart Inc. (WMT) · Costco Wholesale Corporation (COST)**

An end-to-end financial intelligence and business analytics case study by **PARTHA Analytics and Technology (PAT)**. The project transforms publicly available SEC EDGAR financial disclosures into a structured SQL Server data warehouse and a nine-page Power BI report for financial performance monitoring, competitor benchmarking and scenario analysis.

[View the full Power BI report and PDF](https://parthanalytics.co.uk/reports/financial-intelligence.html) · [PAT website](https://parthanalytics.co.uk) · [Company LinkedIn](https://www.linkedin.com/company/partha-analytics-technology/)

[![PAT Financial Intelligence dashboard summary](https://parthanalytics.co.uk/reports/financial-dashboard.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html)

---

## 1. Business problem

Target Corporation's operating income is declining faster than its revenue. This independent case study evaluates the company's financial performance, identifies the accounting contributions to its operating income decline, and benchmarks its financial position against two major retail peers.

The analysis addresses:

- Revenue growth and operating profitability
- Operating income movements and the impact of cost changes
- Liquidity, working capital and inventory efficiency
- Operating cash flow, capital expenditure and free cash flow
- Financial performance relative to retail competitors
- Revenue recovery and cost-of-sales sensitivity scenarios

The goal is to demonstrate how financial intelligence can inform business decisions and identify areas requiring deeper operational investigation.

## 2. Technology stack

| Layer | Technology |
|---|---|
| Data source | SEC EDGAR Company Facts / XBRL financial disclosures |
| Ingestion and transformation | Python, JSON, CSV |
| Database and warehouse | Microsoft SQL Server, T-SQL |
| Data modelling | Dimensional modelling, fact and dimension tables |
| Analytics | SQL views, Power Query, DAX |
| Visualisation | Microsoft Power BI Desktop / Service |
| Report source format | PBIP, PBIR and semantic model JSON |

## 3. End-to-end architecture

```mermaid
flowchart TD
    A["SEC EDGAR Company Facts JSON<br/>TGT · WMT · COST"] --> B["Python extraction and normalisation"]
    B --> C["Processed financial facts CSV"]
    C --> D["SQL Server staging and validation"]
    D --> E["Financial data warehouse"]
    E --> F["Company · Reporting Period · Financial Metric dimensions"]
    E --> G["Financial Performance fact table"]
    F --> H["SQL analytical views and Power BI semantic model"]
    G --> H
    H --> I["DAX measures and sensitivity parameters"]
    I --> J["Nine-page Power BI financial intelligence report"]
```

## 4. Data engineering and warehouse

The ingestion process loaded 49,994 source observations into SQL Server. Reconciliation and filtering retained 23,882 valid observations in the broader staging dataset. The curated reporting scope consists of three annual periods for each of the three companies and 13 financial metrics.

The warehouse includes the following source objects:

| Object | Purpose |
|---|---|
| `dw.DimCompany` | Company identifiers and names |
| `dw.DimReportingPeriod` | Fiscal periods and reporting dates |
| `dw.DimFinancialMetric` | Standardised financial metric definitions |
| `dw.FactFinancialPerformance` | Curated financial observations |
| `dw.vFinancialKPIs` | Financial ratios and performance indicators |
| `dw.vOperatingIncomeBridge` | Year-on-year operating income reconciliation |

Different companies use different XBRL concepts and fiscal year labels. Metric standardisation and period reconciliation are necessary to generate meaningful comparisons. Peer comparisons use each company's latest available annual reporting period, not identical fiscal dates.

## 5. Key financial findings

Target's latest fiscal period in this snapshot ended **31 January 2026** (Target FY2025). All dollar figures are USD.

| Metric | Result |
|---|---:|
| Total revenue | $104.780B |
| Year-on-year revenue change | −1.68% |
| Operating income | $5.117B |
| Year-on-year operating income change | −8.07% |
| Operating margin | 4.88% |
| Net profit margin | 3.54% |
| Total assets | $59.49B |
| Working capital | −$1.225B |
| Current ratio | 0.94× |
| Inventory turnover | 6.03× |
| Operating cash flow | $6.56B |
| Capital expenditure | $3.73B |
| Free cash flow | $2.835B |
| Year-on-year free cash flow change | −36.7% |

### Operating income bridge

| Contribution | USD billions |
|---|---:|
| Prior-year operating income | 5.566 |
| Revenue movement | −1.786 |
| Cost of sales movement | +0.991 |
| Selling, general and administrative expense movement | +0.434 |
| Other operating costs | −0.088 |
| **Current-year operating income** | **5.117** |

Operating income declined by $449 million. Lower cost of sales and administrative expenses partly offset the effect of declining revenue. The bridge reconciles to the reported closing operating income with a zero reconciliation difference.

### Competitor benchmarking

| Metric | Target Corporation | Walmart Inc. | Costco Wholesale Corporation |
|---|---:|---:|---:|
| Operating margin | **4.88%** | 4.18% | 3.85% |
| Inventory turnover | 6.03× | 9.29× | **14.12×** |
| Current ratio | 0.94× | 0.79× | **1.06×** |
| Free cash flow / revenue | 2.71% | 2.09% | **3.09%** |

Target has the highest operating margin of the three latest reported periods, but the lowest inventory turnover. Different business models and reporting periods should be considered when interpreting these comparisons.

### Financial scenario simulator

The disconnected Power BI scenario inputs allow users to explore revenue and cost-of-sales sensitivity.

| Assumption or output | Illustrative result |
|---|---:|
| Revenue increase | +3% |
| Relative cost-of-sales reduction | 1% |
| Baseline operating income | $5.117B |
| Illustrative operating income | $6.773B |
| Operating income uplift | **+$1.656B** |

This is a hypothetical sensitivity analysis, not a financial forecast. Other operating expenses are held constant in the model.

## 6. Report pages

| Page | Purpose |
|---|---|
| Executive overview | Key financial indicators, earnings trends and fiscal period |
| Profitability | Revenue growth, net margin and operating margin |
| Operating income bridge | Reconciliation of operating income changes |
| Balance sheet and liquidity | Assets, working capital, current ratio and inventory turnover |
| Cash flow | Operating cash generation, capex and free cash flow |
| Competitor benchmarking | Comparison of Target, Walmart and Costco |
| Financial scenario simulator | Interactive revenue and cost sensitivity |
| Management recommendations | Financial findings translated into investigation priorities |
| Data quality and methodology | Completeness, duplicate checks and filing-level audit trail |

[Explore all nine report pages](https://parthanalytics.co.uk/reports/financial-intelligence.html)

[Open the full PDF](https://parthanalytics.co.uk/reports/financial-intelligence.pdf)

The website displays static report exports. Interactive controls are available when the Power BI project is opened and connected to its SQL Server data source.

### Dashboard gallery

Click any report preview to open its corresponding full report section on the PAT website.

### 1. Executive overview

Revenue, operating income, operating margin, free cash flow, and historical trends.

[![PAT Financial Intelligence – Executive overview](https://parthanalytics.co.uk/reports/financial-page-1.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-1)

### 2. Profitability

Year-on-year growth, operating and net margins, cost ratios and annual income statement.

[![PAT Financial Intelligence – Profitability](https://parthanalytics.co.uk/reports/financial-page-2.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-2)

### 3. Operating income bridge

Reconciliation from $5.566B to $5.117B, with a net decline of $449M.

[![PAT Financial Intelligence – Operating income bridge](https://parthanalytics.co.uk/reports/financial-page-3.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-3)

### 4. Balance sheet and liquidity

Working capital, current ratio, assets, liabilities and inventory efficiency.

[![PAT Financial Intelligence – Balance sheet and liquidity](https://parthanalytics.co.uk/reports/financial-page-4.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-4)

### 5. Cash flow

Operating cash flow, capital expenditure and free cash flow trends.

[![PAT Financial Intelligence – Cash flow](https://parthanalytics.co.uk/reports/financial-page-5.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-5)

### 6. Competitor benchmarking

Operating margin, liquidity, inventory turnover and free cash flow margin across the three retailers.

[![PAT Financial Intelligence – Competitor benchmarking](https://parthanalytics.co.uk/reports/financial-page-6.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-6)

### 7. Financial scenario simulator

Baseline and interactive sensitivity model; hypothetical changes are not forecasts.

[![PAT Financial Intelligence – Financial scenario simulator](https://parthanalytics.co.uk/reports/financial-page-7.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-7)

### 8. Management recommendations

Revenue, margin, inventory and cash conversion priorities for investigation.

[![PAT Financial Intelligence – Management recommendations](https://parthanalytics.co.uk/reports/financial-page-8.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-8)

### 9. Data quality and methodology

117 expected and valid observations, 100% completeness, no missing observations or duplicate rows within the curated scope.

[![PAT Financial Intelligence – Data quality and methodology](https://parthanalytics.co.uk/reports/financial-page-9.png)](https://parthanalytics.co.uk/reports/financial-intelligence.html#page-9)


## 7. Data quality

Within the curated scope of nine annual periods and 13 expected metrics:

| Validation check | Result |
|---|---:|
| Expected combinations | 117 |
| Valid loaded combinations | 117 |
| Completeness | 100% |
| Missing observations | 0 |
| Duplicate rows | 0 |

The original filing date and accession number are preserved in the audit trail. The completeness score applies to the defined reporting scope, not every metric in the companies' complete SEC filings.

## 8. Management recommendations

1. Investigate revenue deterioration through store traffic, basket size, pricing and category-level performance.
2. Review operating costs while protecting customer experience and commercial performance.
3. Examine inventory ageing, replenishment and availability to identify efficiency opportunities.
4. Evaluate cash conversion and capital expenditure priorities.
5. Establish ongoing financial and peer performance monitoring with Power BI.

Public filings identify financial changes and relative performance. Internal business data would be needed to establish operational causes and validate specific interventions.

## 9. Power BI project setup

### Prerequisites

- Windows with Microsoft Power BI Desktop
- SQL Server instance
- A populated `PAT_FinancialDW` database with the six source objects listed above
- Permission to connect to the database
- Python for the upstream ingestion and processing pipeline

### Open and refresh the report

1. Keep the report and semantic model folders beside `PAT-Financial-Intelligence.pbip`.
2. Open the `.pbip` project using Power BI Desktop.
3. Go to **Transform data → Data source settings** and configure your own SQL Server and database.
4. Use the appropriate authenticated connection.
5. Select **Home → Refresh**.
6. Verify the executive overview and the data quality page against the documented results.

The original pipeline used a separate local SQL Server database. The report definition is not a self-contained database backup; SQL warehouse objects and data must be available before refreshing. Do not commit credentials, private database connections or sensitive information.

### Power BI source structure

```text
PAT-Financial-Intelligence/
├── PAT-Financial-Intelligence.pbip
├── PAT-Financial-Intelligence.Report/
│   ├── definition.pbir
│   └── definition/
├── PAT-Financial-Intelligence.SemanticModel/
│   ├── definition.pbism
│   └── model.bim
├── PAT-theme.json
└── README.md
```

The Python ingestion scripts and SQL warehouse implementation belong alongside the Power BI source when included in the repository. This tree lists only the supplied Power BI project components and this README.

## 10. Data source and limitations

- [SEC EDGAR](https://www.sec.gov/edgar) — public company financial disclosures
- [SEC Company Facts API documentation](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)
- This project is an independent public-data case study, not commissioned by or affiliated with Target, Walmart or Costco.
- Report figures represent a fixed data snapshot and may differ from subsequent amended filings or newer periods.
- Free cash flow is calculated as operating cash flow less capital expenditure; individual companies may use alternative non-GAAP definitions.
- Scenario calculations are illustrative, not forecasts or investment recommendations.

## 11. About PAT

**PARTHA Analytics and Technology (PAT)** is an independent analytics and technology firm focused on creating business value from data.

We offer:

- Power BI development and business intelligence consulting
- Data engineering, SQL databases and data warehousing
- Analytics outsourcing and reporting support
- Financial and business performance analytics
- Training, coaching and mentoring for students and professionals

**Founder:** Debodip Chowdhury — Microsoft Certified Power BI Data Analyst Associate, Fabric Analytics Engineer Associate and Azure Data Scientist Associate; MSc Financial Technology with Data Science, University of Bristol; BSc (Hons) Computer Science, University of East Anglia.

### Connect with us

- **Company website:** https://parthanalytics.co.uk
- **Sample work and reports:** https://parthanalytics.co.uk/reports/
- **Company LinkedIn:** https://www.linkedin.com/company/partha-analytics-technology/
- **Personal LinkedIn:** https://www.linkedin.com/in/debodipchowdhury/
- **GitHub:** https://github.com/Debodip-cloud
- **Portfolio:** https://debodip-cloud.github.io/Debodip.github.io/
- **YouTube:** https://www.youtube.com/@InfometricsLabs
- **Business enquiries:** [info@parthanalytics.co.uk](mailto:info@parthanalytics.co.uk)

**PAT — We create business value from data.**
