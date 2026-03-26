# Session C — High Availability & Business Continuity Patterns

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: C of H
> **Pillar Focus**: 🛡️ WAF Reliability | **Duration**: 45 minutes

---

## 🎯 Objective

Map the current architecture against Azure HA best practices.
Identify gaps in multi-zone and multi-region deployment patterns.
Evaluate **cost-effective HA options** and help the team make informed
trade-off decisions between availability targets and infrastructure cost.

---

## ⏱ Duration & Flow

| Phase                                     | Time   |
| ----------------------------------------- | ------ |
| Azure HA concepts — quick overview        | 10 min |
| Zone-aware architecture mapping           | 15 min |
| HA pattern selection & trade-off analysis | 15 min |
| Output capture                            | 5 min  |

---

## 👥 Participants

| Role                  | Participation Level         |
| --------------------- | --------------------------- |
| Customer Architect    | **Lead on mapping**         |
| Engineering Leads     | **Active**                  |
| Operations/SRE        | **Active**                  |
| Finance / FinOps      | **Active** (cost awareness) |
| Facilitator           | Guide & teach               |

---

## 📋 Pre-Work

- Session A output (architecture diagram)
- Session B output (SPOF list, Reliability scores)
- Current Azure regions and zone configuration from portal

---

## 🗺 Whiteboard Layout

```text
┌─────────────────────────────────────────────────────────────────────────┐
│   HIGH AVAILABILITY ARCHITECTURE MAPPING                                │
│                                                                         │
│  PRIMARY REGION: ___________          SECONDARY REGION (if any): ______│
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                              │
│  │  ZONE 1  │  │  ZONE 2  │  │  ZONE 3  │                              │
│  │          │  │          │  │          │                              │
│  │ [tier 1] │  │ [tier 1] │  │ [tier 1] │                              │
│  │ [tier 2] │  │ [tier 2] │  │ [tier 2] │                              │
│  └──────────┘  └──────────┘  └──────────┘                              │
│                    ↕ Zone Redundant Load Balancer                       │
│  ┌──────────────────────────────────────────────────────────────┐       │
│  │  CURRENT GAPS vs TARGET STATE        COST IMPACT             │       │
│  │  [ ] Zone-redundant front-end        +XX% / month            │       │
│  │  [ ] Zone-redundant database         +XX% / month            │       │
│  │  [ ] Autoscale configured            included                │       │
│  └──────────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Azure HA Concepts Overview (10 min)

Introduce the three layers of Azure availability:

| Layer                    | What It Protects Against                 | Key Services                            |
| ------------------------ | ---------------------------------------- | --------------------------------------- |
| **Availability Zones**   | Single datacenter failure within region  | Zone-redundant services, VMSS zones     |
| **Availability Sets**    | Host/rack-level hardware failures (VMs)  | VMs in fault + update domains           |
| **Region Pairs**         | Regional disasters, planned maintenance  | Geo-redundant storage, SQL Geo-failover |

Draw on whiteboard:

```text
  AZURE REGION
  ├── Availability Zone 1 (datacenter A)
  ├── Availability Zone 2 (datacenter B)
  └── Availability Zone 3 (datacenter C)

  REGION PAIR
  ├── Primary Region (e.g., Sweden Central)
  └── Paired Region (e.g., North Europe)
```

Key rule to share:

> **Zone redundancy adds ~0–30% cost. Regional redundancy (Active-Active) can double costs.**
> Right-size your HA investment to match the RTO/RPO requirement for each workload tier.

---

### Step 2: Zone-Aware Mapping Exercise (15 min)

Take the architecture diagram from Session A and for each tier, ask:

1. "Is this service deployed across multiple Availability Zones?"
2. "Is the load balancer or gateway zone-redundant?"
3. "Is the database using zone-redundant storage or failover groups?"

Mark each component as:

- ✅ Zone-redundant (already configured)
- ⚠️ Zone-aware but not redundant (zonal deployment, single zone)
- ❌ Not zone-aware (single zone, single instance)

**Azure Service HA Tier Reference**:

| Azure Service                  | Zone Redundant Option          | Cost Premium          |
| ------------------------------ | ------------------------------ | --------------------- |
| Azure App Service (P2v3+)      | Zone redundancy settable       | Min 3 instances req'd |
| Azure SQL Database             | Zone-redundant (Business Crit) | ~30% premium          |
| Azure Cosmos DB                | Zone redundancy built-in       | Included in SLA       |
| Azure Storage (ZRS)            | Zone-Redundant Storage         | ~20% over LRS         |
| Azure Kubernetes Service (AKS) | Zone-spread node pools         | Node count × 3 zones  |
| Azure Load Balancer            | Zone-redundant standard        | No extra cost         |
| Azure Application Gateway v2   | Zone-redundant by default      | No extra cost         |
| Azure Front Door               | Global (multi-region native)   | Per request           |
| Azure Service Bus (Premium)    | Zone-redundant                 | Premium tier required |

---

### Step 3: HA Pattern Selection (15 min)

Present the **four HA deployment patterns** and discuss which applies to each workload:

#### Pattern 1: Single Region + Single Zone

```text
Region A
└── Zone 1: [App] → [DB]
```

- **SLA**: Based on service SLAs (typically 99.9%)
- **Cost**: Baseline (1×)
- **Use case**: Dev/test, non-critical batch workloads

---

#### Pattern 2: Single Region + Multi-Zone (Recommended baseline)

```text
Region A
├── Zone 1: [App] ─┐
├── Zone 2: [App] ─┼─ Zone-Redundant Load Balancer → Zone-Redundant DB
└── Zone 3: [App] ─┘
```

- **SLA**: 99.95%–99.99% (composite)
- **Cost**: +20–40% over single-zone
- **Use case**: Production workloads, most customer-facing apps

---

#### Pattern 3: Multi-Region + Active-Passive (Warm Standby)

```text
Region A (Primary)               Region B (Standby)
[App] → [DB] ──── geo-replication ──→ [DB-Replica]
                                        (App scaled to 0 or minimal)
