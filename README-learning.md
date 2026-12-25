# Learning Module

## Purpose
Describe courses, learner progress, completion and verified skills.

## API
| Method | Route | Purpose | Auth |
|---|---|---|---|
| GET | `/api/courses` | List courses | Confirm |
| GET | `/api/courses/:id` | Course details | Confirm |
| POST | `/api/courses/:id/enroll` | Enrol learner | Confirm |
| POST | `/api/courses/:id/complete` | Complete course | Confirm |

Replace example routes with actual routes.

## Events emitted / consumed
Document exact course completion / skill verification events and the shared profile consumer.

## Risky rules and proof
- Only eligible learners can complete a course.
- Completion and skill award are idempotent.
- Users cannot award themselves verified skills by editing profile data.
- Tests: list exact test names/files.
