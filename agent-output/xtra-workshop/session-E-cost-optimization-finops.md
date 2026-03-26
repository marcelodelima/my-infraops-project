# Session E — WAF Cost Optimization: FinOps Foundations

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: E of H
> **Pillar Focus**: 💰 WAF Cost Optimization | **Duration**: 45 minutes

---

## 🎯 Objective

Introduce the **FinOps maturity model** and **WAF Cost Optimization pillars**.
Assess current Azure Cost Management practices, identify quick wins,
and establish a shared cost culture between engineering, finance, and operations.

---

## ⏱ Duration & Flow

| Phase                                     | Time   |
| ----------------------------------------- | ------ |
| FinOps & WAF Cost Optimization overview   | 10 min |
| Current spend analysis & tagging review   | 15 min |
| Quick wins identification                 | 15 min |
| Governance framework setup discussion     | 5 min  |

---

## 👥 Participants

| Role                  | Participation Level              |
| --------------------- | -------------------------------- |
| Customer Architect    | Active                           |
| Engineering Leads     | Active                           |
| Finance / FinOps      | **Lead — essential for this session** |
| Operations/SRE        | Active                           |
| Facilitator           | Guide & educate                  |

---

## 📋 Pre-Work

- Current Azure monthly spend report (Cost Management or billing export)
- Existing tag strategy (if any)
- List of Azure subscriptions in scope
- List of active Reserved Instances or Savings Plans

---

## 🗺 Whiteboard Layout

