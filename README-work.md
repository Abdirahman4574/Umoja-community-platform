# Work Module

## Purpose
Describe gig posting, applications and skills-based matching.

## API
| Method | Route | Purpose | Auth |
|---|---|---|---|
| GET | `/api/gigs` | Browse gigs | Confirm |
| POST | `/api/gigs` | Create gig | Confirm |
| GET | `/api/gigs/:id/matches` | View ranked matches | Confirm |
| POST | `/api/gigs/:id/applications` | Apply to gig | Confirm |

Replace example routes with actual routes.

## Events emitted / consumed
Document exact gig and application events. Explain how verified skills from the shared profile affect matching.

## Risky rules and proof
- Ranking uses verified skills, not unverified profile claims.
- Users cannot apply twice where duplicate applications are disallowed.
- Only authorized users can manage their gigs.
- Tests: list exact test names/files.
