# Digital World Data Safe House

An integrated Governance, Risk, and Compliance (GRC) capstone project modeling a Quality Management System (ISO 9001 aligned) and Information Security Management System (ISO 27001 aligned) for **Digital World Data Safe House**—an SME and community encrypted-backup and document-vault service.

## Executive Summary
Digital World Data Safe House delivers encrypted backups, controlled document archiving, and auditable recovery workflows for small and medium organizations. The program enforces clear scope boundaries, segregation of duties, risk-based controls, disciplined change management, and verifiable corrective actions.

## 1. Scope & Context
Client onboarding, scheduled backup verification, access-request reviews, nonconformity/incident logging, and quarterly management reviews operate inside the controlled boundary. Hardware manufacturing, sovereign cloud ownership, and legal representation remain outside scope.

| Area | In Scope | Out of Scope | Primary Stakeholder |
| :--- | :--- | :--- | :--- |
| **Data Vault Operations** | Client onboarding, backup verification, controlled retrieval | Hardware manufacturing | Clients / SMEs |
| **Access Governance** | RBAC reviews, MFA checks, offboarding revocation | Sovereign cloud ownership | Security Lead |
| **Quality & Compliance** | SOP versioning, internal audits, management reviews | Legal representation | Top Management |

## 2. Policies & Governance Roles
Top Management approves policy, allocates budget, and leads management reviews. The QMS & Risk Lead maintains SOPs and tracks corrective actions, the Security Reviewer verifies IAM and encryption posture, and Operations executes daily backups and tickets.

| Role | Core Responsibility | Review Cadence | Accountability |
| :--- | :--- | :--- | :--- |
| **Top Management** | Approve policy, allocate budget, conduct management reviews | Quarterly | Accountable |
| **QMS & Risk Lead** | Maintain SOPs, track nonconformities, coordinate audits | Monthly | Responsible |
| **Security Reviewer** | Verify IAM access, encryption posture, restore drills | Weekly / Monthly | Consulted |
| **Operations Team** | Execute backups, log tickets, follow change SOP | Daily | Responsible |

## 3. Risk & Nonconformity Register
Each entry pairs an operational threat or finding with a concrete control, severity rating, and owner. Silent backup corruption and stale credentials carry the highest impact and require restore drills plus strict offboarding; outdated SOPs are resolved via single-source archiving; unvetted changes require pre-release impact checks.

| ID | Type | Control Area | Root Cause / Finding | Likelihood | Impact | Corrective Action | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DW-01** | Risk | Backup Integrity | Silent corruption or missed checksums go unnoticed | Medium | High | Automated restore drills & hash logs | Open |
| **DW-02** | Risk | Access Control | Stale credentials remain active after staff exit | Medium | High | Mandatory offboarding checklist & IAM audit | Open |
| **DW-03** | Nonconformity | Documentation | Operators reference outdated or unapproved procedures | Low | Medium | Single source of truth & revision archive | In Progress |
| **DW-04** | Risk | Change Execution | Unvetted config edits trigger downtime or SLA breach | Medium | Medium | Pre-change impact check & rollback plan | Planned |

## 4. Change Control & Assurance
Every change progresses through four gates—request with rollback plan, security and process approval, post-release health and backup verification, and audit closure—preserving traceable evidence for independent review.

| Stage | Purpose | Required Gate / Evidence | Target Owner |
| :--- | :--- | :--- | :--- |
| **Request** | Define scope and blast radius | Change ticket + rollback plan | Requester |
| **Approval** | Prevent unauthorized risk shifts | Security & process sign-off | Change Lead |
| **Verification** | Confirm healthy recovery post-change | Health check + backup log | Operations |
| **Audit Closure** | Prove sustained effectiveness | Corrective action closure record | Internal Auditor |

## 5. Office Governance & Control Chart

```mermaid
flowchart TB
    subgraph GOV["Governance & Leadership"]
        TM["Top Management<br/>Policy & Budget"]
        MR["Quarterly Management Review<br/>KPIs & Resource Decisions"]
    end

    subgraph OPS["Core Operations & Security"]
        SC["Scope & SLA Boundaries<br/>Onboarding & Vaulting"]
        IAM["Identity & Access Control<br/>RBAC, MFA, Offboarding"]
        BKP["Backup & Recovery Vault<br/>Encryption, Checksums, Drills"]
        CHG["Change Control Gate<br/>Approval, Rollback, Verification"]
    end

    subgraph ASSUR["Risk, Nonconformity & Audit"]
        RR["Risk & NC Register<br/>Root-Cause Tracking"]
        AUD["Internal Audit & Closure<br/>Effectiveness Evidence"]
    end

    TM --> MR
    MR --> SC
    SC --> IAM
    SC --> BKP
    IAM --> CHG
    BKP --> CHG
    CHG --> RR
    RR --> AUD
    AUD --> MR

## 5. Office Governance & Control Chart

```mermaid
flowchart LR
    TM[Top Management] --> MR[Management Review]
    MR --> SC[Scope & SLA]
    SC --> IAM[IAM & MFA]
    SC --> BKP[Backups & Drills]
    IAM --> CHG[Change Control]
    BKP --> CHG
    CHG --> AUD[Audit & Closure]
    AUD --> MR
    
flowchart LR
    Q9["ISO 9001<br/>Quality, SOPs & Audits"] --> P["Digital World<br/>Data Safe House"]
    S27["ISO 27001<br/>Security, IAM & Drills"] --> P
    P --> V["Project Value<br/>Fewer Outages, Traceable Proof,<br/>SLA Trust & Fast Audits"]






Dimension,Value Delivered
Operational Reliability,"Fewer silent backup failures and faster, verified recovery"
Access Discipline,Reduced unauthorized or stale-account exposure
Audit Readiness,"Clear ownership, versioned records, and closed corrective actions"
