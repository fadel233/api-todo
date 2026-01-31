# 📝 TODO API

Une API REST moderne et sécurisée pour la gestion de tâches (TODO), construite avec Node.js, Express et MySQL.

## ✨ Fonctionnalités

- 🔐 **Authentification JWT** - Système d'authentification sécurisé avec tokens
- ✅ **CRUD Complet** - Création, lecture, modification et suppression de tâches
- 👥 **Gestion des utilisateurs** - Inscription, connexion et profils utilisateurs
- 🔒 **Sécurité renforcée** - Helmet, CORS, validation des données, hashage des mots de passe
- 📚 **Documentation Swagger** - Documentation interactive de l'API
- 🗄️ **Base de données MySQL** - Avec Sequelize ORM
- ✔️ **Validation des données** - Express-validator pour la validation des entrées
- 🚀 **Production ready** - Gestion des erreurs, logging, health check

## 🛠️ Technologies

- **Runtime:** Node.js
- **Framework:** Express.js
- **Base de données:** MySQL
- **ORM:** Sequelize
- **Authentification:** JSON Web Tokens (JWT)
- **Sécurité:** Helmet, bcrypt, CORS
- **Documentation:** Swagger UI
- **Validation:** Express-validator
- **Logging:** Morgan

## 📋 Prérequis

- Node.js (v14 ou supérieur)
- MySQL (v5.7 ou supérieur)
- npm ou yarn

## 🚀 Installation

1. **Cloner le repository**
```bash
git clone https://github.com/votre-username/todo-api.git
cd todo-api
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Configurer les variables d'environnement**

Créer un fichier `.env` à la racine du projet :
```env
# Serveur
PORT=3000
NODE_ENV=development

# Base de données
DB_HOST=localhost
DB_PORT=3306
DB_NAME=todo_db
DB_USER=root
DB_PASSWORD=votre_mot_de_passe

# JWT
JWT_SECRET=votre_secret_jwt_tres_securise
JWT_EXPIRES_IN=24h

# CORS (optionnel)
CORS_ORIGIN=http://localhost:3000
```

4. **Créer la base de données**
```sql
CREATE DATABASE todo_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

5. **Démarrer l'application**

**Mode développement** (avec nodemon)
```bash
npm run dev
```

**Mode production**
```bash
npm start
```

## 📖 Documentation API

Une fois le serveur démarré, accédez à la documentation interactive Swagger :
```
http://localhost:3000/api-docs
```

## 🔌 Endpoints principaux

### Authentification
```
POST   /api/auth/register     - Créer un compte utilisateur
POST   /api/auth/login        - Se connecter
GET    /api/auth/profile      - Obtenir le profil (authentifié)
```

### Tâches (TODO)
```
GET    /api/todos             - Lister toutes les tâches
POST   /api/todos             - Créer une tâche
GET    /api/todos/:id         - Obtenir une tâche spécifique
PUT    /api/todos/:id         - Modifier une tâche
DELETE /api/todos/:id         - Supprimer une tâche
```

### Utilitaires
```
GET    /health                - Health check du serveur
```

## 🔐 Authentification

L'API utilise JWT (JSON Web Tokens) pour l'authentification. Après connexion, incluez le token dans vos requêtes :
```bash
Authorization: Bearer <votre_token>
```

**Exemple avec curl :**
```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
     http://localhost:3000/api/todos
```

## 📁 Structure du projet
```
todo-api/
├── config/           # Configuration (DB, Swagger, etc.)
├── controllers/      # Logique métier
├── middlewares/      # Middlewares (auth, validation, erreurs)
├── models/           # Modèles Sequelize
├── routes/           # Définition des routes
├── tests/            # Tests unitaires et d'intégration
├── .env              # Variables d'environnement (non versionné)
├── .env.example      # Exemple de variables d'environnement
├── index.js          # Point d'entrée de l'application
└── package.json      # Dépendances et scripts
```

## 🧪 Tests
```bash
npm test
```

## 🔧 Scripts disponibles
```bash
npm start          # Démarrer en mode production
npm run dev        # Démarrer en mode développement avec nodemon
npm test           # Lancer les tests
```

## 🛡️ Sécurité

- ✅ Hashage des mots de passe avec bcrypt
- ✅ Protection contre les injections SQL (Sequelize ORM)
- ✅ Headers de sécurité HTTP (Helmet)
- ✅ CORS configuré
- ✅ Validation des données entrantes
- ✅ Tokens JWT avec expiration
- ✅ Variables d'environnement pour les secrets

## 🐛 Gestion des erreurs

L'API retourne des erreurs au format JSON standardisé :
```json
{
  "status": "error",
  "message": "Description de l'erreur",
  "code": 400
}
```

Codes d'erreur HTTP :
- `200` - Succès
- `201` - Créé
- `400` - Requête invalide
- `401` - Non authentifié
- `403` - Non autorisé
- `404` - Ressource non trouvée
- `500` - Erreur serveur

## 🚀 Déploiement

### Variables d'environnement en production

Assurez-vous de définir :
- `NODE_ENV=production`
- `JWT_SECRET` (chaîne aléatoire sécurisée)
- Paramètres DB de production
- `PORT` si différent de 3000

