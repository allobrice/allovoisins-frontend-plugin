---
name: implementing-ticket
description: Phase d'implémentation d'un ticket WEBFRONT — invoquée par resolving-ticket ou /av, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, Edit, Write, Grep, Glob, AskUserQuestion, Task, Bash(git add:*), Bash(git commit:*), Bash(git checkout:*), Bash(git push:*)
---

# Phase : implement

Crée la branche de travail, établit un plan d'implémentation, fait écrire le code,
commit. Le code lui-même est **délégué** à l'agent `frontend-toolkit:vue-developer`
(via `Task`) — cette phase orchestre, elle ne réécrit pas la logique générique.

## Standing instructions

1. Reprends `branch` / `baseBranch` depuis `state.json` ; crée/checkout la branche
   (worktree si pertinent : `../av-shared/reference/worktree-context.md`).
2. Établis un plan court à partir du ticket et de la spec (si Story).
3. Délègue l'écriture à `frontend-toolkit:vue-developer` avec le plan et le contexte.
   Pour le respect du design system, oriente vers org `design-system-allovoisins`.
4. Commits atomiques avec message portant la clé (`WEBFRONT-xxx: …`).
5. Transition `Démarrer le développement` → En développement
   (`../av-shared/reference/transition-pattern.md`). Mets `state.json` à jour.

## Sortie

Résumé : branche, fichiers touchés (haut niveau), état des commits, transition.
