---
name: closing-ticket
description: Phase de clôture (merge + cleanup) d'un ticket WEBFRONT — invoquée par resolving-ticket ou /av, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, AskUserQuestion, Bash(gh pr view:*), Bash(gh pr merge:*), Bash(git worktree:*), Bash(git branch:*)
---

# Phase : close

Merge la PR, nettoie branches/worktree, ferme le ticket.

## Standing instructions

1. Vérifie l'état de la PR (revue OK, CI verte). Arbitre si ambigu.
2. Merge la PR.
3. Cleanup : suppression de la branche et du worktree
   (`../av-shared/reference/worktree-context.md`).
4. Transition `Mergé` → Fermé (`../av-shared/reference/transition-pattern.md`).
5. Mets `state.json` à jour (phase = close, terminé).

## Sortie

Confirmation merge, cleanup effectué, ticket fermé.
