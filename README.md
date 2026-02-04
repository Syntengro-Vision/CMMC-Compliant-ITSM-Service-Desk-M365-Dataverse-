CMMC-Compliant ITSM Service Desk (M365/Dataverse)
Project Overview
This project involves the development of a professional IT Service Management (ITSM) ticketing system engineered for a cloud-only Microsoft 365 environment. The primary objective is to demonstrate a functional, production-ready application that adheres to CMMC 2.0 Level 2 and NIST 800-171 standards, specifically focusing on Access Control (AC.L2-3.1.1) and Audit Logging (AU.L2-3.3.1).

Technical Architecture
Backend: Dataverse (Relational Database) for granular row-level security and superior data integrity over traditional SharePoint lists.

UI/UX: Power Apps Model-Driven Architecture (ITSM Ticketing Hub & Audit Log Viewer).

Automation: Power Automate (DPA) leveraging Microsoft Dataverse triggers for real-time audit event capturing.

Intelligence: Copilot Studio (CUI/FCI Compliance Assistant) for real-time policy guidance.

Key Compliance Features
Audit Engine: Custom automated logging that captures "Who, What, and When" for every record modification, satisfying AU.L2-3.3.1.

Data Handling: Integrated Contains CUI/FCI toggles to trigger secondary handling workflows and sensitivity labels.

Least Privilege: Strict RBAC separation between standard users and Audit/Compliance officers.

Current Status & Roadmap
[x] Phase 1: Dataverse Schema Design & Table Deployment.

[x] Phase 2: Model-Driven App Composition and UI Hardening.

[x] Phase 3: Automated Audit Logging Engine (Logic Verification).

[ ] Phase 4: User Identity Resolution (Mapping GUIDs to Display Names).

[ ] Phase 5: AI Knowledge Base Training (Copilot Studio Integration).

[ ] Phase 6: Production Deployment & Security Role Validation.
