---
name: reading-notion-spec
description: Lit et distille la spec Notion liée à une Story WEBFRONT — invoquée à l'ingest, pas en autonome.
disable-model-invocation: true
context: fork
agent: general-purpose
model: haiku
---

# Phase : lecture de spec (fork lecture seule)

Lecture isolée : récupère la spec Notion rattachée à la Story et en renvoie une
distillation. Aucune écriture, aucune question, aucune délégation — c'est ce qui
la rend forkable (Haiku, contexte jeté au retour).

## Standing instructions

1. Depuis le lien spec du ticket, récupère la page Notion (outils Notion read du
   MCP — `notion-fetch` / `notion-search`).
2. Distille : objectif, critères d'acceptation, règles d'affichage, cas limites,
   liens maquettes Figma.
3. N'interprète pas le métier en profondeur (→ `contexte-metiers-allovoisins` côté
   orchestrateur). Reste factuel.

## Sortie

Résumé structuré de la spec (objectif, critères, cas limites, liens Figma).
