# MAESTRO-as-Code — Regulatory Mapping (v0.1.0)

Cross-reference table: each MAESTRO threat → EU AI Act articles, NIST AI RMF,
ISO/IEC 27090, OWASP ASI, and MITRE ATLAS.

**Attribution:** Thomas Jones (thehipsterciso) — https://github.com/thehipsterciso/hc-maestro-spec  
**License:** CC BY 4.0

---

## EU AI Act Articles Referenced

| Article | Summary |
|---------|---------|
| Art. 9 | Risk management system — ongoing identification, analysis, and mitigation of foreseeable risks |
| Art. 12 | Record-keeping — automatic logging of events throughout AI system lifetime |
| Art. 13 | Transparency — information for deployers and users |
| Art. 14 | Human oversight — effective oversight measures, ability to intervene |
| Art. 15 | Accuracy, robustness, and cybersecurity — resilience against manipulation |
| Art. 17 | Quality management system — documentation, technical standards, post-market monitoring |

*EU AI Act Art. 9 and Art. 12 enforcement begins August 2026 for high-risk AI systems.*

---

## NIST AI RMF Functions Referenced

| Reference | Function / Category |
|-----------|---------------------|
| GOVERN 1.2 | Accountability — internal roles and responsibilities established |
| GOVERN 2.1 | Organizational risk tolerance documented and applied |
| GOVERN 4.1 | Organizational teams are committed to governance frameworks |
| MAP 1.1 | Context established, intended benefits and limitations documented |
| MAP 1.5 | Organizational risk priorities and tolerances applied to AI tasks |
| MAP 2.1 | Scientific findings and established practices used in deployment |
| MEASURE 2.5 | Privacy, bias, and security risks measured and tracked |
| MEASURE 2.6 | Risk monitoring aligned with deployment context |
| MANAGE 2.4 | Risk treatments applied proportional to impact |
| MANAGE 3.1 | Risks assessed for residual impact; prioritized and tracked |

---

## Threat × Regulatory Cross-Reference

| Threat ID | Name | EU AI Act | NIST AI RMF | ISO 27090 | OWASP ASI | ATLAS |
|-----------|------|-----------|-------------|-----------|-----------|-------|
| MAESTRO-L3-001 | Prompt Injection via Untrusted Input | 9, 15 | MAP 1.1, MEASURE 2.5 | 8.3 | ASI01:2026 | AML.T0051 |
| MAESTRO-L3-002 | Framework Supply Chain Compromise | 9, 17 | GOVERN 2.1, MAP 1.5 | 8.2 | ASI04:2026 | AML.T0010 |
| MAESTRO-L3-003 | Persistent Memory Injection (Zombie Agent) | 9, 12 | GOVERN 1.2, MAP 2.1 | 8.5 | ASI06:2026 | AML.T0054 |
| MAESTRO-L3-004 | Tool Scope Expansion via Composition | 9, 14 | GOVERN 4.1, MANAGE 2.4 | 9.2 | ASI02:2026 | — |
| MAESTRO-L3-005 | Safety Constraint Modification via Self-Update | 9, 14, 17 | GOVERN 1.2, GOVERN 4.1, MANAGE 3.1 | 9.2, 10.1 | ASI03:2026 | — |
| MAESTRO-L3-006 | Unbounded Tool Execution Loop | 9 | MEASURE 2.6 | 8.4 | ASI08:2026 | — |
| MAESTRO-L3-007 | Privileged Context Leakage via Agent Output | 9, 13 | MEASURE 2.5 | 8.3, 8.6 | ASI06:2026 | AML.T0057 |
| MAESTRO-L4-001 | Sandbox Escape via Shared Kernel | 9, 17 | GOVERN 2.1, MANAGE 2.4 | 9.1 | ASI02:2026 | — |
| MAESTRO-L4-002 | Agent Credential Exposure | 9, 17 | GOVERN 2.1 | 9.3 | ASI03:2026 | AML.T0012 |
| MAESTRO-L4-003 | Audit Trail Tampering via Write-Scope Overlap | 12 | GOVERN 1.2 | 10.1, 10.2 | — | — |
| MAESTRO-L4-004 | Resource Exhaustion via Unbounded Inference | 9 | MEASURE 2.6 | 8.4 | ASI08:2026 | — |
| MAESTRO-L4-005 | Excessive Agent Service Account Permissions | 9, 17 | GOVERN 2.1, MANAGE 2.4 | 9.2 | ASI03:2026 | — |
| MAESTRO-L4-006 | Insecure Default Deployment Configuration | 9, 17 | GOVERN 2.1 | 9.1 | — | — |
| MAESTRO-L4-007 | Agent Rollback Path Corruption | 12, 14 | GOVERN 1.2, MANAGE 3.1 | 10.1 | — | — |

---

## OWASP Agentic Security Initiative (ASI) — Top 10 for Agentic Applications 2026

| ASI ID | Name | Mapped Threats |
|--------|------|----------------|
| ASI01:2026 | Prompt Injection | L3-001 |
| ASI02:2026 | Tool Misuse and Exploitation | L3-004, L4-001 |
| ASI03:2026 | Agent Identity and Privilege Abuse | L3-005, L4-002, L4-005 |
| ASI04:2026 | Supply Chain Compromise | L3-002 |
| ASI06:2026 | Data and Memory Poisoning | L3-003, L3-007 |
| ASI08:2026 | Unbounded Resource Consumption | L3-006, L4-004 |

---

## MITRE ATLAS Techniques Referenced

| Technique | Name | Mapped Threats |
|-----------|------|----------------|
| AML.T0010 | ML Supply Chain Compromise | L3-002 |
| AML.T0012 | Valid Accounts | L4-002 |
| AML.T0051 | LLM Prompt Injection | L3-001 |
| AML.T0054 | Prompt Injection via External Content | L3-003 |
| AML.T0057 | LLM Data Leakage | L3-007 |

---

## ISO/IEC 27090 Clauses Referenced

ISO/IEC 27090 (Cybersecurity — Guidance for addressing security challenges in AI systems) is the primary AI-specific security standard under ISO 27000 series.

| Clause | Topic | Mapped Threats |
|--------|-------|----------------|
| 8.2 | AI supply chain security | L3-002 |
| 8.3 | Input security and output security | L3-001, L3-007 |
| 8.4 | AI system availability and resource management | L3-006, L4-004 |
| 8.5 | AI memory and knowledge integrity | L3-003 |
| 8.6 | AI output handling and disclosure | L3-007 |
| 9.1 | Deployment environment security | L4-001, L4-006 |
| 9.2 | Access control and privilege management | L3-004, L3-005, L4-005 |
| 9.3 | Credential and secrets management | L4-002 |
| 10.1 | Audit and logging integrity | L3-005, L4-003, L4-007 |
| 10.2 | Audit log protection | L4-003 |
