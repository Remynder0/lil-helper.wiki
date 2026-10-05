*Langue : [???? English](Match-Queue)*

# 12. Match Queue — File d'attente & Récupération

> **Fichier clé** : [`matchQueue.ts`](file:///c:/dev/deadlock-analyse/src/services/matchQueue.ts)

### États possibles d'un match en queue

| Status | Description |
|:---|:---|
| `pending` | Détecté, en attente de synchronisation |
| `syncing` | Synchronisation en cours |
| `synced` | Synchronisé avec succès ✅ |
| `failed` | Échec de synchronisation (rate limit, 503, etc.) |
| `not_ranked` | Match non-ranked, ignoré |

### Règle de blocage (Blocked Match)

```typescript
export function isMatchBlocked(match: QueuedMatch, now = Date.now()): boolean {
  return match.status !== 'synced' && (now - match.detectedAt >= ONE_DAY_MS);
}
```

> [!WARNING]
> Un match est considéré **bloqué** s'il a été détecté il y a **plus de 24 heures** et n'a jamais été synchronisé. Le `BlockedMatchesRecoveryModal` propose alors la récupération via `.dem`.

### Pattern pub/sub

```typescript
const listeners = new Set<QueueListener>();
// Les composants React s'abonnent aux changements de la queue
export function subscribeToMatchQueue(callback: QueueListener): () => void;
```

### Format de durée écoulée

```
≥ 1 jour : "7j 2h 15m"
≥ 1 heure : "3h 45m"
< 1 heure : "12m"
< 1 minute : "< 1m"
```

---
