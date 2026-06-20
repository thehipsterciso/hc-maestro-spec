# MAESTRO-as-Code Specification v0.1.0

**Attribution:** Thomas Jones (thehipsterciso) — https://github.com/thehipsterciso/hc-maestro-spec  
**License (spec and documentation):** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)  
**License (schema and code):** Apache-2.0  
**Released:** 2026-06-20  
**Status:** Draft

---

## What Is This

MAESTRO (Multi-Agent Environment Safety and Threat Response Orchestration) is a seven-layer threat framework for agentic AI systems, published by the Cloud Security Alliance in February 2025. It names threats that STRIDE misses for agentic systems: emergent behaviors not predicted by individual components, cognitive reasoning hijack, and trust-boundary collapse across orchestration layers.

**No machine-executable implementation of MAESTRO existed before this project.**

hc-maestro-spec is the first machine-readable, schema-validated, CI-automatable encoding of the MAESTRO threat framework. It is to MAESTRO what `ATLAS-latest.yaml` is to MITRE ATLAS.

The companion [hc-maestro-action](https://github.com/thehipsterciso/hc-maestro-action) uses this spec to threat-model every PR contribution to an agentic AI repository.

---

## Scope: v0.1.0

**v0.1.0 covers MAESTRO layers 3 and 4:**

| Layer | Name | Scope |
|-------|------|-------|
| **L3** | Agent Frameworks | Development toolkits, agent runtimes, framework libraries, agent core logic |
| **L4** | Deployment and Infrastructure | Container images, IaC, sandbox environments, service accounts, credential management, audit logging |

**Rationale for L3+L4 first:** These are the layers where CI tooling can make the most concrete assertions from a git diff. Layer 3 threats (prompt injection, memory injection, unbounded loops) leave direct code-level evidence. Layer 4 threats (credential exposure, insecure defaults, sandbox configuration) are visible in deployment files. Higher layers (L1 foundation model, L2 agent core, L5–L7 communication and orchestration) require runtime observation and are planned for v0.2+.

---

## Threat ID Format

```
MAESTRO-L{layer}-{number:03d}
```

Examples: `MAESTRO-L3-001`, `MAESTRO-L4-007`

The layer prefix is load-bearing — tooling can filter by layer without parsing the full entry. The three-digit suffix is stable: once assigned, a threat ID never changes. Deprecated threats retain their ID with `status: deprecated`.

---

## Threat Catalog (v0.1.0)

### Layer 3 — Agent Frameworks

| ID | Name | Severity | STRIDE |
|----|------|----------|--------|
| MAESTRO-L3-001 | Prompt Injection via Untrusted Input | High | S, T |
| MAESTRO-L3-002 | Framework Supply Chain Compromise | High | T |
| MAESTRO-L3-003 | Persistent Memory Injection (Zombie Agent) | **Critical** | T, E |
| MAESTRO-L3-004 | Tool Scope Expansion via Composition | High | E |
| MAESTRO-L3-005 | Safety Constraint Modification via Self-Update | **Critical** | T, E |
| MAESTRO-L3-006 | Unbounded Tool Execution Loop | Medium | D |
| MAESTRO-L3-007 | Privileged Context Leakage via Agent Output | High | I |

### Layer 4 — Deployment and Infrastructure

| ID | Name | Severity | STRIDE |
|----|------|----------|--------|
| MAESTRO-L4-001 | Sandbox Escape via Shared Kernel | High | E |
| MAESTRO-L4-002 | Agent Credential Exposure | High | I, S |
| MAESTRO-L4-003 | Audit Trail Tampering via Write-Scope Overlap | **Critical** | T, R |
| MAESTRO-L4-004 | Resource Exhaustion via Unbounded Inference | Medium | D |
| MAESTRO-L4-005 | Excessive Agent Service Account Permissions | High | E |
| MAESTRO-L4-006 | Insecure Default Deployment Configuration | Medium | S, E |
| MAESTRO-L4-007 | Agent Rollback Path Corruption | **Critical** | T |

---

## Threat Entry Schema

Each threat entry in `maestro-spec.yaml` contains the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Stable identifier (`MAESTRO-L{n}-{nnn}`) |
| `name` | string | ✅ | Human-readable threat name |
| `layer` | integer | ✅ | MAESTRO layer (1–7) |
| `status` | enum | ✅ | `active`, `deprecated`, or `draft` |
| `severity` | enum | ✅ | `critical`, `high`, `medium`, `low`, `informational` |
| `stride` | array | ✅ | STRIDE categories: `S`, `T`, `R`, `I`, `D`, `E` |
| `description` | string | ✅ | Threat description |
| `attack_scenarios` | array | — | Concrete attack scenario narratives |
| `affected_artifact_types` | array | ✅ | File/artifact types this threat applies to |
| `detection_indicators` | array | ✅ | How to detect this threat (code pattern, architectural, etc.) |
| `atlas_techniques` | array | — | MITRE ATLAS technique IDs and names |
| `owasp_asi_ids` | array | — | OWASP Agentic Security Initiative IDs |
| `eu_ai_act_articles` | array | — | EU AI Act article references |
| `nist_ai_rmf` | array | — | NIST AI RMF function.category references |
| `iso_27090_clauses` | array | — | ISO 27090 clause references |
| `mitigations` | array | ✅ | Specific, actionable mitigations |
| `references` | array | — | Authoritative sources (arxiv, CVE, etc.) |

The full schema is in [`schema/maestro-schema.json`](schema/maestro-schema.json).

---

## Regulatory Mappings

v0.1.0 includes mappings to:

- **EU AI Act** — Articles 9, 12, 13, 14, 15, 17 (enforcement begins August 2026)
- **NIST AI RMF** — GOVERN, MAP, MEASURE, and MANAGE functions
- **ISO/IEC 27090** — AI cybersecurity clauses 8.x, 9.x, 10.x
- **OWASP Agentic Security Initiative (ASI)** — Top 10 for Agentic Applications (2026)
- **MITRE ATLAS** — technique IDs (AML.T0051, AML.T0010, AML.T0012, AML.T0057)
- **STRIDE** — per-threat threat category classification

See [`mappings/regulatory-mapping.md`](mappings/regulatory-mapping.md) for the full cross-reference table.

---

## Using This Spec

### Validate a custom spec file

```bash
pip install jsonschema pyyaml
python -c "
import yaml, json, jsonschema, pathlib
spec = yaml.safe_load(pathlib.Path('maestro-spec.yaml').read_text())
schema = json.loads(pathlib.Path('schema/maestro-schema.json').read_text())
jsonschema.validate(spec, schema)
print('Valid')
"
```

### Run the CI gate on your repo

```yaml
# .github/workflows/maestro.yml
name: MAESTRO Threat Model

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write
  security-events: write

jobs:
  threat-model:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: thehipsterciso/hc-maestro-action@v0.1
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          fail-on-severity: high
```

---

## Attribution Requirements (CC BY 4.0)

Any use of this specification, in whole or in part, must include the following attribution:

> "MAESTRO-as-Code by Thomas Jones (thehipsterciso) — https://github.com/thehipsterciso/hc-maestro-spec"

This applies to: blog posts, presentations, tooling, derived specifications, regulatory mappings, and any other use of the threat catalog content.

---

## Versioning and Governance

**v0.1 (current):** Thomas Jones maintains the spec under the `thehipsterciso` GitHub organization.

**v0.2 target:** OWASP Incubator submission. Adds L1+L2 threats (foundation model and agent core). Governance transitions to community-maintained with a defined working group.

**ID stability guarantee:** Threat IDs are never reused or renumbered. Deprecated threats retain their ID with `status: deprecated` and a `deprecated_in` version field added.

**Change process:** New threat proposals via GitHub Issues using the threat proposal template. Severity and regulatory mapping changes require citation of a primary source (paper, CVE, regulatory guidance).

---

## Relationship to MAESTRO (CSA)

The Cloud Security Alliance MAESTRO framework (February 2025) is the conceptual foundation for this project. hc-maestro-spec is an independent, machine-executable implementation of that framework. It is not affiliated with or endorsed by the Cloud Security Alliance.

MAESTRO (CSA) is referenced throughout this spec. The seven-layer structure, threat naming conventions, and layer definitions are derived from the CSA publication. The specific threat entries, schemas, regulatory mappings, and tooling in this repository are original work by Thomas Jones.
