<p align="center">
  <img src="assets/banner.svg" alt="Awesome Embedded Database Visualization — Curated List of Embedded Analytics, In-App Dashboards, and Self-Hosted BI Platforms" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Database-Visualization/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Embedded-Database-Visualization?style=flat-square&color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Database-Visualization/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Embedded-Database-Visualization?style=flat-square&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Embedded Database Visualization

**The definitive curated list of SaaS platforms and open-source GitHub projects for Embedded Database Visualization, In-App Dashboards, Embedded Analytics, and Self-Hosted Business Intelligence (BI).**  
*Last updated: March 2026*

This repository tracks the top **SaaS embedded analytics platforms** and **open-source BI & data visualization projects** that help product teams embed interactive charts, customer-facing dashboards, and self-service analytics directly into their applications—without reinventing the visualization stack.

**Why Open-Source Embedded Analytics?**  
Self-hosted open-source projects give SaaS builders full **data sovereignty** and help avoid compounding **per-viewer or per-seat SaaS pricing** as customer bases scale. For example, **Apache Superset** offers 40+ visualization types with native row-level security in its free edition, **Metabase** provides a fast path to self-service dashboards with an unlimited-user OSS tier, and **Grafana** delivers best-in-class time-series visualization.

> 🤝 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents
- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Embedded Analytics Platforms](#️-saas--hosted-embedded-analytics-platforms)
- [🔓 Open-Source GitHub Projects (Sorted by Stars)](#-open-source-github-projects-sorted-by-stars)
- [🛠️ How to Contribute](#️-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📈 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global **embedded analytics and BI visualization market** is valued at roughly **$25B–$35B+ in 2026** (within the broader ~$40B+ Business Intelligence software market), growing at a **12%–15% CAGR** as SaaS products increasingly ship native, customer-facing analytics.
- **Market Structure:** The sector is **moderately fragmented** rather than winner-take-all—hyperscalers (Google Cloud Looker, Microsoft Power BI, Salesforce Tableau) dominate enterprise suites, while specialized cloud-native challengers (Sigma Computing, Preset, MongoDB Atlas Charts) and mature open-source projects (Grafana, Apache Superset, Metabase) capture developer-first, warehouse-native, and cost-sensitive embedded use cases.

---

## ☁️ SaaS / Hosted Embedded Analytics Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Looker (Google Cloud)](https://cloud.google.com/looker)** | Enterprise BI built on LookML semantic modeling for governed self-service and embedded analytics. | Standard Edition starts at **$5,000/month** (~$60,000/year) for 1 instance, 10 Standard users, and 2 Developer users; extra users ~$30/mo (Viewer), ~$60/mo (Standard), ~$125/mo (Developer). | **90-day free trial** for a $0 Looker core instance (Standard, Enterprise, or Embed); expires after 90 days. New GCP accounts also get $300 in welcome credits for 90 days. | **~$350B+ annual revenue** (Alphabet / Google) |
| **[Power BI Embedded](https://azure.microsoft.com/en-us/products/power-bi/embedded/)** | Capacity-based embedding via Microsoft Fabric F-SKUs and Azure A-SKUs; app-owns-data model without per-viewer fees. | **Fabric F2 starts at ~$263/month** PAYG (or Azure A1 at ~$1.00/hour); report builders require Power BI Pro at **$14/user/month**. | **60-day free trial** for Power BI Pro / Fabric, plus **free embed trial tokens** for local/staging dev testing (strictly capped in volume; not for production concurrency). | **~$281B annual revenue** (Microsoft, FY25) |
| **[Tableau Embedded](https://www.tableau.com/)** | Enterprise visualization with OEM embedding, governed data sources, and Tableau Pulse. | Standard Edition starts at **$15/user/month** (Viewer), **$42/user/month** (Explorer), and **$75/user/month** (Creator), billed annually. | **14-day free trial** for Tableau Cloud and Tableau Desktop with full Creator-tier access (no credit card required). | **~$38B annual revenue** (Salesforce, FY25) |
| **[MongoDB Atlas Charts](https://www.mongodb.com/products/charts)** | Native database visualization embedded directly in MongoDB Atlas for document data. | Included at **$0 extra** on dedicated and Flex clusters; beyond included usage, **$1/GB transferred per month** (no seat-based licensing). | **Forever-free M0 cluster tier**: unlimited users, dashboards, and charts; refreshes capped at every **4 hours**, 1 scheduled report/project/week, and refresh limits on embedded charts. | **~$2.5B annual revenue** (MongoDB, FY26) |
| **[Sigma Computing](https://www.sigmacomputing.com/)** | Cloud-native BI with a spreadsheet-like interface for live-querying cloud data warehouses (Snowflake, Databricks, BigQuery). | Sales-led contracts; entry-level team deployments typically start around **$3,000–$5,000/month** depending on View/Act/Analyze/Build seat mix and compute. | **14-day free trial** connected to your cloud data warehouse; no permanent free tier. | **~$200M ARR** ($3B valuation) |
| **[Preset](https://preset.io/)** | Managed Apache Superset in the cloud with 40+ visualization types, SQL Lab, and semantic layer. | **Professional: $20/user/month** (annual) or $25/mo monthly; **Embedded add-on starts at $500/month** for 50 viewers ($10/viewer). | **Forever-free Starter tier**: up to **5 users**, unlimited dashboards and charts, 40+ viz types, and SQL Lab—but no RBAC, alerts, reports, embedding, or API. | **~$3M–$5M est. ARR** (~$144M est. valuation) |

---

## 🔓 Open-Source GitHub Projects (Sorted by Stars)

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **The industry standard for time-series and observability dashboards.** **Grafana OSS is free with unlimited users**; Grafana Cloud also offers a free tier (10k metrics, 50GB logs/traces, 3 users). Best for engineering teams embedding real-time metrics and observability panels.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  **Enterprise-ready open-source BI platform for embedded analytics.** **Apache 2.0 licensed**, **no seat fees**, 40+ chart types, SQL Lab, and **native governance** (row-level security, RBAC, SSO/SAML) in the free edition—including embedding without per-viewer fees.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  **Easiest open-source BI tool for non-technical users.** **AGPL licensed**, **free self-hosted Open Source edition with unlimited users**, and a visual query builder for joins without SQL. *(Note: SSO/SAML, RBAC, RLS, and white-label embedding require Pro/Enterprise.)*

- **[Redash](https://github.com/getredash/redash)** [![GitHub stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  **SQL-first lightweight dashboarding with a mature codebase.** **BSD-2-Clause licensed** with a fast query editor, autocomplete, results caching, and shareable dashboards. *(Note: Validate security posture and workflow permissions before customer-facing embedding.)*

- **[DataEase](https://github.com/dataease/dataease)** [![GitHub stars](https://img.shields.io/github/stars/dataease/dataease?style=social&color=white)](https://github.com/dataease/dataease/stargazers)  
  **Open-source drag-and-drop data visualization and BI platform.** Supports multi-source connections (MySQL, PostgreSQL, ClickHouse, Excel, APIs) and easy dashboard sharing/embedding.

- **[Cube](https://github.com/cube-js/cube)** [![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  **Universal semantic layer and headless BI API for embedded analytics.** Powers custom-built React/Vue/Angular dashboards with pre-aggregations, caching, and multi-tenant row-level security.

- **[Evidence](https://github.com/evidence-dev/evidence)** [![GitHub stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  **Code-driven BI and data visualization using SQL + Markdown.** Generates fast, static or live-queried data apps and embedded reports that live in Git.

- **[Lightdash](https://github.com/lightdash/lightdash)** [![GitHub stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  **Open-source BI platform built for dbt.** Turns dbt models and YAML into governed dashboards with **SSO/SAML and RBAC available in OSS**—ideal for dbt-native teams.

---

## 🛠️ How to Contribute

1. Fork the repository.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: project name, official link, concise factual description, and pricing/license details.
4. Submit a Pull Request with a brief explanation.

---

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Database-Visualization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Database-Visualization&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Embedded Database Visualization**! 🙌  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team or on social media
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded visualization platforms query production databases and render results to end users; always enforce **row-level security (RLS)** and tenant isolation so embedded dashboards do not leak data across tenants or roles.
- **Embedding costs** vary widely: validate whether you need managed embedding (Preset, Power BI Embedded, Looker), self-hosted governance (Apache Superset, Cube), or internal-only dashboards (Metabase Open Source) before committing.

---

**Made for SaaS builders, platform engineers, and data teams embedding analytics into their products.** 🚀
