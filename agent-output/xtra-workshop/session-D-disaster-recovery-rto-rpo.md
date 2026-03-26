# Session D — Disaster Recovery: RTO/RPO Workshop

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: D of H
> **Pillar Focus**: 🛡️ WAF Reliability | **Duration**: 45 minutes

---

## 🎯 Objective

Define or validate **RTO (Recovery Time Objective)** and **RPO (Recovery Point Objective)**
targets for each workload tier. Design the appropriate DR strategy and quantify the
**cost-vs-reliability trade-off** for each DR option.

---

## ⏱ Duration & Flow

| Phase                                         | Time   |
| --------------------------------------------- | ------ |
| RTO/RPO concepts & business alignment         | 10 min |
| Current DR strategy mapping                   | 10 min |
| DR pattern selection per workload             | 15 min |
| Cost-reliability trade-off analysis           | 5 min  |
| Output capture & next steps                   | 5 min  |

---

## 👥 Participants

| Role                  | Participation Level            |
| --------------------- | ------------------------------ |
| Customer Architect    | **Active**                     |
| Engineering Leads     | **Active**                     |
| Operations/SRE        | **Lead on current DR state**   |
| Finance / FinOps      | **Active** (cost trade-offs)   |
| Business Stakeholder  | **Essential** (RTO/RPO approvals) |
| Facilitator           | Guide & educate                |

---

## 📋 Pre-Work

- Session A output (architecture diagram)
- Session C output (zone redundancy mapping)
- Any existing DR documentation / BCP documents
- Business-approved SLA targets (if documented)

---

## 🗺 Whiteboard Layout

```text
┌─────────────────────────────────────────────────────────────────────┐
│   DISASTER RECOVERY PLANNING                                         │
│                                                                      │
│  WORKLOAD           │ RTO Target │ RPO Target │ DR Strategy          │
│  ─────────────────  │ ─────────  │ ─────────  │ ─────────────────── │
│                     │            │            │                      │
│                     │            │            │                      │
│                                                                      │
│  DR STRATEGY OPTIONS (draw on board):                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐  │
│  │   BACKUP &   │ │    PILOT     │ │    WARM      │ │   ACTIVE   │  │
│  │   RESTORE    │ │    LIGHT     │ │   STANDBY    │ │   ACTIVE   │  │
│  │  RTO: hours  │ │ RTO: 30-60m  │ │ RTO: 15-30m  │ │RTO: < 5min │  │
│  │  Cost: 1×    │ │  Cost: 1.2×  │ │  Cost: 1.5×  │ │ Cost: 2×   │  │
│  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Align on RTO/RPO Definitions (10 min)

Explain clearly:

| Term    | Definition                                                        | Example                                          |
| ------- | ----------------------------------------------------------------- | ------------------------------------------------ |
| **RTO** | Maximum acceptable time to restore service after a failure       | "We must be back online within 4 hours"          |
| **RPO** | Maximum acceptable amount of data loss (in time)                 | "We cannot lose more than 1 hour of transactions"|
| **MTTR**| Mean Time To Recover — average observed recovery time            | Measured from past incidents                     |
| **MTBF**| Mean Time Between Failures — average time between failures       | Informs reliability investment decisions         |

Ask the business stakeholders:

> "If a critical system went down right now, how long could the business operate before
> it caused material financial or reputational damage?"

Typical anchors:

| Business Context                     | RTO Expectation  | RPO Expectation  |
| ------------------------------------ | ---------------- | ---------------- |
| E-commerce / transaction processing  | < 1 hour         | < 5 minutes      |
| Internal business applications       | 4–8 hours        | 1–4 hours        |
| Reporting / analytics                | 24+ hours        | 24 hours         |
| Development / test environments      | Best effort      | Best effort      |

---

### Step 2: Current DR State Mapping (10 min)

For each workload, ask:

1. "Is there a documented DR procedure for this workload?"
2. "When was it last tested? What was the result?"
3. "What is the current RTO/RPO — documented or estimated?"

Mark on whiteboard:

- ✅ Documented + tested within 12 months
- ⚠️ Documented but not tested
- ❌ No DR plan exists

---

### Step 3: DR Pattern Selection (15 min)

Walk the team through the **4 Azure DR patterns** and map each workload:

#### DR Strategy 1: Backup & Restore

```text
Primary Region                  Recovery
[App + DB] ─── Backup ───────→  Restore from backup
              (Azure Backup)     (hours)
```

- **RTO**: 2–24 hours (depends on backup size + restore time)
- **RPO**: Equal to backup frequency (e.g., 24h if daily backups)
- **Monthly cost**: Low — storage cost only (~1.1× baseline)
- **Best for**: Non-critical workloads, development, batch processing

**Azure services**:

- Azure Backup (VMs, SQL, Blob, Files)
- Azure Blob soft-delete + versioning (for data recovery)

---

#### DR Strategy 2: Pilot Light

```text
Primary Region                  Secondary Region
[App + DB] ─── geo-replicate ──→ [DB-Replica]
                                   [Infra: minimal / off]
                                   (scale up on failover)
```

- **RTO**: 30–60 minutes (cold infra spin-up time)
- **RPO**: Near-zero (continuous geo-replication)
- **Monthly cost**: Low (~1.2–1.3× baseline — just replica DB costs)
- **Best for**: Workloads with low RPO but moderate RTO tolerance

**Azure services**:

- Azure SQL Geo-replication / Failover Groups
- Azure Cosmos DB multi-region writes
- Azure Site Recovery for VM replication
- ARM/Bicep templates for fast infra re-deploy

---

#### DR Strategy 3: Warm Standby

```text
Primary Region                  Secondary Region
[App] → [DB] ─── replication ──→ [App: scaled min] → [DB-Replica]
                                   (scaled up on failover)
