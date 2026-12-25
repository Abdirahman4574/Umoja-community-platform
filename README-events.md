# Events Module

## Purpose
Describe how community members discover events and RSVP.

## API
| Method | Route | Purpose | Auth |
|---|---|---|---|
| GET | `/api/events` | List/filter events | Confirm |
| GET | `/api/events/:id` | Get one event | Confirm |
| POST | `/api/events` | Create an event | Confirm |
| POST | `/api/events/:id/rsvp` | RSVP to an event | Confirm |

Replace these example routes with the actual controller routes.

## Events emitted / consumed
Document exact event names, payload schemas and consumers from the shared event catalogue. Include core notification integration.

## Risky rules and proof
- Capacity cannot be exceeded, including concurrent RSVP attempts.
- Duplicate RSVP is prevented.
- Cancelled/closed events cannot accept RSVP.
- Tests: list exact unit, integration and e2e test names/files.
