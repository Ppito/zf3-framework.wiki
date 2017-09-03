Ce fichier sert à définir la configuration du sytème d'intégration continu de `Gitlab`. Son fonctionnement est répartie en 4 étapes :
![gitlab-ci](https://i.imgur.com/ZTykifX.jpg)


# Stage : Build
### composer
- __cible__ - toutes les branches
- __exec__ - Installation et mise à jour des paquets PHP

### yarn
- __cible__ - branch master/develop/*_integ
- __exec__
  - Installation et mise à jour des paquets JS
  - Compilation Webpack en mode production `yarn encore production`

# Stage : Metrics
### phing
- __cible__ - toutes les branches
- __exec__ - execution toutes outils de CI [phing](phing-description)

# Stage : Package
### package
- __cible__ - branch master/develop/*_integ
- __exec__ 
  - désactivation du mode developpeur
  - mise à jour des paquets avec suppression des dépendance de développement
  - création d'une archive de l'application en excluant tous les dossiers inutile (build/node_modules/...)

### tag_version
- __cible__ - master uniquement
- __exec__ - création d'un tag GIT en utilisant l'API gitlab

# Stage : deploy
### deploy to staging
- __cible__ - branch develop/*_integ
- __exec__
  - envoi l'archive via SCP sur l'environnement de preprod
  - execute la commande de deploiement de l'archive

### deploy to production
- __cible__ - master uniquement
- __exec__
  - envoi l'archive sur un bucket S3 AWS via aws-cli


