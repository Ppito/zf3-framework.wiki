Extension `Twig` permettant le controle et le chargement des modules de [TemplateManager](templatemanager-description).

# Fonction : tm_hasModule
Cette fonction `Twig` va vérifier si un module a été configuré sur une position donnée.

```twig
<div class="container">
  {% if tm_hasModule('content-top') %}
    {# Module chargé en postion CONTENT_TOP #}
  {% else %}
    {# Aucun module chargé #}
  {% endif %}
</div>
```

# Fonction : tm_getModule
Cette fonction `Twig` s'occupe de retourner la liste des modules chargés sur une position donnée (le rendu a déjà été traité en amont).

```twig
<div class="container">
  {% for _module in tm_getModule('content-top') %}
      <div class="row">
          <div class="col">
              {{ _module|raw }}
          </div>
      </div>
  {% endfor %}
</div>
```



