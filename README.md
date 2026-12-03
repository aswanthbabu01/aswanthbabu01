# Hi, I'm Aswanth Babu

I'm an aspiring **Business Analyst**, **Business Systems Analyst**, and **Operations Data Analyst**. I work across requirements definition, SQL data cleaning, Python automation, and Tableau dashboards—mostly focused on breaking down messy workflows and raw data into clear rules, clean tables, and practical visuals.

## Portfolio Projects

| Project | Focus | Tools & Skills | Links |
| :--- | :--- | :--- | :--- |
| **Post-Checkout Bill Splitting for Zomato Group Ordering** | Business Analysis / Product | Requirements, Process Flow, Wireframes, Edge Cases, NPCI UPI Rules | [GitHub Repo](https://github.com/aswanthbabu01/zomato-bill-splitting-ba-case-study) |
| **Top 10 Crypto Market Monitor** | Data / BI / Systems | Python (`pandas`, `requests`), CoinMarketCap API, Tableau Public | [GitHub Repo](https://github.com/aswanthbabu01/top-10-crypto-market-monitor) · [Live Tableau Dashboard](https://public.tableau.com/app/profile/aswanth.babu/viz/Top10CryptoMarketMonitor/Dashboard1) |
| **Tech Workforce Reduction Analysis** | SQL / Data Analysis | MySQL 8.0+, CTEs, Window Functions (`ROW_NUMBER`, `DENSE_RANK`, Rolling Totals), Data Cleaning | [GitHub Repo](https://github.com/aswanthbabu01/workforce-reduction-sql-analysis) |

### What Each Project Covers

**1. Post-Checkout Bill Splitting for Zomato Group Ordering (BA Case Study)**
* Designed a post-checkout bill-splitting workflow for Zomato Group Ordering (up to 50 people in a shared cart). Because NPCI discontinued UPI P2P collect requests from October 2025, the flow uses push-based **UPI Intent** and a 2-step confirmation tracker so Zomato stays compliant without holding user funds.
* Worked out the exact itemised calculation rules in integer paise (shared dishes, Treat Rule for deselected guests, optional host fee coverage, ₹0 floor on coupons, and host-absorbed rounding remainders), along with Given/When/Then user stories, 8 edge cases, two-screen wireframes, and pilot KPIs.

**2. Top 10 Crypto Market Monitor (Python + Tableau Public)**
* Built a Python script that pulled 24 hourly snapshots from the CoinMarketCap API for the top 10 cryptocurrencies (`$1,875B` combined market cap, `$98.50B` 24h volume) and split the cleaned data into two separate CSVs (`crypto_snapshots.csv` and `crypto_timeframes.csv`) so unpivoted timeframes wouldn't multiply Market Cap and Volume by 6x in Tableau.
* Built an interactive Tableau Public dashboard covering BTC dominance (`58.5%`), CEX vs. DEX volume share (`2.91%` overall; USDC at `11.98%` and Hyperliquid at `4.75%`), 1h–90d returns with a stablecoin toggle, and click-filtered hourly price trends.

**3. Tech Workforce Reduction Analysis (MySQL)**
* Cleaned `2,361` raw global tech layoff rows down to `1,995` usable records (`383,659` total layoffs across 2020–2023) using staging tables, `ROW_NUMBER()` deduplication, text and date standardising, and a company-and-location self-join to fill missing industries.
* Ran exploratory queries with CTEs, `DENSE_RANK()` top-3 yearly rankings, and rolling monthly totals—showing the sharp early-2023 wave (`125,677` layoffs through March 6, peaking at `84,714` in January 2023) and Post-IPO companies making up `204,132` of the total.

## Tools & Skills
* **Business Analysis:** Requirements Definition, User Stories (Given/When/Then), Business Rules & Edge Cases, Process Flowcharts, Wireframes, KPIs
* **Data & Code:** SQL (MySQL 8.0+), Python (`pandas`, `requests`, `matplotlib`, `seaborn`), REST APIs, Data Cleaning
* **BI & Spreadsheets:** Tableau Public (Calculated Fields, Dashboard Actions, Interactive Dashboards), Excel

## Links
* **LinkedIn:** [linkedin.com/in/aswanthbabu](https://www.linkedin.com/in/aswanthbabu/)
* **Tableau Public:** [public.tableau.com/app/profile/aswanth.babu](https://public.tableau.com/app/profile/aswanth.babu)
* **GitHub:** [github.com/aswanthbabu01](https://github.com/aswanthbabu01)
