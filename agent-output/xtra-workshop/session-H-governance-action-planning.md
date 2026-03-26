# Session H — Governance, Action Planning & Next Steps

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: H of H (Final Session)
> **Pillar Focus**: 💰 WAF Cost Optimization + 🛡️ WAF Reliability | **Duration**: 45 minutes

---

## 🎯 Objective

Consolidate all findings from the day into a **prioritized action plan**.
Define ownership, timelines, and governance guardrails for ongoing
cost and reliability management. Align the team on next steps and
ensure every commitment has a named owner.

---

## ⏱ Duration & Flow

| Phase                                      | Time   |
| ------------------------------------------ | ------ |
| Day recap & findings consolidation         | 10 min |
| Prioritized action backlog creation        | 15 min |
| Governance guardrails setup discussion     | 10 min |
| Next steps, owners & closing               | 10 min |

---

## 👥 Participants

| Role                     | Participation Level                  |
| ------------------------ | ------------------------------------ |
| Customer Architect       | **Active**                           |
| Engineering Leads        | **Active** — will own actions         |
| Operations/SRE           | **Active** — will own actions         |
| Finance / FinOps         | **Active** — will own budget actions  |
| Business Stakeholder     | **Essential** — approves priorities   |
| Facilitator              | Synthesize & drive to action          |

---

## 📋 Pre-Work

- All session outputs (A through G) captured by the scribe
- Session B reliability scores
- Session E/F/G cost savings estimates
- Any decisions made during the day

---

## 🗺 Whiteboard Layout

