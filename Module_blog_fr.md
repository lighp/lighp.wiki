Le paquet **module-blog** va vous permettre de mettre en place un blog minimaliste.

1. Installation
===============

Le paquet **module-blog** est disponible dans les dépôts officiels. Il vous suffit de l'installer.

2. Configuration du module
==========================

Vous pouvez modifier le format de la date et le nombre de billets par page dans le fichier de configuration du module _/etc/app/frontend/blog/config.json_.

3. Routes
=========

Le module fournit les [routes](wiki/Routes_fr) suivantes :
* **/blog** : affiche les premiers billets.
* **/blog/page/<em>n</em>** : affiche une page.
* **/blog/post/<em>name</em>** : affiche un billet.