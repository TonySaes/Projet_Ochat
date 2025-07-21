
# 💬 Application de Messagerie avec IA

Ce projet consiste à développer une **application de messagerie interactive intégrant une intelligence artificielle**. L'utilisateur peut créer des conversations, envoyer et recevoir des messages, tout en interagissant avec un modèle d'IA via une API externe (Mistral AI).

---

## 🧩 Fonctionnalités principales

### 📨 Gestion des messages
- Affichage des messages sous forme de discussion (utilisateur vs IA)
- Envoi et enregistrement du message utilisateur en base de données locale (Pocketbase)
- Envoi du message à l’API d’IA et affichage de la réponse
- Sauvegarde de la réponse de l’IA dans la base locale

### 🔐 Gestion du token d'authentification
- Saisie et enregistrement du token API dans le LocalStorage
- Vérification de la présence du token avant toute requête API

### 💬 Gestion des conversations
- Affichage des conversations existantes (via API locale)
- Création d'une nouvelle conversation avec titre automatique ou personnalisé
- Suppression d'une conversation avec mise à jour de l’interface
- Affichage des messages liés à une conversation sélectionnée

---

## 🛠️ Technologies utilisées

- **Framework Frontend** : Svelte
- **Bibliothèques** :
  - `svelte-exmarkdown` pour l'affichage des messages en Markdown
  - Feuille CSS de style pour Markdown (simple et rapide)
- **Backend local** : Pocketbase
- **API IA** : Mistral AI
- **Stockage local** : LocalStorage (token API)

---

## 🧱 Architecture de l’application

### Composants clés

- **Zone de chat** : Affiche les messages avec distinction IA/utilisateur
- **Zone de saisie** : Champ texte + bouton d’envoi
- **Gestion des conversations** : Liste, création, suppression, sélection
- **Gestion du token** : Formulaire de configuration utilisateur

### Appels API

#### 📡 API locale (Pocketbase)
- `GET /collections/conversations/records` – Récupération des conversations
- `POST /collections/conversations/records` – Création d’une conversation
- `DELETE /collections/conversations/records/{id}` – Suppression
- `GET /collections/messages/records?filter=conversation_id` – Messages par conversation
- `POST /collections/messages/records` – Création de message

#### 🤖 API IA (Mistral)
- `POST https://api.mistral.ai/v1/chat/completions` – Envoi du message IA et récupération de la réponse

---

## 📱 Contraintes techniques

- Application responsive (desktop et mobile)
- Classes CSS spécifiques pour distinguer les messages IA et utilisateur
- Gestion des erreurs API (ex : token manquant, erreur réseau, réponse vide)

---

## 🚧 Étapes de développement

| Jour | Objectif |
|------|----------|
| J1   | Initialisation Svelte + Maquette (Wireframe) + Intégration HTML/CSS |
| J2   | Connexion à l’API Mistral + échange de messages |
| J3   | Persistance des données avec Pocketbase (messages & conversations) |
| J4   | Mise en place de la gestion des conversations (sélection, création, suppression) |

---

## 📦 Livrables

- Code source complet de l’application
- README détaillé (ce fichier)
- Interface responsive et fonctionnelle

---

> Ce projet a été réalisé dans le cadre d’une formation de développement web. Il démontre des compétences en intégration, logique front-end, gestion d’état et interaction avec des APIs.
