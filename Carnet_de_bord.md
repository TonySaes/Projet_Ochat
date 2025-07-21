# Projet SA07 : Intégration et API porjet O'Chat


## Objectif

Mettre en place une application de communication avec une LLM. L'application devra contenir un espace "conversation courante" contenant les messages envoyés par l'utilisateur et les réponses de la LLM, un espace de saisie de texte qui correspond au message que l'utilisateur souhaite envoyer à la LLM et un espace de sauvegarde des discussions avec gestion de ces dernières (création nouvelle discussion et suppression précedentes).

## Organisation 

- Développement prévu sur 4 jours avec création d'un wireframe et mise en place HTML/CSS responsive. 
- Mise en place de la communication "sécurisée" avec l'API de la LLM et affichage des réponses sur l'interface.
- Créer une sauvegarde des données inscrites via l'utilisation d'une "BDD" pocketbase et gestion des conversations via une sidebar.

## Carnet de bord

### Jour 1 

- Wireframe créé sur figma "https://www.figma.com/design/CqtFAgGvcrtlhJpFT67c3Z/Untitled?node-id=1-2&t=zisntQYrcGHKzE9E-0"
- Intégration HTML/CSS intégralement terminée. 
- "BEM" fait sur tout les éléments du HTML. 
- Intégration CSS ok, code couleur et animations **à revoir** en fin de challenge. 
- Responsive sans média query (adaptation envisagée pour les tout petits écrans : un passage à une width de 100 % pour les affichages questions utilisateurs).
- Mise en place du scroll sur la partie dialogue et maintien du formulaire et du header.
- Les asides "conversations" et "login" géré et mis en class hidden avec un display : none pour gestion type "burger menu", gestion de l'ouverture et de la fermeture des menus ok.
- Intégration de l'API Mistral grâce à la récupération de la clé API dans le formulaire login. **Les réponses ne semblent pas prendre en compte les réponses précédentes**
- Auto-scroll à l'ajout de question fonctionnel.

### Jour 2 

- intégration du Markdown
- ajout du localStorage pour la connexion via la clé API
- création pocketBase conversation courante et conversations
- Mise en place de la fonctionnalité de Sidebar conversations
- création d'une nouvelle conversation effective et association des messages courants à cette dernière.
- Mise à jour de l'interface au changement de conversation
- Suppression de conversation via l'interface possible
- ajout d'une alerte pour la sélection obligatoire d'une conversation
- projet global fonctionnel
- TODO : Mise en évidence de la conversation sélectionnée,intégration des composants et factorisation JS (si possible), Mise en variable CSS, Commentaire plus complet.

### Jour 3

- ajout de la fonction de handleKeyPress (correction débrief j2)
- gestion de l'affichage au rechargement des messages (sélection de conversation obligatoire)
- suppression des messages concomitemment à la suppression de la conversation dans pocketbase
- Commentaires explicatifs sur le script
- Ajout Icones via Iconify
- Ajout class selected pour la conversation choisie
- TODO : intégration des composants

### Jour 4

- ajout de tous les composants et intégration dans le fichier App.svelte
- ajout de fonctionnalité de MAJ et création auto de titres de conversation
- Ajustements CSS
- Essai toast non fonctionnel