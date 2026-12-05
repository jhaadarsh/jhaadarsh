<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Adarsh Jha · Customer and Partner Success at Shuffle · Security automation, SOAR, data"/>
</p>

<div align="center">

<a href="https://shuffler.io"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1200&color=F85A3E&center=true&vCenter=true&width=640&lines=From+alert+to+action%2C+automated;Use+case+first%2C+tools+second;Trigger+%E2%86%92+enrich+%E2%86%92+decide+%E2%86%92+act;Data+analyst+turned+automation+person" alt="From alert to action, automated"/></a>

<a href="https://linkedin.com/in/ajha04"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://shuffler.io"><img src="https://img.shields.io/badge/Shuffle-shuffler.io-F85A3E?style=for-the-badge" alt="Shuffle"/></a>
<a href="https://github.com/Shuffle"><img src="https://img.shields.io/badge/Shuffle-on%20GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Shuffle"/></a>

</div>

## About

[Shuffle](https://shuffler.io) is an open-source security automation (SOAR) platform. It takes security teams from "too many alerts" to workflows that triage, enrich and respond on their own, across 2,500+ app integrations. I work in Customer & Partner Success: helping customers and partners get from a use case to a working workflow, and keeping it running.

Before Shuffle I worked in supply chain and procurement analytics, building SQL and BI reporting on ERP data. That's why I care about the part people skip: whether the numbers are right.

## How I approach automation

| Principle | In practice |
| --- | --- |
| **Use case first** | Start from the problem the SOC has, then pick the trigger, apps and actions |
| **Small, testable steps** | Trigger, enrich, decide, act. Test each node before adding the next |
| **Fail safe** | A workflow that does nothing is better than one that writes to the wrong record |
| **Measure it** | App runs, alerts closed, time saved |

## A workflow, end to end

```mermaid
flowchart LR
    A([SIEM alert]):::trig -->|webhook| B[Parse and normalize]:::step
    B --> C[Enrich IOCs<br/>threat intel lookups]:::step
    C --> D{Malicious?}:::step
    D -->|yes| E[Block IP or isolate host]:::bad
    E --> F[Open case and notify the SOC]:::bad
    D -->|no| G[Close as benign and log]:::ok
    classDef trig fill:#F85A3E,stroke:#F85A3E,color:#ffffff
    classDef step fill:#1C2230,stroke:#F85A3E,color:#F0F3F8
    classDef bad fill:#3A1D17,stroke:#F85A3E,color:#ffffff
    classDef ok fill:#1C2230,stroke:#6E7681,color:#C9D1D9
```

## What I do at Shuffle

| Area | Day to day |
| --- | --- |
| **Customers & partners** | Help teams get their security workflows running, and keep them running |
| **Automations** | Build and test workflows with Shuffle's apps, webhooks and APIs |
| **Operations** | Onboarding, CRM and partner processes, with clean data behind them |

## Toolbox

**Automation & security**

<img src="https://img.shields.io/badge/Shuffle-SOAR-F85A3E?style=for-the-badge" alt="Shuffle"/> <img src="https://img.shields.io/badge/Webhooks-%26%20REST%20APIs-6E7681?style=for-the-badge" alt="Webhooks"/> <img src="https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white" alt="JSON"/> <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Notion"/> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>

**Data & analytics**

<img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/> <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/> <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R"/> <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"/> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI"/> <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau"/> <img src="https://img.shields.io/badge/Alteryx-0078C0?style=for-the-badge" alt="Alteryx"/>

**Cloud & data engineering**

<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake"/> <img src="https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=for-the-badge" alt="Azure Data Factory"/> <img src="https://img.shields.io/badge/Azure%20Synapse-0078D4?style=for-the-badge" alt="Azure Synapse"/> <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge" alt="Azure DevOps"/>

**Business systems**

<img src="https://img.shields.io/badge/SAP-0FAAFF?style=for-the-badge&logo=sap&logoColor=white" alt="SAP"/> <img src="https://img.shields.io/badge/Oracle%20ERP-F80000?style=for-the-badge" alt="Oracle ERP"/>

## Right now

- **Building:** a workflow that files meeting notes onto the right CRM card, and only when exactly one card matches
- **Learning:** Shuffle Security, Liquid templating, OCSF
- **Logging:** every working day in a private repo. Each green square below is real work.

## Background

- MS in Business Analytics, Syracuse University (2025)
- BBA, Bharati Vidyapeeth University (2022)
- Lean Six Sigma Green Belt · CSCMP Supply Chain Foundations
