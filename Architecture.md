# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```
# (PAGE A REVOIR)
# 1. Backend

## 1.1 Organisation du code
Le backend suit une architecture MVC classique pour assurer modularité et maintenabilité. Il est codé en Node.js avec Express.js pour la gestion des routes, et utilise MongoDB via Mongoose pour la persistance des données. Voici l’arborescence principale :

backend/
* ├── config/                  # Connexion à MongoDB
* ├── controllers/            # Logique métier
* ├── middleware/             # Authentification JWT
* ├── models/                 # Modèles Mongoose (Utilisateur, Appareil, etc.)
* ├── routes/                 # Définition des routes de l’API REST
* └── server.js               # Point d’entrée du serveur Express

Voir les fichiers *.js dans models/ et controllers/ pour le détail de chaque entité​

## 1.2 Diagramme de classes UML
Diagramme UML disponible ici :

![diagramme](https://github.com/user-attachments/assets/3c740809-b993-4e06-9dad-2a4840ab7f04)

Résumé :

Un Utilisateur possède plusieurs Appareils
Chaque Appareil est lié à des Consommations
Les Notifications sont déclenchées lorsqu’un seuil de consommation est dépassé
Les relations sont modélisées par des ObjectId avec des références (ref) entre collections Mongoose


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données
* La base MongoDB contient 4 collections principales : utilisateurs, appareils, consommations, notifications.
* Les relations sont gérées par Mongoose avec des références (populate) pour reconstruire les liaisons entre documents.
* Chaque document est horodaté (createdAt, updatedAt) grâce à l’option timestamps: true.

Justification des choix : 
* Structure NoSQL idéale pour des données en temps réel et des structures évolutives.
* Relation souple entre utilisateurs et appareils.
* Stockage efficace des mesures de consommation sans schéma rigide.

## 2.2 Résumé du fonctionnement général de l'application 
Schéma global d'architecture : 
![image](https://github.com/user-attachments/assets/5df49f01-cd20-4b02-8e6b-2eb6b45b60a1)

Et côté utilisateur :

![image](https://github.com/user-attachments/assets/307adca5-c270-433d-a350-73c74e0234b7)



* Utilisation de JWT pour sécuriser les accès aux endpoints.

# 3. Frontend

## 3.1 Organisation du code
* Le frontend est développé en React.js pour la version web et React Native pour l'application mobile.
* Utilisation de hooks, components, context API et axios pour la communication avec le backend.

frontend/
* ├── assets/               # Fichiers statiques : icônes, images, logos
* ├── components/           # Composants réutilisables (boutons, cartes, icônes personnalisées)
* ├── context/              # Gestion du contexte global (ex. : utilisateur connecté)
* ├── middleware/           # Middleware de protection des routes (authentification)
* ├── pages/                # Pages principales de l’application (Dashboard, Login, Paramètres, etc.)
* ├── services/             # Fonctions pour les appels API via axios
* ├── App.js                # Point d’entrée principal (déclaration des routes)
* └── index.js              # Fichier racine qui monte l’application React


## 3.2 Apparence
Quelques captures issues du figma [Template PowerTrack.pdf](https://github.com/user-attachments/files/19397348/Template.PowerTrack.pdf) : 

* Écran d’accueil : authentification fluide (login/signup)
* Dashboard utilisateur : graphique de consommation + liste d’appareils
* Notifications : historique et alertes en cas de surconsommation
* Gestion appareils : activation, suppression, mode nuit

Choix design :

* Design épuré basé sur un thème bleu/blanc, pour refléter à la fois la clarté des données et l'aspect énergétique.
* Navigation intuitive, avec des icônes claires et une typographie accessible.
* Mode sombre prévu à terme, mais non prioritaire dans cette première version.

