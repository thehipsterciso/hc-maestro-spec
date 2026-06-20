# hc-maestro-spec

**MAESTRO-as-Code** — the first machine-readable, schema-validated, CI-automatable encoding of the [MAESTRO](https://cloudsecurityalliance.org/research/topics/ai-safety-initiative) threat framework for agentic AI systems.

**Attribution:** Thomas Jones (thehipsterciso)  
**License (spec):** CC BY 4.0  
**License (code):** Apache-2.0  
**Version:** 0.1.0 (draft)

---

## What

MAESTRO (Cloud Security Alliance, Feb 2025) is the canonical seven-layer threat framework for agentic AI systems. It names threats STRIDE misses: cognitive reasoning hijack, memory-layer persistence attacks, trust-boundary collapse across agent orchestration tiers.

No machine-executable MAESTRO implementation existed before this project. This repo is to MAESTRO what `ATLAS-latest.yaml` is to MITRE ATLAS.

## Why

- Every agentic AI project ships with no threat model
- EU AI Act Art. 9/12 enforcement begins August 2026
- OWASP ASI Top 10 for Agentic Applications (2026) references MAESTRO but provides no tooling
- A spec without a schema is a PDF. A schema without a CI gate is a suggestion.

## What's In Here

```
maestro-spec.yaml          # The threat catalog (14 threats, L3+L4)
schema/maestro-schema.json # JSON Schema for validation
mappings/
  regulatory-mapping.md    # EU AI Act × NIST × ISO × OWASP × ATLAS cross-reference
examples/
  example-findings.yaml    # Sample findings output
SPEC.md                    # Human-readable specification
NOTICE                     # Attribution requirements
```

## Quick Start

### Validate the spec

```bash
pip install pyyaml jsonschema
python -c "
import yaml, json, jsonschema, pathlib
spec = yaml.safe_load(pathlib.Path('maestro-spec.yaml').read_text())
schema = json.loads(pathlib.Path('schema/maestro-schema.json').read_text())
jsonschema.validate(spec, schema)
print('Valid')
"
```

### Add a CI gate to your agentic AI repo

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

The action posts MAESTRO threat findings as a PR review comment and uploads SARIF to GitHub Code Scanning. See [hc-maestro-action](https://github.com/thehipsterciso/hc-maestro-action) for full documentation.

## Coverage (v0.1.0)

| Layer | Name | Threats |
|-------|------|---------|
| L3 | Agent Frameworks | 7 |
| L4 | Deployment and Infrastructure | 7 |

L1+L2 (Foundation Model, Agent Core) and L5–L7 (Communication, Orchestration, Ecosystems) are planned for v0.2+.

## Attribution

If you use this spec in your tooling, documentation, or organization, the CC BY 4.0 license requires attribution:

> "MAESTRO-as-Code by Thomas Jones (thehipsterciso) — https://github.com/thehipsterciso/hc-maestro-spec"

## Governance

- **v0.1:** Thomas Jones maintains under `thehipsterciso`
- **v0.2 target:** OWASP Incubator submission, community working group
- Threat IDs are stable and permanent — deprecated threats keep their ID

## Contributing

Threat proposals: open an issue with the threat name, layer, severity, a concrete attack scenario, and at least one primary source citation (paper, CVE, regulatory text). PRs adding threats without citations will not be merged.
