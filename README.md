# Hi, I'm Aswanth Babu

I'm an aspiring **Business Analyst**, **Business Systems Analyst**, and **Operations Data Analyst** with 18 months in ERP implementation and TechOps at Nissi Computing Labs and 2+ years in customer service at EE (BT Group). At Nissi, I delivered 13 ERP implementations for educational institutions, wrote ~10 client-approved BRD/FRDs and 12 change requests, and was the primary contact for 25 client accounts.

I work across requirements definition, SQL data cleaning, Python automation, AI prompt testing, and Tableau dashboards, mostly focused on breaking down messy workflows and raw data into clear rules, clean tables, and practical visuals.

## Portfolio Projects

| Project | Focus | Tools & Skills | Links |
| :--- | :--- | :--- | :--- |
| **NexaLedger ERP: Client Health, Data Migration & Support SLA Analytics** | Operations Data / BSA / BI | MySQL 8.0+ (DataGrip), Relational Cleaning, CTEs, Window Functions, Single-Grain Views, Tableau Public | [GitHub Repo](https://github.com/aswanthbabu01/nexaledger-erp-client-health-sla-analytics) · [Live Tableau Dashboard](https://public.tableau.com/app/profile/aswanth.babu/viz/ExecutiveClientHealthMigrationSLARiskDashboard/Dashboard1-ExecutiveOverview) |
| **Post-Checkout Bill Splitting for Zomato Group Ordering** | Business Analysis / Product | Requirements, Process Flow, Wireframes, Edge Cases, NPCI UPI Rules | [GitHub Repo](https://github.com/aswanthbabu01/zomato-bill-splitting-ba-case-study) · [Full Case Study (PDF)](https://github.com/aswanthbabu01/zomato-bill-splitting-ba-case-study/blob/main/Zomato_Bill_Splitting_Case_Study.pdf) |
| **AI Support Triage Audit** | AI Evaluation / Support Operations | Gemini API, Prompt Testing, SQL (SQLite), Python, Tableau Public, Claude Code | [GitHub Repo](https://github.com/aswanthbabu01/ai-support-triage-audit) · [Live Tableau Dashboard](https://public.tableau.com/app/profile/aswanth.babu/viz/AISupportTriageAudit/Dashboard) |
| **Top 10 Crypto Market Monitor** | Data / BI / Systems | Python (`pandas`, `requests`), CoinMarketCap API, Tableau Public | [GitHub Repo](https://github.com/aswanthbabu01/top-10-crypto-market-monitor) · [Live Tableau Dashboard](https://public.tableau.com/app/profile/aswanth.babu/viz/Top10CryptoMarketMonitor/Dashboard1) |
| **Tech Workforce Reduction Analysis** | SQL / Data Analysis | MySQL 8.0+, CTEs, Window Functions (`ROW_NUMBER`, `DENSE_RANK`, Rolling Totals), Data Cleaning | [GitHub Repo](https://github.com/aswanthbabu01/workforce-reduction-sql-analysis) |

### What Each Project Covers

**1. NexaLedger ERP: Client Health, Data Migration & Support SLA Analytics (MySQL + Tableau Public)**
* Cleaned `4,820` raw rows across 4 operational tables down to `4,688` records (`132` exact duplicates removed, mixed dates and error categories standardised, zero orphan foreign keys) for a simulated B2B ERP portfolio of `150` clients (`$12.21M` ACV), then ran 8 structured SQL root-cause analyses.
* Found that migration batches uploaded without pre-validation failed far more often (`19.40%` vs. `1.67%` record-weighted failure rate, with poorly validated live clients averaging `29.91` days of go-live delay and `85.96%` renewal risk), and modelled 3 single-grain MySQL views connected via Tableau Relationships on `client_id` to power two interactive dashboards tracking `$6.94M` in protectable At-Risk ARR, `32.56%` resolved SLA breaches, and a Top 15 client recovery watchlist.

**2. Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)**
* Designed a post-checkout bill-splitting workflow for Zomato Group Ordering (up to 50 people in a shared cart), as an independent concept not affiliated with Zomato. Because NPCI discontinued UPI P2P collect requests from October 2025, the flow uses push-based **UPI Intent** and a 2-step confirmation tracker so Zomato stays compliant without holding user funds.
* Worked out the exact itemised calculation rules in integer paise (shared dishes, Treat Rule for deselected guests, optional host fee coverage, ₹0 floor on coupons, and host-absorbed rounding remainders), along with Given/When/Then user stories, 8 edge cases, two-screen wireframes, and pilot KPIs.

**3. AI Support Triage Audit (Gemini API + SQL + Tableau Public)**
* Tested how well a Gemini prompt sorts banking support messages into 10 known topics and hands everything else to a person, using a `300`-message sample of the public BANKING77 dataset. It made the correct decision on `95` of `100` unseen messages, handling `71%` itself and handing over `29%` (`30%` were meant to go to a person).
* Scored every run in SQL, reviewed all `33` baseline mistakes by hand (`17` AI errors, `11` dataset label errors, `5` unclear), and tested 2 prompt changes. The one I kept raised the development score from `167` to `171` of `200` (`169` on a repeat run), but the final test stayed at `95` of `100` before and after, so I reported no overall gain. Built with Claude Code: I decided the topic rules, wrote the prompt and SQL with its help, and chose the fixes.

**4. Top 10 Crypto Market Monitor (Python + Tableau Public)**
* Built a Python notebook that pulled 24 hourly snapshots from the CoinMarketCap API for the top 10 cryptocurrencies (`$1,875B` combined market cap, `$98.50B` 24h volume) and split the cleaned data into two separate CSVs (`crypto_snapshots.csv` and `crypto_timeframes.csv`) so unpivoted timeframes wouldn't multiply Market Cap and Volume by 6x in Tableau.
* Built an interactive Tableau Public dashboard covering BTC dominance (`58.5%`), CEX vs. DEX volume share (`2.91%` overall; USDC at `11.98%` and Hyperliquid at `4.75%`), 1h-90d returns with a stablecoin toggle, and click-filtered hourly price trends.

**5. Tech Workforce Reduction Analysis (MySQL)**
* Cleaned `2,361` raw global tech layoff rows down to `1,995` usable records (`383,659` total layoffs across 2020-2023) using staging tables, `ROW_NUMBER()` deduplication, text and date standardising, and a company-and-location self-join to fill missing industries.
* Ran exploratory queries with CTEs, `DENSE_RANK()` top-3 yearly rankings, and rolling monthly totals, showing the sharp early-2023 wave (`125,677` layoffs through March 6, peaking at `84,714` in January 2023) and Post-IPO companies making up `204,132` of the total.

## Tools & Skills
* **Business Analysis:** Requirements Definition, BRD/FRDs, Change Requests, User Stories (Given/When/Then), Business Rules & Edge Cases, Test Cases, Process Flowcharts (Lucidchart), Wireframes, KPIs
* **Data & Code:** SQL (MySQL 8.0+, SQLite, Relational Data Modeling, Single-Grain Views), Python (`pandas`, `requests`, `matplotlib`, `seaborn`), REST APIs, Data Cleaning
* **AI Tools:** Gemini API, Prompt Writing & Testing, AI Accuracy & Fallback Metrics, Claude Code
* **BI & Spreadsheets:** Tableau Public (Relationships, Calculated Fields, Dashboard Actions, Interactive Dashboards), Excel (Pivot Tables, XLOOKUP, Data Cleaning)

## Links
* **LinkedIn:** [linkedin.com/in/aswanthbabu](https://www.linkedin.com/in/aswanthbabu/)
* **Tableau Public:** [public.tableau.com/app/profile/aswanth.babu](https://public.tableau.com/app/profile/aswanth.babu)
