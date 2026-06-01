---
name: knowing-av-jira
description: >-
  Jira AlloVoisins — conventions du projet front WEBFRONT : types de tickets,
  statuts et transitions du workflow, composants, champs custom et versioning
  fixVersion. À charger pour lire et situer un ticket (clé WEBFRONT-xxx, statut,
  type, périmètre fonctionnel) avant analyse ou implémentation. Déclenche sur
  toute mention de Jira, WEBFRONT, ticket, sprint ou version AlloVoisins, et en
  phase Ingest d'un orchestrateur de traitement de ticket. Lecture seule : situe
  et explique le ticket, ne pilote pas les transitions et ne le traite pas.
---

# Lire un ticket Jira AlloVoisins (WEBFRONT)

Ce skill est la carte du Jira front d'AlloVoisins. Il sert à lire et situer un
ticket : de quel type il est, où il en est dans le workflow, et où trouver
l'information utile. Il ne pilote rien et n'agit sur aucun ticket.

## Périmètre

Le projet front est **WEBFRONT** (clés `WEBFRONT-xxx`, ex `WEBFRONT-1044`). C'est
le seul projet de référence pour le front web (Vue / TS / SCSS / Pinia).

Hors périmètre : `AVMOBILE`, `IOS`, `ANDROID`, `AVCRASH` (apps natives et
crashlytics), `BACK` (back-end), `DATA`. Le projet `AVWEB` est le web **legacy
archivé** : il n'est plus alimenté en flux actif — un `WEBFRONT-xxx` est front
actif, un `AVWEB-xxx` ne l'est pas.

Pour le sens **métier** d'un composant ou d'une feature (modèle, parcours,
vocabulaire produit), c'est `contexte-metiers-allovoisins`. Pour **traiter** le
ticket (déclencher une transition, corriger, livrer), c'est l'orchestrateur de
traitement. Ici, on lit et on situe.

## Types de tickets — ce que chacun dit au lecteur

- **Story** : objectif utilisateur (user story). Travail de feature.
- **Tâche** : tâche technique ou dette, sans US rattachée.
- **Bug PROD** : bug constaté en production. `components` obligatoire.
- **Bug PREPROD** : bug en preprod ou hotfix ; le champ *Environnement du bug*
  précise PREPROD / HOTFIX / FEATURE. `components` obligatoire.
- **Recette US** : bug trouvé pendant la recette d'une US **encore en dev**,
  rattaché à la Story parente (`parent`). Ce n'est pas un bug de production.
- **Logs** : remontée Sentry / logs.
- **Epic** : conteneur de stories/tâches/bugs. **Sous-tâche** et **Impediment**
  existent mais sont rares sur le flux front.

Matrice complète types × champs : voir `reference/fields-and-taxonomy.md`.

## Workflow — où en est le ticket

Lecture rapide du statut courant :

- **Nouveau** / **En analyse** : pas encore cadré pour le développement.
- **A développer** : cadré, prêt à coder.
- **En développement** / **Developpement fini** : code en cours / poussé.
- **En recette** : attend la validation QA (`Validé` → Fermé, `Non validé` →
  A développer).
- **En relecture** / **En correction** / **Revue OK, à merger** : cycle de revue
  de code autour du merge.
- **En attente d'informations** : bloqué, il manque des éléments.
- **Fermé** : terminé.

Pipeline nominal : Nouveau → En analyse → A développer → En développement →
Developpement fini → En recette → Fermé, avec une boucle de relecture/correction
avant le merge.

Graphe complet des transitions et vocabulaire métier : voir
`reference/workflow.md`.

## Où trouver l'information utile

- **components** (Composants) : aire fonctionnelle du ticket. **Obligatoire sur
  Bug PROD et Bug PREPROD**, optionnel ailleurs. C'est le meilleur signal de
  périmètre fonctionnel — les labels, eux, ne servent pas (voir Pièges).
- **fixVersions** : version cible au format `YY.S.P` (ex `25.2.0` = Sprint 2,
  OKR 2, 2025). Source de vérité du versioning et du rattachement au sprint.
- **priority** : trois niveaux seulement — `Bloquant`, `Majeur`, `Mineur`
  (défaut `Mineur`).
- **parent** : pour une Recette US ou une Sous-tâche, pointe la Story parente.
- **Epic Link** (`customfield_10006`) : rattachement à l'Epic.
- **Raffiné ?** (`customfield_10122`) : le ticket est passé en raffinement.
- **Champs spécifiques bug** : *User_ID / User email* (`customfield_10041`),
  *Device / Navigateur* (`customfield_10046`, cascading, Bug PROD),
  *Environnement du bug* (`customfield_10089`, Bug PREPROD),
  *Mr Suricate* (`customfield_10088`, Bug PREPROD).

Détail des valeurs (cascading Device, liste des composants) :
`reference/fields-and-taxonomy.md`.

## Pièges

- **Labels** : le champ existe mais n'est jamais renseigné en pratique. Ne pas
  s'en servir pour trier ou router — utiliser `components`.
- Ne pas confondre **Recette US** (bug sur une US en dev) avec **Bug PROD /
  PREPROD** (bug sur du livré).
- `AVWEB` n'est pas le front actif ; tout `WEBFRONT-xxx` l'est.
- Ce skill ne déclenche aucune transition et ne corrige rien : l'action sur le
  ticket relève de l'orchestrateur de traitement.

## Fraîcheur

Les tables `reference/` sont un instantané du **2026-05-29** (projet WEBFRONT).
Re-sourcer via le MCP Atlassian si le workflow, les types ou les champs changent.
