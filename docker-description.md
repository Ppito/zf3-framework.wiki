Fichier de configuration docker.

## Image
- [118000gp/pratique-base:php7.1](https://hub.docker.com/r/118000gp/pratique-base/)

## Configuration
- volumes - ce paramètre peut être sujet à modification suivant votre projet et verson de docker (Windows/Linux/Mac?)
- environnement - possibilité de changer le nom de domain de votre container docker



## Commande
#### Start
Pour démarrer votre docker 
```bash
$> docker-compose up 
```
__Note :__ ajouter l'option `-d` permet de lancer le container en arrière plan, mais ne pas oublier de l'arreter avec la commande `docker-compose stop`
#### Force rebuild
Il arrive de temps à autre que votre docker devient capricieux et ne veulent plus démarrer votre container, cela ce produit souvent lorsqu'il a été mal arrêté, ou après une mise à jour docker alors que votre container est toujours démarré. 

Pour résoudre ce problème lancer simplement les commandes suivantes :
```bash
$> docker-compose rm --force
$> docker-compose up
```

