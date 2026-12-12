---
kind: task
name: Documenter la commande de tests locaux
slug: documenter-tests-locaux
project: pilote
assignee: implementation
---

Documenter dans le `README.md` la commande de vérification réellement disponible dans le dépôt pilote. Le changement se limite au README.

- Exécuter la commande documentée et reporter son résultat. Si le dépôt contient une suite de tests, utiliser sa commande officielle. Pour le dépôt vide de code applicatif, utiliser `git diff --check origin/main...HEAD` et signaler l’absence de suite applicative.
- Vérifier les checks GitHub associés au commit de la PR et signaler ceux qui sont absents.
- Consigner dans Paperclip la branche, la PR et les contrôles exécutés. Si une PR existe déjà pour ce changement, la rattacher au ticket et réutiliser sa branche si elle est encore en revue.
