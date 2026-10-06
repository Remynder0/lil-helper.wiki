*Language: [🇫🇷 Français](API-Deadlock-FR)*

# 14. Deadlock API — REST Client & Rate Limiting

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts)

- Handles Rate Limits (HTTP 429) with `retryAfterSeconds`.
- Handles Steam Coordinator down (HTTP 503) with auto-retry of 1.5s.

---
