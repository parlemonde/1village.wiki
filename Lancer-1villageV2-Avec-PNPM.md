# Lancer 1villageV2 avec PNPM

## Requis pour lancer 1village
Normalement, si vous êtes à cette étape, vous devriez avoir installé et testé le fonctionnement des logiciels suivants:

- Git
- VSCode
- NodeJS
- Docker
- PNPM

## Préparer la configuration du projet

Au préalable, copiez et collez le contenu ci-dessous dans un nouveau fichier `.env` si vous nbe l'avez pas déjà fait.

```bash
APP_SECRET=123

HOST_URL=http://localhost:5000/
NEXT_PUBLIC_HOST_URL=http://localhost:5000/
NEXT_PUBLIC_BASE_APP=/api

DB_TYPE=mysql
DB_HOST=mysql
DB_PORT=3306
DB_PASS=my-secret-pw
DB_USER=root

ADMIN_PSEUDO=PLMO1_admin
ADMIN_PASSWORD=Admin1234

S3_BUCKET_NAME=1village
S3_ACCESS_KEY=minio
S3_SECRET_KEY=minio123
S3_USE_SSL=true
USE_MINIO=true
MINIO_HOST=http://localhost:9000/

STOCKAGE_PROVIDER_NAME=local
```

## Se positionner dans le bon répertoire

Ouvrir un terminal (PowerShell ou console Windows) et se positionner sur 1villageV2
```bash
cd 1villageV2
```

## Packaging (à lancer la première fois et après chaque pull de branche)

Lancer la commande suivante au premier démarrage et après chaque pull de branche :
```bash
pnpm install
```

## Lancer l'application

Pour lancer 1village avec PNPM, il y a juste 1 seule commande en général ! Dans un terminal, tapez:

```bash
pnpm dev
```

**Note:** Le premier lancement est un peu long, car NPNM via docker installe la base de données et les dépendances du projet sur deux machines virtuelles. Mais, lors des prochains lancements, ce sera très rapide. L'application est prête quand la ligne `` apparait.

## Migration de BDD

Pour créer les tables et les données par défaut, dans un autre terminal, lancer la commande suivante : 

```bash
pnpm db:migrate
```

## Tester l'accès à l'application

1. Dans un navigateur web, aller sur http://localhost:3000/
2. Cliquer sur 1Village en famille
3. Saisir "admin@example.org" dans l'e-mail demandé et "Admin1234" pour le mot de passe
4. Vous arrivez sur l'espace admin pour 1villageV2

Pour arrêter l'application, appuyez sur `CTRL-C`

<br />

## Accéder à la BDD de 1villageV2

1. Dans un autre terminal, taper la commande suivante pour lancer [drizzle studio](https://orm.drizzle.team/drizzle-studio/overview) : 
```bash
pnpm db:studio
```
2. Aller sur https://local.drizzle.studio/ pour accéder à une console qui gère la BDD

[<= Précédent: PNPM](https://github.com/parlemonde/1villageV2/wiki/PNPM) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [Suivant: Github workflow =>](https://github.com/parlemonde/1villageV2/wiki/Github-workflow)
