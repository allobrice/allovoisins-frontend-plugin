# Pattern — worktree isolé

Brique de gestion de branche en worktree git, pour isoler le travail d'un ticket.
Pattern porté d'av-tools (`worktree-context`) — reconcilier avec la source.

- Crée un worktree dédié à la branche du ticket plutôt que de switcher dans le repo
  principal (évite de polluer un travail en cours).
- Conventions de chemin/nommage du worktree : à fixer (opérationnel).
- Cleanup du worktree en phase `close`.
