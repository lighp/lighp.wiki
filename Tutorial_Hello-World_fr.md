Ce tutoriel va vous permettre de créer un _Hello World_ sur Lighp. Nous allons donc créer le module **helloWorld**.

1. Les [routes](Routes_fr)
==========================

Dans notre exemple, une seule route : celle qui fait correspondre l'URL `hello-world.html` à l'action `index`.

Créons donc le fichier _/etc/app/frontend/helloWorld/routes.json_ qui ressemblera à :
```json
[
	{
		"url":"/hello-world\\\\.html",
		"action":"index"
	}
]
```

2. Le [contrôleur](Controllers_fr)
==================================

Voici donc le contrôleur, qui se situe dans le fichier _/ctrl/frontend/helloWorld/HelloWorldController.class.php_ :

```php
<?php
class HelloWorldController extends \core\BackController {
  public function executeIndex(\core\HttpRequest $request) {
    //Aucune action particulière à exécuter ici...
  }
}
```

3. Les [_templates_](Templates_fr)
==================================

La _template_ principale sera très simple : elle contiendra juste le texte _Hello World_. Voici donc le fichier _/tpl/frontend/helloWorld/index.html_ :
```html
<h1>Hello World !</h1>
```

4. Tester !
===========

Vous n'avez plus qu'à tester le code en allant à l'URL _hello-world.html_ !