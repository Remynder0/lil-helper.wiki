*Langue : [🇬🇧 English](Deadlock-API)*

# 14. API Deadlock — Client REST & Rate Limiting

> **Fichier clé** : [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts)

- Gère les Rate Limits (HTTP 429) avec backoff `retryAfterSeconds`.
- Gère le Steam Coordinator down (HTTP 503) avec auto-retry de 1.5s.

---
