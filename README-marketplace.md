# Marketplace Module

## Purpose
Describe product listings, checkout and seller notifications.

## API
| Method | Route | Purpose | Auth |
|---|---|---|---|
| GET | `/api/products` | Browse products | Confirm |
| POST | `/api/products` | Create listing | Confirm |
| POST | `/api/payments/initialize` | Start test payment | Confirm |
| POST | `/api/payments/webhook` | Receive provider webhook | Provider signature |

Replace example routes with actual routes.

## Events emitted / consumed
Document payment success/failure and seller notification events, including exact payload fields.

## Risky rules and proof
- Verify webhook signature before trusting payload.
- Process duplicate webhook deliveries idempotently.
- Never mark an order paid from an unverified client redirect.
- Use Paystack test mode only.
- Tests: valid signature, invalid signature, duplicate event, failed payment and seller notification.
