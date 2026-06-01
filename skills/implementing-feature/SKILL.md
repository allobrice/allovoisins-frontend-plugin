---
name: implementing-feature
description: >-
  Création d'une feature front AlloVoisins depuis sa spec : oriente le pipeline
  ingest (spec Notion + maquettes Figma) → implémentation Vue/Nuxt/React → peer
  testing → PR. À utiliser quand on démarre une nouvelle feature ou un écran à
  partir de specs ou de maquettes. Orchestre les skills org (specs-gherkin,
  validation-de-maquettes, design-system-allovoisins) et délègue le code aux
  agents frontend-toolkit.
---

# Implémenter une feature front

Orchestrateur du pipeline de création de feature. Comme `resolving-ticket`, il
oriente et délègue ; chaque phase lourde tourne en `context: fork`.

## Ingest

1. Si la feature est rattachée à une Story WEBFRONT, charge `knowing-av-jira` et
   lis la spec Notion liée (`reading-notion-spec`).
2. Contexte design : délègue à `frontend-toolkit:reading-figma-context` pour
   distiller les maquettes.
3. Sens métier (parcours, vocabulaire produit) → `contexte-metiers-allovoisins`.

## Pipeline

| Phase | Délégation |
|---|---|
| Cadrage spec / critères | org `specs-gherkin`, org `validation-de-maquettes` |
| Implémentation | `frontend-toolkit:vue-developer` + org `design-system-allovoisins` |
| Conformité maquette | `frontend-toolkit:diffing-figma` |
| Peer testing | `planning-peer-testing` (plan P0-P3) ; exécution déléguée à `frontend-toolkit:playwright-*` / `test-runner-fixer` |
| Livraison | `delivering-pr` |

## Frontières

- Faits Jira → `knowing-av-jira`. Specs et maquettes : lecture seule à l'ingest.
- Code, review, tests, contexte Figma → assets `frontend-toolkit`.
- Cadrage specs/maquettes/design → skills org, orchestrés tels quels.
- On n'authore pas le contrat technique en v1 (hors périmètre).