```text
┌──────────────────────────────────────────────────────────────────────────┐
│   PRIORITIZED ACTION PLAN                                                │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  PRIORITY MATRIX                                                 │   │
│  │               HIGH IMPACT                                        │   │
│  │                   │                                              │   │
│  │  HIGH    ┌────────┴──────────┐    LOW    Quick Wins (do first)  │   │
│  │  EFFORT  │   Strategic       │   EFFORT                         │   │
│  │          │   Projects        │   → Immediate actions            │   │
│  │          └────────┬──────────┘                                  │   │
│  │                   │                                              │   │
│  │               LOW IMPACT                                         │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ACTION LOG:                                                             │
│  #  │ Action                   │ Owner    │ Priority │ Due Date           │
│  ───┼──────────────────────────┼──────────┼──────────┼───────────────    │
│     │                          │          │          │                   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Day Recap (10 min)

Walk through the outputs from each session. The facilitator reads aloud
the key findings; the team confirms or corrects.

#### Summary of Findings Checklist

Use this to structure the recap:

**From Session A — Architecture Assessment**:

- [ ] Single points of failure identified: ___ items
- [ ] Known pain points captured: ___ items

**From Session B — WAF Reliability Principles**:

- [ ] Overall reliability score: ___/25
- [ ] Top gaps: ________________________________

**From Session C — High Availability**:

- [ ] Services needing zone redundancy: ___ items
- [ ] Estimated monthly cost for HA improvements: € ___

**From Session D — Disaster Recovery**:

- [ ] Workloads with no DR plan: ___ items
- [ ] RTO/RPO gaps identified: ___ items

**From Session E — Cost Optimization / FinOps**:

- [ ] Estimated quick win savings: € ___/month
- [ ] Governance gaps: tagging / budget / Advisor

**From Session F — Rightsizing & Reservations**:

- [ ] Rightsizing savings estimate: € ___/month
- [ ] Reservation opportunity: € ___/month
- [ ] AHUB opportunity: € ___/month

**From Session G — Database Optimization**:

- [ ] DB optimization savings estimate: € ___/month
- [ ] Reliability gaps (failover groups, DR): ___ items

---

### Step 2: Prioritized Action Backlog (15 min)

Use the **Priority Matrix** to categorize all identified actions:

#### Priority Categories

| Category             | Description                                    | Target Timeline  |
| -------------------- | ---------------------------------------------- | ---------------- |
| 🔴 **Quick Win**     | Low effort + high impact — do immediately      | < 2 weeks        |
| 🟡 **Short-Term**    | Medium effort + high impact                    | 1–3 months       |
| 🟢 **Strategic**     | High effort + high impact — plan carefully     | 3–12 months      |
| ⚪ **Backlog**       | Low impact — defer or deprioritize             | 12+ months       |

#### Reliability Action Items

| Action                                           | Category     | Owner | Due Date |
| ------------------------------------------------ | ------------ | ----- | -------- |
| Enable Azure Budgets + alerts (80/100/120%)      | 🔴 Quick Win |       |          |
| Apply missing tags via Azure Policy              | 🔴 Quick Win |       |          |
| Review Azure Advisor Cost recommendations        | 🔴 Quick Win |       |          |
| Enable AHUB on eligible Windows VMs              | 🔴 Quick Win |       |          |
| Schedule auto-shutdown for dev environments      | 🔴 Quick Win |       |          |
| Enable zone redundancy for [critical service]    | 🟡 Short-Term|       |          |
| Configure App Insights + availability tests      | 🟡 Short-Term|       |          |
| Create runbooks for top 5 failure scenarios      | 🟡 Short-Term|       |          |
| Purchase Reserved Instances for stable VMs       | 🟡 Short-Term|       |          |
| Set up SQL failover groups for production DBs    | 🟡 Short-Term|       |          |
| Conduct DR drill for primary workload            | 🟡 Short-Term|       |          |
| Evaluate elastic pools for multi-DB workloads    | 🟡 Short-Term|       |          |
| Design multi-region Active-Passive for [app]     | 🟢 Strategic |       |          |
| Implement chaos engineering with Chaos Studio    | 🟢 Strategic |       |          |
| Migrate DTU DBs to vCore + enable SQL AHUB       | 🟢 Strategic |       |          |
| Implement full cost chargeback/showback model    | 🟢 Strategic |       |          |

> **Tip**: Ask the business stakeholder to rank the top 3 Quick Wins and top 2 Short-Term items.
> This creates shared commitment and prevents the action list from being forgotten.

---

### Step 3: Governance Guardrails (10 min)

Establish guardrails to **prevent regression** and ensure continuous improvement:

#### Immediate Governance Actions

| Guardrail                              | Azure Tool                              | Priority |
| -------------------------------------- | --------------------------------------- | -------- |
| Enforce mandatory tags on all resources| Azure Policy (Deny + Modify effects)    | 🔴 High  |
| Set monthly budget with 3-tier alerts  | Azure Cost Management Budgets           | 🔴 High  |
| Block creation of large VMs without approval | Azure Policy (Allowed VM SKUs)    | 🟡 Med   |
| Require zone redundancy for production | Azure Policy (Diagnostic Settings)      | 🟡 Med   |
| Auto-shutdown dev/test resources       | Azure Automation or DevTest Labs        | 🔴 High  |
| Weekly Azure Advisor review ritual     | Calendar invite — 30 min/week           | 🟡 Med   |

#### Recommended Tags to Enforce via Policy

| Tag Name        | Example Values                      | Policy Effect |
| --------------- | ----------------------------------- | ------------- |
| `Environment`   | `prod`, `staging`, `dev`, `test`    | Deny (require)|
| `Owner`         | Team or individual email            | Deny (require)|
| `Project`       | Project/application name            | Deny (require)|
| `CostCenter`    | Finance code                        | Deny (require)|
| `ManagedBy`     | `Terraform`, `Bicep`, `Manual`      | Modify (append)|

#### Operating Model Recommendations

Suggest the team establishes these recurring rituals:

| Ritual                          | Frequency | Participants                  | Purpose                           |
| ------------------------------- | --------- | ----------------------------- | --------------------------------- |
| Azure Advisor Review            | Weekly    | Ops / FinOps                  | Catch new cost & reliability issues|
| FinOps Spend Review             | Monthly   | Eng + Finance                 | Validate spend vs. budget          |
| WAF Reliability Check           | Quarterly | Arch + Engineering            | Re-score reliability pillars       |
| DR Drill                        | Bi-annual | Ops + Engineering             | Validate DR plan works              |
| Reservation Renewal Review      | Annual    | FinOps + Finance              | Renew or adjust reservations       |

---

### Step 4: Next Steps & Closing (10 min)

#### Commitment Board

For each action item selected, record:

```text
ACTION ITEM COMMITMENT CARD

