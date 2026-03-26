# Session F — Resource Rightsizing & Reservation Strategy

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: F of H
> **Pillar Focus**: 💰 WAF Cost Optimization | **Duration**: 45 minutes

---

## 🎯 Objective

Analyze current resource sizing, identify over-provisioned compute and database resources,
and build a **Reservation + Azure Hybrid Benefit (AHUB) optimization plan** that delivers
immediate and sustained cost savings without impacting performance or reliability.

---

## ⏱ Duration & Flow

| Phase                                      | Time   |
| ------------------------------------------ | ------ |
| Rightsizing methodology overview           | 10 min |
| VM / compute utilization review            | 15 min |
| Reservation & AHUB opportunity mapping     | 15 min |
| Action plan & savings summary              | 5 min  |

---

## 👥 Participants

| Role                  | Participation Level              |
| --------------------- | -------------------------------- |
| Customer Architect    | Active                           |
| Engineering Leads     | **Active** (knows workload needs)|
| Operations/SRE        | **Lead** (has utilization data)  |
| Finance / FinOps      | **Active** (owns savings targets)|
| Facilitator           | Guide & model savings            |

---

## 📋 Pre-Work

- Azure Monitor / VM Insights utilization data (last 30–90 days)
- Current VM SKU inventory
- Current Reserved Instance / Savings Plan inventory
- Software Assurance license inventory (for AHUB eligibility)

---

## 🗺 Whiteboard Layout

```text
┌─────────────────────────────────────────────────────────────────────┐
│   RIGHTSIZING & RESERVATION OPTIMIZATION                             │
│                                                                      │
│  VM INVENTORY (top 10 by cost):                                     │
│  ┌─────────────┬──────────┬──────────┬───────────┬───────────────┐  │
│  │ VM Name     │ Current  │ Avg CPU% │Recommended│ Monthly Save  │  │
│  │             │ SKU      │ (30d)    │ SKU       │               │  │
│  ├─────────────┼──────────┼──────────┼───────────┼───────────────┤  │
│  │             │          │          │           │               │  │
│  └─────────────┴──────────┴──────────┴───────────┴───────────────┘  │
│                                                                      │
│  RESERVATION OPPORTUNITIES:                                          │
│  [ ] 1-year RI: € ___ saved on [resource]                           │
│  [ ] 3-year RI: € ___ saved on [resource]                           │
│  [ ] AHUB eligible: ___ VMs → save € ___/month                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Rightsizing Methodology (10 min)

Explain the three-step rightsizing approach:

```text
  1. MEASURE → Collect utilization metrics (CPU, Memory, IOPS, Network)
  2. ANALYZE → Identify over/under-provisioned resources
  3. ACT     → Resize, schedule, or replace with right-tier service
```

**Key Metrics to Collect**:

| Metric              | Threshold for Review               | Tool                      |
| ------------------- | ---------------------------------- | ------------------------- |
| CPU avg < 20%       | Potentially oversized VM           | Azure Monitor / VM Insights|
| Memory avg < 40%    | Consider lower memory SKU          | Azure Monitor              |
| IOPS < 30% of limit | Premium SSD may not be needed      | Azure Disk Insights        |
| Network < 10% of cap| Smaller SKU likely sufficient      | Network Watcher            |

> **Important**: Rightsizing requires workload-specific analysis.
> Some workloads have bursty patterns — don't downsize based on averages alone.
> Check **P95 and P99 CPU** metrics, not just averages.

---

### Step 2: Compute Utilization Review (15 min)

For each VM in scope, ask the team to provide (from Azure Monitor or exports):

| VM / Service     | SKU         | Avg CPU (30d) | P95 CPU | Mem Util | AHUB Eligible? |
| ---------------- | ----------- | ------------- | ------- | -------- | -------------- |
| [vm-name]        | Standard_D4s_v3 |           |         |          | Yes / No       |
| ...              |             |               |         |          |                |

#### Rightsizing Decision Tree

```text
  Avg CPU < 20% AND P95 CPU < 50%?
  ├── YES → Consider downsize 1 tier (e.g., D4s → D2s)
  │         Saving: ~50% of VM cost
  └── NO
       │
       Avg CPU < 40% AND P95 CPU < 80%?
       ├── YES → Consider downsize to next smaller SKU
       └── NO → Current size is appropriate
