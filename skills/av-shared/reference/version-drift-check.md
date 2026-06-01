# Pattern — contrôle de drift de fixVersion

Brique de vérification avant livraison. Pattern porté d'av-tools
(`version-drift-check`) — reconcilier avec la source.

But : détecter qu'un ticket cible une `fixVersion` qui ne correspond plus au sprint
de livraison réel (format `YY.S.P`, cf.
`../../knowing-av-jira/reference/fields-and-taxonomy.md`).

1. Lis la `fixVersion` du ticket.
2. Compare à la version cible courante (config opérationnelle / branche de base).
3. Si écart : signale-le avant d'ouvrir la PR ; ne retarget pas silencieusement.