```text
┌──────────────────────────────────────────────────────────────────────┐
│   FINOPS MATURITY & COST OPTIMIZATION                                │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  FINOPS MATURITY: Where are we today?                        │   │
│  │  CRAWL ──────────────────── WALK ─────────────────── RUN    │   │
│  │  (1) Cost Visibility   (2) Optimization   (3) Culture        │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  CURRENT SPEND:  Total: € ______  Forecast: € ______                │
│                                                                      │
│  TOP COST DRIVERS:          QUICK WINS:                             │
│  1. [service/rg]: €___      1. [action]: save €___/month            │
│  2. [service/rg]: €___      2. [action]: save €___/month            │
│  3. [service/rg]: €___      3. [action]: save €___/month            │
│                                                                      │
│  TAGGING STATUS: [consistent / partial / none]                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: FinOps Maturity Overview (10 min)

Introduce the FinOps maturity model (FinOps Foundation):

| Phase    | Description                                                     | Typical Characteristics                         |
| -------- | --------------------------------------------------------------- | ----------------------------------------------- |
| 🐛 Crawl | Basic visibility — know what you're spending                   | Cost reports exist, no allocation, no culture   |
| 🚶 Walk  | Optimization — take action on spending waste                   | Tagging, budgets, rightsizing, some reservations|
| 🏃 Run   | Culture — teams own their cost as a product metric             | Showback/chargeback, engineering cost KPIs      |

Ask the team: **"Where would you place yourselves on this scale today?"**

---

#### WAF Cost Optimization Design Principles

Introduce the 5 WAF Cost Optimization principles:

| # | Principle                    | In Plain English                                              |
| - | ---------------------------- | ------------------------------------------------------------- |
| 1 | **Develop cost awareness**   | Understand current spend, forecast future spend               |
| 2 | **Set spending goals**       | Budgets, alerts, business-value targets                       |
| 3 | **Optimize workload costs**  | Right SKU, right size, right service, right tier              |
| 4 | **Optimize environment**     | Dev/test licensing, idle resource shutdown, lifecycle mgmt    |
| 5 | **Use cloud economics**      | Reservations, Savings Plans, Azure Hybrid Benefit (AHUB)      |

---

### Step 2: Spend Analysis & Tagging Review (15 min)

Open Azure Cost Management (or use exported data) and review together:

#### Spend by Dimension

Ask the customer to share their **Top 10 resources/resource groups by spend**.
If no portal access: estimate from memory, confirm post-workshop.

| Spend Dimension      | Questions to Ask                                         |
| -------------------- | -------------------------------------------------------- |
| By Resource Group    | "Which RGs have the highest spend? Are they expected?"  |
| By Service Type      | "Is compute or storage dominating? Is that expected?"   |
| By Environment       | "Can you tell dev/test from production by spend alone?" |
| By Team/Application  | "Can you attribute each euro to a business owner?"      |

#### Tagging Maturity Assessment

| Tag                    | Applied Consistently? | Used in Cost Reports? |
| ---------------------- | --------------------- | --------------------- |
| Environment            | Yes / Partial / No    | Yes / No              |
| Project / Application  | Yes / Partial / No    | Yes / No              |
| Owner / Team           | Yes / Partial / No    | Yes / No              |
| Cost Center            | Yes / Partial / No    | Yes / No              |
| Workload               | Yes / Partial / No    | Yes / No              |

> **Azure Policy Tip**: Use Azure Policy (Require Tag + Modify Effect) to enforce
> mandatory tags on all new resources automatically.

---

### Step 3: Quick Wins Identification (15 min)

Go through the **Azure Advisor Cost recommendations** (or the list below) and identify
the top 3 quick wins for the customer:

#### Quick Win Categories

**1. Orphaned Resources** (immediately actionable)

- Unattached managed disks (`Premium_LRS` @ 30+ GB = significant cost)
- Public IP addresses with no associated resource
- Empty Application Gateways or Load Balancers
- Stopped VMs still incurring storage and IP costs

> Azure CLI: `az resource list --query "[?tags.status=='orphaned']"` or use Azure Advisor.

**2. Oversized Resources** (rightsizing)

- VMs running at < 20% CPU utilization for 30+ days
- Databases at minimum DTU/vCore with low utilization
- App Service Plans with 1–2% CPU average

**3. Dev/Test Optimization**

- Dev/Test subscriptions for non-production workloads (60–80% discount on VMs)
- Azure Hybrid Benefit on Windows Server VMs in dev
- Schedule-based shutdown for dev environments (8am–6pm only)

**4. Reserved Instances / Savings Plans** (strategic)

- 1-year Reserved Instances for stable production workloads: ~30–40% savings
- 3-year Reserved Instances: ~50–60% savings
- Azure Savings Plans (compute-flexible): ~20–40% savings

**5. Storage Tiers & Lifecycle Management**

- Move infrequently accessed blobs to Cool or Archive tier
- Configure Blob Lifecycle Management policies
- Review SQL backup retention — long-term retention (LTR) storage costs

---

### Step 4: Governance Framework (5 min)

Discuss quick governance actions:

| Governance Tool               | Action                                        | Priority |
| ----------------------------- | --------------------------------------------- | -------- |
| **Azure Budgets**             | Set budget + 80%/100%/120% forecast alerts    | 🔴 High  |
| **Azure Policy (Tags)**       | Enforce mandatory tags on all resources       | 🔴 High  |
| **Azure Advisor**             | Review weekly — Cost section                  | 🟡 Med   |
| **Cost Allocation (Showback)**| Assign costs to business units / teams        | 🟡 Med   |
| **Chargeback model**          | Teams own their Azure costs in budgets        | 🟢 Low   |

---

## ❓ Discussion Prompts

| Prompt                                                                          | Purpose                             |
| ------------------------------------------------------------------------------- | ----------------------------------- |
| "Who currently receives the Azure bill? Who should own each cost?"             | Accountability gap check            |
| "Do engineering teams know what their services cost per month?"                | Engineering cost culture            |
| "Are there any Azure resources that were created 'temporarily' but never removed?"| Orphaned resource detection       |
| "Do you use Dev/Test pricing on non-production subscriptions?"                 | Quick win identification            |
| "What percentage of compute workloads have been running stably for 12+ months?"| Reservation opportunity sizing     |
| "Does your finance team understand the difference between PAYG and reservations?"| FinOps alignment                  |

---

## 💡 WAF Insights to Share

> **WAF Cost Optimization CO:01 — Develop cost awareness**
> The first step to optimization is visibility. Without consistent tagging and
> cost allocation, you cannot identify waste — you can only guess.

> **Azure Hybrid Benefit (AHUB) — often overlooked:**
> If Xtra has Windows Server or SQL Server Software Assurance (SA) licenses,
> AHUB allows them to bring those licenses to Azure — saving 30–50% on Windows
> VM costs. SQL Server SA can save up to 80% when combined with Reserved Instances.

| Scenario                                     | Potential Savings |
| -------------------------------------------- | ----------------- |
| Windows VM (no AHUB) → AHUB                  | ~30%              |
| SQL Server on VM (SA) → AHUB + 1yr RI        | ~60–70%           |
| Azure SQL DB (PAYG) → 1-year Reserved        | ~30%              |
| Azure SQL DB (PAYG) → 3-year Reserved        | ~50%              |
| VM (PAYG, stable) → 1-year Reserved          | ~30–40%           |
| Dev VM (running 24/7) → schedule: 10 hrs/day | ~58%              |

> **Note on Azure Local (formerly Azure Stack HCI)**:
> If Xtra has Software Assurance, Azure Local licensing may already be covered.
> The infrastructure hardware costs remain, but OS/management licensing is included
> in the SA agreement. Verify with the Microsoft licensing team before quoting.

---

## 📊 Output to Capture

```markdown
## FinOps Assessment — [Customer Name]

