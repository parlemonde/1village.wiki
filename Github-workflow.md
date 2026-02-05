# GitHub workflow

Pour contribuer à 1villageV2, suivez le workflow suivant :

1. Mettez-vous à jour avec le code sur main.
2. Créez une branche de travail 'ma-nouvelle-feature' en respectant le format de nom de branche indiqué dans [Convention de nommage](https://github.com/parlemonde/1villageV2/wiki/conventionnommage).
3. Développer les nouvelles fonctionnalités sur cette branche.
4. Testez votre branche sur Staging.
5. Créez une Pull-request de votre branche vers main.
6. Demandez à un autre contributeur au projet de valider les changements.
7. Faites l'opération de 'Merge' de la PR sur main.

## :pushpin: Convention pour les commits : 
Pour les commits, nous recommandons d'utiliser la convention présente sur le site [commit convention](https://www.conventionalcommits.org/en/v1.0.0/) et de les écrire en anglais.
<br />
ex : 
<br />
fix(#430) : added review section ....
<br />
feat(component): new component added....

## Utiliser Git en ligne de commande

Voici les commandes pour Git. (Sinon utiliser GitHub Desktop c'est plus facile 😉)

1. Mettez-vous à jour avec le code sur `main`:
```bash
git checkout main
git pull
```
2. Créez une branche de travail 'ma-nouvelle-feature'.
```bash
git checkout -B "ma-nouvelle-feature"
```
3. Développer les nouvelles fonctionnalités sur cette branche. Régulièrement, faites des commits:
```bash
git add .
git commit -m "mes-changements"
git push
```
4. Testez votre branche sur Staging. (Voir prochaine étape)
5. Créez votre PR : `https://github.com/parlemonde/1villageV2/compare/main...ma-nouvelle-feature`

<br />

[<= Précédent: Lancer 1villageV2 avec PNPM](https://github.com/parlemonde/1villageV2/wiki/Lancer-1villageV2-Avec-PNPM) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [Suivant: Déployer sur Staging =>](https://github.com/parlemonde/1villageV2/wiki/Deployer-sur-Staging)