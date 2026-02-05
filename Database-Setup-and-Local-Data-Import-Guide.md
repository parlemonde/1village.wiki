Ceci est une documentation détaillée pour insérer des données dans la BDD de l'environnement local, particulièrement pour aider de nouveaux développeurs à comprendre le processus et la structure de la BDD.

# Installation de la BDD et guide d'import de données en local

Ce guide explique comment installer la BDD de l'environnement local et y importer les données pour l'application 1villageV2. Il est conçu pour aider de nouveaux développeurs à comprendre la structure de la BDD et le processus d'import de données en local.

## Vue d'ensemble de la structure de la BDD

L'application 1VillageV2 utilise une BDD MySQL les tables principales suivantes :

1. **villages** - Contient des informations sur les villages, qui sont les principales unités organisationnelles
2. **users** - Contient des informations sur les comptes des utilisateurs
3. **classrooms** - Contient des informations sur les classes, liées aux villages et aux utilisateurs
4. **students** - Contient des informations sur les élèves, liées aux classes

Pour information : Quand vous faitez quelque chose relié à une activité, vous devez passer par l'activité et non par l'utilisateur.

## Dépendances entre les tables

Comprendre les dépendances entre les tables est crucial pour un import propre des données :

```
villages <-- classrooms <-- students
```

## Installation de la BDD locale

L'application utilise Docker pour l'environnement local de développement. Le service de BDD est défini dans le fichier `docker-compose.yml` comme un conteneur PostgreSQL 16.

### Pré-requis

- Docker et Docker Compose installés sur votre poste
- Fichiers de dump SQL (fournis dans le dossier `db`)

### Démarrer la BDD

1. Démarrer le conteneur PosgreSQL :
   ```bash
   docker-compose up -d postgres
   ```

2. Attendre que le service PostgreSQL soit prêt :
   ```bash
   docker-compose ps postgres
   ```
   Chercher le statut "healthy" dans l'affichage.

## Importer des données

Nous fournissons un script (`import-db.sh`) qui gère le processus d'import dans le bon ordre pour respecter les dépendances entre les tables.

### Utilisation du script d'import

1. Rendre le script exécutable:
   ```bash
   chmod +x db/import-db.sh
   ```

2. Lancer le script:
   ```bash
   ./db/import-db.sh
   ```

### Comprendre le script d'import

Le script traite les opérations suivantes :

```bash
#!/bin/bash
# Define MySQL connection parameters
MYSQL_USER="root"
MYSQL_PASSWORD="root_password"
MYSQL_DB="village"
# Docker service name (from docker-compose)
DOCKER_MYSQL_SERVICE="mysql"

# Print status message
echo "Starting database import in correct order..."

# Create database if it doesn't exist
echo "Creating database if it doesn't exist..."
docker-compose exec $DOCKER_MYSQL_SERVICE mysql -u$MYSQL_USER -p$MYSQL_PASSWORD -e "CREATE DATABASE IF NOT EXISTS $MYSQL_DB;"

# Import files in correct order based on dependencies
echo "Importing villages table..."
docker-compose exec -T $DOCKER_MYSQL_SERVICE mysql -u$MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DB < un_village_villages.sql

echo "Importing users table..."
docker-compose exec -T $DOCKER_MYSQL_SERVICE mysql -u$MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DB < un_village_users.sql

echo "Importing classrooms table..."
docker-compose exec -T $DOCKER_MYSQL_SERVICE mysql -u$MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DB < un_village_classrooms.sql

echo "Importing students table..."
docker-compose exec -T $DOCKER_MYSQL_SERVICE mysql -u$MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DB < un_village_students.sql

echo "Database import completed successfully!"
```

### Explication de l'ordre des imports

L'ordre des imports est critique dûe à des contraintes de clés étrangères :

1. **villages** - Importée en premier car il n'y a aucune dépendance
2. **users** - Importée en second car il n'y a pas de dépendances avec les autres tables
3. **classrooms** - Dépend des tables **villages** et **users**
4. **students** - Dépend de la table **classrooms**

## Détails des tables

### Table villages
La table **villages** stocke les informations sur les villages, qui sont les principales unités organisationnelles dans l'application.
- Clé primaire : `id`
- Champs notables :
  - `name`: Nom du village
  - `countryCodes` : Pays participant au village
  - `activePhase` : Phase courante du village

### Table users
La table **users** stocke les informations sur les comptes des utilisateurs.
- Clé primaire : `id`
- Champs notables :
  - `name` : Nom de l'utilisateur
  - `email` : Adresse e-mail de l'utilisateur

### Table classrooms
La table **classrooms** contient les informations des classes.
- Clé primaire : `id`
- Clés étrangères :
  - `villageId` : Référence `villages(id)`
  - `userId` : Référence `users(id)`

### Table students
La table **students** contient les informations des élèves.
- Clé primaire : `id`
- Clés étrangères :
  - `classroomId` : Référence `classrooms(id)`
- Champs notables :
  - `firstname`, `lastname` : Prénhom et nom de l'élève
  - `hashedCode` : Utilisé pour l'authentification de l'élève

## Debug

### Problématiques communes

1. **Import en échec en raison de contraintes de clés étrangères** :
   - Assurez-vous d'importer les tables dans le bon ordre
   - Vérifiez si les enregistrements références existent dans les tables parentes

2. **Erreurs d'accès refusé** :
   - Vérifiez l'utilisateur et le mot de passe MySQL dans le script
   - Vérifiez si l'utilisateur a les privilèges suffisants

3. **Erreurs de fichier non trouvé** :
   - Assurez-vous d'exécuter le script depuis le bon répertoire
   - Vérifiez que les fichiers SQL dump sont à l'emplacement attendu

### Vérification du statut de la BDD

Vouus pouvez vous connecter au conteneur MySQL pour vérifier l'import :

```bash
docker-compose exec mysql mysql -uroot -pmy-secret-pw village
```

Then run SQL queries to check the data:

```sql
SHOW TABLES;
SELECT COUNT(*) FROM villages;
SELECT COUNT(*) FROM classrooms;
-- etc.
```

## Réinitilisation de la BDD

Si vous devez réinitialiser la BDD et redémarrer de zéro :

```bash
# Drop and recreate the database
docker-compose exec mysql mysql -uroot -pmy-secret-pw -e "DROP DATABASE IF EXISTS village; CREATE DATABASE village;"

# Re-run the import script
./db/import-db.sh
```

## Ressources complémentaires

Pour plus d'informations sur le schéma de la BDD et l'architecture de l'application, se référer à la documentation du projet.