### Current State
- FinOps Maturity Level: [Crawl / Walk / Run]
- Monthly Spend: € ___________
- Forecast (next 3 months): € ___________
- Tagging Consistency: [%] of resources tagged

### Top 3 Cost Drivers
| Rank | Resource/Service | Monthly Cost | Category        |
|------|-----------------|--------------|-----------------|
| 1    |                  |              |                 |
| 2    |                  |              |                 |
| 3    |                  |              |                 |

### Quick Wins (short-term actions)
| # | Action                    | Estimated Saving | Owner | Timeline |
|---|---------------------------|------------------|-------|----------|
| 1 |                           |                  |       |          |
| 2 |                           |                  |       |          |
| 3 |                           |                  |       |          |

### Governance Actions Required
- [ ] Azure Budget configured: Yes / No → Action: ___
- [ ] Tag policy enforced: Yes / No → Action: ___
- [ ] Azure Advisor reviewed: Yes / No → Action: ___
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                              |
| ---------------------------------------------------- | -------------------------------------------------------- |
| No cost alerts or budget configured                  | Spend can exceed budget without any notification         |
| No consistent tagging                                | Cannot attribute cost to business owners or projects     |
| Dev VMs running 24/7 at production SKUs              | 70–80% of dev compute cost is wasted overnight           |
| No Reserved Instances for 12+ month stable workloads | Leaving 30–50% savings on the table every month          |
| Azure Advisor showing >10 cost recommendations       | Optimization backlog has never been actioned             |

---

## 🔗 References

- [WAF Cost Optimization Pillar](https://learn.microsoft.com/azure/well-architected/cost-optimization/)
- [FinOps Foundation — What is FinOps?](https://www.finops.org/introduction/what-is-finops/)
- [Azure Cost Management + Billing](https://learn.microsoft.com/azure/cost-management-billing/)
- [Azure Budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure Advisor Cost Recommendations](https://learn.microsoft.com/azure/advisor/advisor-cost-recommendations)
- [Azure Hybrid Benefit](https://azure.microsoft.com/pricing/hybrid-benefit/)
- [Azure Dev/Test Pricing](https://azure.microsoft.com/pricing/dev-test/)
- [Azure Reservations Guide](https://learn.microsoft.com/azure/cost-management-billing/reservations/save-compute-costs-reservations)
