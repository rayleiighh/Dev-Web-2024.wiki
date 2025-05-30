# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

Trois éléments essentiels doivent être protégés :

* Le `code source`, pour éviter des modifications malveillantes ou du vol de propriété intellectuelle.
* La base de données` MongoDB`, qui contient des informations sensibles liées aux utilisateurs, aux appareils et à leur consommation électrique.
* Le `serveur`, qui héberge l’API et qui doit rester disponible, intègre et non compromis.

Ces éléments doivent être protégés selon les principes de sécurité : `confidentialité, intégrité, disponibilité` (**CIA**).

## 1.2 Risques

Pour chacun de ces biens, les risques identifiés sont les suivants :

* **`Base de données`** : accès **non autorisé** (risque moyen, impact élevé), injection de données malveillantes (risque faible, **impact élevé**).
* **`Serveur backend`** : attaque par **DDoS** (risque faible, impact élevé), faille via une dépendance obsolète (risque moyen).
* **`Code source`** : fuite accidentelle via **GitHub** (risque moyen), attaque via dépendance non vérifiée (risque faible).  

## 1.3 Contre-mesures

* Accès à la base **MongoDB Atlas** protégé par authentification forte (utilisateur + mot de passe) et filtrage IP.
* Utilisation de **Mongoose** pour éviter les injections de type NoSQL.
* Le serveur est hébergé via `Render`, sans autres ports exposés que ceux nécessaires. Les variables d’environnement sont stockées de manière sécurisée.
* Les mots de passe sont `hashés` côté backend (via `bcrypt`).
* L’API est protégée par un système de middleware d’authentification (**verifAuthUtilisateur**).
* Toutes les requêtes passent par HTTPS.
* Les dépendances sont régulièrement mises à jour pour réduire les risques liés aux failles connues.

## 1.4 Suivi de la sécurisation

Actuellement, la surveillance de l’application passe par des retours manuels et l’observation du comportement en production. Les erreurs sont consultées via les consoles de Vercel et Render, et les comportements suspects peuvent être surveillés dans les logs serveur.

En situation réelle, une personne ou une équipe technique serait désignée pour assurer une surveillance continue, effectuer des analyses régulières des logs, et répondre rapidement à toute alerte.

## 1.5 Diagramme de flux de données
![image](https://github.com/user-attachments/assets/4c861103-31cc-4b0c-a795-e00cf2d2739f)

* Les flux sont sécurisés via HTTPS
* La communication entre le frontend, le backend, et la base est structurée autour d’un schéma RESTful
* Le Raspberry est un acteur autonome qui poste des données à intervalle régulier

# 2. Sécurisation

Les actions concrètes mises en place pour sécuriser le projet sont les suivantes :

* Utilisation de `HTTPS` sur tous les échanges réseau.
* API et base de données uniquement accessibles par les services autorisés.
* `Mots de passe` **hashés** avant stockage.
* **Authentification** obligatoire pour accéder aux routes protégées.
* Environnement de production **séparé** de l’environnement de développement.
* Pas de ports ouverts inutilement sur `Render`.
* Bibliothèques **maintenues à jour** (vérification régulière via npm audit).
* Stockage sécurisé des variables sensibles via les interfaces de **`Render`** et **`Vercel`**.

# 3. Validation de la sécurité

Nous avons utilisé les outils intégrés à Render et Vercel pour vérifier que les builds sont sains et que l’environnement de production est stable. Les éventuelles erreurs de déploiement ou incohérences sont détectées automatiquement lors du push dans la branche `main`.

Bien qu’aucun pentest externe n’ait été réalisé par un autre groupe, nous avons nous-mêmes cherché à exploiter certains comportements erronés ou à tester des injections côté API, sans succès. Aucun comportement critique n’a été identifié.

# 4. Cadre légal

## 4.1 Contraintes légales

En tant qu’application traitant des données personnelles (liées aux utilisateurs) et des habitudes de consommation, notre projet est soumis aux principes du `RGPD` (Règlement Général sur la Protection des Données).

Cela implique notamment :

* Une gestion **responsable** des données utilisateurs.
* Le **droit** à l’information, à la suppression et à la portabilité des données.
* Le principe de **minimisation** des données collectées.

## 4.2 Mise en oeuvre de ces contraintes

Dans le cadre du projet :

* Aucune donnée sensible inutile **n’est collectée **(pas d’adresse, ni de données de paiement, etc.).
* Les données utilisateur sont stockées de manière **sécurisée**.
* L’utilisateur a la **possibilité** de supprimer son compte, ce qui entraîne l’effacement associé des données.
* Les accès à la base Mongo sont **filtrés et protégés**.

# 5. Bilan et Limites

La sécurisation mise en place est suffisante pour un projet académique et offre déjà un bon niveau de protection. Néanmoins, certaines améliorations seraient nécessaires dans un contexte de production réel :

* Ajout de logs et d’outils de monitoring plus poussés (comme `LogRocket` ou `Sentry`).
* **Implémentation** de rate limiting pour éviter les attaques par brute-force.
* Création d’un système de **journalisation** des accès.
* Mise en place d’une politique de **backup automatique** pour MongoDB.
* Une **documentation de sécurité** plus complète (politique de mot de passe, audit régulier…).













