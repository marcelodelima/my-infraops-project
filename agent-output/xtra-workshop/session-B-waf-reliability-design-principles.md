# Session B — WAF Reliability Pillar: Design Principles

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: B of H
> **Pillar Focus**: 🛡️ WAF Reliability | **Duration**: 60 minutes

---

## 🎯 Objective

Introduce the **5 WAF Reliability Design Principles** and score the current workload
against each principle using a structured whiteboard exercise.
Identify the **top 3–5 improvement areas** that will drive the day's action plan.

---

## ⏱ Duration & Flow

| Phase                                    | Time   |
| ---------------------------------------- | ------ |
| Introduction to WAF Reliability Pillar   | 10 min |
| Principle-by-principle assessment        | 30 min |
| Scoring & prioritization                 | 10 min |
| Gap analysis & output capture            | 10 min |

---

## 👥 Participants

| Role                  | Participation Level  |
| --------------------- | -------------------- |
| Customer Architect    | **Active**           |
| Engineering Leads     | **Active**           |
| Operations/SRE        | **Lead on scoring**  |
| Finance / FinOps      | Observer             |
| Facilitator           | Guide & educate      |

---

## 📋 Pre-Work

- Outputs from Session A (architecture diagram, SPOFs, pain points)
- Incident history / postmortem records (if available)
- Current monitoring toolset list

---

## 🗺 Whiteboard Layout

Draw 5 columns — one per WAF Reliability principle:

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│   WAF RELIABILITY ASSESSMENT                                                  │
│                                                                               │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┬─────────────┐ │
│  │  DESIGN FOR  │  RESILIENCY  │ OBSERVABILITY│  CONTINUOUS  │  CAPACITY   │ │
│  │   FAILURE    │  PATTERNS    │              │  VALIDATION  │  PLANNING   │ │
│  ├──────────────┼──────────────┼──────────────┼──────────────┼─────────────┤ │
│  │ Current: /5  │ Current: /5  │ Current: /5  │ Current: /5  │Current: /5  │ │
│  │              │              │              │              │             │ │
│  │ [findings]   │ [findings]   │ [findings]   │ [findings]   │ [findings]  │ │
│  │              │              │              │              │             │ │
│  │ Gaps:        │ Gaps:        │ Gaps:        │ Gaps:        │ Gaps:       │ │
│  └──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘ │
│                                                                               │
│  PRIORITY IMPROVEMENT AREAS:                                                  │
│  #1: ________________   #2: ________________   #3: ________________          │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Introduction (10 min)

Briefly explain the 5 WAF Reliability Design Principles:

| # | Principle               | In Plain English                                                     |
| - | ----------------------- | -------------------------------------------------------------------- |
| 1 | **Design for Failure**  | Assume everything will fail. Build accordingly.                      |
| 2 | **Resiliency Patterns** | Use circuit breakers, retries, bulkheads, graceful degradation       |
| 3 | **Observability**       | Instrument everything — logs, metrics, traces, health probes         |
| 4 | **Continuous Validation** | Regularly test failure modes (chaos engineering, DR drills)        |
| 5 | **Capacity Planning**   | Scale proactively, not reactively. Define demand forecasts.          |

---

### Assessment Exercise (30 min)

For each principle, guide the team through a **1–5 scoring exercise**:

| Score | Description                                                      |
| ----- | ---------------------------------------------------------------- |
| 1     | No awareness or implementation                                   |
| 2     | Ad-hoc / partial implementation, not consistent                  |
| 3     | Implemented for some workloads, not all                          |
| 4     | Consistently implemented, documented                             |
| 5     | Fully implemented, automated, regularly validated                |

#### Principle 1: Design for Failure

Ask:

- "If your primary database fails, what happens automatically?"
- "Are your application retry policies documented and tested?"
- "Are circuit breakers implemented in any service-to-service calls?"

Common findings:

- No retry logic in API calls to third-party services
- Single-region deployments without automatic failover
- Databases without read replicas or failover groups

**Azure Patterns to Introduce**:

- Azure SQL Failover Groups
- Azure Load Balancer health probes + backend pool failover
- Azure Service Bus dead-letter queues
- Azure Front Door for global failover

---

#### Principle 2: Resiliency Patterns

Ask:

- "Do you implement circuit breakers between microservices or API layers?"
- "What happens when a downstream dependency is slow or unavailable?"
- "Is there a bulkhead pattern to isolate failures?"

Common findings:

- Cascading failures in microservice chains
- No graceful degradation (site goes fully down vs. partial functionality)
- Missing timeout configurations on HTTP clients

**Azure Patterns to Introduce**:

- Azure API Management — retry and circuit breaker policies
- Azure Service Bus / Event Grid for decoupled async communication
- Azure Cache for Redis — cache-aside pattern for resiliency
- APIM — backend health probes and failover routing

---

#### Principle 3: Observability

Ask:

- "Do you have end-to-end distributed tracing?"
- "How quickly do you typically detect a production issue — seconds, minutes, hours?"
- "Are SLO / error budget dashboards visible to the team?"

Common findings:

