# Liste des modules de l'application
- [Application](application-description) - Application de base
  - [Header](header-description) - Module de fil d'ariane
  - [Navbar](navbar-description) - Module de navbar
- [GoogleTagManager](googletagmanager-description) - Module Google Tag Manager
- [ModuleAbstract](moduleabstract-description) - Module abstrait permetant d'éviter la duplication
- [TemplateManager](templatemanager-description) - Module de gestion du template

# Création d'un module

Il est __fortement recommandé__ d'utiliser [ModuleAbstract](moduleabstract-description) pour garder uniformisé et maintenabilisé tous les modules de l'application.

#### Composition
Voici la composition de fichier que nous allons utiliser lors de création de module.
Bien évidemment cette composition n'est pas obligatoire et peut-être sujet à modification suivant le type de module créé, [voir la documentation officielle pour plus d'info](https://docs.zendframework.com/zend-modulemanager/intro/).
```
module_root/
├── Module.php
├── config/
|   └── module.config.php
├── public/
|   ├── images/
|   ├── css/
|   └── js/
├── src/
|   └── <module_namespace>/
|       └── <code_files>
├── test/
|   └── <module_namespace>/
|       └── <code_files>
└── view/
    └── <module_namespace>/
        └── <controller_name>/
            └── <twig_files>
```

__Note:__ L'utilisation du plugins `ZF2 Module Creator` de __PhpStorm__ est vivement conseillé. :smiley: 
