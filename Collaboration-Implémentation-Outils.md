# Résumé coaching 6.b
```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.

WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.

GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu

GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.

TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.

OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation

QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

# 1. Organisation du groupe

Le groupe s’organise autour de réunions fréquentes, majoritairement sur **`Discord`**, avec **entre 4 et 5 rencontres par semaine**. En plus de ces échanges en ligne, deux journées sont réservées au travail en présentiel : le mercredi et le jeudi.

Il n’existe pas de planning strict, mais une dynamique fluide s’est installée. Chacun choisit les tâches qui l’intéressent ou pour lesquelles il se sent compétent. L’objectif implicite est que les tâches soient terminées pour le mercredi au plus tard, sauf en cas de difficultés techniques où l’entraide est privilégiée. La planification est principalement guidée par les échéances du calendrier de cours, consulté via Moodle.

Le suivi des tâches est effectué à l’aide de **`GitHub Projects`**, où les tickets et issues sont utilisés pour organiser le travail. Ce système a permis au groupe de répartir efficacement les responsabilités.

# 2. Ambiance dans le groupe

L’ambiance au sein du groupe est très bonne. Les membres s’entendent bien, ce qui facilite la collaboration et la fluidité du travail. Chacun s’investit sérieusement dans les tâches qui lui sont confiées. Il est arrivé que certains membres, plus motivés ou disponibles à certains moments, proposent de prendre en charge davantage de travail. Cette initiative a toujours été bien accueillie, tant qu’elle ne venait pas empiéter sur les responsabilités d’autrui.

Les décisions concernant la répartition du travail sont prises collectivement, souvent au début des réunions. L’objectif reste que chacun ait des tâches à sa mesure, et que l’équilibre soit maintenu tout au long du projet.

# 3. Outils utilisés


## 3.1 Gestionnaire de tâches

Le gestionnaire de tâches utilisé est GitHub Projects. Le tableau est structuré selon les colonnes classiques : **backlog, todo, doing, to review, et done**. Chaque membre s’auto-assigne ses tâches, ce qui responsabilise chacun dans son avancement.

Au début du projet, il était parfois difficile de bien distinguer les User Stories des tâches techniques. Cependant, avec le temps, cette distinction est devenue plus claire, notamment grâce à une meilleure organisation des tickets.

## 3.2 Gestionnaire de temps

Le groupe n’a pas mis en place d’outil ou de méthode spécifique pour mesurer le temps de travail par membre ou par tâche. L’accent a été mis sur le résultat final plutôt que sur le temps passé.

## 3.3 Outils de communication et de partage

La communication passe principalement par Discord, qui est utilisé pour les réunions, les appels vocaux, et le partage rapide d’informations. En complément, les membres utilisent aussi Snapchat et Instagram pour échanger de manière informelle.

Pour le partage de fichiers, `GitHub` est l’outil principal. D’autres outils comme **`Discord`**, **`OneDrive`** ou **`WeTransfer`** ont été utilisés ponctuellement pour transférer des fichiers spécifiques ou plus volumineux.

## 3.4 Outils de développement

L’environnement de développement est principalement basé sur `Visual Studio Code`. Certains membres utilisent également WebStorm. Des linters sont utilisés, notamment `Prettier`, pour harmoniser le code, même si cela reste parfois un travail visuel ou manuel.

## 3.5 Autres outils

Pour le déploiement, le front-end est hébergé sur `Vercel`, et le back-end sur `Render`. Des outils comme `draw.io` ont été utilisés pour la création des diagrammes UML, et `Figma` pour la conception des maquettes.


# 4. Qualité du code

Il n’a pas été défini de convention de codage formelle au sein du groupe, ce qui fait que chacun code à sa manière. Cependant, un certain effort de cohérence est perceptible, notamment grâce à l’usage de Prettier.

Dans l’ensemble, le style de code est relativement uniforme, et le projet bénéficie d’un niveau de lisibilité satisfaisant. Des revues de code sont réalisées systématiquement, souvent à l’oral via **`Discord`**, en partage d’écran, ce qui permet de corriger les erreurs rapidement et de s'assurer que le code reste compréhensible.

Le code est en partie documenté, même si certains commentaires restent encore à ajouter. L’objectif est de rendre le code facilement lisible par un développeur extérieur, et les membres sont conscients de la nécessité de finaliser la documentation interne avant la fin du projet.