# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

L’API a été développée avec Express.js dans une architecture **MERN** (MongoDB, Express, React, Node). L’application expose des ressources RESTful via différents points d’entrée, chacun correspondant à une entité métier bien définie : multiprises, appareils, utilisateurs, consommations, notifications, authentification et contact.

Les endpoints sont regroupés de façon logique sous des chemins du type `/api/<ressource>`. Le nommage suit une convention kebab-case, cohérente avec les bonnes pratiques REST. L’API accepte les méthodes classiques `GET, POST, PUT, DELETE` selon le contexte. Le tout fonctionne en local comme en production (Render).

## 2. Documentation de l'API

La documentation complète de l’API n’est pas encore finalisée, mais elle est prévue dans un futur README. Actuellement, toutes les informations relatives aux endpoints se trouvent directement dans le code.

Chaque route a été pensée pour correspondre à une ressource claire, comme les notifications ou les utilisateurs, mais aucune description formelle n’a encore été rédigée. Les paramètres attendus, les exemples de requêtes, ainsi que les réponses JSON sont pour l’instant uniquement visibles dans les fichiers du backend. Une fois la documentation mise en place, elle inclura pour chaque ressource les méthodes disponibles, les paramètres attendus, des exemples concrets de requêtes, ainsi que les réponses attendues.

### 2.1 `/api/multiprises`

Description : Gère les multiprises connectées associées à un utilisateur.

Méthodes disponibles : GET, POST, PUT, DELETE

**Exemple de requête POST :**

```json
POST /api/multiprises
{
  "nom": "Multiprise Bureau",
  "identifiantUnique": "RASP_3"
}
```
**Exemple de réponse :**

```json
{
  "_id": "...",
  "nom": "Multiprise Bureau",
  "identifiantUnique": "RASP_3",
  "statut": "actif"
}
```
### 2.2 `/api/appareils`
Description : Permet de gérer les appareils branchés sur une multiprise.

Méthodes disponibles : GET, POST, PUT, DELETE

**Exemple de requête POST :**

```json
POST /api/appareils
{
  "nom": "Prise 1 en physique",
  "multiprise": "ObjectId(...)",
  "etat": true
}
```
### 2.3 `/api/consommations`
Description : Gère l'enregistrement et la récupération des données de consommation électrique.

Méthodes disponibles : GET (authentifié)

**Exemple de requête GET :**

```bash
GET /api/consommations
Authorization: Bearer <token>
```

**Exemple de réponse :**

```json
[
  {
    "appareil": "ObjectId(...)",
    "valeur": 35,
    "timestamp": "2025-05-30T12:00:00Z"
  }
]
```

### 2.4 `/api/notifications`
Description : Gère les notifications d’alerte ou informatives envoyées aux utilisateurs.

Méthodes disponibles : POST, GET

**Exemple de requête POST (production) :**

```bash
POST https://dev-web-2024.onrender.com/api/notifications/generer-infos
Content-Type: application/json

{
  "identifiantUnique": "RASP_3",
  "value": 60
}
```

### 2.5 `/api/utilisateurs`
Description : Permet la gestion des comptes utilisateurs.

Méthodes disponibles : GET, POST, PUT, DELETE

Détails supplémentaires : certaines routes sont protégées par un middleware verifAuthUtilisateur.

### 2.6 `/api/device-auth`
Description : Routes spécifiques à l’authentification des Raspberry Pi (appairage avec une multiprise).

**Méthodes disponibles** : POST

### 2.7 `/api/contact`
Description : Permet d’envoyer un message via un formulaire de contact (ex : support utilisateur).

Méthodes disponibles : POST


## 3. Outils utilisés pour développer et tester l'API 

L’API a été développée en utilisant Visual Studio Code et testée avec Postman, qui permet d’envoyer des requêtes aux différentes routes et de vérifier les réponses. En production, les tests continuent via l’interface ou des scripts simples.

Des tests automatisés basiques ont été mis en place, mais la technologie exacte (ex. Jest, Supertest) reste à formaliser.

## 4. Exemple de requête fonctionnelle
Voici un exemple de requête testée en environnement de production, qui fonctionne pleinement et génère une notification informative :

```bash
POST https://dev-web-2024.onrender.com/api/notifications/generer-infos
Content-Type: application/json

{
  "identifiantUnique": "RASP_3",
  "value": 60
}
```
Cette route est utilisée par les Raspberry Pi connectés pour transmettre la consommation électrique à la plateforme.