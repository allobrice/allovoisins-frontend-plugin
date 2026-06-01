# Workflow WEBFRONT — statuts et transitions

> Instantané empirique du 2026-05-29 (échantillon de 100 issues récentes du projet
> WEBFRONT). Les transitions listées sont celles disponibles pour un utilisateur
> standard depuis le statut courant ; le workflow théorique complet peut comporter
> des transitions supplémentaires sous conditions/permissions.

## Statuts et catégories

| Statut | Catégorie Jira | Lecture |
|---|---|---|
| Nouveau | À faire | Créé, pas encore analysé |
| En analyse | En cours | Cadrage / qualification en cours |
| A développer | À faire | Cadré, prêt à coder |
| En développement | En cours | Code en cours |
| Developpement fini | En cours | Code poussé, en attente de suite (recette ou revue) |
| En recette | En cours | Attend la validation QA |
| En relecture | En cours | Revue de code en cours |
| En correction | En cours | Corrections post-revue en cours |
| Revue OK, à merger | En cours | Revue validée, attente de merge |
| En attente d'informations | En cours | Bloqué, éléments manquants |
| Fermé | Terminé | Terminé |

## Graphe des transitions observé

| Statut courant | Transition | → Statut cible |
|---|---|---|
| Nouveau | `A analyser` | En analyse |
| En analyse | `A développer` | A développer |
| En analyse | `A recetter` | En recette |
| En analyse | `A compléter` | En attente d'informations |
| En analyse | `A fermer` | Fermé |
| A développer | `Démarrer le développement` | En développement |
| A développer | `Développent fait` | Developpement fini |
| A développer | `A analyser` | En analyse |
| A développer | `A compléter` | En attente d'informations |
| Developpement fini | `A recetter` | En recette |
| Developpement fini | `Revenir en développement` | En développement |
| En relecture | `Développement terminé` | Developpement fini |
| En relecture | `Revenir en développement` | En développement |
| En recette | `Validé` | Fermé |
| En recette | `Non validé` | A développer |
| En correction | `Corrections revue OK, à merger` | Revue OK, à merger |
| En correction | `Terminée` | Fermé |
| En correction | `A recetter` | En recette |
| En correction | `Remise en développement` | A développer |
| Revue OK, à merger | `Mergé` | Fermé |
| Revue OK, à merger | `Revenir en recette` | En recette |
| Revue OK, à merger | `Reste des corrections` | En correction |
| Fermé | — | *(aucune transition sortante pour l'utilisateur standard)* |

Statuts cibles atteignables mais non observés dans la fenêtre récente :
`En développement`, `En attente d'informations`.

## Pipeline nominal

```
Nouveau
  └─[A analyser]→ En analyse
       └─[A développer]→ A développer
            └─[Démarrer le développement]→ En développement
                 └─ … → Developpement fini
                      └─[A recetter]→ En recette
                           ├─[Validé]→ Fermé
                           └─[Non validé]→ A développer        (boucle recette)

Boucle revue/correction (avant merge) :
  En correction ⇄ Revue OK, à merger ─[Mergé]→ Fermé
```

## Vocabulaire de transition à connaître

`A analyser`, `A développer`, `Démarrer le développement`, `Développent fait`,
`A recetter`, `Validé` / `Non validé`, `Corrections revue OK, à merger`, `Mergé`,
`Reste des corrections`, `Remise en développement`, `A compléter`
(→ *En attente d'informations*).
