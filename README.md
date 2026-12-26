# Awesome-Financial-Consolidation-Reporting

## Top Financial Consolidation & Reporting Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Multi-Entity Group Consolidation, Intercompany Eliminations & Currency Translation (FX), Financial Close & Account Reconciliation, Statutory XBRL/iXBRL Filings, Semantic Metric Layers & Board Reporting*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Consolidation & Reporting**. These Corporate Performance Management (CPM/EPM) suites, multi-entity ERP ledgers, transformation pipelines, and statutory reporting engines unify fragmented subsidiary General Ledgers—automating multi-currency FX translation (ASC 830 / IAS 21), intercompany eliminations, minority interest calculations, financial close checklists, and audit-ready GAAP/IFRS/XBRL disclosures.



**Examples** include Oracle Hyperion Financial Management (HFM & Cloud EPM), OneStream, BlackLine, Workiva, Anaplan, Planful, LucaNet, Wolters Kluwer CCH Tagetik, Fluence Technologies (Anaplan), and Prophix One (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-company double-entry ERP & consolidation ledgers (ERPNext, Odoo Community, iDempiere, LedgerSMB, hledger/Beancount), multi-source ERP extraction & SQL consolidation models (Airbyte, dlt, dbt Core, DuckDB), spreadsheet-database & Excel consolidation workbenches (Grist, xlwings, Univer), statutory XBRL/PDF disclosure tools (Arelle, Evidence, Gotenberg), and BI platforms (Apache Superset, Metabase, Cube) — ideal for group controllers, CFOs, consolidation accountants, and financial systems architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Hyperion Financial Management (HFM) & Oracle Cloud EPM](https://oracle.com)** | Industry-benchmark enterprise financial consolidation and close platform handling complex multi-GAAP/IFRS ownership hierarchies, intercompany eliminations, FX translation, and narrative reporting. | Starts at **$250/user/month** (EPM Standard, 10-user min = ~$30,000/yr); EPM Enterprise at $500/user/month (25-user min). | No always-free tier for EPM Cloud; **$300 free credit for 30 days** on general OCI Free Tier, or guided trial via Oracle sales. | ~$53B+ annual revenue / ~$450B+ market cap (NYSE: ORCL) |
| **[Wolters Kluwer CCH Tagetik](https://wolterskluwer.com)** | Comprehensive Corporate Performance Management suite covering complex regulatory consolidation, ESG/CSRD reporting, corporate tax provisioning, and integrated business planning. | Starts around **$50,000/year** for entry-level deployments (mid-market/enterprise typically $150,000–$220,000+/yr). | No self-service free tier or free trial; **guided live demo only** via Wolters Kluwer sales. | ~€5.9B annual revenue / ~€35B+ market cap (AMS: WKL) |
| **[Anaplan (with Fluence Technologies)](https://anaplan.com)** | Cloud-native Connected Planning and financial consolidation suite uniting multi-entity close, intercompany eliminations, and real-time enterprise FP&A scenario modeling. | Starts at **$30,000–$50,000/year** for small/single-use-case teams (enterprise $150,000–$1M+/yr). | No self-service free tier or free trial; **guided live demo only** via Anaplan sales. | **$10.4B valuation** (Thoma Bravo acquisition) / ~$592M+ annual revenue |
| **[OneStream](https://onestream.com)** | Unified Corporate Performance Management (CPM) platform built on Extensible Dimensionality uniting financial consolidation, close management, planning, and financial data quality in one application. | Starts around **$200,000/year** for entry-level software licenses (enterprise $1M+/yr). | No self-service free tier or free trial; **custom demo & consultation only** via sales. | **$6.4B valuation** (Hg take-private, Jan 2026) / ~$595M annual revenue |
| **[Workiva](https://workiva.com)** | Connected statutory reporting, SEC/ESEF XBRL filing, and ESG disclosure platform linking consolidated ERP numbers directly into board packs, 10-K/10-Q filings, and audit trails. | Enterprise quote-based (typically **$50,000+/year** depending on modules/solutions; unlimited seats in many packages). | No self-service free tier or free trial; **custom demo only** via Workiva sales. | **~$3.4B market cap** / ~$1B TTM revenue (NYSE: WK) |
| **[BlackLine](https://blackline.com)** | Leading financial close and account reconciliation SaaS automating intercompany transaction matching, balance sheet substantiation, journal entry governance, and audit binder preparation. | Starts around **$17,500/year** for entry-level contracts (median $34,000–$77,000+/yr). | No self-service free tier or free trial; **scheduled demo & PoC only** via sales. | **~$1.4B–$1.5B market cap** / ~$748M TTM revenue (NASDAQ: BL) |
| **[LucaNet](https://lucanet.com)** | Dedicated financial consolidation, planning, and disclosure management software renowned for out-of-the-box ERP connectors, automated consolidation wizards, and IFRS/GAAP compliance. | Quote-based across Basic/Advanced/Professional tiers (12-month min; typically **$30,000+/year**). | No self-service free tier or free trial; **guided live demo & custom PoC** via sales. | **>€200M ARR** (private, Hg Capital backed) |
| **[Planful](https://planful.com)** | Cloud Financial Performance Management (FPM) platform automating multi-entity financial consolidation, currency conversion, structured budgeting, and executive management reporting. | Starts at **$15,000–$30,000/year** for entry-level setups (median ~$40,000–$43,000/yr). | No self-service free tier or free trial; **custom demo & consultation only** via sales. | **~$140M–$145M ARR** (private, Vector Capital backed) |
| **[Prophix One](https://prophix.com)** | Financial Performance Platform uniting automated multi-entity financial consolidation, intercompany management, account reconciliation, and collaborative budgeting/forecasting. | Starts around **$50,000/year** for entry-level deployments (mid-market $50,000–$200,000+/yr). | No self-service free tier or free trial; **guided walkthrough & demo only** via sales. | **>$100M ARR** (private, Hg Capital backed) |
| **[Fluence Technologies (by Anaplan)](https://fluencetech.com)** | Purpose-built cloud financial consolidation and close software featuring an Excel-native reporting interface, automated intercompany eliminations, and cash-flow consolidation. | Custom quote-based (typically **$30,000+/year** for mid-market/enterprise consolidation). | No self-service free tier or free trial; **personalized demo only** via sales. | Acquired by Anaplan (Apr 2024); ~$10.2M–$17.2M VC funding prior |



## Open-Source GitHub Projects



- **[ERPNext (`frappe/erpnext` - Multi-Company Tree & Consolidated Financial Statements)](https://github.com)**  

  Flagship open-source enterprise ERP supporting hierarchical parent-subsidiary company trees, multi-currency General Ledgers, intercompany invoicing/eliminations, period-closing vouchers, and Consolidated Trial Balance / P&L / Balance Sheet reports.



- **[Odoo Community Edition (`odoo/odoo` - Multi-Company Accounting & Consolidation)](https://github.com)**  

  Modular open-source business suite uniting multi-company double-entry accounting, automated intercompany transaction rules, multi-currency revaluation, and live spreadsheet financial reports.



- **[iDempiere (`idempiere/idempiere`) & Apache OFBiz (`apache/ofbiz-framework`)](https://github.com)**  

  Enterprise-grade open-source ERP platforms engineered for multi-organization, multi-accounting-schema (US GAAP + IFRS parallel ledgers), and multi-currency financial consolidation.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework widely used by modern finance engineering teams to codify multi-ERP Chart of Accounts mappings, FX translation tables, minority-interest calculations, and intercompany eliminations in Git.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion engines automatically extracting General Ledger trial balances and sub-ledgers from heterogeneous subsidiary ERPs (NetSuite, SAP, Xero, QuickBooks, Sage, Postgres) into one warehouse.



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible and Python formulas, cell-level revision history, granular RBAC permissions, and dynamic consolidation rollups.



- **[xlwings (`xlwings/xlwings`) & OpenPyXL (`openpyxl`)](https://github.com)**  

  Essential open-source Python libraries bridging Microsoft Excel workbooks with live consolidated SQL warehouses and generating formatted multi-tab statutory financial packs with dynamic formulas.



- **[Arelle (`Arelle/Arelle`)](https://github.com)**  

  Premier open-source XBRL and iXBRL validation, taxonomy, and reporting engine written in Python (Workiva filing core) used by regulators and enterprises to validate SEC, ESEF, and statutory filings.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready consolidated financial statements and board packs using Markdown and SQL over DuckDB/PostgreSQL.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer providing centralized group financial KPI definitions, pre-aggregations, entity-level row security, and SQL/REST/GraphQL APIs for BI and Excel clients.



- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  

  Mature, strictly auditable open-source double-entry accounting and ERP system backed by PostgreSQL enforcing separation of duties, immutable posted transactions, and multi-currency reporting.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount` with Fava)](https://github.com)**  

  Auditable, Git-versioned open-source Plain Text Accounting engines supporting multi-entity ledger includes, automated FX valuation assertions, and instant consolidated GAAP/IFRS reports.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of joining millions of subsidiary journal rows, Parquet extracts, and `.xlsx` trial balances in milliseconds.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  

  Enterprise open-source Business Intelligence platforms layered over consolidation warehouses to visualize group P&L, entity-by-entity variance, cash-flow waterfalls, and working-capital KPIs.



- **[ImmuDB (`codenotary/immudb`) & pgAudit (`pgaudit/pgaudit`)](https://github.com)**  

  Cryptographic Merkle-tree immutable database and PostgreSQL audit-logging extension ensuring consolidation adjustments, FX rates, and elimination entries maintain tamper-evident audit trails.



- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  

  Industry-standard open-source data quality framework automating pre-close reconciliation assertions (`Assets == Liabilities + Equity`, zero unmapped accounts, balanced intercompany eliminations).



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`) & MinIO (`minio/minio` Object Lock)](https://github.com)**  

  Self-hosted OCR document archive and SEC 17a-4 WORM-compliant S3 object storage for safeguarding subsidiary audit sign-offs, intercompany agreements, and finalized statutory reports.



- **[Gotenberg (`gotenberg/gotenberg`) & Carbone (`carboneio/carbone`)](https://github.com)**