```

- **RTO**: 15–30 minutes (scaling + DNS TTL)
- **RPO**: Near-zero (continuous replication)
- **Monthly cost**: Medium (~1.4–1.6× baseline — standby runs minimal)
- **Best for**: Tier-1 workloads, regulated industries, moderate budgets

**Azure services**:

- Azure Front Door (traffic manager / failover)
- Azure SQL Failover Groups (automatic failover)
- Azure App Service Deployment Slots or secondary app
- Azure Traffic Manager with priority routing

---

#### DR Strategy 4: Active-Active

```text
Primary Region                  Secondary Region
[App] → [DB Write] ←──────────→ [App] → [DB Write]
              ↕ bidirectional replication ↕
                    Azure Front Door
                   (load balance + failover)
```

- **RTO**: < 5 minutes (automatic routing by Front Door)
- **RPO**: Near-zero (synchronous replication)
- **Monthly cost**: High (~1.8–2.2× baseline — full workload in both regions)
- **Best for**: Mission-critical, zero-tolerance for downtime

**Azure services**:

- Azure Front Door Premium
- Azure Cosmos DB (multi-region writes with consistency levels)
- Azure SQL Hyperscale or Cosmos DB for geo-distributed writes
- Azure Cache for Redis geo-replication

---

### Step 4: Cost-Reliability Trade-off (5 min)

Draw this decision matrix on the board:

```text
     HIGH RPO TOLERANCE          LOW RPO TOLERANCE
        (hours of data loss)         (minutes of data loss)
   ┌──────────────────────────────────────────────────────┐
   │ HIGH RTO   │  Backup & Restore  │  Pilot Light       │
   │ tolerance  │  €X/month          │  €X + 20%/month    │
   │            ├────────────────────┼────────────────────│
   │ LOW RTO    │  Warm Standby      │  Active-Active      │
   │ tolerance  │  €X + 50%/month    │  €X + 100%/month   │
   └──────────────────────────────────────────────────────┘
```

Help the team fill in the actual cost estimates for their workloads using Azure Pricing Calculator.

---

## ❓ Discussion Prompts

| Prompt                                                                           | Purpose                          |
| -------------------------------------------------------------------------------- | -------------------------------- |
| "Has your DR plan ever been invoked in a real incident? What happened?"          | Reveals real vs. theoretical DR  |
| "What is the financial cost to the business of 1 hour of downtime?"             | Justifies DR investment          |
| "Who is authorized to declare a DR failover event?"                             | Governance gap check              |
| "Does your RPO match your backup frequency? (i.e., are you actually protected?)"| Backup-DR alignment check        |
| "If you needed to recover your database from 3 weeks ago, could you do it?"     | Data retention & audit readiness |

---

## 💡 WAF Insights to Share

> **WAF Reliability RE:09 — Test your disaster recovery procedure**
> A DR plan that has never been tested is not a DR plan — it's a hypothesis.
> Azure Chaos Studio and Azure Site Recovery drills allow you to test failover
> without impacting production.

> **Software Assurance & Azure Site Recovery**
> If Xtra has Software Assurance licenses, **Azure Site Recovery** is included
> at no additional cost. This is a significant DR investment that may already be available.

> **RPO ≠ Backup Frequency**
> If backups run every 24 hours and a failure occurs at hour 23, you lose ~23 hours of data.
> Geo-replication continuously replicates changes, typically achieving RPO of seconds to minutes.

---

## 📊 Output to Capture

```markdown
## DR Assessment — [Customer Name]

### Workload RTO/RPO Targets
| Workload       | Current RTO | Current RPO | Target RTO | Target RPO | DR Strategy |
|----------------|-------------|-------------|------------|------------|-------------|
|                |             |             |            |            |             |

### DR Test History
| Workload       | Last DR Test | Result | MTTR Measured |
|----------------|--------------|--------|---------------|
|                |              |        |               |

### DR Investment Required
| Workload       | Current Cost | DR Strategy Cost | Monthly Delta |
|----------------|--------------|------------------|---------------|
|                |              |                  |               |

### Actions
1. [Action] — Owner: ___ — Target date: ___
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                               |
| ---------------------------------------------------- | --------------------------------------------------------- |
| "We've never tested the DR plan"                     | DR plan likely broken — test immediately                  |
| RPO = 24h but workload is customer-facing            | Business stakeholders likely unaware of data loss risk    |
| No failover automation — all manual                  | Under stress, manual steps are error-prone and slow       |
| DR region never provisioned                          | Pilot Light/Warm Standby need pre-provisioned infra       |
| DNS TTL > 5 minutes for critical services            | DNS failover will be slow even if infra failover is fast  |

---

## 🔗 References

- [WAF Reliability — Business Continuity Management](https://learn.microsoft.com/azure/well-architected/reliability/business-continuity-management-guide)
- [Azure Site Recovery](https://learn.microsoft.com/azure/site-recovery/site-recovery-overview)
- [Azure SQL Failover Groups](https://learn.microsoft.com/azure/azure-sql/database/failover-group-overview)
- [Azure Backup](https://learn.microsoft.com/azure/backup/backup-overview)
- [Azure Chaos Studio](https://learn.microsoft.com/azure/chaos-studio/)
- [DR Patterns — Azure Architecture Center](https://learn.microsoft.com/azure/architecture/solution-ideas/articles/disaster-recovery-smb-azure-site-recovery)