Action: _______________________________________
Owner: _______________________________________
Expected Outcome: _______________________________________
Target Date: _______________________________________
Success Metric: _______________________________________
Dependencies / blockers: _______________________________________
```

#### Microsoft Support & Resources

Offer the following as next steps from Microsoft / Partner side:

| Resource                                    | Who to Contact                |
| ------------------------------------------- | ----------------------------- |
| WAF Assessment (online tool)                | Self-service or CSA assist    |
| Azure Advisor deep-dive session             | Schedule with CSA             |
| Reservation purchase assistance             | Microsoft account team        |
| Azure Policy governance implementation help | Azure FastTrack or Partner    |
| Azure Cost Management setup                 | Azure FastTrack or CSE        |
| DR drill planning support                   | Azure Site Recovery team      |

---

## ❓ Discussion Prompts

| Prompt                                                                          | Purpose                          |
| ------------------------------------------------------------------------------- | -------------------------------- |
| "Which of today's findings surprised you most?"                                | Surface blind spots              |
| "Which 3 actions would you start on Monday morning?"                           | Drive immediate commitment       |
| "Who in this room owns each of these action items?"                            | Accountability assignment        |
| "What would stop these actions from happening?"                                | Identify blockers early           |
| "In 6 months, how would you measure if today was successful?"                  | Define success metrics            |
| "Are there organizational approvals needed before any of these can start?"     | Governance and budget clearance  |

---

## 💡 WAF Insights to Share

> **The Well-Architected Framework is not a one-time exercise.**
> Use the [WAF Assessment Tool](https://learn.microsoft.com/assessments/azure-architecture-review/)
> to run a full assessment and track scores over time.
> Aim to re-run the assessment quarterly and measure improvement.

> **Microsoft Assessments Available for Xtra**:
> - **WAF Architecture Review** — formal assessment with scoring
> - **Azure Optimization Assessment** — cost and performance focused
> - **Security Assessment** — if not covered today

> **Compounding Effect of Cost Savings**:
> The quick wins from today (AHUB, rightsizing, dev shutdown) typically deliver
> **10–30% total Azure spend reduction** within 30–60 days.
> Reservations, when purchased after rightsizing, compound the savings further.

---

## 📊 Output to Capture (Action Plan)

```markdown
## Workshop Action Plan — [Customer Name]
**Date**: ____________  **Facilitator**: ____________

### Quick Wins (< 2 weeks)
| # | Action                           | Owner        | Due Date     | Est. Saving |
|---|----------------------------------|--------------|--------------|-------------|
| 1 |                                  |              |              |             |
| 2 |                                  |              |              |             |
| 3 |                                  |              |              |             |

### Short-Term Actions (1–3 months)
| # | Action                           | Owner        | Due Date     | Est. Saving |
|---|----------------------------------|--------------|--------------|-------------|
| 1 |                                  |              |              |             |
| 2 |                                  |              |              |             |

### Strategic Investments (3–12 months)
| # | Action                           | Owner        | Due Date     | Investment  |
|---|----------------------------------|--------------|--------------|-------------|
| 1 |                                  |              |              |             |

### Governance Actions
| # | Guardrail                        | Azure Tool   | Owner        | Due Date    |
|---|----------------------------------|--------------|--------------|-------------|
| 1 |                                  |              |              |             |

### Total Estimated Monthly Savings (at completion)
| Category               | Monthly Saving |
|------------------------|---------------|
| Rightsizing            | € __________ |
| Reservations + AHUB    | € __________ |
| Dev/test optimization  | € __________ |
| DB optimization        | € __________ |
| Orphaned resources     | € __________ |
| **TOTAL**              | **€ _______**|

### Follow-Up Meetings Scheduled
| Meeting                          | Date         | Participants               |
|----------------------------------|--------------|----------------------------|
| WAF Assessment follow-up         |              |                            |
| Reservation purchase decision    |              |                            |
| DR drill planning                |              |                            |
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                              |
| ---------------------------------------------------- | -------------------------------------------------------- |
| No owner assigned to any action item                 | Action plan will not be executed                         |
| "We'll review this internally" without a date        | Polite dismissal — push for specific date                |
| Finance not present for cost actions                 | Budget approval bottleneck ahead                         |
| No governance actions planned                        | Savings will erode within months as new resources appear |
| Same team members for all actions                    | Single point of failure in execution — distribute load   |

---

## 🔗 References

- [WAF Assessment Tool](https://learn.microsoft.com/assessments/azure-architecture-review/)
- [Azure Well-Architected Review](https://learn.microsoft.com/azure/well-architected/pillars)
- [Azure Cost Management Best Practices](https://learn.microsoft.com/azure/cost-management-billing/costs/cost-mgt-best-practices)
- [Azure Policy Overview](https://learn.microsoft.com/azure/governance/policy/overview)
- [Azure Advisor](https://learn.microsoft.com/azure/advisor/advisor-overview)
- [Azure FastTrack for Azure](https://azure.microsoft.com/programs/azure-fasttrack/)
- [FinOps Foundation Maturity Model](https://www.finops.org/framework/maturity-model/)
- [Microsoft Cloud Adoption Framework — Manage](https://learn.microsoft.com/azure/cloud-adoption-framework/manage/)