- Logs exist but no structured querying (no Log Analytics workspace)
- No correlation IDs for cross-service tracing
- Alerts configured but no on-call rotation or runbooks

**Azure Services to Introduce**:

- Azure Monitor + Log Analytics Workspace
- Application Insights (APM, distributed tracing, availability tests)
- Azure Monitor Workbooks for custom dashboards
- Azure Alert Rules with Action Groups (PagerDuty, Teams, email)

---

#### Principle 4: Continuous Validation

Ask:

- "When did you last run a DR drill?"
- "Have you done any chaos engineering or fault injection testing?"
- "Are availability tests (synthetic monitoring) running in production?"

Common findings:

- DR plan written but never tested
- No availability tests for critical endpoints
- Post-mortem process is informal or non-existent

**Azure Services to Introduce**:

- Application Insights Availability Tests
- Azure Chaos Studio (fault injection)
- Azure Site Recovery drill capabilities

---

#### Principle 5: Capacity Planning

Ask:

- "Do you have auto-scaling configured for your compute tiers?"
- "How do you handle seasonal or campaign-driven traffic spikes?"
- "What is your over-provisioning buffer today?"

Common findings:

- Manual scaling — operations team scales up reactively after incidents
- Fixed VM sizes with no autoscale rules
- No load testing before major releases

**Azure Services to Introduce**:

- Azure Virtual Machine Scale Sets (VMSS) — autoscale rules
- Azure App Service Autoscale
- Azure Load Testing service
- Azure Monitor Autoscale

---

### Scoring & Prioritization (10 min)

Plot the scores in a simple radar chart or table:

```text
  RADAR CHART - Reliability Score
  (Plot team's scores for visual impact)

  Design for Failure      [===       ] 3/5
  Resiliency Patterns     [==        ] 2/5
  Observability           [====      ] 4/5
  Continuous Validation   [=         ] 1/5
  Capacity Planning       [===       ] 3/5
                           TOTAL: 13/25 (52%)
```

Prioritize the **lowest scoring + highest business impact** areas.

---

## ❓ Discussion Prompts

| Prompt                                                                      | Purpose                           |
| --------------------------------------------------------------------------- | --------------------------------- |
| "What is your current MTTR (mean time to recover) for a P1 incident?"       | Establishes baseline              |
| "Do you have documented runbooks for your top 5 failure scenarios?"         | Operational readiness             |
| "If I simulate a database failover right now, what would break?"            | Tests failure assumptions          |
| "Which services have the most alerts that teams currently ignore (noise)?"  | Observability hygiene             |
| "What would a 1-hour outage cost the business in revenue or reputation?"    | Connects reliability to business  |

---

## 💡 WAF Insights to Share

> **Cost-Reliability Trade-off**: Higher reliability generally costs more.
> The goal is not maximum reliability everywhere — it's **right-sized reliability**
> for each workload tier. A front-office transaction API needs 99.99%.
> A batch reporting job may accept 99.5%.

| Availability Target | Max Downtime / Month | Typical Architecture Cost Multiplier |
| ------------------- | -------------------- | ------------------------------------- |
| 99.0%               | ~7.3 hours           | Baseline                              |
| 99.5%               | ~3.6 hours           | +10–20%                               |
| 99.9%               | ~44 minutes          | +30–50%                               |
| 99.95%              | ~22 minutes          | +50–80%                               |
| 99.99%              | ~4.4 minutes         | +100–150%                             |

---

## 📊 Output to Capture

```markdown
## WAF Reliability Assessment — [Customer Name]

### Scores
| Principle              | Score (1-5) | Top Gap                        |
|------------------------|-------------|--------------------------------|
| Design for Failure     |             |                                |
| Resiliency Patterns    |             |                                |
| Observability          |             |                                |
| Continuous Validation  |             |                                |
| Capacity Planning      |             |                                |

### Priority Improvement Areas
1. [Principle] — [Specific gap] — [Business impact]
2. [Principle] — [Specific gap] — [Business impact]
3. [Principle] — [Specific gap] — [Business impact]

### Quick Wins (can be done in < 2 weeks)
- [ ] [Action item]
- [ ] [Action item]
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                          |
| ---------------------------------------------------- | ---------------------------------------------------- |
| Score < 2 on Observability                           | Blind operations — incidents detected by customers   |
| Score 1 on Continuous Validation                     | DR plan is theoretical — high risk of failed recovery|
| No circuit breakers in microservice calls            | Single slow dependency can cascade to full outage    |
| Manual on-call with no runbooks                      | Long MTTR — reliability incidents become costly      |

---

## 🔗 References

- [WAF Reliability Pillar Overview](https://learn.microsoft.com/azure/well-architected/reliability/)
- [WAF Reliability Design Principles](https://learn.microsoft.com/azure/well-architected/reliability/principles)
- [WAF Assessment Tool](https://learn.microsoft.com/assessments/azure-architecture-review/)
- [Azure Chaos Studio](https://learn.microsoft.com/azure/chaos-studio/chaos-studio-overview)
- [Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview)
- [Azure Monitor Alerting](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)
