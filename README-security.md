# Security Module

## Purpose
Describe anonymous reporting, case status, officer access and audit logging.

## API
| Method | Route | Purpose | Auth |
|---|---|---|---|
| POST | `/api/reports` | Submit report | Public/anonymous as designed |
| GET | `/api/reports/status/:caseCode` | Check status | Case-code access |
| GET | `/api/officer/cases/:id` | Officer opens case | Officer role |
| PATCH | `/api/officer/cases/:id` | Update case | Officer role |

Replace example routes with actual routes.

## Events emitted / consumed
Document report submitted, case status changed and audit events. Explain how the shared audit log records authorized actions.

## Risky rules and proof
- Anonymous report storage must not retain reporter identity or identifying request metadata unless the approved design explicitly requires it.
- Case codes must be sufficiently unguessable and rate-limited.
- Only authorized officers can access case details.
- Admin audit view is read-only / appropriately protected.
- Tests: anonymity, unauthorized access, valid case-code lookup, rate limiting and audit entry creation.
- When showing raw database data in a demo, redact sensitive content and use a disposable test report.
