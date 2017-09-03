Extension `Twig` permettant le de récupère le nom d'une class PHP.

# Fonction : getClassName
Cette fonction ne sert que pour la page d'erreur pour afficher le nom d'une class PHP dans lequel une erreur c'est produite.

__Note :__ Cet extension risque de disparaitre, car peu utils avec le système de [Whoops](http://filp.github.io/whoops/)

```twig
<p>{{ getClassName(exception) }}</p>
```