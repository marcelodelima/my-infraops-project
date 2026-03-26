# Xtra Workshop — Azure Architecture Design Session (ADS) Plan

> **Session 1 of 1** | On-site Whiteboard Sessions | Xtra Team
> **Focus**: WAF Reliability Pillar + Cost Optimization Pillar

---

## 1. Workshop Overview

### 1.1 Purpose

This workshop applies the **Azure Architecture Design Session (ADS)** methodology to guide the Xtra Team
through a structured, customer-led exploration of their current and target-state Azure workloads.
All sessions use the **Microsoft Well-Architected Framework (WAF)** as the primary assessment lens,
with deep focus on:

- 🛡️ **Reliability** — ensuring workloads are resilient, available, and recoverable
- 💰 **Cost Optimization** — aligning spend with business value using FinOps practices

### 1.2 Delivery Format

| Attribute       | Detail                                                   |
| --------------- | -------------------------------------------------------- |
| Format          | On-site whiteboard sessions                              |
| Audience        | Xtra Team (architecture, engineering, finance, ops)      |
| Duration        | Full day (approx. 6–7 hrs with breaks)                   |
| Methodology     | ADS — Architecture Design Sessions                       |
| Framework       | WAF — Well-Architected Framework (Microsoft)             |
| Primary Pillars | Reliability + Cost Optimization                          |
| Tools           | Whiteboard, sticky notes, WAF Assessment tool (optional) |

### 1.3 Key Outcomes

By end of session the Xtra Team will have:

1. A whiteboard-documented **current state architecture** with identified gaps
2. Prioritized **reliability risks** mapped to WAF Reliability pillars
3. A **cost optimization backlog** with quick wins and strategic investments
4. Defined **action items** with owners and target dates
5. A shared language around WAF and FinOps practices

---

## 2. Pre-Workshop Preparation

### 2.1 Required Inputs (Customer to Provide)

- [ ] Current Azure architecture diagram (or describe verbally)
- [ ] List of critical workloads / application tiers
- [ ] Current monthly Azure spend breakdown (resource group or subscription level)
- [ ] Recent incidents or outages (last 6–12 months)
- [ ] Current SLAs / SLOs defined for customer-facing services
- [ ] List of databases in use (engine, tier, size)
- [ ] Existing backup and DR documentation (if available)

### 2.2 Facilitator Checklist

- [ ] Print or prepare digital WAF Reliability Checklist
- [ ] Print or prepare digital WAF Cost Optimization Checklist
- [ ] Prepare whiteboard sections (see session templates)
- [ ] Review Azure Pricing Calculator for relevant SKUs
- [ ] Review Azure Advisor recommendations (if portal access available)
- [ ] Confirm attendee list and roles

---

## 3. Participant Roles

| Role                     | Expected Participants                              |
| ------------------------ | -------------------------------------------------- |
| Facilitator              | Microsoft / Partner CSA or Architect               |
| Customer Lead            | CTO / Architect / Engineering Lead                 |
| Engineering Team         | Dev leads, platform engineers                      |
| Finance / FinOps         | Finance manager or cloud cost owner                |
| Operations               | SRE / platform ops                                 |
| Scribe                   | One designated person to capture whiteboard output |

---

## 4. Workshop Agenda

### 4.1 Day Overview

| Time          | Section                                              | Duration |
| ------------- | ---------------------------------------------------- | -------- |
| 09:00 – 09:30 | Welcome, Introductions & Workshop Goals              | 30 min   |
| 09:30 – 10:30 | **Session A** — Current Architecture Assessment      | 60 min   |
| 10:30 – 10:45 | ☕ Break                                             | 15 min   |
| 10:45 – 11:45 | **Session B** — WAF Reliability: Design Principles   | 60 min   |
| 11:45 – 12:30 | **Session C** — HA & Business Continuity Patterns    | 45 min   |
| 12:30 – 13:15 | 🥗 Lunch                                             | 45 min   |
| 13:15 – 14:00 | **Session D** — Disaster Recovery: RTO/RPO Workshop  | 45 min   |
| 14:00 – 14:45 | **Session E** — WAF Cost Optimization & FinOps       | 45 min   |
| 14:45 – 15:00 | ☕ Break                                             | 15 min   |
| 15:00 – 15:45 | **Session F** — Resource Rightsizing & Reservations  | 45 min   |
| 15:45 – 16:15 | **Session G** — Database Architecture & Cost         | 30 min   |
| 16:15 – 17:00 | **Session H** — Governance, Action Plan & Next Steps | 45 min   |

---

### 4.2 Detailed Agenda

Each topic below has a dedicated **Interactive Session** document. Links point to the
corresponding session guide in this folder.

#### 4.2.1 — Current Architecture Assessment (Whiteboard)

> 📄 [Session A Guide](./session-A-current-architecture-assessment.md)

**Goal**: Capture and visualize the current-state architecture collaboratively on the whiteboard.
Identify all workload tiers, integration points, data flows, and potential single points of failure.

**Key Questions**:

- What does the workload look like today?
- Where is each tier deployed (region, zone, subscription)?
- What external dependencies exist (SaaS, on-premises, third-party APIs)?
- Where are current pain points or known risks?

---

