Les routes permettent de faire correspondre des URLs à des pages du framework.

1. Deux sortes de routes
========================

1.1 Routes des modules
----------------------

Il y a un fichier de routes par module. Celui-ci se trouve dans **/etc/app/<em>nom de l'application</em>/<em>nom du module</em>/routes.json**.

1.2 Routes des applications
--------------------------

Des routes appliquées aux applications sont également existantes. Elles se trouvent dans **/etc/app/<em>nom de l'application</em>/routes.json**.

Ces routes sont traitées avant les routes des modules, elles sont donc prioritaires. Elles sont également modifiables via l'[espace d'administration](wiki/Administration_fr).

Elles servent principalement à définir des routes personnalisées. Par exemple, elles seront utilisées pour définir l'accueil du portfolio comme la page d'index du site.

2. La structure d'une route
===========================

Une route contient plusieurs éléments :
* son **masque**, c'est-à-dire l'expression régulière (Regex) qui va être testée. Si celle-ci correspond à l'URL demandée par le visiteur, la page correspondante sera affichée.
* son **module**, si la route est une route d'application. Dans le cas d'une route d'un module, inutile de spécifier ce dernier.
* son **action**
* éventuellement ses **variables** (ex: ID d'une news à afficher contenu dans l'URL). La première variable va correspondre à la première parenthèse capturante du masque, la deuxième variable à la deuxième parenthèse capturante, etc..
* il est aussi possible de définir une route comme redirection. Une en-tête HTTP 301 sera renvoyée et l'utilisateur sera redirigé.

En pratique, voici la structure JSON d'une route pour afficher un projet du module _portfolio_ :
```json
{
	"url":"/portfolio-project-([a-zA-Z0-9-_.]+)\\\\.html",
	"action":"showProject",
	"vars": ["name"]
}
```
Le masque est ```/portfolio-project-([a-zA-Z0-9-_.]+)\.html``` (attention, le ```\``` doit être échappé en JSON). L'action qui sera appelée est _showProject_. La variable _name_ correspondra au contenu de la première parenthèse capturante.

Par exemple, si l'utilisateur accède à la page _/portfolio-project-lighp.html_, l'action _showProject_ du module _portfolio_ sera appelée et la variable _name_ prendra la valeur _lighp_.

Il est aussi possible d'ajouter `"redirect": true` pour définir la route comme redirection.

3. Construction d'une URL a partir d'une route
==============================================

Écrire des URLs en dur dans les liens des _templates_ n'est pas une bonne pratique :
```html
<p>Voir mon <a href="portfolio.html">portfolio</a> !</p>
```
En effet, l'URL `portfolio.html` correspond a une route d'un module. Or l'utilisateur peut modifier les routes des applications a sa guise, et celles-ci ont priorité sur les autres routes. Par exemple, si l'utilisateur veut se servir du portfolio comme page d'accueil, il ajoutera une route faisant correspondre `index.html` et le portfolio. Il y aura donc deux URLs pour accéder au même contenu : `portfolio.html` et `index.html`.

Pour le référencement, ces doublons sont une mauvaise pratique. Il faut donc écrire les URLs en tenant compte des routes des applications.

3.1 Dans une _template_
-----------------------

La syntaxe est la suivante :
```html
{{#buildUrl}}module action variable1 variable2 ...{{/buildUrl}}
```
Par exemple, pour le module _portfolio_ et l'action _index_ :
```html
<p>Voir mon <a href="{{#buildUrl}}portfolio index{{/buildUrl}}">portfolio</a> !</p>
```
Autre exemple, avec le module _blog_, l'action _showArticle_ et la 1e variable égale a _mon-super-article_ :
```html
<p>Voir mon <a href="{{#buildUrl}}blog showArticle mon-super-article{{/buildUrl}}">super article</a> !</p>
```
Il est aussi possible d'utiliser les variables des _templates_ :
```html
<p>Voir mon <a href="{{#buildUrl}}blog showArticle {{articleName}}{{/buildUrl}}">{{articleTitle}}</a> !</p>
```
Ici, la 1e variable aura pour valeur celle de la variable `articleName`.

3.1 Dans un contrôleur
----------------------

Le principe est le même. Voici son utilisation :
```php
<?php
//Récupération du routeur
$router = $this->app->router();

//Module : "blog", action : "index"
$url = $router->getUrl('blog', 'action');

//Module : "blog", action : "showArticle", nom de l'article : "mon-super-article"
$url = $router->getUrl('blog', 'action', array(
  'articleName' => 'mon-super-article'
));
```