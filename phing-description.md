# Jobs
- __full-build__ - exécute les jobs suivants : `prepare`, `static-analysis`, `phpunit-coverage`, `phpdox`
- __full-build-parallel__ - exécute les jobs suivants : `prepare`, `composer`, `static-analysis-parallel`, `phpunit-coverage`, `phpdox`
- __quick-build__ - exécute les jobs suivants : `prepare`, `lint`, `phpunit`
- __static-analysis__ - exécute les jobs suivants : `lint`, `phploc`, `pdepend`, `phpmd-ci`, `phpcs-ci`, `phpcpd-ci`
- __static-analysis-parallel__ - exécute les jobs suivants en parallèle : `lint`, `phploc`, `pdepend`, `phpmd-ci`, `phpcs-ci`, `phpcpd-ci`
- __clean__ - supprime les répertoires de _build_ et _dist_
- __prepare__ - créer les répertoires de _build_ et _dist_
- __composer__ - mise à jour des paquets _composer_
- __lint__ - Vérifie la syntaxe des files PHP du répertoire _module_
- __phploc__ - Mesure différentes informations de base du projet
- __pdepend__ - Mesure différentes informations beaucoup plus poussé du projet 
- __phpmd-ci__ - Mesure différentes informations du projet (complément de mesure)
- __phpcs__ - Vérifie les différentes règles de style de code ([PSR1](http://www.php-fig.org/psr/psr-1/),[PSR2](http://www.php-fig.org/psr/psr-2/))
- __phpcs-ci__ - Exécute le même job que `phpcs` en loggant les résultats dans des fichiers
- __phpcpd__ - Vérifie les duplication de code du projet
- __phpcpd-ci__ - Exécute le même job que `phpcpd-ci` en loggant les résultats dans un fichier
- __phpunit-coverage__ - Exécute les tests unitaires de l'application avec l'analyse de la couverture de code (requis __xdebug__)
- __phpunit__ - Exécute les tests unitaires de l'application sans couverture de code
- __phpdox__ - Génère la documentation du projet


# Liste des outils
- Gitlab CI - Continuous Integration system.
- [Phing](https://www.phing.info/) - Build system of PHP project.
- [PHPUnit](https://phpunit.de/) - Run unit tests with PHPUnit.
- [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) - Find coding standard violations using PHP_CodeSniffer.
- [PHPLoc](https://github.com/sebastianbergmann/phploc) - Measure project size using PHPLOC.
- [PHP Depend](https://pdepend.org/) - Calculate software metrics using PHP_Depend.
- [PHP Mess Detector](https://phpmd.org/) - Perform project mess detection using PHP Mess Detector.
- [PHP Copy/Paste Detector](https://github.com/sebastianbergmann/phpcpd) - Find duplicate code using PHPCPD.
- [PHPdox](http://phpdox.de/) - Generate project documentation using phpDox.