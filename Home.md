# Introduction
Description du l'architecture du projet __zf3-framework__ basé sur `Zend Framework 3`

# Architecture 
├── [config](config-description)/ - Répertoire de configuration<br>
├── [module](module-description)/ - Répertoire des modules<br>
├── [public](public-description)/ - Répertoire des ressources static (css/js/img)<br>
├── [.gitlab-ci.yml](gitlab-ci-description) - Fichier de configuration Gitlab CI<br>
├── [build.xml](phing-description) - Fichier de configuration Phing<br>
├── [composer.json](composer-description) - Fichier de configuration composer<br>
├── [docker-compose.yml](docker-description) - Fichier de configuration docker<br>
├── [package.json](yarn-description) - Fichier de configuration Yarn<br>
└── [webpack.config.js](webpack-description) - Fichier de configuration Webpack<br>

# Template Manager
L'architecture de template est basé sur `Twig 2` et `Bootstrap 4`, [voir la description du module pour plus d'info](templatemanager-description).

# Installation de l'application
Pour permettre d'ouvrir l'application nous avons besoin d'installer les différents pacquets nécessaire pour son bon fonctionnement.
- __Composer__ - installation des librairies PHP externe
- __Yarn__ - installation des librairies NodeJS/JS nécessaire pour la compilation des ressources static CSS/JS
- __Webpack-Encore__ - compilation des ressources static CSS/JS

```bash
$> docker run -w /app -v `pwd`:/app 118000gp/pratique-base:php7.1-dev composer update
$> docker run -w /app -v `pwd`:/app kkarczmarczyk/node-yarn yarn install # or update
$> docker run -w /app -v `pwd`:/app kkarczmarczyk/node-yarn yarn encore dev # webpack-encore
```

# Technologie utilisées
__Back__
- [Zend Framework 3](https://framework.zend.com/) - Framework PHP.
- [Composer](https://getcomposer.org/) - Package manager for PHP.
- [Twig](https://twig.symfony.com/) - Template engine.
- [Whoops](http://filp.github.io/whoops/) - Error handler framework.

__Front__
- [Yarn](https://yarnpkg.com/fr/) - Package manager for JS (NodeJS).
- [Webpack Encore](https://symfony.com/doc/current/frontend.html) - Webpack is a module bundler.
- [RequireJS](http://requirejs.org/) - JavaScript file and module loader.
- [Babel/ECMAScript 6](https://babeljs.io) - The compiler for writing next generation JavaScript.
- [jQuery](https://jquery.com/) - JavaScript Library.
- [Sass](http://sass-lang.com/) - CSS Preprocessors.
- [Bootstrap 4](http://getbootstrap.com/) - The most popular HTML, CSS, and JS library.
- [Fontawesome](http://fontawesome.io/) - The iconic font and CSS toolkit.

__Intégration Continue__
- Gitlab CI - Continuous Integration system.
- [Phing](https://www.phing.info/) - Build system of PHP project.
- [PHPUnit](https://phpunit.de/) - Run unit tests with PHPUnit.
- [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) - Find coding standard violations using PHP_CodeSniffer.
- [PHPLoc](https://github.com/sebastianbergmann/phploc) - Measure project size using PHPLOC.
- [PHP Depend](https://pdepend.org/) - Calculate software metrics using PHP_Depend.
- [PHP Mess Detector](https://phpmd.org/) - Perform project mess detection using PHP Mess Detector.
- [PHP Copy/Paste Detector](https://github.com/sebastianbergmann/phpcpd) - Find duplicate code using PHPCPD.
- [PHPdox](http://phpdox.de/) - Generate project documentation using phpDox.

# Docker Images
- [118000gp/pratique-base:php7.1](https://hub.docker.com/r/118000gp/pratique-base/)
- [kkarczmarczyk/node-yarn](https://hub.docker.com/r/kkarczmarczyk/node-yarn/)
