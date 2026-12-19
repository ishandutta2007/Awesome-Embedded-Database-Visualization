# Awesome-Embedded-Database-Visualization

## Top Embedded Database Visualization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on In-App Dashboards, Embedded Analytics & Self-Hosted BI Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Database Visualization**. These tools help products embed charts, dashboards, and analytics directly into their own interfaces—covering everything from native database visualization layers and managed BI services to open-source platforms that let you self-host the entire analytics stack without per-viewer fees.

**Examples** include MongoDB Atlas Charts, Metabase, Apache Superset, Preset, Grafana, Redash, Looker, Tableau, Power BI, and Sigma Computing (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted embedded analytics, open-source BI dashboards, and community-driven visualization—ideal for SaaS builders seeking data sovereignty and avoiding per-viewer or per-seat SaaS pricing that compounds as customer bases grow. The open-source landscape is genuinely mature: **Apache Superset** offers 40+ visualization types with native row-level security in its free edition , **Metabase** provides the fastest path to self-service dashboards with a free unlimited-user tier , and **Grafana** delivers time-series visualization with a generous free cloud tier .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Looker (Google Cloud)](https://cloud.google.com/looker)** | Enterprise BI built on LookML semantic modeling for governed self-service and embedded analytics. | Standard Edition starts at **$5,000/month** (~$60,000/year) for 1 instance, 10 Standard users, and 2 Developer users; extra users ~$30/mo (Viewer), ~$60/mo (Standard), ~$125/mo (Developer). | **90-day free trial** for a $0 Looker core instance (Standard, Enterprise, or Embed); expires after 90 days. New GCP accounts also get $300 in welcome credits for 90 days. | **~$350B+ annual revenue** (Alphabet / Google) |
| **[Power BI Embedded](https://azure.microsoft.com/en-us/products/power-bi/embedded/)** | Capacity-based embedding via Microsoft Fabric F-SKUs and Azure A-SKUs; app-owns-data model without per-viewer fees. | **Fabric F2 starts at ~$263/month** PAYG (or Azure A1 at ~$1.00/hour); report builders require Power BI Pro at **$14/user/month**. | **60-day free trial** for Power BI Pro / Fabric, plus **free embed trial tokens** for local/staging dev testing (strictly capped in volume; not for production concurrency). | **~$281B annual revenue** (Microsoft, FY25) |
| **[Tableau Embedded](https://www.tableau.com/)** | Enterprise visualization with OEM embedding, governed data sources, and Tableau Pulse. | Standard Edition starts at **$15/user/month** (Viewer), **$42/user/month** (Explorer), and **$75/user/month** (Creator), billed annually. | **14-day free trial** for Tableau Cloud and Tableau Desktop with full Creator-tier access (no credit card required). | **~$38B annual revenue** (Salesforce, FY25) |
| **[MongoDB Atlas Charts](https://www.mongodb.com/products/charts)** | Native database visualization embedded directly in MongoDB Atlas for document data. | Included at **$0 extra** on dedicated and Flex clusters; beyond included usage, **$1/GB transferred per month** (no seat-based licensing). | **Forever-free M0 cluster tier**: unlimited users, dashboards, and charts; refreshes capped at every **4 hours**, 1 scheduled report/project/week, and refresh limits on embedded charts. | **~$2.5B annual revenue** (MongoDB, FY26) |
| **[Sigma Computing](https://www.sigmacomputing.com/)** | Cloud-native BI with a spreadsheet-like interface for live-querying cloud data warehouses (Snowflake, Databricks, BigQuery). | Sales-led contracts; entry-level team deployments typically start around **$3,000–$5,000/month** depending on View/Act/Analyze/Build seat mix and compute. | **14-day free trial** connected to your cloud data warehouse; no permanent free tier. | **~$200M ARR** ($3B valuation) |
| **[Preset](https://preset.io/)** | Managed Apache Superset in the cloud with 40+ visualization types, SQL Lab, and semantic layer. | **Professional: $20/user/month** (annual) or $25/mo monthly; **Embedded add-on starts at $500/month** for 50 viewers ($10/viewer). | **Forever-free Starter tier**: up to **5 users**, unlimited dashboards and charts, 40+ viz types, and SQL Lab—but no RBAC, alerts, reports, embedding, or API. | **~$3M–$5M est. ARR** (~$144M est. valuation) |

## Open-Source GitHub Projects

- **[Apache Superset](https://github.com/apache/superset)**  
  **The most enterprise-ready open-source BI platform for embedded analytics.** **Apache 2.0 licensed**, **no seat fees and no paid feature tiers** in the open-source project . **34+ chart types** (examples alone) and **81 listed databases** . **SQL Lab** for ad-hoc queries and a no-code viz builder for business users . **Native governance in the free edition**: row-level security via SQL predicates, RBAC with Admin/Alpha/Gamma/Public roles, and **SSO/SAML via Flask-AppBuilder** . **Embedding with no per-viewer fees**—a key differentiator vs. Metabase, which gates embedding behind Pro . **Trade-off**: production requires real ops work (Celery, Redis, metadata database) and installs can break without pinned dependencies . **Best for SQL-literate data teams** wanting broad charting, native governance, and embedding without per-seat fees.

- **[Metabase](https://github.com/metabase/metabase)**  
  **The easiest open-source BI tool for non-technical users with a genuine unlimited-user free tier.** **AGPL licensed**, **self-hosted Open Source edition is free with unlimited users** . **Visual query builder** handles joins without SQL—business users can build dashboards without engineering help . **20+ database connectors** including PostgreSQL, MySQL, BigQuery, Snowflake, and Redshift. **Trade-off**: **SSO/SAML, RBAC, and row-level security are not available in Open Source**—they require Pro ($575/month, 10 users included, $12/user/month after) or Enterprise (from $20K/year) . **Best for startups and business teams** wanting self-service analytics without per-user licensing for internal use.

- **[Grafana](https://github.com/grafana/grafana)**  
  **The standard for time-series and observability dashboards.** **Grafana OSS is free with unlimited users**—you pay for servers and staff time . **Grafana Cloud Free tier**: 10k metrics, 50GB logs, 50GB traces, 50GB profiles, 50k frontend sessions, 500VUh k6 testing, **2 weeks data retention, and 3 users** . **Pro** adds $8/month per additional user; **Advanced** adds custom users . **Trade-off**: **not designed for self-service business intelligence**—no visual query builder for non-technical users, and it lacks the SQL-native dashboard builder of Superset or Metabase . **Best for engineering teams** wanting embedded observability dashboards alongside existing metrics infrastructure.

- **[Redash](https://github.com/getredash/redash)**  
  **SQL-first lightweight dashboarding with a mature codebase.** **BSD-2-Clause licensed**, **29k GitHub stars** . **Query editor** with autocomplete, results caching, and dashboards. **Trade-off**: **OpenSSF Scorecard 6.1/10 with SAST score 0/10**—no static analysis in CI; token permissions score 0/10 with excessive workflow permissions . **Maintenance score 10/10** (14 commits in last 90 days) but **security posture lags Superset and Metabase** . **Best for SQL-heavy teams** wanting simple query-to-dashboard workflows—but validate security practices before embedding in customer-facing products.

### Additional Strong Open-Source Options

- **Lightdash** (MIT core) — **BI platform built for dbt.** Turns dbt models into dashboards without SQL—uses dbt YAML as the semantic layer. **SSO/SAML and RBAC available in OSS** . **Best for dbt-native teams** wanting governed embedded analytics as code .
- **Grafana OSS** — **Free with unlimited users**, best for time-series and observability. **Best when embedded analytics are metrics-focused** rather than business BI .

**Frameworks for building custom systems**: Choose **Apache Superset** for native governance and embedding without per-viewer fees , **Metabase** for non-technical self-service with unlimited internal users , and **Grafana** for observability dashboards. For managed Superset, **Preset** eliminates operational overhead at $20/user/month with embedding as a paid add-on .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded visualization platforms query production databases and render results to end users; enforce **row-level security** and permission inheritance so embedded dashboards do not leak data across tenants or roles. **Apache Superset and Metabase Pro/Enterprise support RLS; Metabase Open Source does not** .
- **Embedding costs are the hidden line item in this category.** **Preset charges $500/month for 50 embedded viewers**—on top of the $20/user/month Professional plan . **Metabase gates embedding behind Pro at $575/month**—the free Open Source edition does not include it . **Apache Superset includes embedding with no per-viewer fees in the Apache 2.0 license**—the trade-off is operational effort (Celery, Redis, upgrades) . **Redash's security posture is weaker than Superset or Metabase**—SAST score 0/10 and excessive workflow token permissions . **MongoDB Atlas Charts is included free on Flex/Dedicated clusters** but M0 free tier limits refreshes to every 4 hours . **Validate whether you need managed embedding (Preset, Power BI Embedded), self-hosted with governance (Superset), or internal-only dashboards (Metabase Open Source)** before committing.

---

**Made for SaaS builders, platform engineers, and data teams embedding analytics into their products.**  
Let's make embedded database visualization more open, governed, and cost-predictable.
