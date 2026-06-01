---
name: planning-peer-testing
description: Génère le plan de peer testing P0-P3 d'une feature/ticket WEBFRONT — invoquée par un orchestrateur, pas en autonome.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, AskUserQuestion, Write
---

# Phase : plan de peer testing

Produit le plan de vérification d'une feature à partir de ses critères
d'acceptation, regroupé par sévérité **P0 → P3**. C'est le cadrage métier AV du
peer testing ; l'**exécution** est déléguée aux agents `frontend-toolkit:playwright-*`
par l'orchestrateur.

## Standing instructions

1. Lis les critères d'acceptation (spec Notion / design doc) et le périmètre
   (`components` du ticket via `../knowing-av-jira/reference/fields-and-taxonomy.md`).
2. Décline les cas à vérifier par sévérité P0 (bloquant) → P3 (mineur).
3. Applique la stratégie par plateforme si pertinent
   (`../av-shared/reference/config/peer-testing-strategy.yml` — à remplir).
4. Écris le plan dans un format exploitable par les agents d'exécution.

## Sortie

Plan P0-P3 structuré, prêt à passer aux agents Playwright.
