PAT FINANCIAL INTELLIGENCE | REVIEWED EDITION
===========================================
Changes:
- Currency formats: 62 original USD measures use unscaled standard currency
  format, so Power BI can abbreviate cards and axes once. Tables may show full USD.
- Operating income bridge: ordered opening income plus four contributions; native
  waterfall's closing Total is the resulting income, not an added data category.
  An additional reconciliation difference should be zero when inputs are complete.
- Executive overview: added latest Target reporting date.
- Peer comparison: free cash flow relative to revenue instead of absolute scale,
  plus a table of actual reporting dates, revenue, absolute FCF and FCF margin.
- Data quality: distinct valid non-null period/metric combinations divided by
  expected combinations. Missing observations and duplicate records are separate.
- Scenario: one assumption per slicer, explicit baseline and blank-input safeguards.
- Chronological sorting; more space for liquidity ratio charts.
- Same SQL Server, database, source queries, relations, and report scope as before.

Refresh and verify in Windows Power BI Desktop before publishing:
  Executive: Target period end 2026-01-31; revenue $104.780bn;
  operating income $5.117bn; operating margin 4.8835%; FCF $2.835bn.
  Bridge: opening 5.566bn; movements -1.786, +0.991, +0.434, -0.088bn;
  closing Total 5.117bn; reconciliation difference $0 (expected).
  Scenario: select 0% revenue and 0% cost reduction = operating income $5.117bn;
  uplift $0 (expected). Select 3% revenue, 2% cost reduction = approximately
  $7.5506bn operating income and +$2.4336bn uplift.
  Data quality: for the supplied 9 periods and 13 metrics, expected 117,
  valid completeness 100%, missing 0 and duplicate 0 if all records meet criteria.

Static checks passed: JSON parses, all visual field bindings resolve, pages have
no overlapping or out-of-bounds visual containers, SQL source queries and model
relationships preserved, sample financial arithmetic reconciles. The live SQL
database and Windows rendering are not accessible in this environment, so
these are reference checks against the supplied query output, not a live refresh.


1. Extract the entire ZIP into a new folder. Keep the .Report and .SemanticModel folders next to the .pbip file.
2. Open PAT-Financial-Intelligence.pbip in current Power BI Desktop. If project/enhanced report support is disabled, enable the relevant preview features in File > Options and settings > Options > Preview features and restart.
3. The dataset already points to DESKTOP-PGRRLES / PAT_FinancialDW. Sign in with Windows authentication, then Home > Refresh. If your server differs, use Transform data > Data source settings > Change Source, or replace server name in model.bim before opening. If certificate is untrusted, use your existing trusted local SQL Server setup; do not approve an unknown server.
4. Check Data quality and methodology: 117/117 observations, 100%. Check latest Target Revenue $104.78B, operating income $5.117B, free cash flow $2.835B and operating margin 4.8835%.
5. Optional: apply PAT-theme.json via View > Themes > Browse for themes. Save as PBIX if you prefer a single-file local deliverable.

Model source views: dw.DimCompany, dw.DimReportingPeriod, dw.DimFinancialMetric, dw.FactFinancialPerformance, dw.vFinancialKPIs, dw.vOperatingIncomeBridge. SQL views must exist on your machine, as created in the preceding project steps. No credentials, real data cache or passwords are embedded.

Scope: 9 annual periods / 13 metrics, not all 49,994 source observations. Fiscal years are reported labels; peer latest dates differ. The current SQL periods are fixed until expanded. The scenario assumptions are disconnected sensitivity inputs.

This project was authored in source-controlled PBIP/PBIR/TMSL format. JSON, file links, visual bindings and layout bounds were checked locally, but the report could not be opened or refreshed in Windows Power BI Desktop here. If Desktop displays a format or connection error, capture the complete message and share it for correction.
