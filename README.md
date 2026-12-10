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
