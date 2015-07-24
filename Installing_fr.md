# Installation automatique

Il est conseillé d'installer Lighp avec l'aide de l'installeur. Vous pouvez le télécharger ici : https://github.com/lighp/lighp-installer/releases

Il vous suffit de télécharger et copier le fichier `installer.php` sur votre serveur. Accédez-y ensuite via votre navigateur pour commencer l'installation.

# Installation manuelle

## 1. Téléchargement

Vous pouvez télécharger la dernière version de Lighp depuis [cette page](https://github.com/lighp/lighp/releases).

Si vous voulez récupérer la dernière révision, rendez-vous sur la [page d'accueil](https://github.com/lighp/lighp). Néanmoins, attention : les révisions ne sont pas toujours très stables, veillez à ne pas les utiliser en production.

Dans le cas ou vous avez opté pour la dernière révision, vous devrez exécuter `composer install` pour installer les dépendances de Lighp. Pour en savoir plus sur Composer, visitez le site officiel : [http://getcomposer.org/](http://getcomposer.org/).

## 2. Copie des fichiers

Une fois le code récupéré, il faut décompresser l'archive et envoyer tous les fichiers sur le serveur.

Pour que le gestionnaire de paquets puisse faire son travail, il devra avoir accès en écriture à tous les fichiers. Néanmoins, il est possible que les scripts PHP dans le répertoire _/public/_ et les fichiers _.htaccess_ doivent être protégés en écriture pour pouvoir être exécutés.

En résumé :
* Faire un chmod de tous les dossiers et fichiers en 0777.
* Si vous obtenez une erreur 500, faire un chmod du fichier _.htaccess_ a la racine et dans le répertoire _/public/_ en 0755. Si l'erreur persiste, faire un chmod des fichiers PHP contenus dans _/public/_ en 0755.

## 3. Configuration de base

### 3.1 Configuration du noyau

Une configuration de base est nécessaire. Pour cela, éditez le fichier _/etc/core/website.json_. En voici un exemple :

```json
{
	"name":"Lighp",
	"description":"A light-weight php framework based on a package system.",
	"author":"Simon Ser",
	"root":"/projects/lighp"
}
```

Voici la signification des variables :
* **name** : le nom du site
* **description** : la description courte du site
* **author** : l'auteur du site
* **root** : le chemin vers la racine du site par rapport au nom de domaine, si le site est dans un sous-dossier (avec un slash au début, sans slash a la fin). Sinon, simplement laisser le champ vide (pas de slash). Par exemple, si l'utilisateur doit taper http://example.com/private/lighp/ pour accéder au site, `root` sera `/private/lighp`. Si en tapant http://example.com/ l'utilisateur arrive directement sur le site, `root` sera vide.

Une fois que cette opération est effectuée, vous pouvez accéder a Lighp. Néanmoins, aucun paquet n'est installé par défaut, vous tomberez donc sur une erreur 404.

### 3.2 Configuration de l'espace d'administration

Vous pouvez accéder à l'[espace d'administration](Administration_fr) via l'URL _/admin/_.

Par défaut, le nom d'utilisateur est _admin_ mot de passe est _admin_. Pour des raisons de sécurité évidentes, il est essentiel de modifier des identifiants.

Vous devrez donc vous connecter sur l'espace d'administration et modifier les identifiants (section _Compte administrateur_).

## 4. Célébrez !

Vous avez à présent une installation complète de Lighp ! Vous pouvez dès à présent commencer à installer des modules, publier du contenu et inviter vos amis !