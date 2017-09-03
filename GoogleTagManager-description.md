Module front de configuration de Google Tag Manager.

# Configurations 
- [TemplateManager](templatemanager-description) - configuration du menu `Pirorité : 1 / Position : custom-top`
- service_manager/factory - enregistrement des services
- view_manager - définition des templates utilisé par le module
- gtm - options de configuration
    - **gtmId** - id du container GTM

# Services
- [GoogleTagManager](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php)::[init](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php#L22) - Initialisation du container avec récupération des paramètres à GTM 
- [GoogleTagManager](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php)::[configure](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php#L48) - Configuration du container GTM
- [GoogleTagManager](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php)::[render](https://github.com/Ppito/zf3-framework/tree/master/module/GoogleTagManager/src/GoogleTagManager/Service/GoogleTagManager.php#L57) - Rendu du module