```

- **SLA**: 99.99%+
- **Cost**: +50–80% over single-region (standby kept warm)
- **Use case**: Regulated industries, tier-1 business-critical apps
- **RTO**: 15–60 minutes (manual or automated failover)

---

#### Pattern 4: Multi-Region + Active-Active (Highest Reliability)

```text
Region A (Primary) ←─── Azure Front Door ──→ Region B (Secondary)
[App] → [DB Write] ──── bidirectional sync ──→ [DB Write]
```

- **SLA**: 99.995%+
- **Cost**: ~2× single-region
- **Use case**: Zero-downtime requirement, global user base
- **RTO**: Near-zero (automatic routing)

---

### Trade-off Decision Matrix

Help the team map each workload to the right pattern:

```text
┌────────────────────┬──────────────────────────────────────────┐
│  RTO/RPO Target    │  Recommended Pattern                     │
├────────────────────┼──────────────────────────────────────────┤
│ RTO > 4 hrs        │ Pattern 1 (Single zone) + Backup         │
│ RTO 1–4 hrs        │ Pattern 2 (Multi-zone) + Geo Backup      │
│ RTO 15–60 min      │ Pattern 3 (Active-Passive)               │
│ RTO < 15 min       │ Pattern 4 (Active-Active)                │
└────────────────────┴──────────────────────────────────────────┘
```

---

## ❓ Discussion Prompts

| Prompt                                                                        | Purpose                         |
| ----------------------------------------------------------------------------- | ------------------------------- |
| "Are any of your services currently using Availability Zones today?"          | Baseline check                  |
| "What is the business SLA you are contractually obligated to meet?"           | Drive RTO/RPO framing           |
| "What is the annual revenue impact of a 1-hour outage?"                       | Quantify HA investment ROI      |
| "Would your customers notice if the site degraded gracefully vs. went down?"  | Graceful degradation value      |
| "Are you willing to invest 30% more in compute to achieve 99.99% SLA?"       | Cost-reliability trade-off      |

---

## 💡 WAF Insights to Share

> **WAF Reliability RE:05 — Use zone-redundant services**
> When you use zone-redundant services, the platform automatically replicates resources
> across zones to provide resiliency against zone-wide failures.

> **Cost Trade-off Reality**: Zone redundancy for App Service requires a minimum of 3
> instances. If you were running 1 instance before, you'll need 3 after enabling zone
> redundancy — a 3× compute cost for the tier. But the SLA jumps from 99.95% to 99.99%.

**Composite SLA Formula** (share with the team):

```text
Composite SLA = SLA(A) × SLA(B) × SLA(C)...

Example: App Service (99.95%) × SQL Database (99.99%) × Storage (99.9%)
       = 0.9995 × 0.9999 × 0.999
       = 99.84% composite SLA
       = ~13 hours downtime/year
```

---

## 📊 Output to Capture

```markdown
## HA Architecture Assessment — [Customer Name]

### Zone Redundancy Status
| Service/Tier  | Zone Aware? | Multi-Zone? | Current SLA | Target SLA |
|---------------|-------------|-------------|-------------|------------|
|               |             |             |             |            |

### HA Pattern Selected per Workload
| Workload Name | Current Pattern | Target Pattern | Delta Cost/Month |
|---------------|-----------------|----------------|-----------------|
|               |                 |                |                 |

### HA Investment Required
- Total estimated additional monthly cost: € ___________
- Key actions:
  1. [Action] — Owner: ___ — Target date: ___
  2. ...
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                               |
| ---------------------------------------------------- | --------------------------------------------------------- |
| All production services in single zone               | One datacenter failure = full outage                      |
| App Service with Basic/Standard tier                 | Zone redundancy not available — must upgrade              |
| No load balancer health probes configured            | Failed instances receive traffic silently                 |
| Database with no read replica or failover group      | Any DB failure = application completely down              |
| "We use ZRS for storage but single-zone databases"   | Asymmetric HA — weakest link dominates the composite SLA  |

---

## 🔗 References

- [Azure Availability Zones](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Reliability guidance per service](https://learn.microsoft.com/azure/reliability/overview)
- [App Service Zone Redundancy](https://learn.microsoft.com/azure/reliability/reliability-app-service)
- [Azure SQL High Availability](https://learn.microsoft.com/azure/azure-sql/database/high-availability-sla)
- [Azure Front Door](https://learn.microsoft.com/azure/frontdoor/front-door-overview)
- [Business Continuity with Azure SQL](https://learn.microsoft.com/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview)
