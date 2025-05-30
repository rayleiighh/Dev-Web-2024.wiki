# 1. Liste des US personnelles par étudiant avec les liens pour y accéder

### Mohamed Mokhtar El Mazani



### US-001 – Affichage en temps réel des consommations électriques

#### Formulation de l'US
**En tant qu'utilisateur**, je veux **voir en temps réel la consommation électrique de mes appareils** depuis le tableau de bord, **afin d’identifier les pics d'utilisation et optimiser ma consommation**.


#### Scénario utilisateur (début → fin)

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


### Ben Lhaj Rayane 

#### US-007 – Notification quotidienne de consommation moyenne

##### Formulation de l'US
En tant qu’utilisateur, je veux recevoir une notification informative chaque jour résumant la consommation moyenne de mes appareils, afin de mieux comprendre mes habitudes et ajuster ma consommation sur le long terme.

---

##### Scénario utilisateur (début → fin)
- L’utilisateur se connecte à l’application.
- Il configure dans ses préférences s’il souhaite recevoir des notifications informatives quotidiennes.
- Chaque jour à une heure définie (ex. 13h), une tâche planifiée calcule la **consommation moyenne des dernières 24h**.
- Une notification est générée et envoyée par **email** (ou autre moyen sélectionné).
- L’utilisateur peut retrouver un **historique de ces notifications** dans une page dédiée.

---

##### Maquette associée
![image](https://github.com/user-attachments/assets/6ec0c36b-a60a-48be-895a-28a1495d8fad)

---

##### Critères d’acceptation
- Le backend calcule automatiquement la moyenne quotidienne de consommation par multiprise.
- La tâche planifiée s'exécute chaque jour à heure fixe via **cron (node-cron)**.
- Une notification informative est générée avec les données pertinentes.
- L'utilisateur peut choisir d'activer/désactiver cette fonctionnalité.
- L’historique des notifications est consultable dans l’application.
- Les notifications sont envoyées de manière fiable (ex : via **Nodemailer**).

---

##### Lien avec autres User Stories
- **Dépend de :**  
  - US-001 – Affichage en temps réel des consommations
- **Peut être suivie par :**  
  - US-010 – Gestion des préférences utilisateur
  - US-011 – Export hebdomadaire ou mensuel

### US-010 – Gestion des préférences utilisateur

#### Formulation de l'US
En tant qu’utilisateur, je souhaite pouvoir personnaliser les paramètres de mon compte (unités, alertes, apparence) afin d’adapter l’application à mes besoins et à mes préférences.

---

#### Scénario utilisateur (début → fin)
- L’utilisateur se connecte à l’application.
- Depuis le menu utilisateur, il accède à la page “Préférences”.
- Il peut configurer les éléments suivants :
  - Les **unités de mesure** (kWh, Wh, A…)
  - Le **thème visuel** (mode clair ou sombre)
  - L’activation ou non des **notifications** informatives
  - La **fréquence d’actualisation** des données en temps réel
- Les préférences sont sauvegardées dans MongoDB.
- Elles sont appliquées automatiquement dans le dashboard à chaque connexion.

---

#### Maquette associée
![image](https://github.com/user-attachments/assets/0674cba6-245d-4468-ac93-8b26486dd6d4)
---

#### Critères d’acceptation
- Une page dédiée permet à l’utilisateur de modifier ses préférences.
- Les données sont **sauvegardées** dans la base MongoDB.
- Les préférences sont **appliquées automatiquement** dans toute l’interface.
- L’utilisateur peut **activer/désactiver les notifications informatives**.
- Les paramètres sont persistants même après déconnexion ou redémarrage.
- L’expérience utilisateur est personnalisée de bout en bout.

---

#### Lien avec autres User Stories
- **Dépend de :**  
  - US-001 – Implémentation du dashboard
  - US-007 – Notification quotidienne de consommation
- **Peut être suivie par :**  
  - US-011 – Personnalisation avancée (profils, planification horaire, etc.)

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
```
## US-003 – Authentification, réinitialisation et assistance utilisateur

### Formulation de l'US

> En tant qu’utilisateur, je souhaite pouvoir me connecter, réinitialiser mon mot de passe en cas d’oubli, et contacter le support, afin d’accéder à mon compte et de résoudre mes problèmes rapidement.

---

### Scénario utilisateur (début → fin)

1. L’utilisateur arrive sur la page **Connexion**.
2. Il saisit son email et son mot de passe.
3. Il clique sur **Se connecter** :
   - Si les identifiants sont corrects, il est redirigé vers le dashboard.
   - Sinon, un message d’erreur s’affiche.

4. En cas d’oubli, il clique sur **Mot de passe oublié ?**
5. Il est redirigé vers une page pour saisir son adresse email.
6. Un email de réinitialisation avec lien sécurisé est envoyé.
7. En cliquant sur ce lien, il accède à la page **Réinitialiser le mot de passe**.
8. Il entre et confirme son nouveau mot de passe, et est redirigé vers la page de connexion.

9. L’utilisateur peut aussi cliquer sur **Besoin d’aide ?**
10. Il accède à une page **Contact**, saisit son message, et le soumet.
11. Une confirmation d’envoi s’affiche à l’écran.

---

### Maquettes associées

#### Page de connexion

![image](https://github.com/user-attachments/assets/a81c915a-0442-4b38-bbb1-aef266be53b0)

#### Page de réinitialisation
![Réinitialisation](https://github.com/user-attachments/assets/32fc1adc-e3af-4145-8591-6a9f084151fe.png)

#### Page contact
![Contact](https://github.com/user-attachments/assets/faadc3bc-bffc-4532-b8d4-6d3a9c1dced5.png)

---

### Critères d’acceptation (checklist)

- [x] L’utilisateur peut saisir ses identifiants et se connecter.
- [x] Un message d’erreur apparaît si les identifiants sont incorrects.
- [x] Le lien "Mot de passe oublié ?" fonctionne et envoie un email.
- [x] Le lien reçu par email mène vers une page de réinitialisation.
- [x] Le nouveau mot de passe doit être confirmé.
- [x] Un bouton permet d’afficher/masquer les mots de passe.
- [x] L’utilisateur peut accéder à une page de contact en cas de besoin.
- [x] Une confirmation d’envoi de message est affichée après soumission.
- [x] Les boutons incluent un état de chargement (spinner).
- [x] Les pages sont sécurisées (accessible uniquement aux non-connectés sauf contact).

---

### 🔗 Liens avec d’autres US

- **US – Gestion de profil (changement email, mot de passe depuis profil)**
- Cette US peut être implémentée indépendamment et en parallèle.



![Capture d'écran 2025-05-30 233355](https://github.com/user-attachments/assets/5fdc5cc2-4712-40b9-816c-40a1f88908c6)

![Capture d'écran 2025-05-30 233409](https://github.com/user-attachments/assets/83959229-92fa-456b-abec-d969b01e9cc6)


![image](https://github.com/user-attachments/assets/111f41fc-077b-4c93-8855-815ecab72490)





































