# Changelog

All notable changes to hc-maestro-spec are documented here.

Threat IDs are stable — once assigned, they are never reused or renumbered.
Deprecated threats retain their ID with `status: deprecated`.

---

## [0.1.0] — 2026-06-20

Initial release.

### Added

**Layer 3 — Agent Frameworks (7 threats):**
- MAESTRO-L3-001: Prompt Injection via Untrusted Input
- MAESTRO-L3-002: Framework Supply Chain Compromise
- MAESTRO-L3-003: Persistent Memory Injection (Zombie Agent)
- MAESTRO-L3-004: Tool Scope Expansion via Composition
- MAESTRO-L3-005: Safety Constraint Modification via Self-Update
- MAESTRO-L3-006: Unbounded Tool Execution Loop
- MAESTRO-L3-007: Privileged Context Leakage via Agent Output

**Layer 4 — Deployment and Infrastructure (7 threats):**
- MAESTRO-L4-001: Sandbox Escape via Shared Kernel
- MAESTRO-L4-002: Agent Credential Exposure
- MAESTRO-L4-003: Audit Trail Tampering via Write-Scope Overlap
- MAESTRO-L4-004: Resource Exhaustion via Unbounded Inference
- MAESTRO-L4-005: Excessive Agent Service Account Permissions
- MAESTRO-L4-006: Insecure Default Deployment Configuration
- MAESTRO-L4-007: Agent Rollback Path Corruption

**Schema:**
- `schema/maestro-schema.json` — JSON Schema (draft/2020-12) for spec validation

**Regulatory mappings:**
- EU AI Act articles 9, 12, 13, 14, 15, 17
- NIST AI RMF GOVERN, MAP, MEASURE, MANAGE functions
- ISO/IEC 27090 clauses 8.x, 9.x, 10.x
- OWASP Agentic Security Initiative Top 10 (2026): ASI01, ASI02, ASI03, ASI04, ASI06, ASI08
- MITRE ATLAS: AML.T0010, AML.T0012, AML.T0051, AML.T0054, AML.T0057

---

## Planned

**[0.2.0]** — OWASP Incubator submission
- Layer 1: Foundation Model threats
- Layer 2: Agent Core threats
- Governance transition to community working group
- OWASP Incubator project application

**[1.0.0]** — Stable release
- Full seven-layer coverage (L1–L7)
- Monthly update cadence (aligned with MITRE ATLAS)
- Machine-readable changelog in YAML for automated tooling
