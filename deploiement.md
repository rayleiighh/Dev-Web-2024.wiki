# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

L’application **front-end** a été hébergée sur **`Vercel`**, principalement pour sa **simplicité** d’utilisation, sa **gratuité** et son **intégration** directe avec **`GitHub`**. À chaque push dans la branche main, **`Vercel`** détecte automatiquement les modifications et déploie une nouvelle version de l’application. Cette automatisation nous a permis de gagner du temps et d’éviter les déploiements manuels.

Une configuration minimale a été nécessaire : il a fallu définir les paramètres de build (`npm run build`) et renseigner les variables d’environnement nécessaires à l’application pour fonctionner correctement (par exemple pour remplacer les URLs localhost en production). Le service utilisé est entièrement **gratuit**.

En termes de performances, Vercel propose une distribution **`CDN globale`**, permettant un chargement rapide des pages dans le monde entier. Toutefois, en version gratuite, aucune garantie de **`SLA`** (service level agreement) n’est fournie, et certaines optimisations avancées (custom caching, monitoring pro) ne sont pas accessibles.

## 2. Choix du serveur d'hébergement

Le **back-end** (API) a été hébergé sur **`Render`**, là encore pour des raisons de **gratuité** et de **facilité** de déploiement. Comme pour le front-end, l’outil est connecté à **GitHub** et déclenche automatiquement un redéploiement dès qu’un push est détecté dans la branche principale.

La configuration du serveur est celle de l’offre **gratuite Render**, soit `0.1 CPU` et `512 MB de RAM`. Ce serveur **gratuit** est largement suffisant pour des tests et un usage léger, mais présente quelques **_limitations_**, notamment le mode veille automatique après une période d’inactivité. Cela entraîne parfois des délais au premier chargement de l’API.

Ce choix permet cependant un bon équilibre entre accessibilité et rapidité de mise en ligne.

## 3. Technique de déploiement

Le déploiement se fait en moyenne **1 à 2 fois par semaine**, souvent le mercredi. Dès qu’une tâche est terminée et validée par le groupe, le code est intégré à la branche `main`. À ce moment-là, **`Vercel`** et **`Render`** déclenchent automatiquement le redéploiement.

L’étape de déploiement est donc très fluide :

* Le `code` est écrit et testé en local.
* Une fois prêt, il est poussé sur **GitHub** (`branche main`).
* **`Vercel`** et **`Render`** détectent ce push et reconstruisent le projet.
* Les dernières modifications sont visibles quelques minutes plus tard sur les URLs de production.

Des variables d’environnement ont été renseignées sur les deux plateformes pour assurer la compatibilité avec MongoDB, l’authentification ou encore les URLs du backend.

Un lien vers une page dédiée détaillant l’ensemble de la procédure de déploiement a été ajoutée dans le wiki.

## 4. Automatisation (CI/CD)

Une forme de CI/CD automatique a été mise en place grâce aux intégrations natives proposées par **`Vercel`** et **`Render`**. À chaque push dans la branche principale, les deux plateformes reconstruisent et redéploient automatiquement la version la plus à jour du front-end et du back-end.

**`Vercel`** et **`Render`** effectuent également des vérifications automatiques avant chaque déploiement, incluant la vérification du `build`. Cela permet de s’assurer qu’aucune erreur de compilation ne bloque la mise en ligne.

Nous n’avons pas encore mis en place de pipeline CI plus poussée (avec tests unitaires, étapes conditionnelles, etc.), mais cela pourrait être envisagé dans une version future du projet.
