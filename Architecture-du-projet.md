### Le projet suit une strcuture MVC:

- bin/www: Point d'entrée, configuration du serveur HTTP.
- app.js: Configuration d'Express et des middlewares.
- entities/: Logique d'accès aux données (Models) utilisant des Promises.
- controllers/: Logique métier et gestion des réponses HTTP.
- routes/: Définition des endpoints et validation des entrées.
- config/: Configuration de la base de données SQLite.
---
### Dépendances principales
- express
- sqlite3
- express-validator
- dotenv