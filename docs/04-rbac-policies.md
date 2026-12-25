# 04 — RBAC Policies & Role Engineering Architecture

## Context & Objective
To prevent **role explosion** while enforcing **least privilege**, **Helios Therapeutics** uses a **two-tier RBAC + ABAC hybrid model**:
- **RBAC (Coarse-Grained Access):** Groups entitlements into standardized **Business Roles** mapped to **Technical/IT Roles** across downstream systems.
- **ABAC (Fine-Grained Guardrails):** Dynamically scopes permissions at runtime using attributes such as `region`, `environment`, `studyId`, and `dataClassification` without creating hundreds of duplicate roles.

---

## Hierarchical RBAC + ABAC Hybrid Model

```mermaid
flowchart TB
    subgraph Users["Identities (HR Attributes)"]
        U1["Alice Chen (Dept: R&D, Region: EU, FTE)"]
        U2["Marcus Vance (Dept: Finance, Region: US, FTE)"]
        U3["Priya Nair (Dept: Cloud Ops, Region: APAC, FTE)"]
    end

    subgraph BizRoles["Layer 1: Business Roles (Role Catalog)"]
        BR1["BR_Clinical_Study_Manager"]
        BR2["BR_AP_Invoice_Specialist"]
        BR3["BR_Cloud_Platform_Engineer"]
    end

    subgraph TechRoles["Layer 2: Technical / IT Roles"]
        TR1["Vault_Study_Editor"]
        TR2["Snowflake_Trial_Reader"]
        TR3["ERP_AP_Invoice_Entry"]
        TR4["AWS_NonProd_Deployer"]
        TR5["PAM_Prod_BreakGlass_Eligible"]
    end

    subgraph ABAC["Layer 3: ABAC Runtime Guardrails"]
        COND["Policy Conditions: region == resource.region AND env != prod (unless PAM JIT)"]
    end

    subgraph Ent["Target System Entitlements"]
        E1["Veeva Vault: Read/Edit Study Docs (EU Only)"]
        E2["Analytics DB: SELECT on Anonymized Trial Views"]
        E3["Finance ERP: Create/Edit Invoices (<= $25k, No Payment Release)"]
        E4["AWS Dev/Stage: Deploy ECS/Lambda"]
        E5["AWS Prod: Time-Bound 2h JIT Admin via PAM"]
    end

    U1 --> BR1
    U2 --> BR2
    U3 --> BR3

    BR1 --> TR1
    BR1 --> TR2
    BR2 --> TR3
    BR3 --> TR4
    BR3 --> TR5

    TR1 --> COND
    TR2 --> COND
    TR3 --> COND
    TR4 --> COND
    TR5 --> COND

    COND --> E1
    COND --> E2
    COND --> E3
    COND --> E4
    COND --> E5
```

---

## Role Engineering & Governance Lifecycle

```mermaid
flowchart LR
    MINE["1. Bottom-Up Role Mining (Analyze Existing Entitlements)"]
    BIZ["2. Top-Down Business Validation (Interview Role Owners)"]
    SOD["3. Pre-Publish SoD Validation (Zero Toxic Bundles)"]
    CAT["4. Publish to IGA Role Catalog (Versioned Policy-as-Code)"]
    CERT["5. Quarterly Access Recertification & Usage Telemetry"]
    PRUNE["6. Role Optimization (Remove Unused Entitlements > 90d)"]

    MINE --> BIZ
    BIZ --> SOD
    SOD -- "Conflict Found" --> BIZ
    SOD -- "Clean" --> CAT
    CAT --> CERT
    CERT --> PRUNE
    PRUNE -. "Continuous Feedback" .-> MINE
```

---

## Sample Enterprise RBAC Policy Matrix

| Business Role | Target Systems | Included Permissions | Explicit Deny / Boundary | ABAC Guardrail | Review Cadence |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **`BR_Clinical_Study_Manager`** | Clinical Vault, Analytics DB | Draft & update study artifacts; read anonymized trial dashboards | Cannot QA-approve own documents (`SOD-REG-04`) | `user.region == study.region` AND `user.trainingStatus == "Current"` | Quarterly |
| **`BR_AP_Invoice_Specialist`** | Finance ERP | Create/edit supplier invoices; view payment status | Cannot create vendors or release wire payments (`SOD-FIN-01`) | `invoice.amount <= 25000` AND `user.costCenter == invoice.costCenter` | Quarterly |
| **`BR_Cloud_Platform_Engineer`** | AWS / Azure, CI/CD | Full deploy in Dev/Stage; read-only observability in Prod | No standing Prod write access (`SOD-IT-02`) | Prod elevation requires PAM JIT ticket + FIDO2 MFA (`max 2h`) | Monthly |
| **`BR_IAM_Governance_Analyst`** | IGA Platform, SIEM | Run access certifications, SoD analytics, audit reporting | Cannot self-approve requests (`SOD-IAM-03`) or purge SIEM logs (`SOD-SEC-05`) | Managed compliant device + corporate ZTNA session | Monthly |

---

## Policy-as-Code Artifact
See the declarative YAML specification for these roles, ABAC conditions, and SoD rules in [`policies/rbac-sod-policies.yaml`](../policies/rbac-sod-policies.yaml).

---

[← Previous: 03 — Zero Trust Mapping](03-zero-trust-mapping.md) | [Portfolio Overview](../README.md) | [Next: Policy-as-Code YAML →](../policies/rbac-sod-policies.yaml)
