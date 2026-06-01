---
name: analyzing-ticket
description: Phase d'analyse d'un ticket WEBFRONT — invoquée par resolving-ticket ou /av, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, AskUserQuestion, Bash(git status:*), Bash(git branch:*), Bash(git fetch:*)
---

# Phase : analyze

Phase du pipeline `resolving-ticket` (inline : elle arbitre avec l'utilisateur, donc
pas de fork). Reçoit une clé de ticket, prépare le développement, renvoie un résumé
court.

## Standing instructions

1. **Faits du ticket** : lis `../knowing-av-jira/reference/workflow.md` et
   `../knowing-av-jira/reference/fields-and-taxonomy.md` pour interpréter type,
   statut et `components`. Ne pas redocumenter ces faits ici.
2. **Base branch** : détermine la branche de base selon le type (feature vs hotfix)
   et le contexte repo ; arbitre si ambigu (`../av-shared/reference/tui-question-pattern.md`).
3. **Nom de branche** : dérive-le de la clé et du résumé
   (ex. `fix/WEBFRONT-1044-messagerie-scroll`).
4. **Transition** : applique l'entrée d'analyse selon le statut courant
   (`A analyser` → En analyse, puis `A développer` → A développer quand le cadrage
   est prêt). Mécanique : `../av-shared/reference/transition-pattern.md`.
5. **État** : mets à jour `state.json` (`phase`, `branch`, `baseBranch`, `notes`).

## Sortie

3-4 lignes : base branch, nom de branche, transition effectuée, points d'attention.
