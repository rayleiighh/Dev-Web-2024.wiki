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











































