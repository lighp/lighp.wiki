**JSONDB** (<em>Javascript Object Notation Database</em>) est un [DAO](DAOs_fr) et [SGBD](http://fr.wikipedia.org/wiki/SGBD) qui est basé sur l'enregistrement des données dans des fichiers JSON.

Ses performances sont très mauvaises pas rapport à une base de données classique pour de gros volumes, mais ses objectifs sont la simplicité et le support de données non volumineuses. Idéal pour des sites légers, des sites vitrines, des modules ne stockant pas de nombreuses données.

1. Fonctionnement
=================

1.1 Organisation en théorie
---------------------------

* La **[base de données](../blob/master/core/dao/json/Database.class.php)** est l'ensemble de toutes les données.
* Cette base de données est constituée de **[fichiers](../blob/master/core/dao/json/File.class.php)**, support pour les données.
* Une **[collection](../blob/master/core/dao/json/Collection.class.php)** est un ensemble de données similaires, contenues dans un seul fichier. Par exemple pour un blog, une collection _articles_ contiendra l'ensemble des articles du blog. C'est l'équivalent d'une table sur une base de données classique.
* Un **[item](../blob/master/core/dao/json/Item.class.php)** est l'unité de base. Par exemple, pour un blog, c'est un seul article. C'est l'équivalent d'une ligne sur une base de données classique.

1.2 Organisation en pratique
---------------------------

En pratique, ces fichiers sont stockés dans le dossier de l'[arborescence](Directories structure_fr) _/db/_. Chaque sous-dossier correspond à un module, chaque fichier d'un sous-dossier correspond à une collection de données.

2. Utilisation basique
======================

Il est possible de gérer les données de la base avec un objet `\core\dao\json\Database`.

2.1 Le _factory_
----------------

Il faut utiliser le _factory_ `\core\dao\JSONDBFactory` pour récupérer l'objet `\core\dao\json\Database`. Il suffit d'appeler la méthode `getLocalConnexion()` :
```php
<?php
//On récupère la base de données
$db = \core\dao\JSONDBFactory::getLocalConnexion();
```

2.2 Récupérer des collections
-----------------------------

Une fois l'objet de la base de données récupéré, il est possible d'ouvrir ses fichiers :
```php
<?php
$db = \core\dao\JSONDBFactory::getLocalConnexion();

//On peut maintenant ouvrir un fichier, ici celui des articles du blog
//NB: on spécifie ici l'index du fichier, et non son chemin complet.
//On ne marque donc pas l'extension.
$file = $db->open('blog/articles');
```
Une fois le fichier ouvert, on peut lire son contenu, c'est-à-dire récupérer la collection correspondante :
```php
<?php
$db = \core\dao\JSONDBFactory::getLocalConnexion();

$file = $db->open('blog/articles');

//On lit le fichier
$articles = $file->read();
```
On peut alors manipuler les données extraites, par exemple les afficher :
```php
<?php
$db = \core\dao\JSONDBFactory::getLocalConnexion();

$file = $db->open('blog/articles');
$articles = $file->read();

//Affichage des articles
foreach($articles as $article) {
	echo $article['title'] . '<br />';
}
```

2.3 Modifier des collections
----------------------------

On peut aussi modifier une collection puis écrire les nouvelles données dans le fichier. Il faudra faire appel à la méthode `write()` du fichier :
```php
<?php
$db = \core\dao\JSONDBFactory::getLocalConnexion();

$file = $db->open('blog/articles');
$articles = $file->read();

//On change l'auteur des articles
foreach($articles as $key => $article) {
	$articles[$key]['author'] = 'Moi !';
}

//On a maintenant une collection modifiée, on va enregistrer les changements :
$file->write($articles);
```

3. Utilisation dans un gestionnaire
===================================

La plupart du temps, on utilisera la base de données au sein d'un [gestionnaire](Managers_fr). On n'aura donc pas à s'occuper de récupérer la base de données. Par exemple, voici une méthode pour récupérer la liste des articles :
```php
<?php
/**
 * Gestionnaire pour les articles du blog, fonctionnant avec JSONDB.
 */
class BlogArticlesManager_json extends BlogArticlesManager {
	/**
	 * Récupérer les articles du blog.
	 * @return array
	 */
	public function getArticles() {
		$db = $this->dao; //Ici, la base de données est le DAO
		$file = $db->open('blog/articles'); //On ouvre le fichier correspondant

		$collection = $file->read(); //On lit les données et on récupère la collection
		$articles = array();

		//Pour chaque article, on va créer un objet BlogArticle à partir des données de la collection
		foreach($collection as $item) {
			$articles[] = new \lib\entities\BlogArticle($item);
		}

		return $articles; //Il ne reste plus qu'à retourner les articles !
	}
}
```
NB: la classe `BlogArticlesManager` doit être abstraite héritant de `\core\Manager`. Son principal intérêt est de spécifier des méthodes identiques pour `BlogArticlesManager_json` et les gestionnaires des autres [DAOs](DAOs_fr).