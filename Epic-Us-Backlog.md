# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```
# 1. Liste des utilisateurs
* Administrateur : Peut accéder à toutes les données, modifier les appareils, et consulter les alertes globales. Peut également supprimer des appareils ou des comptes utilisateurs.

* Client connecté (utilisateur principal) : Peut ajouter/supprimer des appareils, consulter la consommation en temps réel, planifier le mode nuit, recevoir des alertes, partager les accès à ses appareils.




# 2. EPICs
Nous avons travaillé en nous répartissant les tâches par User Stories (US), et non par EPICs.



# 3. User Stories
Le backlog et les User Stories détaillées sont maintenus ici :  https://github.com/users/rayleiighh/projects/5

### Mohamed Mokhtar El Mazani



### US-001 – Affichage en temps réel des consommations électriques

#### Formulation de l'US
**En tant qu'utilisateur**, je veux **voir en temps réel la consommation électrique de mes appareils** depuis le tableau de bord, **afin d’identifier les pics d'utilisation et optimiser ma consommation**.


#### 📍 Scénario utilisateur (début → fin)

1. L'utilisateur se **connecte** (ou crée un compte, puis se connecte).
2. Il arrive sur le **Dashboard** de l’application.
3. Une **section “Utilisation de l’énergie”** s’affiche automatiquement.
4. Cette section affiche :
   - L’**heure actuelle** de la mesure
   - L’**énergie consommée** en kWh
   - Le **courant mesuré** en Ampères
5. Ces valeurs sont **mises à jour automatiquement toutes les 10 secondes** (sans recharger la page).
6. L'utilisateur peut cliquer sur le bouton **“Historique”** pour passer à l'affichage historique complet.



####  Maquette associée

La capture d'écran ci-dessous illustre la version implémentée de cette US dans le tableau de bord :

![dashbaord ](https://github.com/user-attachments/assets/fdbf7d55-74e1-4b21-91b2-e7a741511f8d)



#### Critères d’acceptation (checklist)

-  La **section “Utilisation de l’énergie”** est visible sur le dashboard dès la connexion.
-  L’heure de la dernière mesure est affichée dynamiquement (ex : `17:29:48`).
-  La consommation en énergie (kWh) et le courant (A) sont affichés avec **3 à 4 décimales**.
-  Les valeurs sont **rafraîchies toutes les 10 secondes automatiquement**.
-  Un bouton “Historique” permet d’accéder à la page dédiée aux données anciennes.
-  L’interface comprend aussi :
      -  Une section utilisateur avec **photo de profil**, bouton **paramètres** ⚙️ et **notifications** 🔔.
      -  Une section “Appareils favoris” (liste avec icônes circulaires).
      -  Une section “Contact” pour accéder au support technique.


#### Lien avec autres User Stories

- Cette US **ne dépend d’aucune autre US** pour fonctionner.
- Elle peut être suivie par :
  - **US-002** (affichage historique des consommations)
  - **US-007** (alerte en cas de dépassement de seuil)
  - **US-005**  (Activation/Désactivation des appareils)

## User Story : Gestion du profil utilisateur (Zebiri Saad)

### Objectif de la fonctionnalité
Permettre à l’utilisateur connecté de consulter et **modifier ses informations personnelles** (nom, email, mot de passe, photo de profil) de manière sécurisée et fluide, depuis une page dédiée (`/profil`).

![image](https://github.com/user-attachments/assets/db4a9a36-6e6f-4696-b531-87d5a7e1c5ba)


---

### Fonctionnalités couvertes

- Affichage des informations actuelles de l’utilisateur (nom, prénom, email, photo de profil).
- Upload et enregistrement d’une nouvelle photo de profil (format image).
- Modification du nom et de l’email.
- Changement sécurisé du mot de passe :
  - Saisie de l’ancien mot de passe (obligatoire).
  - Confirmation du nouveau mot de passe.
  - Mot de passe visible/masqué via un toggle.
- Envoi automatique de **mails de confirmation** en cas de modification sensible (mot de passe, email, etc.).

---

### Technologies utilisées

| Côté frontend (React)                   | Côté backend (Node.js + Express)             |
|----------------------------------------|----------------------------------------------|
| `Profil.js` – composant principal      | `utilisateurController.js` – méthode `mettreAJourProfil()` |
| `useState`, `useEffect`, `axios`       | `bcrypt` pour la vérification du mot de passe |
| Composant `input[type="file"]`         | `nodemailer` pour l’envoi d’e-mails          |
| Toggle personnalisé pour afficher mdp  | JWT pour identifier l’utilisateur (`req.userId`) |

---

### Sécurité

- L’accès à la page `/profil` est **protégé par une route sécurisée** :

```jsx
<Route path="/profil" element={user ? <Profil /> : <Navigate to="/login" />} />




