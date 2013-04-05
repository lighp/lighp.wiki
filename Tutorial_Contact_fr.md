Un page de contact est constituée d'un formulaire qui enverra un e-mail au responsable du site. Nous allons donc créer un module _contact_.

NB: ce module est disponible dans les dépôts officiels.

Attention : cette page est en cours de rédaction !

1. Les [routes](Routes_fr)
==========================

Dans notre exemple, une seule route : celle qui fait correspondre l'URL `contact.html` à l'action `index`.

Créons donc le fichier _/etc/app/frontend/contact/routes.json_ ressemblera à :
```json
[
	{
		"url":"/contact\\\\.html",
		"action":"index"
	}
]
```

2. Le [contrôleur](Controllers_fr)
==================================

Voici donc le contrôleur, qui se situe dans le fichier _/ctrl/frontend/contact/ContactController.class.php_ :

```php
<?php
class ContactController extends \core\BackController {
  public function executeIndex(\core\HttpRequest $request) {
    //Aucune action particulière à exécuter ici pour l'instant...
  }
}
```

3. Les [_templates_](Templates_fr)
==================================

La _template_ principale contiendra juste le formulaire de contact. Voici donc le fichier _/tpl/frontend/contact/index.html_ :
```html
<form action="" method="post"> <!-- Un page cible vide redirigera le visiteur vers la page courrante lors de la validation du formulaire -->
  
</form>
```

4. Tester !
===========

Vous n'avez plus qu'à tester le code en allant à l'URL _contact.html_ !

5. Améliorations possibles
==========================

* Le formulaire n'a pas de protection contre les spams : un programme malveillant pourrait vous envoyer en boucle des e-mails indésirables. Il faut ajouter un _captcha_ (code de vérification) pour s'en protéger.
* Il est possible d'ajouter d'autres champs, tels que le nom du visiteur, son e-mail, le sujet du message...