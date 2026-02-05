# Installation et utilisation de Git via GitHub

Nous utilisons Git pour versionner le projet.

Le lien du projet est: https://github.com/parlemonde/1villageV2

Étapes à suivre décrites plus bas dans cette page :

- [Créer votre compte Github](https://github.com/parlemonde/1villageV2/wiki/GitHub#si-aucun-compte-github-cr%C3%A9er-votre-compte-github)
- [Indiquer son compte GitHub](https://github.com/parlemonde/1villageV2/wiki/GitHub#Indiquer-son-compte-GitHub-%C3%A0-un-membre-long-terme-de-1villagev2)
- [Ajouter une clé SSH sur Github](https://github.com/parlemonde/1villageV2/wiki/GitHub#ajouter-une-cl%C3%A9-ssh-sur-github-mac-et-linux-seulement)
- [Installer Github Desktop](https://github.com/parlemonde/1villageV2/wiki/GitHub#installer-github-desktop)
- [Cloner le projet](https://github.com/parlemonde/1villageV2/wiki/GitHub#cloner-le-projet)

<br />

## Si aucun compte GitHub, créer votre compte Github

Il vous faut créer un compte GitHub en suivant le lien suivant : https://github.com/join

## Indiquer son compte GitHub à un membre long terme de 1villageV2

Vérifiez si vous avez accès à ce lien : https://github.com/parlemonde/1villageV2
Si ce n'est pas le cas, demandez une invitation à **Élise Kenmegne** où **David Robert-Ansart** sur le Slack ou par mail (https://join.slack.com/share/zt-kjee5hu8-y_ESxGcR2HTLdf4AXrIvgg).

## Ajouter une clé SSH sur Github (Mac et Linux seulement)

### :rotating_light: Vous pouvez suivre le tutoriel ci-dessous ou directement celui de Github en respectant bien les étapes et vos environnements => [tutoriel ici](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Cette étape est optionnelle si vous utilisez le logiciel [Github Desktop](https://desktop.github.com/). (Je reviendrai dessus plus tard.)

Pour les utilisateurs Windows, utilisez Github Desktop.

1. Ouvrez votre terminal.
2. Tapez:
```bash
ssh-keygen -o -b 4096
```
3. Entrez un mot de passe lorsque cela est demandé (**si vous voulez utiliser une passphrase**).
4. Vous devriez avoir maintenant une **clé privée** `~/.ssh/id_rsa` et une **clé publique** `~/.ssh/id_rsa.pub` (Notez bien le `.pub` pour la clé publique). Votre clé privée est sensible, ne la perdez pas et ne la copiez pas ! Elle doit rester sans rien faire là où elle est.
5. Nous allons utiliser ssh-agent pour éviter d'avoir à taper le mot de passe tout le temps (**si vous avez entré une passphrase à l'étape 3**) :
```bash
eval "$(ssh-agent -s)"
```
6.
```bash
touch ~/.ssh/config
```
7. Ouvrez `~/.ssh/config` et ajoutez:
```text
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_rsa
```
Si ça ne marche pas avec les lignes plus haut, il faut ajouter _IgnoreUnknown UseKeychain_ comme suit : 
```text
Host * 
  IgnoreUnknown UseKeychain 
  AddKeysToAgent yes 
  UseKeychain yes 
  IdentityFile ~/.ssh/id_rsa 
```
8. Tapez dans le terminal:
```bash
ssh-add -K ~/.ssh/id_rsa
```
Si une erreur _“Unprotected Private Key File” (Permissions 0644)_ arrive, faites: `chmod 0600 ~/.ssh/id_rsa`
Si vous n'avez pas utilisé un poste Windows, il faut taper la commande suivante : 
```bash
ssh-add ~/.ssh/id_rsa
```
9. Enfin, ajoutez votre clé publique sur GitHub:
   * Copiez votre clé publique dans le presse papier:
```bash
pbcopy < ~/.ssh/id_rsa.pub
```
   * Allez sur les [Paramètres GitHub](https://github.com/settings/keys)
   * Cliquez sur **Nouvelle clé SSH**
   * Ajoutez un titre: "Clé SSH perso"
   * Collez votre clé publique dans le champ "Key"
   * Enfin, cliquez sur **Ajouter votre clé SSH**.

## Installer GitHub Desktop

Pour les utilisateurs Windows, utilisez GitHub Desktop.

Aller sur le site [GitHub Desktop](https://desktop.github.com/) et installer le logiciel. Ce n'est pas nécessaire, mais c'est plus simple qu'utiliser Git en ligne de commande sur le terminal.

Si vous utilisez des postes Windows avec WSL2, GitHub Desktop risque de ne pas fonctionner correctement (cf issue [ici](https://github.com/desktop/desktop/issues/13953)). 

Le mieux reste d'utiliser VS Code (ou autre) et le terminal dans ce cas.

## Cloner le projet

- Avec le terminal
Dans le dossier de votre choix, clonez le projet Git. (Un dossier nommé "1villageV2" sera créé avec tout le contenu dedans)
```bash
git clone git@github.com:parlemonde/1villageV2.git
```
- Avec GitHub Desktop :
   * Ouvrez GitHub Desktop.
   * Connectez-vous.
   * Cliquez sur 'Add', puis sur 'Clone repository'.
   * Cherchez 1villageV2, saisissez le répertoire de destination et clonez le projet.

<br/>

Vous êtes maintenant prêt à utiliser Git via GitHub suur le projet 1villageV2 !

<br />

[<= Précédent: Premiers pas](https://github.com/parlemonde/1villageV2/wiki/Premiers-pas) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [Suivant: Installer VSCode =>](https://github.com/parlemonde/1villageV2/wiki/VSCode)