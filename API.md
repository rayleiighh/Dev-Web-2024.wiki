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

L’API a été développée en Express.js, dans le cadre d’un projet MERN. Même si nous n’avons pas utilisé de routeurs séparés de manière formelle, plusieurs points d’entrée ont été définis selon les fonctionnalités nécessaires, notamment pour les notifications, l’authentification ou encore la gestion de la consommation par exemple :

* `/api/notifications`
* `/api/auth`
* `/api/consommation`

Nous avons choisi d’utiliser le format kebab-case pour nommer nos endpoints afin de garantir une certaine cohérence. L’API respecte les principes REST : les méthodes HTTP sont utilisées selon leur usage prévu, avec GET pour les consultations, POST pour l’ajout de données, PUT pour les mises à jour, et DELETE pour les suppressions éventuelles. L’API fonctionne aussi bien en local qu’en production grâce à un déploiement sur Render.

## 2. Documentation de l'API

La documentation complète de l’API n’est pas encore finalisée, mais elle est prévue dans un futur README. Actuellement, toutes les informations relatives aux endpoints se trouvent directement dans le code.

Chaque route a été pensée pour correspondre à une ressource claire, comme les notifications ou les utilisateurs, mais aucune description formelle n’a encore été rédigée. Les paramètres attendus, les exemples de requêtes, ainsi que les réponses JSON sont pour l’instant uniquement visibles dans les fichiers du backend. Une fois la documentation mise en place, elle inclura pour chaque ressource les méthodes disponibles, les paramètres attendus, des exemples concrets de requêtes, ainsi que les réponses attendues.

## 3. Outils utilisés pour développer et tester l'API 

Le développement et les tests de l’API ont été réalisés avec Postman, ce qui a permis de tester facilement les différents endpoints tout au long de l’avancement du projet. L’équipe a également mis en place quelques tests automatisés, bien que la technologie utilisée pour ces tests n’ait pas encore été précisée.

Voici un exemple de requête fonctionnelle en production :
```bash
POST https://dev-web-2024.onrender.com/api/notifications/generer-infos
Content-Type: application/json

{
  "identifiantUnique": "RASP_3",
  "value": 60
}
```