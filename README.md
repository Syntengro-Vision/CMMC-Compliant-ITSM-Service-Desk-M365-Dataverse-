# CMMC-Compliant ITSM Service Desk &amp; AI Compliance Engine

![Dataverse](https://img.shields.io/badge/Dataverse-088142?style=flat-square) ![Model-driven Apps](https://img.shields.io/badge/Model--driven%20Apps-742774?style=flat-square&logo=powerapps&logoColor=white) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![Copilot Studio](https://img.shields.io/badge/Copilot%20Studio-107C10?style=flat-square) ![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

A high-security **IT service management** system designed for **CMMC 2.0 Level 2** and **NIST SP 800-171**. It runs on Dataverse and gives you a tamper-resistant record of the support lifecycle with strict handling of Controlled Unclassified Information (CUI).

## Architecture

```mermaid
flowchart TB
    U[Technicians &amp; end users] --> APP[ITSM Ticketing Hub<br/>model-driven app]
    APP --> T[(IT Support Tickets<br/>Dataverse)]
    T -->|row modified| F[Audit engine<br/>Power Automate]
    F --> L[(Audit Log<br/>Dataverse)]
    L --> V[Audit Log Viewer<br/>read-only, compliance officers]
    T --> AI[CUI Compliance Assistant<br/>Copilot Studio]
```

| Layer | Implementation |
|---|---|
| **Data** | Custom *IT Support Tickets* and *Audit Log* tables with lookups, system-managed timestamps and GUID tracking |
| **Application** | *ITSM Ticketing Hub* for the support lifecycle, plus a restricted, read-only *Audit Log Viewer* |
| **Automation** | A cloud flow triggered by Dataverse changes that resolves user GUIDs into readable identities for the audit trail |
| **Intelligence** | A *CUI Compliance Assistant* in Copilot Studio that helps identify and classify sensitive data, deployable in Teams |

## Compliance alignment

| Control | How it's addressed |
|---|---|
| **AC.L2-3.1.1**: Access control | Row-level security and least-privilege Dataverse security roles |
| **AU.L2-3.3.1**: Audit &amp; accountability | Every ticket change is logged with an immutable actor and timestamp |
| **CUI handling** | Automatic CUI/FCI tagging triggers administrative and technical safeguards |

## Deployment

The whole system is packaged as a **Dataverse solution**, so it moves cleanly between environments. Connection references are provisioned explicitly to meet Azure naming standards.

## Roadmap

- Microsoft Defender integration for automatic vulnerability-to-ticket conversion
- Power BI dashboards for real-time compliance scoring

---

<sub>Built by <b>Alejandro (Alex) Cortez</b> · Founder &amp; Chief Solutions Architect, <a href="https://syntengrovision.com">Syntengro Vision</a> · San Diego, CA</sub>
