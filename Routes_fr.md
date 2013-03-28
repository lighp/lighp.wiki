Les routes permettent de faire correspondre des URLs à des pages du framework.

1. Deux sortes de routes
========================

1.1 Routes des modules
----------------------

Il y a un fichier de routes par module. Celui-ci se trouve dans **/etc/app/ _nom de l'application_ / _nom du module_ /routes.json**.

1.2 Routes des applications
--------------------------

Des routes appliquées aux applications sont également existantes. Elles se trouvent dans **/etc/app/ _nom de l'application_ /routes.json**.

Ces routes sont traitées avant les routes des modules, elles sont donc prioritaires. Elles sont également modifiables via l'[espace d'administration](wiki/Administration_fr).

Elles servent principalement à définir des routes personnalisées. Par exemple, elles seront utilisées pour définir l'accueil du portfolio comme la page d'index du site.

2. La structure d'une route
===========================

Une route contient plusieurs éléments :
* son **masque**, c'est-à-dire l'expression régulière (Regex) qui va être testée. Si celle-ci correspond à l'URL demandée par le visiteur, la page correspondante sera affichée.
* son **module**, si la route est une route d'application. Dans le cas d'une route d'un module, inutile de spécifier ce dernier.
* son **action**
* éventuellement ses **variables** (ex: ID d'une news à afficher contenu dans l'URL). La première variable va correspondre à la première parenthèse capturante du masque, la deuxième variable à la deuxième parenthèse capturante, etc..

En pratique, voici la structure JSON d'une route pour afficher un projet du module _portfolio_ :
```json
{
	"url":"/portfolio-project-([a-zA-Z0-9-_.]+)\\\\.html",
	"action":"showProject",
	"vars": ["name"]
}
```
Le masque est ```/portfolio-project-([a-zA-Z0-9-_.]+)\\.html``` (attention, le ```\``` doit être échappé en JSON). L'action qui sera appelée est _showProject_. La variable _name_ correspondra au contenu de la première parenthèse capturante.

Par exemple, si l'utilisateur accède à la page _/portfolio-project-lighp.html_, l'action _showProject_ du module _portfolio_ sera appelée et la variable _name_ prendra la valeur _lighp_.