# Enterprise IAM Architecture Diagrams

![IAM](https://img.shields.io/badge/Domain-IAM%20%26%20IGA-0969DA?style=flat-square)
![Zero Trust](https://img.shields.io/badge/Framework-NIST%20SP%20800--207-1F883D?style=flat-square)
![Mermaid](https://img.shields.io/badge/Diagrams-GitHub%20Mermaid-8250DF?style=flat-square)
![Policy as Code](https://img.shields.io/badge/Policies-YAML%20Specs-D97706?style=flat-square)

A portfolio of **fictional enterprise Identity & Access Management (IAM) architecture flows** designed for a regulated global enterprise (**Helios Therapeutics**, a fictional multi-region life-sciences organization). Each flow translates governance requirements—least privilege, auditability, and continuous verification—into concrete end-to-end architecture diagrams and policy definitions.

## Enterprise IAM Reference Architecture

```mermaid
flowchart TB
    subgraph AuthSource["Authoritative Sources"]
        HR["Workday HRIS (Employees)"]
        VMS["Vendor Portal (Contractors)"]
    end

    subgraph CoreIGA["Identity Governance & Administration (IGA)"]
        JML["JML Lifecycle Engine"]
        RBAC["RBAC / ABAC Role Catalog"]
        SOD["SoD Policy & Risk Engine"]
        CERT["Access Certification"]
    end

    subgraph AuthN["Authentication & Zero Trust Control Plane"]
        IDP["Enterprise IdP (SSO / MFA)"]
        PDP["Zero Trust Policy Engine (PDP)"]
        PEP["Policy Enforcement Points (ZTNA / API GW)"]
        EDR["Device Posture (MDM / EDR)"]
    end

    subgraph Targets["Protected Workloads & Targets"]
        ERP["Finance ERP"]
        CLIN["Clinical & Quality Systems"]
        CLOUD["Cloud & DevOps (AWS / Azure)"]
        PAM["Privileged Access Vault (PAM)"]
    end

    SIEM["SIEM / SOAR Audit & Telemetry"]

    HR --> JML
    VMS --> JML
    JML --> RBAC
    RBAC <--> SOD
    JML --> IDP
    CERT --> JML

    IDP --> PDP
    EDR --> PDP
    PDP --> PEP
    PEP --> ERP
    PEP --> CLIN
    PEP --> CLOUD
    PEP --> PAM

    CoreIGA -.-> SIEM
    AuthN -.-> SIEM
    Targets -.-> SIEM
```

## Portfolio Architecture Modules

| # | Architecture Flow | Core Focus | Key Standards & Patterns |
| :-: | :--- | :--- | :--- |
| **01** | [Identity Lifecycle (JML)](docs/01-identity-lifecycle-jml.md) | HR-driven Joiner, Mover, Leaver automation, birthright access, and instant kill-switch offboarding | SCIM 2.0, Authoritative Source Sync, Orphan Account Detection |
| **02** | [Segregation of Duties (SoD) Enforcement](docs/02-sod-enforcement.md) | Preventive request-time conflict checks, detective recertification, and time-bound mitigating controls | SOX / GxP Controls, Toxic Combination Matrix, Risk Owner Sign-off |
| **03** | [Zero Trust Mapping](docs/03-zero-trust-mapping.md) | Continuous verification across Identity, Device Posture, PDP/PEP, and micro-segmented workloads | NIST SP 800-207, Adaptive Risk-Based MFA, ZTNA |
| **04** | [RBAC Policies & Role Engineering](docs/04-rbac-policies.md) | Business-to-technical role hierarchy, ABAC contextual guardrails, and quarterly role governance | NIST RBAC, Least Privilege, Policy-as-Code |
| **05** | [Policy-as-Code Definitions](policies/rbac-sod-policies.yaml) | Machine-readable sample RBAC role catalog, ABAC conditions, and SoD ruleset | YAML Declarative Policy Spec |

## Architectural Design Principles

- **Identity as the Primary Control Plane:** Every human and non-human identity is anchored to an authoritative system of record with an explicit lifecycle owner.
- **Preventive Before Detective:** High-risk Segregation of Duties conflicts are blocked at request time before provisioning, backed by scheduled detective access reviews.
- **Assume Breach & Verify Explicitly:** Network location never grants implicit trust; every session is continuously scored on identity risk, device compliance, and resource sensitivity.
- **Least Privilege by Default:** Birthright access covers only baseline collaboration tools; elevated or regulated entitlements require RBAC/ABAC matching, approval, or Just-in-Time (JIT) PAM elevation.
- **Audit-Ready Telemetry:** All lifecycle transitions, policy decisions, SoD exceptions, and privileged sessions emit immutable logs to the enterprise SIEM.
