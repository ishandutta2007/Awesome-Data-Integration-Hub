# Awesome-Data-Integration-Hub

## Top Data Integration Hub Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Integration Platforms as a Service (iPaaS), Workflow & API Automation, ELT/CDC Data Connectors, Event-Driven Webhooks & Enterprise Integration Hubs*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Integration Hubs**. These tools bridge operational SaaS applications, relational/NoSQL databases, analytical data warehouses, and internal microservices—automating bi-directional API workflows, event-driven webhooks, bulk ELT ingestion, and enterprise system orchestration from a unified integration hub.



**Examples** include MongoDB Integration Hub, Workato, Zapier, Fivetran, Airbyte Cloud, Tray.ai (Tray.io), MuleSoft Anypoint, Boomi, Make, and Pipedream (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted iPaaS & workflow automation (`n8n`, `Activepieces`, `Windmill`, `Node-RED`, `Huginn`, `Automatisch`), open-source ELT & database connector hubs (`Airbyte`, `Meltano`, `dlt`, `Apache SeaTunnel`), enterprise message & event integration routers (`Apache Camel`, `Apache NiFi`, `Redpanda Connect`, `Apache Kafka Connect`), and real-time CDC & Reverse ETL bridges (`Debezium`, `Multiwoven`, `RudderStack`) — ideal for integration architects, data engineers, and automation builders creating sovereign integration hubs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise integration and API-led connectivity suite linking legacy ERPs, databases, mainframes, and SaaS clouds with centralized governance and reuse. | Starts at $2,000/month (billed annually, $24,000/yr) | 30-day free trial (access to integration, API management, and design center with restricted vCores and request limits) | ~$135B market cap (Salesforce parent; ~$45.3B TTM revenue) |
| **[MongoDB Atlas Integration Hub & Partner Ecosystem](https://mongodb.com)** | Centralized cloud integration hub connecting MongoDB Atlas clusters with Apache Kafka, Confluent, Fivetran, Airbyte, AWS EventBridge, and BI/AI connectors. | Flex tier starts at ~$0.011/hr ($8–$30/month max); Dedicated M10 starts at ~$0.08/hr (~$57–$60/month) | Free forever M0 tier: 512 MB storage, shared RAM/vCPU, no automated backups | ~$19B–$21B market cap (~$2.78B TTM revenue) |
| **[Workato](https://workato.com)** | Enterprise automation and iPaaS leader uniting low-code recipe builders, 1,200+ pre-built ERP/CRM/database connectors, API management, and AI agent orchestration. | Workato Pro starts at $75/month (scales up to $1,275/month by credit tier) | Free forever plan: one-time grant of 50,000 credits for evaluation and testing | $5.7B valuation (~$150M–$190M est. ARR) |
| **[Fivetran](https://fivetran.com)** | Managed ELT data movement hub offering 500+ automated, zero-maintenance connectors syncing SaaS apps, ERPs, and databases into cloud warehouses and lakehouses. | $5/month minimum base charge per standard connection (1–1M MAR), ~$500 per 1M MAR | Free forever plan: up to 500,000 Monthly Active Rows (MAR), 3,500 activation MAR, 5,000 model runs/month, 15-min syncs | $5.6B valuation (~$300M+ ARR) |
| **[Zapier](https://zapier.com)** | No-code automation hub connecting 7,000+ web applications with multi-step workflows, webhooks, tables, interfaces, and AI-powered routing for business and operations teams. | Professional starts at $19.99/month billed annually ($29.99/month monthly) for 750 tasks | Free forever plan: 100 tasks/month, 2-step Zaps only, 15-min polling interval, 1 user, core apps only | $5B valuation (~$310M est. ARR) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS uniting low-code application and data integration, B2B/EDI trading partner management, master data hub, and Rivery ELT pipelines. | Pay-As-You-Go starts at $99/month + ~$0.05 per Boomi Message | 30-day free trial of the full platform (core integration, mapping, and basic API management) | ~$3B–$4B valuation ($500M+ ARR) |
| **[Airbyte Cloud](https://airbyte.com)** | Hosted edition of the open-source ELT hub featuring 400+ pre-built connectors, AI-assisted Connector Builder, Change Data Capture (CDC), and flat-rate capacity pricing. | Standard tier starts at $10–$20/month (credit-based) | 14-day free trial with 400 credits (~100 GB of standard data syncs) | $1.5B valuation (~$10M–$20M est. revenue) |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Composable enterprise iPaaS and AI integration hub enabling technical and business teams to orchestrate complex multi-API workflows, data transformations, and embedded integrations. | Pro plans start around $500–$595/month | Free-to-start tier: one-time $100 starter credit (~30,000 tasks or 100 HCUs) with no time limit | $600M valuation (~$70M–$71M est. revenue) |
| **[Make (formerly Integromat)](https://make.com)** | Visual no-code/low-code integration platform featuring an interactive node-based scenario builder, complex JSON/API transformations, iterators, and 1,800+ app modules. | Core plan starts at $9–$12/month billed annually ($10.59–$16/month monthly) for 10,000 credits | Free forever plan: 1,000 credits/month, max 2 active scenarios, 15-min interval, 5 MB file limit, 5-min timeout | >$100M acquisition by Celonis (~$50M–$100M est. ARR) |
| **[Pipedream](https://pipedream.com)** | Developer-first serverless integration platform combining 2,000+ pre-built app triggers/actions with custom Node.js, Python, Go, and Bash code steps. | Startup plan starts at $99/month billed annually ($150/month monthly) for 10,000 credits | Free forever dev plan: daily credit cap, max 750 seconds/day test runtime, restricted active workflows | Acquired by Workday (~$3M–$3.5M est. ARR pre-acquisition) |



## Open-Source GitHub Projects



- **[n8n](https://github.com)**  

  Leading extendable workflow automation and self-hosted iPaaS platform featuring 400+ integrations, native AI agent nodes, JavaScript/Python code blocks, and webhook triggers.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  The largest open-source ELT data integration hub featuring 350+ community and certified connectors, CDC replication, and a low-code Connector Development Kit (CDK).



- **[Activepieces](https://github.com)**  

  Modern, MIT-licensed open-source Zapier and Workato alternative offering a clean visual builder, TypeScript piece framework, human-in-the-loop approvals, and AI automation flows.



- **[Node-RED](https://github.com)**  

  Battle-tested open-source flow-based programming tool built on Node.js with thousands of community nodes for wiring together APIs, MQTT/IoT brokers, databases, and cloud services.



- **[Windmill](https://github.com)**  

  High-performance open-source developer platform and workflow engine turning Python, TypeScript, Go, Bash, and SQL scripts into scheduled jobs, webhook endpoints, and internal UIs.



- **[Apache Camel](https://github.com)**  

  Industry-standard open-source Enterprise Integration Patterns (EIP) framework providing 300+ components to route, mediate, and transform messages across virtually any transport or protocol.



- **[Apache NiFi](https://github.com)**  

  Enterprise-grade visual dataflow and integration hub automating high-throughput routing, transformation, protocol mediation, and backpressure across edge and cloud systems.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, enriching, and routing high-volume events across Kafka, S3, HTTP APIs, and databases.



- **[dlt (data load tool)](https://github.com)**  

  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts and workflows with automatic schema evolution and warehouse normalization.



- **[Meltano](https://github.com)**  

  GitOps-native open-source ELT hub orchestrating hundreds of Singer taps/targets, dbt transformations, and data quality validations in version-controlled YAML.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed open-source data integration engine supporting batch and streaming synchronization across 100+ databases, message queues, and lakehouses.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) hub streaming real-time row-level changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and downstream sinks.



- **[Automatisch](https://github.com)**  

  Open-source Zapier alternative designed for business workflow automation connecting CRMs, messaging tools, spreadsheets, and webhooks on self-hosted infrastructure.



- **[Huginn](https://github.com)**  

  Classic self-hosted automation agent system creating autonomous background agents that monitor websites, APIs, and event streams to trigger custom data workflows.



- **[Apache Kafka Connect](https://github.com)**  

  Scalable, fault-tolerant streaming integration hub inside Apache Kafka connecting external databases, object stores, and SaaS queues via pluggable source/sink connectors.



- **[Kestra](https://github.com)**  

  Event-driven, declarative YAML workflow orchestrator boasting hundreds of built-in plugins for integrating cloud storage, databases, APIs, dbt, and Python scripts.



- **[Multiwoven](https://github.com)** & **[RudderStack (`rudder-server`)](https://github.com)**  

  Open-source Reverse ETL and Customer Data Platform engines syncing unified profiles and warehouse tables back into operational CRMs, marketing tools, and webhooks.



- **[Apache Hop](https://github.com)**  

  Metadata-driven, visual open-source data orchestration and ETL platform featuring hundreds of drag-and-drop input, transform, and output plugins.



### Additional Strong Open-Source Options



- **[Temporal](https://github.com)** for durable, fault-tolerant microservice and API workflow execution when integrations require long-running retries and sagas.

- **[Webhook.site / Svix](https://github.com)** for enterprise-grade webhook sending, signature verification, retry queues, and delivery inspection.

- **[Steampipe](https://github.com)** for zero-ETL SQL querying across 140+ cloud and SaaS APIs without building custom ingestion pipelines.

- **[OpenBao / HashiCorp Vault](https://github.com)** for centralized OAuth token refresh, API key storage, and dynamic credential injection across integration hubs.

- Many community **n8n & Activepieces Workflow Templates** automating CRM-to-warehouse syncs, Slack approval bots, and AI document routing.



**Frameworks for building custom systems**: Combine **n8n / Activepieces / Windmill** (API & event workflow automation), **Airbyte / dlt + Debezium** (bulk ELT & real-time CDC ingestion), **Redpanda Connect / Apache Camel** (high-throughput message routing), **Multiwoven** (Reverse ETL), and **OpenBao** (centralized credential vault) for a sovereign Data Integration Hub stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer
