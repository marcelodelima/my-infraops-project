# Session G — Database Architecture & Cost Optimization

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: G of H
> **Pillar Focus**: 💰 WAF Cost Optimization + 🛡️ WAF Reliability | **Duration**: 30 minutes

---

## 🎯 Objective

Review database architecture decisions, current SKU selection, backup and retention policies,
and identify **cost optimization opportunities** for data services without compromising
reliability or recovery objectives.

---

## ⏱ Duration & Flow

| Phase                                          | Time   |
| ---------------------------------------------- | ------ |
| Database inventory review                      | 8 min  |
| SKU & tier optimization analysis               | 12 min |
| Backup, retention & DR cost review             | 5 min  |
| Action items & savings summary                 | 5 min  |

---

## 👥 Participants

| Role                  | Participation Level                |
| --------------------- | ---------------------------------- |
| Customer Architect    | Active                             |
| Engineering Leads     | **Lead** (knows query patterns)    |
| Operations/SRE        | **Active** (manages DB ops)        |
| Finance / FinOps      | Active                             |
| DBA (if present)      | **Essential**                      |
| Facilitator           | Guide & ask cost questions         |

---

## 📋 Pre-Work

- Database inventory (engine type, tier, vCores/DTUs, storage size)
- Database utilization metrics (CPU, DTU%, memory, IOPS — last 30 days)
- Backup and retention policy documentation
- Long-term retention (LTR) configuration
- Current monthly DB spend (from Cost Management)

---

## 🗺 Whiteboard Layout

```text
┌───────────────────────────────────────────────────────────────────────┐
│   DATABASE ARCHITECTURE & COST REVIEW                                 │
│                                                                       │
│  DB INVENTORY:                                                        │
│  ┌─────────────┬───────────┬────────────┬──────────┬──────────────┐  │
│  │ DB Name     │ Service   │ Tier/SKU   │ Util%    │ Monthly Cost │  │
│  │             │ Type      │            │          │              │  │
│  ├─────────────┼───────────┼────────────┼──────────┼──────────────┤  │
│  │             │           │            │          │              │  │
│  └─────────────┴───────────┴────────────┴──────────┴──────────────┘  │
│                                                                       │
│  OPTIMIZATION OPPORTUNITIES:            RELIABILITY RISKS:            │
│  [ ] Elastic pools: save € ___          [ ] No failover group         │
│  [ ] Serverless: save € ___             [ ] RPO > target              │
│  [ ] LTR cost: € ___ can reduce         [ ] No geo-replication        │
└───────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Database Inventory Review (8 min)

Capture current database landscape:

| Question                                                   | Purpose                            |
| ---------------------------------------------------------- | ---------------------------------- |
| "What database engines are you using?" (SQL, Postgres, MySQL, Cosmos, Redis) | Service diversity     |
| "Are these single databases, elastic pools, or managed instances?" | Pooling opportunity check    |
| "What tier are each database on?" (General Purpose, Business Critical, etc.) | Over-provisioning check  |
| "What is the storage provisioned vs. actually used for each DB?" | Storage waste identification |
| "Are there any databases created for a project that ended?"| Orphaned DB detection               |

---

### Step 2: SKU & Tier Optimization (12 min)

#### Azure SQL Database Tier Reference

| Tier                 | Use Case                                    | Relative Cost  |
| -------------------- | ------------------------------------------- | -------------- |
| **Free**             | Dev/test exploration, small apps            | Free (limited) |
| **Basic/S0-S3 DTU**  | Light workloads, single app                 | Lowest         |
| **Standard DTU**     | Moderate workloads, predictable load        | Low            |
| **Premium DTU**      | High-throughput, in-memory OLTP             | High           |
| **General Purpose**  | Most production workloads (vCore model)     | Medium         |
| **Business Critical**| High I/O, in-memory OLTP, highest SLA      | Highest        |
| **Hyperscale**       | Large databases (>4TB), high read scale     | Medium-High    |
| **Serverless**       | Intermittent, unpredictable usage           | Variable       |

**Key Optimization Questions**:

1. **DTU to vCore migration?**
   - DTU model is simple but less flexible for optimization
   - vCore model allows decoupled CPU/memory sizing and AHUB eligibility
   - SQL Server SA holders get free licensing in vCore model with AHUB

2. **Elastic Pool opportunity?**
   - If you have **multiple databases** that don't all peak simultaneously:
     - Elastic pools share compute across databases
     - 50–70% cost savings vs. individual provisioned databases
   - Ideal for: multi-tenant SaaS, per-department DBs, dev/test databases

3. **Serverless for intermittent workloads?**
   - Serverless auto-scales compute from min to max vCores
   - Pauses (and stops billing for compute) when idle for a configurable period
   - Great for: dev/test DBs, reporting databases, non-critical APIs

4. **Hyperscale for large databases?**
   - Cost-effective for databases > 4 TB
   - Fast backup/restore independent of database size
   - High read-scale with replicas at lower cost

---

#### Elastic Pool Decision Exercise

Draw on whiteboard:

```text
  Current: 5 × Azure SQL DB (General Purpose, 4 vCores each)
  Cost: 5 × €450/month = €2,250/month

  Peak analysis:
  DB-1: peaks Mon-Fri 9am-5pm
  DB-2: peaks Mon-Fri 9am-5pm
  DB-3: light usage, mostly batch at night
  DB-4: light usage, dev testing only
  DB-5: peaks weekends only

  → Elastic Pool (8 vCores, General Purpose) can serve all 5 DBs
  → Cost: ~€700/month (saving ~€1,550/month = €18,600/year)
```

Ask: "Are your databases peak at the same time, or do they peak at different times?"

---

#### Azure SQL AHUB for SQL Server Enterprise SA Customers

```text
  Without AHUB (vCore, General Purpose, 8 vCore):
    Compute: €500/month
    SQL License: €400/month
    Total: €900/month

  With AHUB (bring your own SQL Server Enterprise SA license):
    Compute: €500/month
    SQL License: €0/month (covered by SA)
    Total: €500/month → saving €400/month = €4,800/year per database
```

---

### Step 3: Backup, Retention & DR Cost Review (5 min)

#### Backup Costs Overview

| Backup Type             | What It Covers                        | Cost Driver                    |
| ----------------------- | ------------------------------------- | ------------------------------ |
| Automated backups       | Full/diff/log backups (Azure-managed) | Included in DB cost (up to 7d) |
| Point-in-time restore   | 1–35 day retention window             | Storage beyond free tier       |
| Long-Term Retention (LTR) | Monthly/weekly/yearly backups       | Blob storage cost              |
| Geo-redundant backup    | Backup replicated to paired region    | ~50% premium on storage        |

**Questions to ask**:

1. "What is your backup retention configured to today? (7 days? 35 days?)"
2. "Do you need long-term retention (LTR) for compliance? How many years?"
3. "Are your backups geo-redundant? Is that required for your RPO?"

> **Cost-Reliability Trade-off**: Keeping 35-day point-in-time restore (PITR) costs
> significantly more than 7 days. If the compliance requirement is 90-day retention,
> using LTR with monthly snapshots is far cheaper than 90-day PITR.

---

#### Cost of Common Retention Strategies (approximate for 100 GB DB)

| Strategy                              | Storage Cost / Month |
| ------------------------------------- | -------------------- |
| 7-day PITR (default, LRS)             | Included in DB cost  |
| 35-day PITR (LRS)                     | ~€ 15–25            |
| 35-day PITR (GRS — geo-redundant)     | ~€ 30–50            |
| LTR: 12 monthly backups (1 year)      | ~€ 5–10             |
| LTR: 5 years compliance retention     | ~€ 15–25            |

**Recommendation**: Use **35-day PITR** for operational recovery.
Use **LTR with monthly snapshots** for compliance and audit requirements.
This separation avoids the high cost of keeping 90-day+ PITR.

---

## ❓ Discussion Prompts

| Prompt                                                                          | Purpose                           |
| ------------------------------------------------------------------------------- | --------------------------------- |
| "Are there databases provisioned for projects that are no longer active?"       | Orphaned DB detection             |
| "Do all your databases peak at the same time of day?"                          | Elastic pool opportunity          |
| "Are you on the DTU model? Have you evaluated migrating to vCores?"            | AHUB eligibility unlock           |
| "How many SQL Server Enterprise SA licenses does your organization hold?"       | Large cost savings opportunity    |
| "What is the longest point-in-time restore you've ever actually needed?"        | Right-size retention window       |
| "Is your database backup geo-redundant? Is that required by your RPO/DR plan?" | Backup cost-reliability balance   |
| "Are any dev/test databases provisioned at production tiers?"                  | Dev cost waste                    |

---

## 💡 WAF Insights to Share

> **WAF Cost Optimization CO:03 — Optimize workload costs**
> Database costs often represent 30–40% of total Azure spend.
> Choosing the right tier for the actual workload pattern is the single highest-value
> optimization in most Azure deployments.

> **WAF Reliability RE:07 — Use managed services where possible**
> Azure-managed databases (Azure SQL, Azure Database for PostgreSQL/MySQL, Cosmos DB)
> handle patching, HA, and backups automatically — reducing operational burden and
> increasing reliability compared to self-managed SQL on VMs.

**Common Database Cost Mistakes**:

| Mistake                                        | Fix                                              | Potential Saving     |
| ---------------------------------------------- | ------------------------------------------------ | -------------------- |
| Using Business Critical when GP is sufficient  | Downgrade tier                                   | 50–70%               |
| DTU model without AHUB (have SA licenses)      | Migrate to vCore + enable AHUB                   | 40–60% on licensing  |
| Individual DBs that could share an elastic pool| Consolidate into elastic pool                    | 50–70%               |
| 35-day PITR for compliance (need 1-year)       | Switch to 7-day PITR + LTR monthly               | 30–50% on backup     |
| Dev databases at production tier               | Downgrade or use serverless                      | 50–80% on dev spend  |

---

## 📊 Output to Capture

```markdown
## Database Optimization Plan — [Customer Name]

### Current Database Inventory
| DB Name       | Service          | Tier            | vCores/DTUs | Monthly Cost |
|---------------|------------------|-----------------|-------------|--------------|
|               |                  |                 |             |              |

### Optimization Recommendations
| DB Name       | Recommendation          | Action                         | Monthly Saving |
|---------------|-------------------------|--------------------------------|----------------|
|               | Elastic Pool            | Consolidate with [DB-X, DB-Y]  |                |
|               | Serverless              | Enable auto-pause              |                |
|               | AHUB (SQL SA)           | Enable Hybrid Benefit          |                |
|               | Tier downgrade          | GP → Serverless                |                |

### Backup & Retention Review
| DB Name       | Current Retention | Required Retention | Action               |
|---------------|-------------------|-------------------|----------------------|
|               |                   |                   |                      |

### Total Estimated DB Savings: € ___________
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                                  |
| ---------------------------------------------------- | ------------------------------------------------------------ |
| Business Critical tier with < 40% DTU utilization   | 2–3× overpaying for rarely-used in-memory OLTP features      |
| 5+ individual DBs that peak at different times       | Elastic pool could cut cost by 50–70%                        |
| SQL Server on VM (IaaS) without AHUB enabled         | Free licensing savings not applied — likely oversight        |
| 90-day PITR instead of LTR for compliance            | Paying ~10× more than needed for compliance retention        |
| No failover group on production database             | Single database failure = extended outage                    |

---

## 🔗 References

- [Azure SQL Database Pricing](https://azure.microsoft.com/pricing/details/azure-sql-database/)
- [Azure SQL Elastic Pools](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview)
- [Azure SQL Serverless](https://learn.microsoft.com/azure/azure-sql/database/serverless-tier-overview)
- [Azure SQL Hybrid Benefit](https://learn.microsoft.com/azure/azure-sql/azure-hybrid-benefit)
- [Azure SQL Long-Term Backup Retention](https://learn.microsoft.com/azure/azure-sql/database/long-term-retention-overview)
- [Azure SQL Failover Groups](https://learn.microsoft.com/azure/azure-sql/database/failover-group-overview)
- [DTU to vCore Migration](https://learn.microsoft.com/azure/azure-sql/database/migrate-dtu-to-vcore)
- [Azure Database for PostgreSQL Pricing](https://azure.microsoft.com/pricing/details/postgresql/)