#### 4.2.2 — WAF Reliability Pillar: Design Principles

> 📄 [Session B Guide](./session-B-waf-reliability-design-principles.md)

**Goal**: Introduce the 5 WAF Reliability design principles and assess current state
against each. Score the workload and identify the top 3–5 improvement areas.

**Key Questions**:

- Are workloads designed for failure?
- What is the current MTTR? MTBF?
- Are health probes and circuit breakers in place?
- Is observability (tracing, metrics, logs) fully implemented?

---

#### 4.2.3 — High Availability & Business Continuity Patterns

> 📄 [Session C Guide](./session-C-ha-business-continuity.md)

**Goal**: Map current HA architecture against Azure best practices for multi-zone and
multi-region deployments. Identify gaps and cost-effective HA patterns.

**Key Questions**:

- Are services deployed across Availability Zones?
- What happens during a zone or regional outage?
- Are auto-scaling policies configured and tested?
- What is the cost impact of adding zone redundancy?

---

#### 4.2.4 — Disaster Recovery: RTO/RPO Workshop

> 📄 [Session D Guide](./session-D-disaster-recovery-rto-rpo.md)

**Goal**: Define or validate RTO and RPO targets for each workload tier. Design the
DR strategy and quantify the cost-reliability trade-off for each option.

**Key Questions**:

- What are the current business-agreed RTO and RPO values?
- What DR strategy is currently in place (if any)?
- What is the cost difference between Warm Standby vs Pilot Light vs Active-Active?
- Has the DR plan been tested recently?

---

#### 4.2.5 — WAF Cost Optimization: FinOps Foundations

> 📄 [Session E Guide](./session-E-cost-optimization-finops.md)

**Goal**: Introduce FinOps maturity model and current Azure Cost Management practices.
Identify quick wins and strategic cost optimizations aligned to business outcomes.

**Key Questions**:

- Who owns the cloud budget and cost decisions today?
- Are cost allocation tags applied consistently?
- Is Azure Cost Management + Budgets configured with alerts?
- What is the current monthly spend vs budget?

---

#### 4.2.6 — Resource Rightsizing & Reservation Strategy

> 📄 [Session F Guide](./session-F-rightsizing-reservations.md)

**Goal**: Analyze current resource sizing, identify over-provisioned resources, and
build a Reservation and Azure Hybrid Benefit (AHUB) optimization plan.

**Key Questions**:

- What is the current VM/SKU utilization (CPU, memory, IOPS)?
- Are Reserved Instances or Savings Plans in use?
- Are there Software Assurance licenses eligible for Azure Hybrid Benefit?
- What are the biggest cost reduction opportunities from rightsizing?

---

#### 4.2.7 — Database Architecture & Cost Optimization

> 📄 [Session G Guide](./session-G-database-architecture-cost.md)

**Goal**: Review database architecture decisions, current SKU selection, backup and
retention policies, and identify cost optimization opportunities for data services.

**Key Questions**:

- What database engines and services are currently in use?
- Are databases sized appropriately for the actual workload?
- What are the backup and retention policies and their cost implications?
- Are elastic pools or serverless tiers being leveraged where applicable?

---

#### 4.2.8 — Governance, Action Planning & Next Steps

> 📄 [Session H Guide](./session-H-governance-action-planning.md)

**Goal**: Consolidate all findings from the day into a prioritized action plan.
Define ownership, timelines, and governance guardrails for ongoing cost and reliability management.

**Key Questions**:

- What are the top 3 reliability risks to address immediately?
- What are the top 3 cost optimization opportunities for quick wins?
- Who owns each action item?
- What governance controls should be put in place (Azure Policy, budgets, tagging)?

---

## 5. Interactive Session Format

Each session in section 4.2 follows this structure:

```text
┌─────────────────────────────────────────────────────────────────┐
│  🎯 OBJECTIVE          What we want to achieve in this session   │
│  ⏱  DURATION           Recommended time allocation               │
│  👥 PARTICIPANTS        Who should be actively involved           │
│  📋 PRE-WORK           What to prepare before this session       │
├─────────────────────────────────────────────────────────────────┤
│  🗺  WHITEBOARD LAYOUT  Suggested board structure                 │
│  🔄 ACTIVITY           Step-by-step facilitation guide           │
│  ❓ DISCUSSION PROMPTS  Questions to drive conversation           │
│  💡 INSIGHTS           WAF guidance, Azure best practices        │
├─────────────────────────────────────────────────────────────────┤
│  📊 OUTPUT TEMPLATE    What to capture at the end                │
│  🚨 RED FLAGS          Warning signs to watch for                │
│  🔗 REFERENCES         Azure docs, WAF links, pricing tools      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. References

- [Microsoft Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [WAF Reliability Pillar](https://learn.microsoft.com/azure/well-architected/reliability/)
- [WAF Cost Optimization Pillar](https://learn.microsoft.com/azure/well-architected/cost-optimization/)
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [FinOps Foundation](https://www.finops.org/introduction/what-is-finops/)
- [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/)
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure Reservations](https://learn.microsoft.com/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Azure Hybrid Benefit](https://azure.microsoft.com/pricing/hybrid-benefit/)
- [WAF Assessment Tool](https://learn.microsoft.com/assessments/azure-architecture-review/)
