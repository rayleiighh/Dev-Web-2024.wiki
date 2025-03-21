# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```
# (REVOIR CETTE PAGE)
# 1. Liste des utilisateurs
* Administrateur : Peut accéder à toutes les données, modifier les appareils, gérer les utilisateurs secondaires, et consulter les alertes globales. Peut également supprimer des appareils ou des comptes utilisateurs.

* Client connecté (utilisateur principal) : Peut ajouter/supprimer des appareils, consulter la consommation en temps réel, planifier le mode nuit, recevoir des alertes, partager les accès à ses appareils.

* Utilisateur secondaire (partagé) : Dispose d’un accès restreint selon les permissions données (lecture seule ou modification). Peut consulter les données mais ne peut pas modifier les paramètres sans autorisation.

* Invité : Accès temporaire ou limité à la visualisation uniquement. Aucun droit d’interaction avec les appareils.



# 2. EPICs

EPIC 1 – Rayane Ben Lhaj
* Suivi et affichage de la consommation énergétique

  * Gérer et afficher les données de consommation des appareils connectés.

  * User Stories :

    * US-001 : Affichage en temps réel des consommations
    * US-002 : Historique détaillé et filtrage des consommations
Maquette associée : Tableau de bord + graphique interactif 


EPIC 2 – Mohamed Mokhtar El Mazani
* Gestion et contrôle des appareils

  * Ajouter, supprimer, activer/désactiver les appareils et gérer les paramètres comme le mode nuit.

  * User Stories :

    * US-004 : Ajout/Suppression d'appareils
    * US-005 : Activation/Désactivation des appareils
    * US-006 : Mode nuit
    * US-007 : Alerte sur seuil de consommation (facultatif)

Maquette associée : Gestion des appareils (boutons ON/OFF + planification)​

EPIC 3 – Hippolyte Amaury
* Partage et accès utilisateur

  * Gérer l’accès aux données par d'autres utilisateurs (famille, collègues, invités).

  * User Stories :

    * US-009 : Partage des données avec plusieurs utilisateurs
    * US-010 : Mode invité
Maquette associée : Gestion des rôles utilisateurs / paramètres de partage​


EPIC 4 – Saad Zebiri
* Authentification & sécurité

  * Gérer l’inscription, la connexion, la sécurisation des données (mot de passe, JWT, etc.).

  * User Stories (en cours de rédaction) :

    * En tant qu'utilisateur, je veux m’authentifier de manière sécurisée afin de protéger mes données.
Maquette associée : Écran de login / création de compte


EPIC 5 – Khasan Aktamirov
* Notifications et alertes

  * Notifier les utilisateurs en cas de surconsommation, dysfonctionnements ou événements importants.

  * User Stories (prévue) :

    * En tant qu’utilisateur, je veux être alerté quand un seuil est dépassé, afin d'agir rapidement.
Maquette associée : Centre de notifications​

Lien vers le backlog
Le backlog et les User Stories détaillées sont maintenus ici :
🔗 https://github.com/users/rayleiighh/projects/5




# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté