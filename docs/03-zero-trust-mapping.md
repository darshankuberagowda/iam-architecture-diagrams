# 03 — Zero Trust Architecture Mapping (NIST SP 800-207)

## Context & Objective
Under a **Zero Trust Architecture**, corporate network location (office Wi-Fi or legacy VPN) never grants implicit trust. Every access request at **Helios Therapeutics** is evaluated dynamically per session across **identity risk, device posture, behavioral telemetry, and resource sensitivity** before a Policy Enforcement Point (PEP) brokers a short-lived connection.

---

## Control Plane vs. Data Plane (NIST SP 800-207)

```mermaid
flowchart LR
    subgraph Subject["Untrusted Zone (Requesting Subject)"]
        USER["User / Workload Identity"]
        DEV["Endpoint (Managed Laptop / Mobile / BYOD)"]
    end

    subgraph ControlPlane["Zero Trust Control Plane (PDP)"]
        PE["Policy Engine (PE): Trust Score & Risk Algorithm"]
        PA["Policy Administrator (PA): Token / Session Broker"]
        IDP["Enterprise IdP (SSO / FIDO2 MFA)"]
        MDM["MDM / EDR Device Health (Intune / CrowdStrike)"]
        TI["Threat Intel & UEBA Risk Signals"]
        IGA["IGA Entitlement & SoD Store"]
    end

    subgraph DataPlane["Data Plane (Enforcement)"]
        PEP["Policy Enforcement Point (ZTNA Proxy / API Gateway)"]
    end

    subgraph Resources["Micro-Segmented Enterprise Resources"]
        TIER1["Tier-0 / Critical (PAM Vault, Prod Cloud, ERP)"]
        TIER2["Tier-1 / Regulated (Clinical & Quality Vault)"]
        TIER3["Tier-2 / Standard (Intranet, Collaboration SaaS)"]
    end

    SIEM["SIEM / SOAR Continuous Session Telemetry"]

    USER --> DEV
    DEV -- "1. Access Request + Device Cert" --> PEP
    PEP -- "2. Context Forward" --> PA
    PA <--> PE

    IDP -- "Identity & MFA Proof" --> PE
    MDM -- "Device Compliance Score" --> PE
    TI -- "Impossible Travel / IP Rep" --> PE
    IGA -- "RBAC / ABAC Policy" --> PE

    PA -- "3. Short-Lived Scoped Token (Allow / Step-Up / Deny)" --> PEP

    PEP -- "mTLS + JIT Session" --> TIER1
    PEP -- "Scoped OIDC + DLP" --> TIER2
    PEP -- "Standard SSO" --> TIER3

    PEP -. "Session Logs" .-> SIEM
    PE -. "Decision Audit" .-> SIEM
```

---

## Adaptive Risk & Step-Up Authentication Flow

```mermaid
flowchart TD
    START["Incoming Session Request"]
    SCORE["Policy Engine Computes Real-Time Risk Score"]
    RISK{"Risk Level?"}

    LOW["Low Risk: Managed Compliant Device + Known Geo + Valid Passkey"]
    MED["Medium Risk: New Location or Sensitive Tier-1 App"]
    HIGH["High Risk: Unmanaged Device, Impossible Travel, or EDR Alert"]

    ALLOW["Grant Short-Lived Scoped Token (8h Max)"]
    STEPUP["Enforce Phishing-Resistant Step-Up MFA (FIDO2) + Session Recording"]
    RESTRICT["Block Access OR Restrict to Read-Only Browser Isolation"]
    REVOKE["Trigger Continuous Access Evaluation (CAE): Revoke Active Tokens + Alert SOC"]

    START --> SCORE
    SCORE --> RISK
    RISK -- "Low" --> ALLOW
    RISK -- "Medium" --> STEPUP
    STEPUP -- "MFA Passed" --> ALLOW
    STEPUP -- "MFA Failed" --> REVOKE
    RISK -- "High / Critical" --> RESTRICT
    RESTRICT --> REVOKE
```

---

## Zero Trust Five-Pillar IAM Control Mapping

| Zero Trust Pillar | Core Security Principle | Concrete IAM / Security Control | Telemetry Fed to Policy Engine |
| :--- | :--- | :--- | :--- |
| **1. Identity** | Verify explicitly with strong auth | Phishing-resistant MFA (FIDO2/WebAuthn), passwordless SSO, PAM JIT elevation | Auth strength, impossible travel, leaked credential alerts |
| **2. Devices** | Only healthy devices reach sensitive apps | MDM enrollment, disk encryption, OS patch baseline, EDR healthy status | Real-time device compliance & threat score |
| **3. Network** | Eliminate flat network trust | ZTNA per-app tunnels replacing broad VPNs; mTLS for service-to-service traffic | Source ASN, anonymous proxy/Tor detection, geo-fencing |
| **4. Applications** | Enforce least privilege per workload | Fine-grained OAuth scopes, API gateway PEP, RBAC/ABAC policy enforcement | Target app sensitivity tier (Tier-0 / Tier-1 / Tier-2) |
| **5. Data** | Classify and protect data in motion | Sensitivity labels (Public / Internal / Confidential / GxP), CASB & DLP controls | Bulk download anomalies, unsanctioned external sharing |

---

## Conditional Access Policy Matrix

| Target Resource Tier | Managed + Compliant Device | Unmanaged / BYOD Device | High-Risk Session (UEBA / EDR) |
| :--- | :--- | :--- | :--- |
| **Tier-0 (PAM / Prod Cloud / ERP)** | Allow with FIDO2 MFA + 1h JIT token | **Block** | **Block + Immediate Token Revoke** |
| **Tier-1 (Regulated Clinical / HR)** | Allow with MFA + 4h session | **Block** (or Browser Isolation Read-Only) | **Block + SOC Alert** |
| **Tier-2 (Email / Chat / Wiki)** | Allow with SSO + 8h session | Allow Web-Only (Download Blocked via CASB) | Step-Up FIDO2 MFA Required |

---

[← Previous: 02 — SoD Enforcement](02-sod-enforcement.md) | [Portfolio Overview](../README.md) | [Next: 04 — RBAC Policies →](04-rbac-policies.md)
