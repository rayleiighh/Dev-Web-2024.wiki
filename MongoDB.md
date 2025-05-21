# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans MongoDB ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```
## 1. Les données dans MongoDB

Le projet utilise MongoDB Atlas pour stocker les données de l’application. Plusieurs collections sont utilisées pour structurer les différentes entités du système, notamment :

* `utilisateurs`
* `appareils`
* `multiprises`
* `consommations`
* `notifications`

Chaque collection suit une structure cohérente au format `JSON`. Par exemple, voici un extrait du format utilisé pour un `appareil connecté` :

```json
{
  "nom": "Prise 1 en physique",
  "multiprise": "ObjectId(...)",
  "etat": true,
  "seuilConso": 0,
  "gpioIndex": 0,
  "modeNuit": {
    "actif": false,
    "heureDebut": null,
    "heureFin": null
  },
  "favori": true,
  "createdAt": "...",
  "updatedAt": "..."
}
```
Et pour une `multiprise` :
```json
{
  "nom": "Nouvelle multiprise",
  "identifiantUnique": "RASP_3",
  "secret": "clé_secrète",
  "statut": "actif",
  "utilisateurs": [ObjectId("..."), ...],
  "dateAppairage": "..."
}
```
Ces données sont automatiquement horodatées et parfois reliées entre elles via des références **`MongoDB`** (`ObjectId`).
## 2. Enregistrement de données

Les données sont enregistrées de plusieurs façons :

* Par le `Raspberry Pi` via le **Wi-Fi**, qui envoie des requêtes `HTTPS` vers l’API `Express` hébergée.
* Par `l’application web`, grâce aux routes de l’API développées en **Node.js/Express**.
* Initialement, les données ont aussi été insérées à la main via `Postman` pour les tests.

L’API contient les routes nécessaires pour enregistrer les données (par exemple `POST /api/consommation`). Le backend utilise `Mongoose` comme ODM pour gérer la communication entre l’application et la base **`MongoDB`**.

## 3. Récupération de données

La récupération des données est assurée par les routes **GET** de l’API. Par exemple, la route `GET /api/consommation` permet de récupérer les mesures liées à un utilisateur, protégées par un middleware d’**authentification** (`verifAuthUtilisateur`).

Ces données sont ensuite utilisées dans plusieurs parties de l’application :

* Le `dashboard` de suivi de consommation
* La page `historique` avec filtres (**par date, par multiprise, etc.**)
* La liste des `appareils` connectés

Un travail de filtrage a été effectué notamment dans la page historique pour permettre une lecture plus ciblée des données selon les préférences de l'utilisateur.

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

La base de données est hébergée sur MongoDB Atlas, un service cloud fiable et performant. L’accès se fait via une URI sécurisée, protégée par un système de `login/mot de passe`. De plus, pour des raisons de sécurité, chaque adresse IP devant accéder à la base doit être déclarée et autorisée dans l’interface MongoDB Atlas.

Le projet utilise actuellement un cluster en ligne, ce qui permet d’avoir une base de données accessible depuis n’importe quelle machine autorisée. Aucune difficulté majeure n’a été rencontrée. L’équipe a même été agréablement surprise par la simplicité d’utilisation et la cohérence globale de MongoDB Atlas.