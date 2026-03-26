# Session A — Current Architecture Assessment (Whiteboard)

> **Workshop**: Xtra Workshop — Azure ADS | **Session**: A of H
> **Pillar Focus**: All WAF Pillars (baseline) | **Duration**: 60 minutes

---

## 🎯 Objective

Collaboratively draw and document the **current-state architecture** on the whiteboard.
Capture all workload tiers, integration points, data flows, dependencies, and known risks.
This session is the foundation for all reliability and cost discussions that follow.

---

## ⏱ Duration & Flow

| Phase                           | Time    |
| ------------------------------- | ------- |
| Opening & context setting       | 5 min   |
| Whiteboard drawing (live)       | 20 min  |
| Dependency & flow mapping       | 15 min  |
| Risk & pain point identification| 15 min  |
| Capture & summary               | 5 min   |

---

## 👥 Participants

| Role                  | Participation Level |
| --------------------- | ------------------- |
| Customer Architect    | **Lead** — draws    |
| Engineering Leads     | Active contributor  |
| Operations/SRE        | Active contributor  |
| Finance / FinOps      | Observer            |
| Facilitator           | Guide & prompt      |
| Scribe                | Capture output      |

---

## 📋 Pre-Work

Before this session, ask the customer to:

- Bring any existing architecture diagrams (printed or on laptop)
- List all Azure subscriptions and resource groups in use
- Identify the top 3–5 critical business workloads
- Note any recent incidents or pain points

---

## 🗺 Whiteboard Layout

Draw the following sections on the whiteboard before participants arrive:

```text
┌──────────────────────────────────────────────────────────────────────┐
│   CURRENT STATE ARCHITECTURE                                          │
│                                                                       │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │
│  │   USERS /   │───>│   FRONTEND  │───>│   BACKEND   │              │
│  │  CLIENTS    │    │   (tier 1)  │    │   (tier 2)  │              │
│  └─────────────┘    └─────────────┘    └─────────────┘              │
│                                               │                       │
│                                        ┌──────▼──────┐              │
│                                        │   DATA      │              │
│                                        │  (tier 3)   │              │
│                                        └─────────────┘              │
│                                                                       │
│  INTEGRATION POINTS:          KNOWN RISKS / PAIN POINTS:             │
│  [ ]                          [ ]                                     │
│  [ ]                          [ ]                                     │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Facilitation Guide

### Step 1: Set the Scene (5 min)

Say to the room:

> "The goal of this first session is to make sure we all share the same understanding
> of how your architecture looks today — not how it should look. There are no wrong answers.
> We're building a baseline we can then improve."

Ask the **Customer Architect** to walk up to the whiteboard and draw:

1. The outer boundary: users/clients on the left, data on the right
2. The main application tiers (frontend, API, backend, workers, etc.)
3. Network boundaries (VNets, subnets, NSGs, firewalls)

### Step 2: Add Integration Points (15 min)

Prompt the team to identify:

- External systems (on-premises, SaaS, third-party APIs)
- Internal shared services (identity, DNS, monitoring)
- Message queues or event buses
- CDN / WAF / DDoS protection layers

Draw arrows for each integration with:
- Direction of data flow (→)
- Protocol (HTTPS, AMQP, TCP, etc.)
- Criticality rating (H/M/L)

### Step 3: Mark Single Points of Failure (10 min)

Go through each component and ask:

> "If this component goes down, what breaks?"

Mark each **single point of failure** with a ⚡ on the whiteboard.
This list will feed directly into Session B (Reliability Principles).

### Step 4: Capture Known Pain Points (10 min)

Use sticky notes or a designated box on the whiteboard. Ask:

> "What keeps you up at night? What's the one thing in this architecture
> you wish you could change tomorrow if budget wasn't a constraint?"

Capture verbatim. Do not filter or dismiss any response.

---

## ❓ Discussion Prompts

Use these to drive deeper conversation:

| Prompt                                                                     | Purpose                           |
| -------------------------------------------------------------------------- | --------------------------------- |
| "How many Availability Zones are you deployed in today?"                   | Reveals HA gaps                   |
| "What is your current deployment process — manual or automated?"           | CI/CD and IaC maturity            |
| "When was the last time this architecture diagram was updated?"            | Signals documentation hygiene     |
| "What is the most complex integration in your environment?"                | Identifies fragility               |
| "If your primary region goes down, what is the business impact in minutes?"| Seeds DR discussion for Session D |
| "Which component has the most unplanned downtime historically?"            | Focus area for Session B          |

---

## 💡 WAF Insights to Share

> **WAF Reliability — Design for Failure**
> Every component will eventually fail. Systems should be designed to handle failures
> gracefully. Identify your failure domains now so we can design recovery strategies later.

> **WAF Cost Optimization — Understand Your Spend Profile**
> You can't optimize what you don't understand. This whiteboard is also the first step
> in cost visibility — each component on this board has a cost associated with it.

Key Azure concepts to introduce if not already known:

- **Availability Zones** — physically separate datacenters within a region (3 per region)
- **Availability Sets** — fault and update domain separation for VMs
- **Region Pairs** — geo-redundant region pairing for DR scenarios
- **Service-level SLAs** — composite SLA formula for dependent services

---

## 📊 Output to Capture

At the end of this session, photograph the whiteboard and ensure the scribe captures:

```markdown
## Current Architecture Summary — [Customer Name]

### Workload Tiers
| Tier       | Azure Service Used | Region | Zone-Aware? | SLA     |
|------------|--------------------|--------|-------------|---------|
| Frontend   |                    |        | Yes / No    |         |
| API Layer  |                    |        | Yes / No    |         |
| Backend    |                    |        | Yes / No    |         |
| Database   |                    |        | Yes / No    |         |
| ...        |                    |        |             |         |

### Single Points of Failure Identified
1. [Component] — [Impact if fails]
2. ...

### Known Pain Points / Risks
1. [Pain point] — [Owner / who raised it]
2. ...

### Integration Points
- [System A] → [System B] via [Protocol] — Criticality: H/M/L
- ...
```

---

## 🚨 Red Flags to Watch For

| Signal                                               | Implication                                              |
| ---------------------------------------------------- | -------------------------------------------------------- |
| No architecture diagram exists                       | Ad-hoc infrastructure, high operational risk             |
| All tiers in single region, single zone              | High blast radius for outages                            |
| Manual deployments (no IaC or CI/CD)                 | Slow recovery, configuration drift risk                  |
| No mention of monitoring or alerting                 | Blind spots — reliability issues go undetected           |
| "We've never tested our DR plan"                     | DR plan is theoretical — needs validation                |
| Resources deployed directly in Production by devs   | Governance and cost control gaps                         |

---

## 🔗 References

- [Azure Architecture Center — Application Architecture Guide](https://learn.microsoft.com/azure/architecture/guide/)
- [Azure Regions and Availability Zones](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [WAF Reliability — Design Principles](https://learn.microsoft.com/azure/well-architected/reliability/principles)
- [Composite SLA Calculator](https://learn.microsoft.com/azure/well-architected/reliability/metrics)
