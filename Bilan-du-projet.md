# 0. Lien de la vidéo de présentation du projet 
Vidéo déposé sur le canal teams et sur [Youtube](https://youtu.be/3IYCpe-y8Ic)

# 1. Bilan de la web app réalisée

Nous sommes très fiers du résultat obtenu au terme de ces quatre mois de travail : l’ensemble des phases (spécifications, conception, développement, tests et déploiement) a été mené à bien dans les délais impartis. L’équipe est pleinement satisfaite de la qualité fonctionnelle et technique de l’application.

Nous avons atteint tous les objectifs : toutes les User Stories prévues ont été implémentées et validées en recette. Le planning a été respecté, aucun jalon n’a été décalé grâce à une gestion rigoureuse des Sprints. Pour la prochaine itération, nous envisageons de renforcer l’expérience utilisateur (UX), d’ajouter un dashboard de statistiques plus riche et de prévoir une phase de tests de charge / performance.



### Bugs résiduels & dette technique

Après de longues sessions de tests unitaires, d’intégration et de tests manuels en équipe, nous n’avons pas identifié de « bugs » bloquants ni de régressions critiques en production. La couverture de tests actuelle est de 60 – 70 % sur certaines branches de logique métier, notamment dans les controllers. Il conviendrait de consolider la validation et la sanitation dans les schémas Mongoose via des hooks et des messages d’erreur standardisés. De plus, la gestion des logs gagnerait à être unifiée, en adoptant un préfixe cohérent pour les erreurs (plutôt que d'utiliser un format :  `Erreur …`) et en centralisant les logs via une solution comme Winston.





### Évolution d’architecture

1. Mise en place d’un middleware JWT mixte (`autoriserAppareils`), afin de réutiliser la même couche d’authentification pour l’utilisateur et l’appareil (device).  
2. Séparation des responsabilités : extraction des services d’envoi de mail/SMS (`notificationsService`), et factorisation des règles métier dans les `jobs` (génération de notifications info).  
3. Passage en WebSocket pour les flux de consommation temps réel, ce qui a nécessité de découpler le controller de la logique d’émission d’événements.

Ces ajustements ont amélioré la maintenabilité, la réutilisabilité et la clarté du code ; ils pourront servir de base pour l’ajout futur de fonctionnalités (API publiques, micro-services, etc.).


# 2. Points forts du projet
## Global

Le projet a été mené à bien grâce à une forte implication de l’équipe, une organisation fluide et une répartition naturelle des tâches. Même si la stack technique MERN et les fonctionnalités JWT étaient classiques, leur mise en œuvre a été robuste et bien structurée.
L’aspect temps réel du dashboard, les notifications automatiques et l’interface utilisateur ont été salués par notre encadrant, Mr Ramsamy, qui a souligné la qualité globale de l’application malgré les ajustements hebdomadaires.

L’un des plus grands succès a été notre capacité à travailler ensemble efficacement : l’écoute, la coordination et la bienveillance dans l’équipe ont joué un rôle crucial dans la réussite du projet. Chacun a eu l’espace de s’exprimer, d’apporter ses idées, et cela s’est ressenti dans la cohérence du produit final.

### Étudiant 1 – Mohamed Mokhtar El Mazani

* Contribution principale : Implémentation du tableau de bord en temps réel.

* User Story clé : US-001 – Affichage en temps réel des consommations électriques.

* Point fort : Très impliqué dans la logique de consommation dynamique, Mohamed a développé un composant réactif et fluide qui se met à jour automatiquement toutes les 10 secondes, sans rechargement.

* Qualité remarquable : Travail acharné et souci de la précision dans l’affichage des données.

### Étudiant 2 – Ben Lhaj Rayane
* Contributions principales : Notifications programmées, préférences utilisateur.

* User Stories : US-007 (notifications quotidiennes), US-010 (gestion des préférences).

* Point fort : A su mettre en place une logique back-end précise pour gérer les tâches planifiées (via cron) et un système de préférences personnalisables.

* Qualité remarquable : Coordination, rigueur et soin dans l’expérience utilisateur.

### Étudiant 3 – Zebiri Saad
* Contributions principales : Gestion du profil utilisateur, sécurité des actions sensibles.

* User Stories : US – Profil utilisateur, US – Authentification et réinitialisation.

* Point fort : A pris en charge des parties critiques de l’application liées à la sécurité et à l’authentification, y compris le reset de mot de passe avec token sécurisé et la mise à jour de l’email avec confirmation.

* Qualité remarquable : Esprit analytique et réflexion en profondeur sur l’UX et la sécurité.

### Étudiant 4 – Khasan Aktamirov
* Contribution principale : Support transverse sur les choix techniques et la cohérence d’ensemble.

* User Stories : A contribué de manière transversale à plusieurs aspects de l’application.

* Point fort : A apporté une vraie valeur ajoutée lors des phases de recherche et d'optimisation technique.

* Qualité remarquable : Curiosité technique et capacité à proposer des solutions adaptées.

# 3. Bilan de la Collaboration
## Bilan de l'organisation du groupe
Nous n’avions pas défini de rôles formels (scrum master, lead dev…), mais la répartition des tâches s’est faite naturellement selon les préférences et les compétences de chacun.
Nous organisions des réunions régulières via Discord, Teams ou même Snapchat, environ 2 à 3 fois par semaine, pour faire le point et répartir les prochaines tâches.

La communication a été notre principal levier pour résoudre les éventuels blocages : chaque désaccord ou difficulté a été traité collectivement et avec bienveillance. L’esprit d’équipe a joué un rôle central dans l’avancement fluide du projet.

## Bilan de l'utilisation de Git
Nous avons mis en place une stratégie Git basée sur des branches par fonctionnalité, que nous mergions ensuite sur une branche develop, puis main pour la mise en production.
Les conflits étaient rares, mais lorsqu’ils survenaient, nous les résolvions ensemble en réunion, en présence de tous les développeurs concernés.
Chaque membre s’occupait de ses propres merges, tout en vérifiant les PRs des autres pour éviter les erreurs ou doublons.

## Bilan de l'utilisation du gestionnaire de tâches
Nous n’avons pas utilisé d’outil dédié à la gestion du temps comme Trello ou Jira, ce qui a parfois compliqué le suivi fin des tâches.
Cela dit, nous mettions à jour le wiki dès que nécessaire et communiquions activement sur les priorités à venir.
Grâce au déploiement continu et au suivi collectif, chacun avait une vision claire de l’état d’avancement du projet.


## Temps (estimé) consacré au projet 

| Type de tâche     | Mohamed | Rayane | Saad  | Khasan |
|-------------------|---------|--------|-------|--------|
| Formation         |   12h   |  12h   |  12h  |  12h   |
| Analyse US        |   7h   |  7h   |  7h  |  7h   |
| Réunion           |   30h   |  30h   |  30h  |  30h   |
| Backend           |   35h   |  30h   |  25h  |  25h   |
| Backend DB        |   20h   |  15h   |  15h  |  15h   |
| Backend API       |   20h   |  20h   |  20h  |  15h   |
| Frontend          |   30h   |  35h   |  30h  |  25h   |
| Rédaction wiki    |    6h   |   8h   |   3h  |   3h   |
| Tests & Debug     |   9h   |  3h   |  3h  |  10h   |
| Déploiement       |   3h   |   10h   |   3h  |   2h   |
| Support & Design  |    10h   |  5h   |   5h  |  3h   |
| **Total**         | **182h**|**175h**|**153h**|**147h**|


## Analyse réflexive
Globalement, la charge de travail a été bien répartie, même si certains membres ont pu y consacrer un peu plus de temps, notamment Mohamed et Rayane.
Nous avons souvent travaillé ensemble en temps réel sur Discord, mais aussi individuellement lorsque cela s’y prêtait – avec un bon niveau de confiance mutuelle.

Avec du recul, nous aurions pu organiser plus de réunions formelles pour clarifier davantage les jalons et gagner en efficacité. L’expérience acquise sur ce premier projet web nous permettra d’être plus rigoureux dans l’utilisation de Git, des outils collaboratifs et du suivi projet à l’avenir.


# Bilans individuels

_[Ne pas oublier de remettre le formulaire individuel qui fera office de rapport individuel.]_
