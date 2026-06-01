# Types, champs et taxonomie WEBFRONT

> Instantané du 2026-05-29 (projet WEBFRONT). Métadonnées de création récupérées
> via `getJiraProjectIssueTypesMetadata`.

## Issue types

| id | Nom (FR / EN) | Hiérarchie | Lecture |
|---|---|---|---|
| 10000 | Epic | 1 | Conteneur de stories/tâches/bugs |
| 10001 | Story | 0 | Objectif utilisateur (US) |
| 10002 | Tâche / Task | 0 | Tâche technique ou dette |
| 10003 | Sous-tâche / Sub-task | −1 | Sous-unité d'un parent |
| 10004 | Bug PROD | 0 | Bug détecté en production |
| 10007 | Recette US | 0 | Bug sur une US encore en dev (rattaché à la Story) |
| 10011 | Impediment | 0 | Obstacle (rare) |
| 10018 | Logs | 0 | Remontée Sentry / logs |
| 10020 | Bug PREPROD | 0 | Bug en preprod / hotfix |

## Champs système

**Requis (tous types)** : `summary` (Résumé), `issuetype`, `project`, `reporter`
(défaut auto).

**Optionnels (communs)** : `assignee`, `attachment`, `description`, `issuelinks`,
`parent`, `priority`, `fixVersions`.

**`components`** : requis sur **Bug PROD** et **Bug PREPROD**, optionnel ou absent
sur les autres types.

## Champs custom par type (création)

`✓` = présent. `req` = requis.

| Champ | id | type | Story | Tâche | Bug PROD | Recette US | Bug PREPROD |
|---|---|---|:--:|:--:|:--:|:--:|:--:|
| Epic Link | `customfield_10006` | gh-epic-link | ✓ | ✓ | ✓ | ✓ | ✓ |
| Labels | `customfield_10080` | labels | ✓ | ✓ | ✓ | ✓ | ✓ |
| Raffiné ? | `customfield_10122` | multicheckbox | ✓ | ✓ | ✓ | ✓ | ✓ |
| Projet (atlas) | `customfield_10221` | atlas-project | ✓ | ✓ | ✓ | ✓ | ✓ |
| Composants | `components` (système) | array | — | — | ✓ req | — | ✓ req |
| User_ID / User email | `customfield_10041` | textfield | — | — | ✓ | ✓ | ✓ |
| Device / Navigateur | `customfield_10046` | cascadingselect | — | — | ✓ | — | — |
| Mr Suricate | `customfield_10088` | multicheckbox | — | — | — | — | ✓ |
| Environnement du bug | `customfield_10089` | select | — | — | — | — | ✓ |

## Valeurs des champs à options

**Environnement du bug** (`customfield_10089`, Bug PREPROD) : `PREPROD`, `HOTFIX`,
`FEATURE`.

**Device / Navigateur** (`customfield_10046`, Bug PROD), cascading :

- `Desktop` → `Windows - Chrome` / `Windows - Firefox` / `Windows - Edge` /
  `Windows - IE` / `Windows - Autre` / `Mac - Safari` / `Mac - Chrome` /
  `Mac - Firefox` / `Mac - Autre` / `Autre - Autre`
- Valeurs simples : `Android app`, `iOS app`, `Responsive iOS`,
  `Responsive Android`

## Priorités

Trois niveaux seulement (défaut **Mineur**) :

| Priorité | id |
|---|---|
| Bloquant | 1 |
| Majeur | 3 |
| Mineur (défaut) | 4 |

## Composants fonctionnels (catalogue, 17)

Abonnements · Accueil / Inscription / Gestion identifiant · Autres · Avis ·
BO / outils internes · Demandes · Menu offreurs / cartes offreurs / profil
offreurs · Messagerie · SEO · DF · Batchs · Alerting / mails / flux · Mes
supports de communication · Mon profil & KYC · Signalement · Variabilisation ·
MOB - CrashFix

> Les 9 premiers sont ceux effectivement observés sur le flux récent ; les autres
> complètent le catalogue déclaré.

## Versioning — fixVersions

Format `YY.S.P` (ex `25.2.0`) : année, numéro de Sprint, et palier OKR. ~90
versions déclarées. C'est la source de vérité du rattachement sprint/livraison.

## Labels

Champ `customfield_10080` présent sur tous les types mais **jamais renseigné** en
pratique. Ne pas l'utiliser comme axe de tri ou de routage : préférer
`components`.
