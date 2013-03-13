L'espace d'administration fournit une interface simple et efficace pour gérer le framework.

Vous pouvez y accéder via l'URL _/admin/_.

1. Configuration
================

Par défaut, le nom d'utilisateur est _admin_ mot de passe est _admin_. Pour des raisons de sécurité évidentes, il est essenciel de modifier des identifiants.

Vous devrez donc modifier le fichier _/etc/app/backend/login/config.json_.

```json
{
	"username": "admin",
	"password": "admin"
}
```

Ici, la configuration semble intuitive : **username** correspond au nom d'utilisateur, **password** au mot de passe.

2. Utilisation
==============

La page d'accueil vous propose une liste des modules pouvant être administrés. Leur sélection affiche une liste des actions associés au module. Il est également possible de faire une recherche globale pour trouver rapidement une action spécifique.