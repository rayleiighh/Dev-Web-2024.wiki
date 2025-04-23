# Déploiement du projet sur Render et Vercel

## 1. Préparation de la branche `main`

Avant tout déploiement, il faut s'assurer que le code de la branche `develop` est fonctionnel et prêt :

```bash
git checkout main
git merge develop
git push origin main
```

## 2. Remplacement des `localhost`

Dans tout le projet, remplacez les `localhost` par des **variables d'environnement** :

- Dans le frontend (React) : `process.env.REACT_APP_API_URL`
- Dans le backend (Node.js) : `process.env.CLIENT_URL`

Cela permet de gérer dynamiquement les URLs selon l’environnement (dev, prod, etc.).

## 3. Déploiement du backend sur Render

### Étapes à suivre :

1. Aller sur [https://dashboard.render.com](https://dashboard.render.com)
2. Cliquer sur **New Web Service**
3. Connecter votre dépôt GitHub contenant le **backend**
4. Sélectionner la branche `main`
5. Configurer les variables d’environnement :
   - `MONGO_URI` : URL de la base MongoDB
   - `CLIENT_URL` : URL du frontend (déployé sur Vercel)
   - Autres variables nécessaires (ex: `JWT_SECRET`, `EMAIL_USER`, etc.)
6. Définir la commande de lancement :
   ```bash
   node server.js
   ```
7. Lancer le déploiement
8. Surveiller les **logs Render** pour corriger les erreurs éventuelles

## 4. Déploiement du frontend sur Vercel

### Étapes à suivre :

1. Aller sur [https://vercel.com](https://vercel.com)
2. Créer un nouveau projet via **Import Git Repository**
3. Sélectionner votre repo contenant le **frontend**
4. Choisir la branche `main`
5. Ajouter la variable d’environnement :
   - `REACT_APP_API_URL` : URL du backend Render
6. Lancer le déploiement

Vercel détecte automatiquement les projets React. Aucun script de build spécifique n’est à ajouter si vous utilisez `create-react-app`.

## 5. Vérification finale

- Tester toutes les fonctionnalités du site
- Vérifier les consoles du navigateur (frontend) et les logs Render (backend)
- Corriger les éventuelles erreurs
- Pousser les correctifs sur `main`, ce qui relancera automatiquement un déploiement
