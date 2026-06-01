---
name: reviewing-code
description: Phase de revue de code d'un ticket WEBFRONT — invoquée par resolving-ticket ou /av, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Task, AskUserQuestion, Bash(git diff:*), Bash(git log:*)
---

# Phase : review

Lance la revue de code et gère la boucle revue ⇄ correction avant merge. Le moteur
de review est **délégué** à l'agent `frontend-toolkit:code-reviewer` (via `Task`).

## Standing instructions

1. Récupère le diff de la branche vs base.
2. Délègue la revue à `frontend-toolkit:code-reviewer` ; agrège un résumé
   actionnable (pas la sortie brute).
3. Poste le résumé accessible sur le ticket Jira (commentaire via le MCP Atlassian).
4. Boucle : si corrections nécessaires, repasse par `implementing-ticket` ; sinon
   avance. Transitions de la boucle review/correction :
   `Corrections revue OK, à merger` → Revue OK à merger, `Reste des corrections` →
   En correction (`../av-shared/reference/transition-pattern.md`).
5. Mets `state.json` à jour.

## Sortie

Verdict de revue (OK / corrections), points P0-P3 éventuels, transition appliquée.
