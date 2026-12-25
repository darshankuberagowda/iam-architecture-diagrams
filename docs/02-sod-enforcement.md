# 02 — Segregation of Duties (SoD) Enforcement Architecture

## Context & Objective
In regulated industries (SOX financial controls, GxP clinical/quality compliance), no single individual should hold conflicting entitlements that allow them to **initiate, execute, and approve** a sensitive business transaction without independent oversight. This architecture demonstrates **Preventive SoD** (real-time blocking at access request time) combined with **Detective SoD** (continuous monitoring and periodic certification) for **Helios Therapeutics**.

---

## Preventive & Detective SoD Enforcement Flow

```mermaid
flowchart TD
    REQ["User / Manager Submits Access Request (ITSM / IGA Portal)"]
    SIM["Pre-Provisioning SoD Simulation Engine"]
    CURRENT["Fetch Existing Entitlements + Requested Roles"]
    RULES["Evaluate Against SoD Toxic-Combination Ruleset"]
    DECISION{"Conflict Detected?"}

    LOW["No Conflict: Standard Manager + App Owner Approval"]
    PROV["Automated Provisioning (SCIM / ERP Connector)"]

    SEV{"Conflict Severity?"}
    HARD["Critical / Hard-Block SoD: Auto-Reject Request"]
    NOTIFY_REJ["Notify Requester & Log Blocked Attempt in SIEM"]

    SOFT["High / Soft-Block SoD: Exception Workflow"]
    JUST["Requester Submits Business Justification & Duration (<= 90d)"]
    COMP["Attach Mandatory Compensating Control (e.g., Dual-Review Log)"]
    RISK["Risk Owner + Compliance Officer Approval"]
    APPROVED{"Exception Approved?"}
    TEMP["Time-Bound Provisioning with Expiry Timer"]
    DETECT["Detective Monitoring: Daily Transaction Audit & Quarterly Review"]

    REQ --> SIM
    SIM --> CURRENT
    CURRENT --> RULES
    RULES --> DECISION

    DECISION -- "No" --> LOW
    LOW --> PROV

    DECISION -- "Yes" --> SEV
    SEV -- "Critical (Hard Block)" --> HARD
    HARD --> NOTIFY_REJ

    SEV -- "High (Soft Block)" --> SOFT
    SOFT --> JUST
    JUST --> COMP
    COMP --> RISK
    RISK --> APPROVED
    APPROVED -- "No" --> NOTIFY_REJ
    APPROVED -- "Yes" --> TEMP
    TEMP --> DETECT
```

---

## Fictional SoD Toxic-Combination Matrix

| Rule ID | Business Domain | Conflicting Function A | Conflicting Function B | Severity | Enforcement Mode | Compensating Control (If Exception Granted) |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **SOD-FIN-01** | Procure-to-Pay (SOX) | `ERP_Vendor_Create` (Create/Edit Vendor Master) | `ERP_Payment_Approve` (Release Wire/ACH Payment) | **Critical** | Hard Block | None permitted (strict prohibition) |
| **SOD-IT-02** | Change Management | `DevOps_Code_Commit` (Write/Merge App Code) | `Prod_Deploy_Admin` (Deploy to Production) | **High** | Soft Block (JIT Only) | Peer PR approval + immutable CI/CD pipeline audit |
| **SOD-IAM-03** | Access Governance | `IGA_Access_Request` (Submit Request) | `IGA_Access_Approve` (Self-Approve Request) | **Critical** | Hard Block | System-enforced self-approval block |
| **SOD-REG-04** | Clinical / Quality (GxP) | `Vault_Doc_Author` (Draft Regulatory Submission) | `Vault_QA_Final_Approve` (QA Release Sign-Off) | **Critical** | Hard Block | Independent QA reviewer required per 21 CFR Part 11 |
| **SOD-SEC-05** | Security Operations | `Cloud_IAM_Admin` (Modify IAM Policies) | `SIEM_Log_Admin` (Alter/Purge Audit Logs) | **Critical** | Hard Block | Separate Security Audit account with WORM storage |

---

## Continuous Detective SoD Architecture

Even with preventive controls, conflicts can emerge through **role redefinition**, **direct native app changes**, or **M&A system onboarding**. Detective controls close this gap:

```mermaid
sequenceDiagram
    participant Target as Target Apps (ERP / Vault / AWS)
    participant IGA as IGA Reconciliation Engine
    participant SoD as SoD Analytics Engine
    participant Risk as Risk & Compliance Owner
    participant SIEM as SIEM / GRC Dashboard

    Target->>IGA: Nightly Entitlement & Account Snapshot
    IGA->>SoD: Correlated User-to-Entitlement Graph
    SoD->>SoD: Cross-App Toxic Combination Evaluation
    alt New Violation Found
        SoD->>Risk: Create Remediation Ticket (15-Day SLA)
        SoD->>SIEM: Emit SoD Violation Alert
        Risk->>IGA: Revoke Conflicting Role OR Attach Mitigating Control
    else Expired Mitigation Found
        SoD->>IGA: Auto-Revoke Temporary Exception Entitlement
        SoD->>SIEM: Log Automated Expiry Revocation
    end
```

---

## Key Governance Metrics (KPIs)
- **Preventive Block Rate:** Percentage of toxic access requests stopped before provisioning (target: `100%` for Critical rules).
- **Mean Time to Remediate (MTTR) Detective Violations:** Target `<= 15 business days`.
- **Exception Hygiene:** `0` indefinite SoD waivers; all compensating controls require quarterly attestation and auto-expire at `<= 90 days`.

---

[← Previous: 01 — Identity Lifecycle (JML)](01-identity-lifecycle-jml.md) | [Portfolio Overview](../README.md) | [Next: 03 — Zero Trust Mapping →](03-zero-trust-mapping.md)
