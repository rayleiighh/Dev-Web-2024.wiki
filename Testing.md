# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

**Outil de test**  
- Framework : Jest  
- Configuration Jest : `jest.config.test.js`  

**Nombre de tests**  
- Suites : 11  
- Tests : 73 (60 réussis / 13 en échec)  

**Couverture de code (`npm run coverage`)**  
- **Global**  
  - Statements : 60.66 % (384 / 633)  
  - Branches   : 58.41 % (125 / 214)  
  - Functions  : 51.92 % (27 / 52)  
  - Lines      : 61.04 % (373 / 611)  

- **Par dossier**  

  | Dossier        | Statements | Branches | Functions | Lines   |
  | -------------- | :--------: | :------: | :-------: | :-----: |
  | **controllers**| 51 %       | 53 %     | 41 %      | 52 %    |
  | **jobs**       | 96.77 %    | 100 %    | 100 %     | 96.42 % |
  | **middleware** | 100 %      | 100 %    | 100 %     | 100 %   |
  | **models**     | 77.27 %    | 0 %      | 0 %       | 80.95 % |
  | **services**   | 100 %      | 100 %    | 100 %     | 100 %   |



### Méthodologie de conception des tests

1. **Couverture des flux nominaux**  
   - Scénarios de réussite (ex. : création d’un appareil, enregistrement de consommation).
2. **Gestion des erreurs et flux alternatifs**  
   - Validation des payloads manquants ou malformés.  
   - Simulations d’erreurs BD via `mockRejectedValue`.  
   - JWT absent, invalide ou expiré.
3. **Choix des valeurs d’input**  
   - Classes d’équivalence : header `Authorization` présent vs absent, token `"Bearer …"` vs token nu.  
   - Valeurs frontières : timestamp en début/fin de journée, tableaux vides vs non‐vides.
4. **Tableaux input/output**  

   | Cas de test                                        | Input                                   | Output attendu                                           |
   | -------------------------------------------------- | --------------------------------------- | -------------------------------------------------------- |
   | JWT manquant (authDevice)                          | pas de header `Authorization`           | `401` + `{ message: "Token manquant" }`                  |
   | JWT invalide (authDevice)                          | `Authorization: "Bearer invalidtoken"`  | `403` + `{ message: "Token device invalide ou expiré" }` |
   | Création conso – OK                                | `{ identifiantUnique, value }` valides  | `201` + conso persistée + WebSocket émis                 |
   | Création conso – multiprise introuvable            | `{ identifiantUnique: "wrong" }`        | `404` + `{ message: "Multiprise introuvable." }`         |
   | Batch mesures vide (createBatchConsommation)       | `{ measurements: [] }`                  | `400` + `{ message: "Liste des mesures requise." }`      |
   | Récupération dernière conso > 45 s (getLast)        | consommation ancienne                   | `{ active: false, message: "Multiprise éteinte" }`       |



### Liens vers les tests

- Dépôt des tests :  
  `https://github.com/rayleiighh/Dev-Web-2024/tree/main/backend/tests`



## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Pas réalisé due à un manque de temps.


## 2.3 Tests end-to-end : Bilan 

Pas réalisé.

# 3. Rapport de test et interprétation

## 3.1 Bilan global
- **Suites exécutées** : 11  
- **Tests total**   : 73  
  -  Passés : 60  
  -  Échoués : 13  
- **Durée moyenne** : ~5 s par exécution complète  
- **Exit code** : Le process Jest renvoie un code d’erreur (tests en échec et couverture en-dessous des seuils).

## 3.2 Analyse de la couverture
- **Global**  
  - Statements : 60.66 % (objectif 80 %)  
  - Branches   : 58.41 % (objectif 80 %)  
  - Functions  : 51.92 % (objectif 80 %)  
  - Lines      : 61.04 % (objectif 80 %)  

- **Points forts**  
  - **middleware** et **jobs** : couverture à 100 % et ~97 % respectivement.  
  - **services** et **config/db** : tests complets sur la configuration et l’envoi de notifications.

- **Points à améliorer**  
  - **controllers** : couverture moyenne autour de 50–75 %, avec de nombreuses branches non-testées (flux d’erreur, cas limites).  
  - **models** et **utilisateurController** : méthodes non-testées (hooks, validations, méthodes statiques).

## 3.3 Interprétation des échecs
- **Tests unitaires échoués**  
  - Assertions de console (icônes emoji manquants ou espaces)  
  - Mocks de hashing (`motDePasse`) retournant la valeur brute plutôt que le hash simulé  
  - Gestion des erreurs dans `notificationController` (préfixe de message non-exact)

- **Conséquence**  
  - Les tests ne reflètent pas précisément les messages de log / d’erreur produits en production.  
  - Les flows de validation d’utilisateurs et d’appareils ne sont pas entièrement couverts.

## 3.4 Recommandations et prochaines étapes
1. **Standardiser les messages de log**  
   - Harmoniser les préfixes pour correspondre aux tests.
2. **Augmenter la couverture des controllers**  
   - Ajouter des tests pour tous les `catch` (scénarios d’erreur DB, validations).  
   - Couvrir les méthodes utilitaires et hooks de `utilisateurModel`.
3. **Refiner les mocks**  
   - Utiliser des spies plus précis sur `bcrypt.hash` / `jwt.verify`.  
   - Simuler `result.modifiedCount` dans les méthodes qui modifient plusieurs documents.
4. **Atteindre les seuils de CI**  
   - Cibler d’abord les fichiers controllers pour passer les 80 % global.  
   - Revoir les tests de routes si besoin (test d’intégration légère avec Supertest).



