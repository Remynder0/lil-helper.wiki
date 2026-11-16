*Langue : [🇬🇧 English](Match-History)*

# 12. Match History — Suivi & Récupération

> **Fichiers clés** : [`matchQueue.ts`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts), [`HistoryList.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryList.tsx), [`HistoryRankStandingCards.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryRankStandingCards.tsx), [`HistoryMatchCard.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryMatchCard.tsx), [`ReplayRecoveryModal.tsx`](file:///c:/dev/lil-helper/src/components/history/ReplayRecoveryModal.tsx)

### États possibles dans la file d'attente

| Status | Description |
|:---|:---|
| `pending` | Détecté dans `console.log` ou ajouté manuellement, en attente de sync |
| `syncing` | Synchronisation en cours |
| `synced` | Synchronisé avec succès ✅ |
| `failed` | Échec de synchronisation (rate limit, 503, ou non encore indexé) |
| `not_ranked` | Match non-ranked / casual |

### Règle de blocage (Blocked Match > 5h)

```typescript
// matchQueue.ts
export const FIVE_HOURS_MS = 5 * 60 * 60 * 1000;

// HistoryList.tsx (handleSyncIncompleteMatch)
const elapsedMs = Date.now() - new Date(m.date).getTime();
const isOlderThan5h = elapsedMs >= FIVE_HOURS_MS;
```

> [!WARNING]
> Un match incomplet est considéré **bloqué** s'il a démarré il y a **plus de 5 heures** (`FIVE_HOURS_MS`) et n'a pas encore été indexé par l'API Valve. Cliquer sur "Synchronize" ouvre alors [`ReplayRecoveryModal.tsx`](file:///c:/dev/lil-helper/src/components/history/ReplayRecoveryModal.tsx) pour récupérer le match hors-ligne via le fichier replay `.dem`.
>
> **Protection Saison 2** : [`addMatchToQueue`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts) rejette immédiatement tout match de Saison 2, [`HistoryList.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryList.tsx) s'arrête sans ouvrir la récupération sur `season_2_blocked`, et le filtrage s'appuie sur la barre unifiée [`HeroFilter.tsx`](file:///c:/dev/lil-helper/src/components/HeroFilter.tsx) (matchs ranked Saison 1 uniquement).

### Pattern pub/sub

```typescript
const listeners = new Set<QueueListener>();
export function subscribeToMatchQueue(callback: QueueListener): () => void;
```

### Format de durée écoulée

```text
≥ 1 jour   : "7j 2h 15m"
≥ 1 heure  : "3h 45m"
< 1 heure  : "12m"
< 1 minute : "< 1m"
```

---
