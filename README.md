# Hack-an-AI-Agent-Live-When-AI-Trusts-AI-Webinar
Cybersecurity Learning Journey


````markdown
# Hack an AI Agent Live — When AI Trusts AI

![Cybersecurity](https://img.shields.io/badge/Focus-AI%20Security-red)
![Agentic AI](https://img.shields.io/badge/Topic-Agentic%20AI-blue)
![AI Governance](https://img.shields.io/badge/AI-Governance-purple)
![EC-Council](https://img.shields.io/badge/EC--Council-CyberTalks-black)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Overview

This repository documents my participation in the EC-Council CyberTalks webinar:

> **Hack an AI Agent Live: When AI Trusts AI**

**Date:** 26 August 2026  
**Speaker:** Kevin King — Director of Integrated Learning, EC-Council  
**Format:** Cybersecurity / AI Security Webinar

The session explored a modern AI security problem: **what happens when one AI agent trusts information provided by another AI agent?**

The webinar demonstrated how an attacker can introduce malicious instructions into an upstream AI system, exploit trust relationships between agents, and influence downstream agents and business actions.

This repository also documents my study of the **ADG (Adopt, Defend, Govern) AI Security Governance Framework**, which provides a structured approach for securing, governing, and responsibly deploying AI systems.

---

# 🎯 Webinar Objectives

The webinar focused on the security risks created by increasingly autonomous and interconnected AI systems.

Key concepts included:

- Agent-to-agent prompt injection
- Agentic AI security
- AI trust boundaries
- Transitive trust
- Malicious context propagation
- Prompt injection
- Tool and API trust
- AI agent identity and authorization
- Automated decision-making
- Excessive agency
- Business-impacting AI actions
- Provenance and validation
- Least privilege
- Human approval for high-impact actions

---

# 🤖 When AI Trusts AI

Traditional prompt injection often focuses on attacking a single AI system.

Agentic systems introduce a larger problem.

Consider:

```text
User / Attacker
       ↓
   Agent A
       ↓
   Agent B
       ↓
   Agent C
       ↓
Business Action
````

If Agent B trusts information received from Agent A without independently validating its origin, the attacker may be able to influence the downstream workflow.

The security problem is therefore not only:

> "Can I manipulate this AI?"

It becomes:

> "Can I manipulate one trusted component and cause another trusted component to act on my instructions?"

---

# 🔥 Agent-to-Agent Prompt Injection

A simplified attack chain can be represented as:

```text
1. Attacker introduces malicious content
              ↓
2. Upstream AI processes the content
              ↓
3. Malicious instructions become part of the context
              ↓
4. Upstream agent passes the information downstream
              ↓
5. Downstream agent trusts the message
              ↓
6. The malicious intent propagates
              ↓
7. An authorized agent uses its tools
              ↓
8. Unauthorized business action occurs
```

The important lesson is that each individual agent may appear to operate correctly.

The weakness can exist in the **trust relationship between the agents**.

---

# 🧠 Trust vs Validation

One of the most important concepts from the session was the difference between:

```text
Trust
```

and:

```text
Validation
```

An agent receiving information from another agent should not automatically assume that:

```text
Trusted Source = Trusted Instruction
```

A message can come from a legitimate AI agent while still containing malicious or manipulated content.

Therefore:

```text
Identity
   ≠
Authorization
   ≠
Integrity
   ≠
Trustworthiness
```

Each property must be evaluated independently.

---

# 🌐 Transitive Trust

Transitive trust occurs when an agent implicitly trusts information because another trusted agent passed it along.

Example:

```text
Agent A trusts external data
        ↓
Agent B trusts Agent A
        ↓
Agent C trusts Agent B
        ↓
Agent C executes an action
```

The original malicious input may disappear from the visible workflow while its influence remains.

This can create a significant security problem in multi-agent systems.

---

# 🧪 Provenance

**Provenance** answers an important question:

> Where did this information actually come from?

For AI systems, provenance should help establish:

```text
Source
  ↓
Retrieval
  ↓
Context
  ↓
Agent
  ↓
Decision
  ↓
Action
```

Without adequate provenance, downstream agents may not know whether information originated from:

* A trusted internal source
* An external website
* A user
* Another AI agent
* A compromised data source
* Previously poisoned context

---

# 💥 Automation Blast Radius

The risk increases when AI agents have permission to perform real-world actions.

For example:

```text
AI Agent
   ↓
API
   ↓
Database
   ↓
Financial System
```

or:

```text
AI Agent
   ↓
Email
   ↓
Cloud Platform
   ↓
Production System
```

The more authority an agent possesses, the greater the potential impact of a successful compromise.

This is why **least privilege and constrained tool permissions** are critical for agentic AI.

---

# 🛡️ Defensive Principles

Important defensive measures discussed in relation to agentic AI include:

## 1. Provenance Checks

Track where information originated and maintain its trust context throughout the workflow.

## 2. Least Privilege

AI agents should receive only the permissions required for their specific task.

```text
Required Permission
        ↓
Minimum Permission
        ↓
Limited Blast Radius
```

## 3. Constrained Tool Access

Tools and APIs should have:

* Explicit permissions
* Restricted capabilities
* Input validation
* Invocation controls
* Logging
* Monitoring

## 4. Independent Validation

Do not assume that an upstream agent has correctly validated information.

Downstream systems should perform their own security and integrity checks.

## 5. Human Approval

High-impact or irreversible actions should require appropriate human oversight.

Examples:

* Financial transactions
* Account deletion
* Privilege changes
* Production deployments
* Sensitive data access

---

# 🏛️ ADG Framework

## Adopt — Defend — Govern

The ADG Framework provides an enterprise operating model for AI security and responsible AI governance.

```text
                 ADG
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
     ADOPT      DEFEND     GOVERN
       │          │          │
    Deliver     Secure     Oversee
    AI safely   & Validate & Decide
```

---

# 🟢 1. ADOPT

### Execute & Deliver

ADOPT focuses on safely delivering AI capabilities and business value.

Key areas include:

* AI use-case selection
* Architecture
* Model selection
* Deployment
* AI operations
* DevSecOps
* Capability planning
* Reliability

The key question is:

> Can we deploy the AI system effectively and safely?

---

# 🔴 2. DEFEND

### Secure & Validate

DEFEND focuses on identifying and preventing harmful AI behaviour.

Key areas include:

* AI red teaming
* Threat modelling
* Security testing
* Guardrails
* Runtime monitoring
* Incident response
* Abuse resistance
* Fairness evaluation
* Agentic security

The key question is:

> Can this AI system be abused, fail dangerously, or cause harm?

---

# 🔵 3. GOVERN

### Oversee & Decide

GOVERN provides organizational oversight and accountability.

Key areas include:

* AI policies
* Risk management
* Regulatory alignment
* Decision rights
* Audit evidence
* Accountability
* Board-level reporting
* Responsible AI

The key question is:

> Should this AI system be approved, under what conditions, and who is accountable?

---

# 🏛️ AI Governance Council

A notable component of ADG is the **AI Governance Council**.

The Council helps resolve conflicts between:

```text
ADOPT
  ↕
Business Value

DEFEND
  ↕
Security & Safety
```

It can establish:

* Go / no-go criteria
* Exception policies
* Escalation processes
* Governance decisions
* Accountability boundaries

This provides a mechanism for resolving situations where business objectives and security requirements conflict.

---

# 🔍 9 Governance Surfaces

ADG defines nine areas that must be governed regardless of the underlying AI architecture.

| # | Surface       | Security Focus                          |
| - | ------------- | --------------------------------------- |
| 1 | Model         | Provenance, evaluation, drift           |
| 2 | Prompt        | Injection and instruction manipulation  |
| 3 | Context       | Poisoning, leakage, retrieval risks     |
| 4 | Tools         | API access, actions, permissions        |
| 5 | Orchestration | Workflows, loops, multi-agent behaviour |
| 6 | Identity      | Credentials and delegated authority     |
| 7 | Safety Layer  | Guardrails and policy enforcement       |
| 8 | Telemetry     | Logs, traces, monitoring and evidence   |
| 9 | Learning Loop | Feedback, retraining and drift          |

A particularly important concept for agentic AI is:

> **Tool use is a high-risk control plane.**

An AI agent that can call tools can potentially move from generating information to performing actions.

---

# ⚠️ 4 AI Harm Classes

ADG expands AI risk beyond traditional cybersecurity vulnerabilities.

## 1. Technical Harm

Examples:

* Prompt injection
* Data leakage
* Model exploitation
* Tool misuse

## 2. Societal Harm

Examples:

* Bias
* Discrimination
* Unfair outcomes
* Privacy concerns

## 3. Operational Harm

Examples:

* Incorrect decisions
* Reliability failures
* Business process failures
* Unsafe automation

## 4. Systemic Harm

Examples:

* Multi-agent failures
* Cascading failures
* Emergent behaviour
* Large-scale AI interactions

The key lesson is:

```text
AI Security ≠ Only Cybersecurity
```

AI governance must also consider safety, fairness, reliability, accountability and societal impact.

---

# ⚖️ Responsible AI

ADG embeds Responsible AI across the three pillars rather than treating it as a separate activity.

Key dimensions include:

* Fairness & non-discrimination
* Transparency & explainability
* Privacy & data protection
* Accountability
* Human oversight
* Robustness & safety
* Sustainability & societal well-being

---

# 🔐 12 Minimum Controls

ADG defines twelve minimum controls that provide an implementation baseline.

| Control | Focus                               |
| ------- | ----------------------------------- |
| MC-1    | AI System Inventory                 |
| MC-2    | Risk Classification                 |
| MC-3    | Separation of Duties                |
| MC-4    | Pre-Production Evaluation           |
| MC-5    | Change Control                      |
| MC-6    | Context Policy                      |
| MC-7    | Tool & MCP Register                 |
| MC-8    | Runtime Monitoring                  |
| MC-9    | AI Incident Response                |
| MC-10   | Periodic Governance Review          |
| MC-11   | Fairness & Bias Evaluation          |
| MC-12   | Shared Responsibility Documentation |

A major principle is that controls should produce **evidence**.

Security should not simply be:

```text
"We tested it."
```

It should be:

```text
Test
 ↓
Evidence
 ↓
Review
 ↓
Decision
 ↓
Accountability
```

---

# 🤖 Agentic AI Security

ADG provides additional governance for modern agentic architectures.

Important areas include:

* Agent authority
* Tool permissions
* MCP security
* Context management
* Agent-to-agent communication
* Multi-agent interoperability
* Circuit breakers
* Kill switches
* Forensic replay
* Human oversight

---

# 🧩 Deployment Overlays

ADG includes deployment-specific overlays such as:

* LLMOps
* Agentic Orchestration
* Agent
* Agentic Hardening
* Tools & MCP
* Context & Long-Window
* Pre/Post-Training
* Multi-Agent Interoperability
* Multi-Modal / Composite AI

These overlays allow governance to adapt to the architecture being deployed.

---

# 👤 AI Autonomy Levels

ADG identifies three autonomy tiers.

## HITL — Human-in-the-Loop

The AI recommends or drafts, but a human reviews the output before action.

```text
AI
 ↓
Human Review
 ↓
Action
```

## HOTL — Human-on-the-Loop

The AI operates within predefined boundaries while a human monitors the system and can intervene.

```text
AI
 ↓
Automated Operation
 ↓
Human Monitoring
```

## HOOTL — Human-out-of-the-Loop

The AI operates autonomously with periodic governance rather than continuous human approval.

```text
AI
 ↓
Autonomous Operation
 ↓
Periodic Governance
```

The more autonomous the system becomes, the stronger the governance and technical controls need to be.

---

# 🗺️ ADG Implementation Roadmap

ADG proposes a staged approach to maturity.

```text
Foundation
0–3 months
     ↓
Control Deployment
3–9 months
     ↓
Agentic Readiness
9–15 months
     ↓
Maturity
15–24 months
```

### Phase 1 — Foundation

* AI inventory
* System owners
* Risk classification
* Governance roles
* AI Governance Council

### Phase 2 — Control Deployment

* Release gates
* Change control
* Context policies
* Monitoring
* Adversarial testing
* Fairness evaluation

### Phase 3 — Agentic Readiness

* Agent authority statements
* Tool trust tiers
* MCP governance
* Circuit breakers
* Multi-agent controls
* Forensic replay

### Phase 4 — Maturity

* Continuous evaluation
* Persistent red teaming
* Drift governance
* Responsible AI measurement
* Board-level reporting

---

# 🔗 Relationship Between the Webinar and ADG

The webinar and ADG Framework connect particularly well around **agentic trust**.

```text
                    AI Agent
                       │
                 ┌─────┴─────┐
                 ↓           ↓
              Context      Tools
                 │           │
                 └─────┬─────┘
                       ↓
                 Orchestration
                       ↓
                  AI-to-AI Trust
                       ↓
                  Business Action
```

The webinar demonstrated why these relationships need to be secured.

The ADG Framework provides governance controls for these exact surfaces.

For example:

```text
Agent-to-Agent Trust
        ↓
Context Governance
        ↓
Identity & Authority
        ↓
Tool Controls
        ↓
Runtime Monitoring
        ↓
Incident Response
```

---

# 🧠 Key Lessons

### 1. AI agents introduce new trust boundaries

The security boundary is no longer only:

```text
User → Application
```

It can become:

```text
User
 ↓
Agent A
 ↓
Agent B
 ↓
Agent C
 ↓
Tool
 ↓
Business System
```

Every connection represents a potential trust boundary.

### 2. Trust must not replace validation

A trusted AI agent can still pass malicious or incorrect information.

### 3. Agent permissions should be limited

The less authority an agent has, the smaller the potential blast radius.

### 4. Context is part of the attack surface

AI systems consume dynamic context from:

* Users
* Documents
* APIs
* Retrieval systems
* Memory
* Other agents

That context must be governed.

### 5. Tool access is especially sensitive

An AI system capable of calling external tools can potentially move from:

```text
Generate
```

to:

```text
Act
```

That transition requires strong authorization and monitoring.

### 6. Security needs evidence

AI governance should produce measurable evidence that systems were:

* Tested
* Approved
* Monitored
* Reviewed
* Controlled
* Audited

---

# 🛡️ Security Mindset

The central lesson I took from this webinar is:

> **AI security is not only about securing the model. It is about securing the entire chain of trust around the model.**

That includes:

```text
Model
Prompt
Context
Identity
Tools
Orchestration
Agents
APIs
Data
Telemetry
Governance
Human Oversight
```

---

# 📚 Knowledge Areas

This learning experience strengthened my understanding of:

* Artificial Intelligence Security
* Agentic AI
* AI Governance
* Prompt Injection
* Agent-to-Agent Attacks
* Multi-Agent Security
* Trust Boundaries
* Context Security
* AI Red Teaming
* AI Threat Modeling
* Tool Security
* MCP Security
* Responsible AI
* AI Risk Management
* Least Privilege
* Runtime Monitoring
* Incident Response
* Security Governance

---

# 🏆 Achievement

**Event:** Hack an AI Agent Live — When AI Trusts AI
**Provider:** EC-Council CyberTalks
**Date:** 26 August 2026
**Status:** ✅ Participated

I received a **Certificate of Participation** for attending the webinar.

---


# ⚠️ Disclaimer

This repository is for educational and professional development purposes.

The security concepts discussed here should only be applied to AI systems, applications, agents, APIs, and infrastructure that you own or have explicit authorization to test.

No unauthorized systems should be targeted.

---

LinkedIn: [https://www.linkedin.com/feed/update/urn:li:activity:7499029617559728128/]

X: [https://x.com/charisma1385/status/2093259200176533556]

---

#CyberSecurity #AISecurity #ArtificialIntelligence #AgenticAI #AIGovernance #AIThreats #AIThreatModeling #PromptInjection #AgenticSecurity #MultiAgentSystems #AIredTeaming #EthicalHacking #CyberDefense #InfoSec #InformationSecurity #ResponsibleAI #AITrust #TrustBoundaries #MCP #ModelContextProtocol #LLMSecurity #GenAI #MachineLearning #CloudSecurity #ApplicationSecurity #ThreatIntelligence #IncidentResponse #LeastPrivilege #ECcouncil #CyberTalks #ContinuousLearning #CybersecurityJourney


