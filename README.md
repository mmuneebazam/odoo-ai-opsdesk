# Odoo AI OpsDesk

An Odoo 19 support-operations addon for explainable ticket triage.

## Capabilities
- Deterministic ticket categorization (security, incident, billing, access, general).
- Transparent priority score with visible contributing reasons.
- SLA deadline risk indicators.
- Support-team recommendation by category.
- Similar open-ticket hints.
- Agent-reviewed response drafts.

## Important scope
This version uses local, deterministic rules. It does not call an external LLM, claim to detect fraud or incidents with certainty, send replies, or close tickets automatically. Scores are heuristics, not probabilities.

## Installation
Copy `opsdesk_triage` into an Odoo addons path, restart Odoo, update the Apps list, and install **OpsDesk Triage**. Validate on a disposable Odoo 19 database before production use.

## Tests
Run with an Odoo 19 test database:
```bash
odoo-bin -d opsdesk_test -i opsdesk_triage --test-enable --stop-after-init
```
Static syntax check:
```bash
python -m compileall -q opsdesk_triage
```
