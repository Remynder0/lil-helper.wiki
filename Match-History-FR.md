*Langue : [🇬🇧 English](Match-History)*

# 12. Match History — Suivi & Récupération

> **Fichier clé** : [`matchQueue.ts`](file:///c:/dev/deadlock-analyse/src/services/matchQueue.ts)

### États possibles dans l'historique

| Status | Description |
|:---|:---|
| `pending` | Détecté, en attente de synchronisation |
| `syncing` | Synchronisation en cours |
| `synced` | Synchronisé avec succès ✅ |
| `failed` | Échec de synchronisation (rate limit, 503, etc.) |
| `not_ranked` | Match non-ranked (automatiquement supprimé de l'historique) |

### Règle de blocage (Blocked Match)

```typescript
export function isMatchBlocked(match: QueuedMatch, now = Date.now()): boolean {
  return match.status !== 'synced' && (now - match.detectedAt >= ONE_DAY_MS);
}
```

> [!WARNING]
> Un match est considéré **bloqué** s'il a été détecté il y a **plus de 5 heures** et n'a jamais été synchronisé. Le `BlockedMatchesRecoveryModal` propose alors la récupération via `.dem`. De plus, chaque clic sur "Sync" tente de synchroniser tous les matchs non-sync de l'historique en plus de chercher de nouveaux matchs.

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
