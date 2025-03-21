# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```
# (REVOIR LA PAGE)
# 1. Backend
Technologies choisies :
Node.js avec Express.js (framework web léger et rapide pour construire des API RESTful).
JWT (JSON Web Token) pour l’authentification des utilisateurs.
Mongoose pour interagir avec la base de données MongoDB.

1.1 Justification du choix :
Nous avons choisi Node.js car il permet de développer rapidement une API asynchrone, efficace et facilement scalable. Couplé à Express.js, cela facilite la création d’une API RESTful en respectant une architecture MVC claire
 


# 2. Backend : base de données
Technologie choisie :
* MongoDB (NoSQL) via le driver Mongoose

## 2.1 Justification du choix 
MongoDB est une base de données orientée document, parfaitement adaptée à notre structure d’application où les entités sont fortement imbriquées (utilisateurs → appareils → consommations). Mongoose permet une modélisation claire avec validation, relations, et middleware comme le pré-hachage des mots de passe

# 3. Frontend

Technologies choisies :
* React.js pour l’application web.

## 3.1 Justification du choix 
React est un framework moderne, réactif et modulaire. Il permet de créer des interfaces interactives, dynamiques et maintenables. React Native permet de mutualiser la logique métier entre le web et le mobile, optimisant notre temps de développement​.

Avantages :

* Composants réutilisables.
* Grande communauté, nombreux outils.
* Compatible avec Firebase pour les données en temps réel.

# 4. Autres choix
* JWT : pour une authentification sécurisée, simple à gérer avec les API REST.
* GitHub : versionning, CI/CD (GitHub Actions), gestion des issues.
* Figma : prototypage UI/UX des interfaces mobile/web.

