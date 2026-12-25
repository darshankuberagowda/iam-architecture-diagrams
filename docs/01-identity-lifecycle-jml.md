# 01 — Identity Lifecycle Architecture (Joiner / Mover / Leaver)

## Context & Objective
At **Helios Therapeutics** (fictional global enterprise), human identities are governed through an **HR-driven Joiner-Mover-Leaver (JML)** pipeline. Workday HRIS (for employees) and the Vendor Management System (for contractors) act as the sole authoritative sources, eliminating manual ad-hoc account creation and preventing orphaned accounts across regulated clinical, finance, and cloud environments.

---

## End-to-End JML Provisioning Flow

```mermaid
flowchart TD
    subgraph Sources["1. Authoritative Sources"]
        WD["Workday HRIS (Full-Time / Interns)"]
        VMS["Vendor Portal (Contractors / Partners)"]
    end

    subgraph IGA["2. IGA Lifecycle Engine"]
        SYNC["Authoritative Feed Sync (Hourly / Webhook)"]
        CORR["Identity Correlation & Unique ID Generation"]
        EVENT{"Lifecycle Event Classifier"}
        JOIN["Joiner Workflow: Birthright RBAC + Staging"]
        MOVE["Mover Workflow: Delta Provisioning + Re-Cert"]
        LEAVE["Leaver Workflow: Kill-Switch + Deprovisioning"]
    end

    subgraph CoreDir["3. Identity Provider & Directory"]
        ENTRA["Enterprise IdP (Entra ID / Okta)"]
        MFA["MFA Enrollment & Passwordless Passkey"]
    end

    subgraph Targets["4. Target Applications (SCIM / Connectors)"]
        M365["Collaboration Suite (M365 / Slack)"]
        ERP["Finance ERP (SAP / NetSuite)"]
        CLIN["Clinical & Quality Vault (GxP)"]
        CLOUD["Cloud Accounts (AWS / Azure IAM)"]
    end

    SIEM["SIEM Audit Log & Orphan Account Monitor"]

    WD --> SYNC
    VMS --> SYNC
    SYNC --> CORR
    CORR --> EVENT

    EVENT -- "New Hire (T-14d)" --> JOIN
    EVENT -- "Dept / Title / Manager Change" --> MOVE
    EVENT -- "Termination / Contract End" --> LEAVE

    JOIN --> ENTRA
    JOIN --> MFA
    MOVE --> ENTRA
    LEAVE --> ENTRA

    ENTRA -- "SCIM 2.0 / SAML" --> M365
    ENTRA -- "Role Mapping" --> ERP
    ENTRA -- "Approval-Gated" --> CLIN
    ENTRA -- "SSO + JIT PAM" --> CLOUD

    IGA -. "Lifecycle Events" .-> SIEM
    ENTRA -. "Auth & Token Revocation" .-> SIEM
```

---

## Identity State Transition Model

```mermaid
stateDiagram-v2
    [*] --> PreHire: HR Record Created (T-14 Days)
    PreHire --> Active: Start Date Reached & MFA Enrolled
    Active --> Active: Mover Event (Role / Dept Transfer)
    Active --> Suspended: Leave of Absence (LOA) or Security Hold
    Suspended --> Active: Return to Work Verified
    Active --> Offboarding: Voluntary / Involuntary Termination
    Suspended --> Offboarding: Contract / Employment Ended
    Offboarding --> Disabled: Immediate Session & Token Revocation
    Disabled --> Archived: 30-Day Retention & Mailbox Legal Hold Complete
    Archived --> [*]: Account Purged (Audit Trail Retained 7 Years)
```

---

## Lifecycle Phase Breakdown

### 1. Joiner (Pre-Hire to Day 1)
- **T-14 Days (Pre-Hire Staging):** HRIS webhook triggers identity creation in IGA in a `PreHire` (disabled) state; unique immutable `employeeId` and corporate email are reserved.
- **T-3 Days (Birthright Provisioning):** Base collaboration entitlements (email, chat, intranet) are pre-staged based on department, country, and worker type. Regulated applications (Finance ERP, GxP Clinical Vault) are **never** granted as birthright without explicit approval and SoD validation.
- **Day 1 (Activation):** Account transitions to `Active`; user completes phishing-resistant MFA (FIDO2/Passkey) enrollment via a Temporary Access Pass (TAP) delivered to their manager.

### 2. Mover (Transfer, Promotion, Re-Org)
- **Attribute Delta Detection:** IGA detects changes in `department`, `jobCode`, `costCenter`, or `managerId`.
- **Additive vs. Subtractive Sync:** New role-aligned birthright entitlements are provisioned automatically. Legacy entitlements from the prior department enter a **14-day transition grace window**, triggering a mandatory **Mover Access Recertification** to the new manager.
- **Unapproved Stale Access:** Any legacy entitlement not explicitly re-approved within 14 days is automatically revoked to eliminate privilege creep.

### 3. Leaver (Voluntary & Involuntary Offboarding)
- **Involuntary (Immediate Kill-Switch):** HR marks `terminationType = Involuntary`, triggering an event-driven webhook within **< 5 minutes**:
  1. Disable IdP account and revoke all active OAuth/OIDC refresh tokens and SAML sessions.
  2. Revoke VPN/ZTNA certificates and lock managed endpoint via MDM/EDR.
  3. Disable downstream target accounts via SCIM 2.0 and revoke PAM vault checkout rights.
- **Voluntary (Scheduled):** Revocation executes automatically at `17:00 local time` on the employee's final working day.
- **Retention & Archival:** Mailbox and cloud drive data transfer to the direct manager or legal hold for 30 days before permanent archival.

---

## Governance Controls & SLA Targets

| Control Area | Enforcement Mechanism | Target SLA | Audit Evidence |
| :--- | :--- | :--- | :--- |
| **Involuntary Termination** | Real-time HRIS webhook -> IdP & SCIM kill-switch | `< 15 minutes` | SIEM revocation timestamp vs. HR termination timestamp |
| **Voluntary Offboarding** | Scheduled IGA deprovisioning job | Same day (`17:00` local) | Deprovisioning ticket & IdP disable log |
| **Mover Stale Access** | Automated 14-day manager recertification | `<= 14 days` | Completed certification sign-off & revocation log |
| **Orphan Account Detection** | Nightly reconciliation comparing target apps vs. IGA | Daily scan, `48h` remediation | Reconciliation exception report |
| **Contractor Expiration** | Mandatory 90-day sponsor renewal | Auto-disable at Day `91` | Sponsor attestation record |

---

[← Back to Portfolio Overview](../README.md) | [Next: 02 — SoD Enforcement →](02-sod-enforcement.md)
