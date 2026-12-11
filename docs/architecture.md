# Architecture

The addon separates deterministic triage helpers from Odoo persistence:
- `models/triage_engine.py`: pure classification, scoring, and reply-template functions.
- `models/opsdesk_ticket.py`: ticket/team models and user-triggered triage action.
- `security/`: group access and company record rules.
- `views/`: list, form, and navigation definitions.

Triage results are recommendations. No automatic customer communication or ticket
closure occurs.
