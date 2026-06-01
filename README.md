# allovoisins-frontend

Plugin Claude Code — métier frontend AlloVoisins. Traite les tickets Jira WEBFRONT
et orchestre la création de features (specs Notion + maquettes Figma) en
Vue/Nuxt/React.

Dépend de **`frontend-toolkit`** (déclaré dans `plugin.json`) pour tout le générique :
agents `vue-developer` / `code-reviewer` / `test-runner-fixer` / `playwright-*`,
skills `developing-*`, `creating-vue-components`, `reading-figma-context`,
`diffing-figma`, `auditing-*`. Ce plugin ne duplique aucun de ces assets : il les
invoque par référence (`frontend-toolkit:*`). Il orchestre aussi les skills org AV
(`specs-gherkin`, `validation-de-maquettes`, `design-system-allovoisins`,
`contexte-metiers-allovoisins`) tels quels.

## Skills

| Skill | Invocation | Rôle |
|---|---|---|
| `knowing-av-jira` | model-invocable | Référence des conventions Jira WEBFRONT (lecture) |
| `resolving-ticket` | model-invocable | Orchestrateur traitement de ticket |
| `implementing-feature` | model-invocable | Orchestrateur création de feature |
| `analyzing-ticket` · `implementing-ticket` · `reviewing-code` · `delivering-pr` · `closing-ticket` · `planning-peer-testing` | phases inline (`disable-model-invocation`) | Étapes du pipeline ; arbitrent / délèguent |
| `reading-notion-spec` | phase `context: fork` (Haiku) | Lecture isolée de la spec Notion |

## Commande

- `/av <phase> <WEBFRONT-key>` — rejoue une phase précise sans cascade.

## Frugalité

Always-on ≈ 3 descriptions (~400 tokens) : seules les 3 entrées sont
model-invocable, toutes les phases sont `disable-model-invocation` (0 always-on).
Bodies courts ; pas de cascade.

## À compléter

Conventions opérationnelles (`skills/av-shared/reference/config/*.yml`), bricks
`av-shared` à reconcilier avec la source av-tools, et le mécanisme `state.json`.
Voir les `TODO` dans les fichiers.
EOF
