Ce tutoriel vous aidera à créer un [module](Modules_fr).

1. Les [routes](Routes_fr)
==========================

Les routes feront correspondre une URL à une page spécifique dans votre module. Par exemple, il associera à l'URL `/coffee.html` l'action `brewCoffee` du module `coffeePot`.

Pour cela, il vous faut créer un fichier **/etc/app/frontend/<em>nom du module</em>/routes.json**.

Dans notre exemple, le fichier _/etc/app/frontend/coffeePot/routes.json_ ressemblera à :
```json
[
	{
		"url":"/coffee\\\\.html",
		"action":"brewCoffee"
	}
]
```
L'URL est notée sous la forme d'une **expression régulière** (<em>regex</em>).
Notez le double antislash `\\` pour échapper le point dans la _regex_.

Pour plus d'informations sur les routes, vous pouvez vous référer à [cette page](Routes_fr).

2. Le [contrôleur](Controllers_fr)
==================================



3. Les [_templates_](Templates_fr)
==================================


4. Quoi d'autre ?
=================

Pour créer un module plus complexe gérant les accès à la base de données, offrant un espace d'administration ou autre, il vous faudra :
* Créer des **[gestionnaires et entités](Tutorial_Managers and entities_fr)**
* Etc...