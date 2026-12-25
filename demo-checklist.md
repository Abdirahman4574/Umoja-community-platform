# Ship It — 7-minute demo checklist

## Timing

### 0:00–1:00 — Problem and SDG
- Explain the real problem the module addresses.
- Name the relevant SDG and explain the connection.
- State who benefits.

### 1:00–5:00 — Live module demo (4 minutes)
- Demonstrate the main user journey on the deployed site.
- Demonstrate one risky rule with a real test/evidence:
  - Events: last-seat / capacity boundary and concurrent RSVP behaviour.
  - Learning: completion cannot award the same verified skill twice; show the relevant test.
  - Work: match ranking uses verified skills and does not trust unverified claims.
  - Marketplace: duplicate webhook is idempotent and does not double-process a payment.
  - Security: anonymous report record does not store reporter identity; show a safely redacted database view or test.
- Do not expose secrets, personal data, real payment information or confidential case details.

### 5:00–6:00 — Ecosystem connection (1 minute)
- Explain the module's emitted/consumed events.
- Show how it connects to the shared profile and notifications/audit services.

### 6:00–7:00 — Team problem-solving story (1 minute)
Use this structure:
1. Situation: what broke or what disagreement happened?
2. Action: what did you investigate or change?
3. Result: what evidence showed the fix worked?
4. Learning: what would you do differently next time?

## Before presenting

- [ ] Confirm production deployment is healthy.
- [ ] Prepare test accounts for each role.
- [ ] Prepare a clean browser/private window for the anonymous report flow.
- [ ] Ensure Paystack is in test mode.
- [ ] Have screenshots or a short backup recording in case the live service is unavailable.
- [ ] Ensure no secrets or private records are visible.
- [ ] Rehearse within seven minutes.
