# 🤖 n8n-github-agent

> *Agent autonome n8n connecté via MCP (Model Context Protocol) à l'API GitHub, propulsé par Google Gemini 2.5 Flash.*

Ce projet implémente un agent conversationnel autonome capable d'analyser des profils GitHub et de gérer automatiquement le README de profil d'un utilisateur, en s'appuyant sur le protocole standardisé **MCP**.

---

## 🏗️ Architecture du Workflow

Le workflow n8n utilise l'écosystème **Advanced AI** de n8n pour orchestrer l'agent :

```
             ┌────────────────────────────────┐
             │   When chat message received   │ (Chat Trigger)
             └───────────────┬────────────────┘
                             │
                             ▼
 ┌──────────────┐    ┌──────────────┐    ┌───────────────┐
 │ Google Gemini│ ──►│   AI Agent   │◄── │ Simple Memory │ (Memory Buffer)
 │ (2.5 Flash)  │    └──────┬───────┘    └───────────────┘
 └──────────────┘           │
                            ├───────────────────────┐
                            ▼                       ▼
                ┌───────────────────────┐ ┌───────────────────────┐
                │ List Tools MCP Client │ │ Execute tools Client  │ (GitHub MCP Tools)
                └───────────────────────┘ └───────────────────────┘
```

---

## ⚙️ Fonctionnalités & Règles Métier

L'agent suit des règles strictes définies dans son `systemMessage` :
- **Analyse de profil** : Recherche d'utilisateurs (`search_users`) et de leurs dépôts publics (`search_repositories`).
- **Gestion du README de profil** : 
  1. Vérification de l'existence du dépôt correspondant au pseudo de l'utilisateur (ex: `offenssiveskills-jpg/offenssiveskills-jpg`).
  2. Si le dépôt n'existe pas, création automatique via `create_repository` (public, autoInit=true) puis initialisation du README.
  3. Si le dépôt existe mais est vide, mise à jour ou création directe de `README.md`.
  4. Si le dépôt contient déjà un README, récupération préalable du `sha` (via `get_file_contents`) pour effectuer une mise à jour propre.
- **Langue** : L'agent répond exclusivement en français, de manière factuelle et concise.

---

## 🛠️ Stack Technologique

- **n8n** (Nodes LangChain & MCP Client)
- **Google Gemini 2.5 Flash** (Modèle de langage)
- **GitHub MCP Server** (Intégration d'API GitHub standardisée)
- **LangChain** (Orchestrateur sous-jacent de n8n)

---

## 🚀 Installation & Configuration

1. **Prérequis** :
   - Une instance n8n active avec les nœuds d'IA activés.
   - Un token d'API Google AI Studio pour Gemini (`googlePalmApi` credentials).
   - Un client/serveur MCP GitHub configuré (`Github Client MCP` credentials) sur votre instance n8n.

2. **Importation** :
   - Clonez ce dépôt.
   - Dans l'interface n8n, créez un nouveau workflow et cliquez sur **Import from file...**.
   - Sélectionnez le fichier `workflow.json` de ce projet.
   - Associez vos comptes d'API Gemini et GitHub MCP aux nœuds correspondants.

3. **Exécution** :
   - Ouvrez la console de chat intégrée dans n8n et commencez à dialoguer avec votre agent GitHub !
