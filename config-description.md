# Contenu
```
config/
├── autoload/
│   ├── development.local.php.dist
│   ├── doctrine-mongo.global.php
│   ├── doctrine-mongo.local-development.php
│   ├── errorhandler.global.php
│   └── zenddevelopertools.local.php.dist
├── ci/
│   ├── bootstrap.php
│   ├── phpdox.xml
│   └── phpunit.xml
├── application.config.php
├── development.config.php.dist
└── modules.config.php
```
# Description
Répertoire de configuration global de l'application.

- [Aplication.config.php](https://github.com/Ppito/zf3-framework/tree/master/config/application.config.php) - défini la configuration principale du Framework
- [development.config.php](https://github.com/Ppito/zf3-framework/tree/master/config/development.config.php.dist) - défini la configuration et le chargement des modules pour l'environnement de développement.
- [modules.config.php](https://github.com/Ppito/zf3-framework/tree/master/config/modules.config.php) - liste des modules chargé par le Framework

## Répertoire Autoload
Contient les fichiers de configuration global des modules externes.

- [development.local.php.dist](https://github.com/Ppito/zf3-framework/tree/master/config/autoload/development.local.php.dist) - Configuration pour l'environnement de dev
- [errorhandler.global.php](https://github.com/Ppito/zf3-framework/tree/master/config/autoload/errorhandler.global.php) - Configuration du module d'erreur handler Whoops
- [zenddevelopertools.local.php.dist](https://github.com/Ppito/zf3-framework/tree/master/config/autoload/zenddevelopertools.local.php.dist) - Configuration de la toolbar de développement Zend

## Répertoire CI
- [bootstrap.php](https://github.com/Ppito/zf3-framework/tree/master/config/ci/bootstrap.php) - Fichier d'autoload bootstrap pour PHPUnit
- [phpdox.xml](https://github.com/Ppito/zf3-framework/tree/master/config/ci/phpdox.xml) - Fichier de configuration des pour la génération de la documentation (PHPDox)
- [phpunit.xml](https://github.com/Ppito/zf3-framework/tree/master/config/ci/phpunit.xml) - Fichier de configuration des tests unitaires (PHPUnit)