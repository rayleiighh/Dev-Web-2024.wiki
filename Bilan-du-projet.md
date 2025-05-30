# 0. Lien de la vidéo de présentation du projet 
Vidéo déposé sur le canal teams et sur [Youtube](https://youtu.be/3IYCpe-y8Ic)

# 1. Bilan de la web app réalisée

Nous sommes très fiers du résultat obtenu au terme de ces quatre mois de travail : l’ensemble des phases (spécifications, conception, développement, tests et déploiement) a été mené à bien dans les délais impartis. L’équipe est pleinement satisfaite de la qualité fonctionnelle et technique de l’application.

Nous avons atteint tous les objectifs : toutes les User Stories prévues ont été implémentées et validées en recette. Le planning a été respecté, aucun jalon n’a été décalé grâce à une gestion rigoureuse des Sprints. Pour la prochaine itération, nous envisageons de renforcer l’expérience utilisateur (UX), d’ajouter un dashboard de statistiques plus riche et de prévoir une phase de tests de charge / performance.



### Bugs résiduels & dette technique

Après de longues sessions de tests unitaires, d’intégration et de tests manuels en équipe, nous n’avons pas identifié de « bugs » bloquants ni de régressions critiques en production. La couverture de tests actuelle est de 60 – 70 % sur certaines branches de logique métier, notamment dans les controllers. Il conviendrait de consolider la validation et la sanitation dans les schémas Mongoose via des hooks et des messages d’erreur standardisés. De plus, la gestion des logs gagnerait à être unifiée, en adoptant un préfixe cohérent pour les erreurs (plutôt que de d'utiliser un format :  `Erreur …`) et en centralisant les logs via une solution comme Winston.





### Évolution d’architecture

1. Mise en place d’un middleware JWT mixte (`autoriserAppareils`), afin de réutiliser la même couche d’authentification pour l’utilisateur et l’appareil (device).  
2. Séparation des responsabilités : extraction des services d’envoi de mail/SMS (`notificationsService`), et factorisation des règles métier dans les `jobs` (génération de notifications info).  
3. Passage en WebSocket pour les flux de consommation temps réel, ce qui a nécessité de découpler le controller de la logique d’émission d’événements.

Ces ajustements ont amélioré la maintenabilité, la réutilisabilité et la clarté du code ; ils pourront servir de base pour l’ajout futur de fonctionnalités (API publiques, micro-services, etc.).


# 2. Points forts du projet

_[Eléments que vous souhaitez mettre en avant pour l'évaluation : réalisation particulièrement qualitative, dépassements, bonus originaux, ... ]_

## Global 

## Etudiant 1

## Etudiant 2

## Etudiant 3

## Etudiant 4

# 3. Bilan de la Collaboration

[Quelles conclusions tirez-vous de cette collaboration au niveau des interactions, des outils, du temps?  Que changeriez vous une prochaine fois pour améliorer ça? Proposez des pistes/mesures **concrètes**. ]

## Bilan de l'organisation du groupe

## Bilan de l'utilisation de Git

## Bilan de l'utilisation du gestionnaire de tâches

## Temps consacré au projet 

[Tableau à adapter à votre projet sur base de vos timesheets]

| Type de tâche | Etudiant 1 | Etudiant 2 | Etudiant 3 |  Etudiant 4 |
|---------------|------------|------------|------------|------------|
| Formation     |      xxh   |            |            |            |
| Analyse US    |      xxh   |            |            |            |
| Réunion       |      xxh   |            |            |            |
| Backend       |      xxh   |            |            |            |
| Backend DB    |      xxh   |            |            |            |
| Backend API   |      ...   | ...        |            |            |
| Frontend      |            |            |            |            |
| Rédaction wiki|            |            |            |            |
| ...           |            |            |            |            |
| **Total**     |   **xxxh** |**xxxh**    |            |            |

_[+ analyse réflexive : Qu'avez-vous pensé de l'investissement en temps ? Comment les efforts ont-ils été réparti dans le projet ? Le travail a-t-il été équilibré entre vous?  ]_


# Bilans individuels

_[Ne pas oublier de remettre le formulaire individuel qui fera office de rapport individuel.]_
