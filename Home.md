Bienvenue dans les prémices du wiki d'1villageV2 !


1. pnpm install (a faire 1 fois, et après pull des branches)
2. pnpm dev pour lancer le projet.
3. dans un autre terminal: pnpm db:migrate pour créer les tables et les données par défaut.
4. Aller à http://localhost:3000/ et utiliser: admin@example.org/Admin1234 pour se connecter.
5. dans un autre terminal: pnpm db:studio pour lancer [drizzle studio](https://orm.drizzle.team/drizzle-studio/overview).
6. Aller à https://local.drizzle.studio/ pour accéder à une console qui gère la BDD.


Le .env
APP_SECRET=123
STOCKAGE_PROVIDER_NAME=local
S3_BUCKET_NAME=1village
S3_ACCESS_KEY=minio
S3_SECRET_KEY=minio123
S3_USE_SSL=true
USE_MINIO=true
MINIO_HOST=http://localhost:9000/
NEXT_PUBLIC_HOST_URL=http://localhost:5000/
HOST_URL=http://localhost:5000/
NEXT_PUBLIC_BASE_APP=/api
DB_TYPE=mysql
DB_HOST=mysql
DB_PORT=3306
DB_PASS=my-secret-pw
DB_USER=root
ADMIN_PSEUDO=PLMO1_admin
ADMIN_PASSWORD=Admin1234


Identifiants : 
id : Admin
mdp : Admin1234

