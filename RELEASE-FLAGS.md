# Feature Flag Release Matrix

Backend `ENABLED_MODULES` and frontend `VITE_ENABLED_MODULES` must use identical comma-separated IDs.

| State | `ENABLED_MODULES` | `VITE_ENABLED_MODULES` |
|---|---|---|
| Initial deployment | empty | empty |
| Events | `events` | `events` |
| Learning after Events | `events,learning` | `events,learning` |
| Work after Learning | `events,learning,work` | `events,learning,work` |
| Marketplace after Work | `events,learning,work,marketplace` | same |
| Security after Marketplace | `events,learning,work,marketplace,security` | same |

Do not paste these cumulative values all at once during the staged release. Add one module at a time and run its live tests before proceeding.

If your implementation expects JSON, arrays, booleans, or another delimiter, adapt this matrix to the actual feature-flag parser in your code. Keep backend and frontend semantics aligned.
