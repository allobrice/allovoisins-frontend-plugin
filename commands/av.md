---
description: Reprend une phase précise du traitement d'un ticket WEBFRONT sans cascade. Valide la phase et la clé, contrôle state.json, route vers la phase.
argument-hint: "<phase> <WEBFRONT-key>"
allowed-tools: Read
---

# Dispatcher mono-phase

Point de ré-entrée frugal : exécute **une seule** phase puis s'arrête. Aucune
cascade — c'est l'orchestrateur `resolving-ticket` qui enchaîne, pas ce dispatcher.

Arguments : `$ARGUMENTS` = `<phase> <WEBFRONT-key>`.
Phases valides : `analyze`, `implement`, `review`, `deliver`, `close`.

## Procédure

1. Parse la phase (`$ARGUMENTS[0]`) et la clé (`$ARGUMENTS[1]`). Si l'une manque,
   demande-la en une question (brique `av-shared/reference/tui-question-pattern.md`).
2. Lis `state.json` du ticket (cf. `resolving-ticket/reference/state-schema.md`).
   - Absent → la phase doit être `analyze` ; sinon, indique qu'il faut démarrer par
     `resolving-ticket` ou `analyze`.
   - Présent → vérifie que la phase demandée est cohérente avec `state.phase`
     (phase courante, suivante, ou une reprise explicite). Signale tout saut.
3. Invoque le skill de phase correspondant (il tourne en `context: fork`) :
   `analyze`→`analyzing-ticket`, `implement`→`implementing-ticket`,
   `review`→`reviewing-code`, `deliver`→`delivering-pr`, `close`→`closing-ticket`.
4. Au retour du fork, n'enchaîne pas : rends la main avec le résumé de la phase.
