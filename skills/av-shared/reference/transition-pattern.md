# Pattern — transition Jira sûre

Brique réutilisée par les phases qui changent le statut d'un ticket WEBFRONT.
Pattern porté d'av-tools (`transition-pattern`) — reconcilier avec la source.

Principe : on ne code pas en dur un id de transition.

1. Liste les transitions disponibles depuis le statut courant (MCP Atlassian
   `getTransitionsForJiraIssue`).
2. Repère la transition par **nom** attendu (cf.
   `../../knowing-av-jira/reference/workflow.md`).
3. Si absente (permissions, statut inattendu) : ne force pas, signale et arbitre.
4. Applique la transition, puis vérifie le nouveau statut.

Noms de transition de référence : `A analyser`, `A développer`,
`Démarrer le développement`, `A recetter`, `Validé`/`Non validé`, `Mergé`,
`Corrections revue OK, à merger`, `Reste des corrections`.
