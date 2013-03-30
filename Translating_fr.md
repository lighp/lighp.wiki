Les **fichiers de traduction** sont dans le dossier _/share/locale/_. Ce dossier contient un sous-dossier par langue qui contiendra un fichier par module. Les fichiers de traduction sont au format [YAML](http://fr.wikipedia.org/wiki/YAML).

Par exemple, le fichier de traduction français du module _blog_ sera _/share/locale/fr_FR/blog.yaml_.

Ces fichiers contiendront une section par action du module. Par exemple, pour le module _blog_ ayant pour actions _index_ et _showArticle_ :
```yaml
index:
  title: 'Accueil'
  description: Bienvenue sur l'accueil !
showArticle:
  title: 'Afficher un article'
  description: 'Vous lisez maintenant un article...'
  comments:
    title: 'Commentaires'
    description: '{{nbrComments}} commentaires ont étés postés :'
```
NB: il est possible d'utiliser la syntaxe du moteur de _templates_ (Mustache) dans les fichiers de traduction.

1. Accès a partir d'une _template_
==================================

Il est possible d’accéder a une traduction depuis une template comme ceci :
```html
{{#translate}}title{{/translate}} <!-- Fonction de traduction classique -->
{{#__}}title{{/__}} <!-- Fonction de traduction raccourcie -->
{{#__}}comments.title{{/__}} <!-- Il est possible de naviguer dans les traductions avec une notation avec points -->
```

2. Accès a partir d'un contrôleur
=================================

```php
<?php
$translation = $this->translation();

$dictionnary = $translation->read(); //Lire toutes les traductions et les stocker dans $data

$commentsDictionnary = $translation->get('comments'); //Récupérer une section de traduction

$title = $translation->get('comments.title'); //Récupérer une seule traduction
```