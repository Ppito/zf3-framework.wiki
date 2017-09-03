Répertoire contenant les ressources statique de l'application.
#### contenu
```
public/
├── assets/
│   ├── js/
│   └── scss/
├── build/
├── fonts/
├── img/
└── index.php
```

# Composition SASS/SCSS
C'est en suivant le guide de développement [SMACSS](https://smacss.com/) (Scalable and Modular Architecture for CSS) qu'est conçu l'architecture CSS.

#### contenu
```
scss/
├── base/
├── theme/
│   ├── _bootstrap-variables.scss
│   └── _variables.scss
├── _modules.scss
└── style.scss
```
- [_bootstrap-variables.scss](https://github.com/Ppito/zf3-framework/tree/master/assets/scss/theme/_bootstrap-variables.scss) - fichier de surcharge des variables de bootstrasp
- [_variables.scss](https://github.com/Ppito/zf3-framework/tree/master/assets/scss/theme/_variables.scss) - fichier de configuration des variable de base de l'application.
- [_modules.scss](https://github.com/Ppito/zf3-framework/tree/master/assets/scss/_modules.scss) - fichier d'import des différentes modules utilisé par l'application.

@ TODO : à compléter

# Composition JS
@ TODO :  à compléter