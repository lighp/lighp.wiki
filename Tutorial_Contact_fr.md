Un page de contact est constituée d'un formulaire qui enverra un e-mail au responsable du site. Nous allons donc créer un module _contact_. Ce module sera minimaliste : ici, le but est d'exposer le fonctionnement du _framework_ (ce sera à vous d'améliorer le module).

_NB: ce module est disponible dans les dépôts officiels._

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

Le double antislash avant le point est ici nécessaire. La page de contact aura l'URL `contact.html`, donc la regex correspondante sera `/contact\.html` (il faut échapper le `.`), et comme le fichier est au format JSON il faut à nouveau échapper le _backslash_, d'où le résultat final `/contact\\.html`.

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
<!-- Une page cible vide redirigera le visiteur vers la page courante lors de la validation du formulaire -->
<form action="" method="post">
  <label>E-mail : <input type="email" name="email" required/></label><br />
  <label>Message :<br /><textarea name="msg" required></textarea></label>
</form>
```

4. Retour sur le contrôleur
===========================

Notre contrôleur va devoir envoyer un e-mail lors de la validation du formulaire.

```php
<?php
class ContactController extends \core\BackController {
  public function executeIndex(\core\HttpRequest $request) {
    //Si le formulaire a été posté et les champs bien remplis
    if (isset($_POST['email']) && isset($_POST['msg']) && !empty($_POST['email']) && !empty($_POST['msg'])) {
      //On envoie le message à l'administrateur
      mail('admin@example.com', 'Message de '.$_POST['email'], $_POST['msg']);
    }
  }
}
```

5. Tester !
===========

Vous n'avez plus qu'à tester le code en allant à l'URL _contact.html_ !

6. Améliorations possibles
==========================

* Le formulaire n'a pas de protection contre les spams : un programme malveillant pourrait vous envoyer en boucle des e-mails indésirables. Il faut ajouter un _captcha_ (code de vérification) pour s'en protéger.
* Il n'y a pas de vérification pour les erreurs comme un e-mail invalide, une erreur lors de l'envoi de l'e-mail...
* Il est possible d'ajouter d'autres champs, tels que le nom du visiteur, le sujet du message...