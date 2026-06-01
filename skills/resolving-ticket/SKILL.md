---
name: resolving-ticket
description: >-
  Traitement d'un ticket Jira AlloVoisins WEBFRONT de bout en bout : oriente le
  pipeline analyze → implement → review → deliver → close, avec reprise via
  state.json. À utiliser quand on demande de traiter, prendre ou avancer un ticket
  WEBFRONT-xxx. S'appuie sur knowing-av-jira pour les faits, délègue le code et la
  review aux agents frontend-toolkit. Pour rejouer une seule phase : commande /av.
---

# Traiter un ticket WEBFRONT

Orchestrateur du pipeline de traitement d'un ticket. Il pilote l'enchaînement des
phases ; chaque phase tourne en contexte isolé (`context: fork`) et ne renvoie
qu'un résumé, pour garder le contexte principal léger.

## Ingest (assuré ici, avant toute phase)

1. Récupère la clé du ticket. Si absente, demande-la
   (`av-shared/reference/tui-question-pattern.md`).
2. Charge `knowing-av-jira` et lis le ticket : type, statut, `components`,
   `fixVersions`, parent éventuel. C'est la seule source des faits Jira — ne pas
   les redocumenter ici.
3. Crée ou relis `state.json` (cf. `reference/state-schema.md`) : clé, phase
   courante, branche, PR, horodatage. Si un état existe, propose la **reprise** à
   la phase courante plutôt que de repartir du début.

## Pipeline

| Phase | Skill (fork) | Transition WEBFRONT visée | Délégation |
|---|---|---|---|
| analyze | `analyzing-ticket` | → En analyse / A développer | — |
| implement | `implementing-ticket` | → En développement | `frontend-toolkit:vue-developer` |
| review | `reviewing-code` | boucle revue/correction | `frontend-toolkit:code-reviewer` |
| deliver | `delivering-pr` | → En relecture | — |
| close | `closing-ticket` | → Fermé (Mergé) | — |

Pour les noms exacts de transition, les phases lisent
`knowing-av-jira/reference/workflow.md`. Les tests sont délégués à
`frontend-toolkit:test-runner-fixer` depuis la phase qui en a besoin.

## Conduite

- Enchaîne les phases dans l'ordre, en mettant `state.json` à jour à chaque passage.
- Après chaque fork, conserve le résumé de phase, pas le détail.
- Une phase échoue ou demande un arbitrage → arrête-toi, expose le point, ne force
  pas la suite.

## Frontières

- Faits Jira → `knowing-av-jira`. Sens métier d'un composant/feature →
  `contexte-metiers-allovoisins`. Code, review, tests → agents `frontend-toolkit`.
- Ne réimplémente aucune logique générique : on oriente et on délègue.
