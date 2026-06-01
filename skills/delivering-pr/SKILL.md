---
name: delivering-pr
description: Phase de livraison (push + PR) d'un ticket WEBFRONT — invoquée par resolving-ticket ou /av, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, AskUserQuestion, Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*)
---

# Phase : deliver

Pousse la branche, ouvre la PR, passe le ticket en relecture.

## Standing instructions

1. Push de la branche.
2. Ouvre la PR (titre portant la clé `WEBFRONT-xxx`, description liée au ticket).
   Enregistre le numéro de PR dans `state.json`.
3. Vérifie le drift de version cible avant de livrer :
   `../av-shared/reference/version-drift-check.md`.
4. Transition `A recetter`/livraison → En relecture
   (`../av-shared/reference/transition-pattern.md`).

## Sortie

Numéro de PR, URL, transition appliquée, alerte drift éventuelle.
