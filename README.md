# CI/CD Lab — GitHub Actions

Lab 422 de Mohamed Reda Boujir : API Express, tests Jest/Supertest et pipeline `build → test → deploy`.

## Utiliser l'application

Prérequis : Node.js 22 et npm.

```sh
npm ci
npm run check
npm test
npm start
```

- `GET /` : `{"message":"Hello from CI/CD Lab!"}`.
- `GET /health` : statut 200, texte `OK`.
- Le serveur écoute sur `PORT` ou, par défaut, 3000. L'import par les tests ne démarre pas le serveur.

## Workflow

[Consulter les exécutions](https://github.com/whosredais/ci-cd-lab/actions).

Le fichier `.github/workflows/ci.yml` définit :

| Job | Dépendance | Travail |
| --- | --- | --- |
| `build` | aucune | `npm ci`, vérification syntaxique, génération et publication de `build-info.txt` |
| `test` | `build` | téléchargement de l'artefact, `npm ci`, deux tests HTTP et vérification du secret de démonstration |
| `deploy` | `test` | simulation du déploiement, génération de `version.txt` et publication de l'artefact `deployment-version` |

Les pushes sont limités à `main`. Les PR peuvent cibler toutes les branches ; les activités PR par défaut sont ouverture, réouverture et mise à jour. Le job `deploy` exige à la fois un événement `push` et la référence `refs/heads/main`. Un échec de `test` empêche son exécution. Une fusion de PR vers `main` produit aussi un événement push pouvant déclencher la simulation.

Les jobs ont chacun un environnement distinct : les dépendances sont installées dans chaque job avec `npm ci`, à partir du lockfile. Le cache npm accélère les téléchargements ; l'artefact `build-info` transfère explicitement un fichier du build au test.

## Secret de démonstration

Configurer `DEPLOY_TOKEN` dans **Settings → Secrets and variables → Actions → New repository secret**, avec la valeur fictive indiquée dans l'énoncé. Aucun vrai accès à une infrastructure n'est nécessaire.

Le workflow injecte `${{ secrets.DEPLOY_TOKEN }}` avec `env`, uniquement dans les étapes qui en ont besoin. La valeur n'est pas affichée. La vérification compare son empreinte SHA-256 à celle de l'exemple public du lab ; ce contrôle est pédagogique et ne transforme pas cette valeur connue en identifiant sécurisé.

Les PR issues de forks exécutent les tests sans l'étape de vérification du secret, car GitHub ne leur fournit pas les secrets du dépôt. Le workflow utilise `pull_request`, sans exécution privilégiée de type `pull_request_target`.

## Déploiement simulé

`deploy` n'envoie rien sur un serveur. Il vérifie la présence du secret, crée un fichier indiquant le SHA du commit et la date UTC, puis conserve ce fichier comme artefact GitHub Actions. Il n'existe donc pas d'URL de production à ouvrir.

## Exercice de débogage

1. Dans `/health`, remplacer temporairement `send('OK')` par `send('KO')` et publier le commit `Introduce bug in health check`.
2. Attendre la fin du run : `build` doit réussir, `test` échouer avec `Expected: "OK" / Received: "KO"`, `deploy` être ignoré.
3. Restaurer `OK` avec le commit `Fix health check bug`.
4. Attendre un nouveau run réussi, puis consulter les deux artefacts.

L'exercice est réalisé sur ce dépôt de lab, sans application de production.

## Adaptations de l'énoncé

- Script `npm test` configuré explicitement pour Jest ; `npm start` et `npm run check` sont aussi fournis.
- Node.js 22 remplace Node.js 18 en fin de support ; les actions officielles checkout/setup-node utilisent leur génération v6.
- Injection explicite du secret par `env`, absente dans les exemples de l'énoncé ; aucune commande n'affiche le token, même avec redirection.
- Le fichier de version est conservé comme artefact pour pouvoir être vérifié après la fin du runner.
- Les actions sont fixées à leurs SHA complets ; `permissions: contents: read` limite les droits du workflow.
- La publication utilise le connecteur GitHub. Aucun `git push` natif vers GitHub n'est prétendu exécuté. Les exécutions Actions sont réelles et déclenchées par les mises à jour de la branche.

## Références

- [Node.js : versions et support](https://nodejs.org/en/about/previous-releases)
- [GitHub Actions : secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- [GitHub Actions : événements](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
