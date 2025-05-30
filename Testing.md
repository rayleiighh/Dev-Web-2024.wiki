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



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4

