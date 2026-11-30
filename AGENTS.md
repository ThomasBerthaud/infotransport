# Consignes pour les agents

Les consignes propres à l'environnement local (suivi des tickets, instances privées)
se trouvent dans `CLAUDE.local.md`, fichier non versionné.

## Lancer l'app

`npm run dev` lance le serveur (port 3000) et le front Vite (port 5173). À lancer pour un retour sur l'interface ou pour vérifier qu'un parcours marche encore.

## Vérifier sans gaspiller

Règles communes :

- Ne jamais lancer la vérification complète (tous les tests, lint, format, typecheck ou e2e de tout le dépôt) : seule la CI de la PR le fait.
- Ne rien lancer entre deux itérations.
- Au moment de pousser la PR seulement, une fois le travail validé : lancer les vérifications ciblées sur ce qui a changé (les tests concernés, lint et format des fichiers modifiés), avec les commandes ci-dessous.
- En cas d'échec, corriger puis relancer seulement la commande qui a échoué.
- Préférer les sorties concises (reporters courts, filtrage des erreurs) sans masquer le code de sortie, le résumé ni les erreurs.

Commandes ciblées :

| Besoin                                         | Commande                                                                             |
| ---------------------------------------------- | ------------------------------------------------------------------------------------ |
| Un fichier de test                             | `NODE_ENV=test node --import tsx --test --test-reporter=dot tests/<fichier>.test.ts` |
| Un test par son nom                            | même commande avec `--test-name-pattern="<nom>"`                                     |
| Lint et format des fichiers modifiés           | `npx oxlint <fichiers>` puis `npx oxfmt --check <fichiers>`                          |
| Types, si des signatures ou des types changent | `npm run typecheck`                                                                  |

La vérification complète (`npm run lint`, `npm run fmt:check`, `npm test`, `npm run build`) est lancée par la CI de la PR : ne pas la lancer en local.
