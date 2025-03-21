# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

Nous avons adopté un workflow Git basé sur le modèle “Feature Branch”, qui favorise la collaboration en équipe et limite les conflits lors du développement. Voici les grandes lignes de notre stratégie :

Structure du workflow

* `main` : branche stable utilisée pour les versions livrables et testées de l’application.
* `develop` : branche de développement intégrant les fonctionnalités validées avant fusion dans `main`.
* `develop-<nom>` : branches dédiées à une fonctionnalité spécifique (ex: `develop-connexion`, `develop-dashboard`).
* `hotfix/<nom>` : utilisées pour corriger rapidement des bugs critiques détectés en production.


Cycle de contribution

* Chaque membre du groupe crée une branche `develop-` liée à son EPIC.
* Il développe et teste localement la fonctionnalité.
* Une fois terminée, la branche est mergeée dans `develop` via une pull request avec revue de code.
* La branche `develop` est régulièrement mise à jour avec toutes les fonctionnalités validées.
* En fin de sprint ou avant déploiement, `develop` est fusionnée dans `main`.

Avantages du workflow utilisé

* Permet à chaque étudiant de travailler indépendamment sur son EPIC sans bloquer les autres.
* Facilite la relecture de code (pull requests) et la détection des conflits.
* Offre une traçabilité claire des évolutions du projet.
* Compatible avec des outils comme GitHub Actions pour CI/CD et vérification automatique.

👥 Utilisation effective par l’équipe
Tous les membres du groupe utilisent GitHub pour versionner leur code et collaborer :

* Repository partagé : [GitHub du projet](https://github.com/rayleiighh/Dev-Web-2024)
* Backlog + assignation des tâches : [Board GitHub Project](https://github.com/users/rayleiighh/projects/5)
* Commits fréquents et bien commentés.