```

**Azure Advisor Recommendation Review**:
If Azure Advisor access is available, pull the **Cost** recommendations section.
Azure Advisor automatically identifies VMs where CPU utilization was < 5% for 14+ days.

#### VM SKU Rightsizing Reference

| Current SKU       | Use Case              | Downsized Option  | Savings |
| ----------------- | --------------------- | ----------------- | ------- |
| Standard_D8s_v3   | Low CPU utilization   | Standard_D4s_v3   | ~50%    |
| Standard_D4s_v3   | Low CPU utilization   | Standard_D2s_v3   | ~50%    |
| Standard_E8s_v3   | Low memory utilization| Standard_D8s_v3   | ~20%    |
| Standard_F16s_v2  | Low compute           | Standard_F8s_v2   | ~50%    |

---

### Step 3: Reservation & AHUB Strategy (15 min)

#### Azure Reserved Instances (RI) — Decision Framework

```text
  Is the VM/resource running stable load for 12+ months?
  ├── YES → Is it running > 70% of the time?
  │         ├── YES → 1-year RI (30–40% savings) or 3-year RI (50–60% savings)
  │         └── NO  → Azure Savings Plan (compute-flexible, 20–35% savings)
  └── NO  → PAYG or Azure Spot Instances (for interruptible workloads)
```

**Reservation Scope Options**:

| Scope                  | Best For                                              |
| ---------------------- | ----------------------------------------------------- |
| Single subscription    | Dedicated workloads in one subscription               |
| Shared (management group) | Flexible — reservation applies across subscriptions|
| Resource group         | Scoped to a specific project/team                    |

**RI vs Savings Plan Comparison**:

| Feature               | Reserved Instance           | Azure Savings Plan            |
| --------------------- | --------------------------- | ----------------------------- |
| Flexibility           | Specific SKU/region         | Any compute (VM, AKS, ACI)    |
| Discount              | 30–60%                      | 15–40%                        |
| Term                  | 1 or 3 years                | 1 or 3 years                  |
| Exchange/Cancel       | Yes (one-time)              | Not exchangeable              |
| Best for              | Stable, specific workloads  | Mixed or evolving compute     |

---

#### Azure Hybrid Benefit (AHUB) Analysis

AHUB allows use of on-premises licenses with Software Assurance in Azure.

**Eligibility Checklist**:

| License Type                  | AHUB Applies To                     | Saving                           |
| ----------------------------- | ----------------------------------- | -------------------------------- |
| Windows Server SA (2-core)    | Windows VM (covers 2 vCores each)   | ~30% on Windows VM OS cost       |
| SQL Server Standard SA        | Azure SQL DB / Managed Instance     | ~55% on SQL licensing             |
| SQL Server Enterprise SA      | Azure SQL DB / Managed Instance     | ~80% on SQL licensing             |
| SQL Server Enterprise SA      | SQL Server on Azure VM              | Free SQL license on VM            |

> **Key Question for Xtra**: "How many Windows Server or SQL Server SA licenses
> does the organization currently have that are not already used with AHUB?"

**AHUB Calculator Exercise** (do on whiteboard):

```text
  Example: 10 × Standard_D4s_v3 Windows VMs
  
  Without AHUB: € 800/month
  With AHUB:    € 560/month  (saving ~€ 240/month = € 2,880/year)
  
  If also adding 1-year Reserved Instances:
  RI + AHUB:    € 390/month  (saving ~€ 410/month = € 4,920/year)
