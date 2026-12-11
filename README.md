# Agentic Software Factory

Dépôt de test du pilote qui relie un ticket Paperclip à une pull request GitHub.

## Vérification locale

Depuis la racine du dépôt, après avoir commité les changements sur la branche de travail, exécuter :

```sh
git fetch origin main
git diff --check origin/main...HEAD
```

La commande vérifie l’absence d’erreurs d’espacement et de marqueurs de conflit dans les changements proposés. Elle se termine avec le code 0 si le contrôle réussit.

Le dépôt ne contient encore ni suite de tests applicatifs ni workflow GitHub Actions.

## Modèle Paperclip « Software Factory »

Le dossier [`paperclip/software-factory`](paperclip/software-factory/) est un modèle d’organisation pour Paperclip 2026.1207.0. Il fournit le projet **Pilote**, l’agent Codex **Implémentation** et le ticket **Documenter la commande de tests locaux**, placé dans le backlog.

Sur une instance Paperclip autohébergée, connectez-vous comme administrateur, puis prévisualisez et importez le dossier depuis les paramètres de l’organisation. En ligne de commande, avec une session Paperclip déjà authentifiée :

```sh
paperclipai company import ./paperclip/software-factory --target new --dry-run
paperclipai company import ./paperclip/software-factory --target new
```

Dans l’interface, laissez l’option de pause des agents importés sélectionnée. Avant d’activer l’agent, sélectionnez un runtime local avec Codex authentifié et vérifiez le test **Harness / Runtime**. Confirmez le workspace du projet et l’isolation Git sur le premier run. Pour réutiliser le modèle sur un autre dépôt, changez l’URL et la branche du workspace.

Configurez dans GitHub l’identité dédiée au pilote, la revue humaine et les checks requis sur la branche de base. Renseignez le seuil d’alerte et le plafond du pilote dans Paperclip selon votre enveloppe. Démarrez ensuite le ticket manuellement. Pour ce dépôt, rattachez la [PR pilote existante](https://github.com/episanchez/agentic-software-factory/pull/1) avant toute relance.
