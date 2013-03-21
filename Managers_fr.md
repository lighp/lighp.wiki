Les gestionnaires (<em>managers</em>) sont des classes qui font le lien entre les [contrôleurs](Controllers_fr) et les [DAOs](DAOs_fr). Ils héritent de la classe [`core\Manager`](../blob/master/core/Manager.class.php).

Ces managers possèdent des méthodes pour **récupérer** des données et les **modifier**. Ces données sont contenues dans des objets appelés [**entités** (<em>entities</em>)](Entities_fr).

Par exemple, un gestionnaire pour les articles d'un blog pourra posséder une méthode `getArticles()`. Il retournera alors un tableau d'articles (c'est-à-dire un _array_ contenant des objets `lib\entities\BlogArticle`, les entités).

Ce gestionnaire pourra également avoir une méthode `update(\lib\entities\BlogArticle $article)` qui modifiera l'article correspondant avec les données contenues dans l'entité `$article`. On peut aussi ajouter les méthodes `insert(\lib\entities\BlogArticle $article)` et `delete($articleId)`, respectivement pour ajouter et supprimer un article.