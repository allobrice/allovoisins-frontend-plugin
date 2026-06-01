# Pattern — question d'arbitrage (gate)

Brique réutilisée par les phases inline qui doivent arbitrer avec l'utilisateur.
Pattern porté d'av-tools (`tui-question-pattern`, réutilisé 17×) — à reconcilier
avec la source si besoin.

Principe : **une seule question à la fois**, options courtes et mutuellement
exclusives, via `AskUserQuestion`. On ne devine pas un choix structurant (base
branch, override de phase, merge) : on demande.

- Pose la question seulement si l'information n'est pas déjà dans `state.json` ou
  déductible du contexte.
- Formule positivement, propose 2-4 options.
- N'enchaîne pas plusieurs questions : groupe ou séquence au strict nécessaire.

> Indisponible dans un skill `context: fork` (les subagents n'ont pas
> `AskUserQuestion`) : réserver ce pattern aux phases inline.