```

---

#### Dev/Test Cost Optimization

| Scenario                                    | Action                                     | Saving              |
| ------------------------------------------- | ------------------------------------------ | ------------------- |
| Dev VMs running 24/7                        | Auto-shutdown at 18:00, start at 08:00    | ~58%                |
| Dev on Production SKU subscriptions         | Move to Dev/Test subscription              | 30–80% on VMs       |
| Dev databases at Business Critical tier     | Downgrade to General Purpose               | 50–70%              |
| Test environments running weekends          | Scheduled scale-to-zero or delete          | 30% of monthly cost |

---

## ❓ Discussion Prompts

| Prompt                                                                          | Purpose                            |
| ------------------------------------------------------------------------------- | ---------------------------------- |
| "Do you know which VMs have been running at < 20% CPU for the past month?"     | Rightsizing awareness              |
| "Are you currently using Azure Hybrid Benefit on any Windows VMs?"             | AHUB adoption check                |
| "Do you have SQL Server Enterprise SA licenses on-premises?"                   | Large SQL savings opportunity       |
| "When do your current Reserved Instances expire?"                              | Renewal planning                   |
| "Are development environments running overnight and on weekends?"              | Dev cost waste detection            |
| "What is the process for right-sizing a VM — how long does it take?"           | Identifies operational friction     |

---

## 💡 WAF Insights to Share

> **WAF Cost Optimization CO:05 — Use cloud economics**
> Azure offers several pricing models designed to reduce cost for predictable workloads.
> Not using Reservations on stable workloads is the most common form of cloud overspend.

> **Savings Priority Order**:
> 1. Remove unused/orphaned resources (immediate — free)
> 2. Rightsize over-provisioned resources (immediate — significant)
> 3. Apply Azure Hybrid Benefit (immediate if SA licenses exist)
> 4. Purchase Reserved Instances (1-year minimum commitment required)
> 5. Apply Azure Savings Plans (more flexible than RI, less discount)

**Typical customer savings from a rightsizing exercise**:

| Optimization Area       | Average Savings Found   |
| ----------------------- | ----------------------- |
| Orphaned resources      | 5–15% of total spend    |
| VM rightsizing          | 10–30% of compute spend |
| AHUB (Windows + SQL)    | 15–40% of VM cost       |
| Reserved Instances      | 25–50% of steady-state  |
| Dev/test optimization   | 40–60% of dev spend     |

---

## 📊 Output to Capture

```markdown
## Rightsizing & Reservation Plan — [Customer Name]

### Rightsizing Opportunities
| VM / Resource | Current SKU | Recommended SKU | Monthly Saving |
|---------------|-------------|-----------------|----------------|
|               |             |                 |                |

### Reservation Opportunities
| Resource      | Type         | Term  | Current Cost | RI Cost | Monthly Saving |
|---------------|--------------|-------|--------------|---------|----------------|
|               |              |       |              |         |                |

### AHUB Opportunities
| VM / DB Count | License Type | AHUB Applied? | Monthly Saving |
|---------------|-------------|----------------|----------------|
|               |              | Yes / No       |                |

### Total Estimated Monthly Savings
| Category          | Saving     |
|-------------------|------------|
| Rightsizing       | € ________ |
| Reservations      | € ________ |
| AHUB              | € ________ |
| Dev optimization  | € ________ |
| **TOTAL**         | **€ _____**|
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                              |
| ---------------------------------------------------- | -------------------------------------------------------- |
| VMs running at < 10% CPU for months                  | Significant rightsizing opportunity — immediate action   |
| No Reserved Instances on production workloads        | 30–50% compute savings left on the table                 |
| AHUB not applied to Windows VMs with SA licenses     | Free savings — just a configuration change               |
| Dev environments running 24/7 at production SKUs    | 60%+ dev cost waste — scheduled shutdown needed          |
| RI inventory not reviewed regularly                  | Expiring RIs revert to PAYG rates automatically          |

---

## 🔗 References

- [Azure VM Rightsizing — Advisor](https://learn.microsoft.com/azure/advisor/advisor-cost-recommendations)
- [Azure Reserved VM Instances](https://learn.microsoft.com/azure/virtual-machines/prepay-reserved-vm-instances)
- [Azure Savings Plans](https://learn.microsoft.com/azure/cost-management-billing/savings-plan/savings-plan-compute-overview)
- [Azure Hybrid Benefit — Windows Server](https://azure.microsoft.com/pricing/hybrid-benefit/)
- [Azure Hybrid Benefit — SQL Server](https://learn.microsoft.com/azure/azure-sql/azure-hybrid-benefit)
- [Dev/Test Pricing](https://azure.microsoft.com/pricing/dev-test/)
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
