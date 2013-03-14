1. Téléchargement
=================

Vous pouvez télécharger la dernière version de Lighp depuis [cette page](tags/).

Si vous voulez récupérer la dernière révision, rendez-vous sur la [page d'accueil](.). Néanmoins, attention : les révisions ne sont pas toujours très stables, veillez à ne pas les utiliser en production.

2. Copie des fichiers
=====================

Une fois le code récupéré, il faut décompresser l'archive et envoyer tous les fichiers sur le serveur.

Pour que le gestionnaire de paquets puisse faire son travail, il devra avoir accès en écriture à tous les fichiers. Néanmoins, les scripts PHP dans le répertoire _/public/_ doivent être protégés en écriture pour qu'ils puissent être éxécutés.

En résumé :
* Faire un chmod de tous les dossiers et fichiers en 0777.
* Faire un chmod de tous les fichiers PHP situés dans _/public/_ en 0755.

3. Configuration de base
========================

3.1 Configuration du noyau
--------------------------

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
* **root** : le dossier racine du site, s'il est dans un sous-dossier. Sinon, simplement laisser le champ vide.

3.2 Configuration de l'espace d'administration
----------------------------------------------

Vous pouvez accéder à l'[espace d'administration](wiki/Administration_fr) via _/admin/_.

Par défaut, le nom d'utilisateur est _admin_ mot de passe est _admin_. Pour des raisons de sécurité évidentes, il est essenciel de modifier des identifiants.

Vous devrez donc modifier le fichier _/etc/app/backend/login/config.json_.

```json
{
	"username": "admin",
	"password": "admin"
}
```

Ici, la configuration semble intuitive : **username** correspond au nom d'utilisateur, **password** au mot de passe.

4. Célébrez !
=============

Vous avez à présent une installation complète de Lighp ! Vous pouvez dès à présent commencer à installer des modules, publier du contenu et inviter vos amis !