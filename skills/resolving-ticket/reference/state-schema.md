# state.json — schéma de reprise

Fichier d'état local d'un ticket en cours de traitement. Permet la reprise par
`resolving-ticket` ou la commande `/av` sans recharger tout l'historique.

| Champ | Type | Rôle |
|---|---|---|
| `key` | string | Clé du ticket (`WEBFRONT-1044`) |
| `type` | string | Type d'issue (Story, Bug PROD…) — copié à l'Ingest |
| `phase` | string | Phase courante : `analyze` / `implement` / `review` / `deliver` / `close` |
| `branch` | string \| null | Branche de travail décidée en phase analyze |
| `baseBranch` | string \| null | Branche de base |
| `pr` | number \| null | Numéro de PR une fois ouverte (deliver) |
| `updatedAt` | string | Horodatage ISO du dernier passage |
| `notes` | string[] | Résumés de phase accumulés (court) |

Exemple :

```json
{
  "key": "WEBFRONT-1044",
  "type": "Bug PROD",
  "phase": "implement",
  "branch": "fix/WEBFRONT-1044-messagerie-scroll",
  "baseBranch": "develop",
  "pr": null,
  "updatedAt": "2026-05-29T14:00:00Z",
  "notes": ["analyze: base=develop, composant=Messagerie"]
}
```

Emplacement et nommage du fichier : convention opérationnelle à fixer (ex.
`.av/state-<key>.json` dans le repo, hors versionnement). À porter depuis le
mécanisme `state.json` d'av-tools lors de l'implémentation.
