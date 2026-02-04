CMMC-Compliant ITSM Ticketing & AI Compliance Engine
Architecture: Dataverse | Power Platform | Azure AI Foundry | Copilot Studio

🚀 Project Overview
This project delivers a high-security IT Service Management (ITSM) system designed to meet CMMC 2.0 Level 2 (Advanced) and NIST 800-171 standards. Built on a Dataverse backend, the solution provides a tamper-proof environment for managing technical support lifecycles while ensuring the strict handling of Controlled Unclassified Information (CUI).

🛡️ Compliance Alignment (NIST 800-171 / CMMC 2.0)
The system is architected to satisfy core federal cybersecurity controls:

AC.L2-3.1.1 (Access Control): Implemented Row-Level Security (RLS) and Role-Based Access Control (RBAC) via Dataverse Security Roles, ensuring "Least Privilege" access.

AU.L2-3.3.1 (Audit & Accountability): A custom-engineered automated auditing engine captures every ticket modification, linking an immutable "Actor" and "Timestamp" to every state change.

Data Handling: Integrated automated tagging for CUI/FCI to trigger specific administrative and technical safeguards.

🏗️ Technical Architecture
1. Data Layer (Dataverse)
Primary Tables: Custom IT Support Tickets and Audit Log tables leveraging complex Lookups and OData naming conventions.

Integrity: Hardened schema utilizing system-managed timestamps and unique GUID tracking for all entities.

2. Application Layer (Model-Driven Apps)
ITSM Ticketing Hub: A data-first interface for technicians and end-users to manage the support lifecycle.

Audit Log Viewer: A restricted administrative portal providing a read-only, forensic view of system modifications for compliance officers.

3. Automation Layer (Power Automate)
Engine: A high-performance cloud flow triggered by Dataverse modifications.

Identity Resolution: Implemented OData lookups to resolve User GUIDs into human-readable identity metadata for audit logging.

Security: Bypassed AI-generated naming conflicts through manual Connection Reference provisioning (meeting ARM regex standards).

4. Intelligence Layer (Copilot Studio)
CUI Compliance Assistant: An agentic AI workflow trained on ticket data to assist in the identification and classification of sensitive data.

Integration: Designed for cross-platform deployment within Microsoft Teams to provide real-time compliance guidance to the workforce.

🛠️ Deployment & Portability
The entire system is packaged as a Dataverse Solution, enabling seamless ALM (Application Lifecycle Management) and environment-to-environment migration while maintaining security references.

🕒 Future Development Note
The system is designed for modular expansion, including upcoming integrations with Azure M365 Defender for automated vulnerability-to-ticket conversion and Power BI for real-time compliance scoring dashboards.
