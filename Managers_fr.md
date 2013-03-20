Les gestionnaires (<em>managers</em>) sont des classes qui font le lien entre les [contrôleurs](wiki/Controllers_fr) et les [DAOs](wiki/DAOs_fr). Ils héritent de la classe [`\core\Manager`](../blob/master/core/Manager.class.php).

Ces managers possèdent des méthodes pour **récupérer** des données et les **modifier**. Ces données sont contenues dans des objets appelés [entités (<em>entities</em>)](wiki/Entities_fr).

Par exemple, un gestionnaire pour les articles d'un blog pourra posséder une méthode _getArticles()_. Il retournera alors un tableau d'articles (c-à-d un _array_ contenant des objets `lib\entities\BlogArticle`).