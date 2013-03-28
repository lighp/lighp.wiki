Le paquet **portfolio** va vous permettre de mettre en place un portfolio (comme son nom l'indique), c'est-à-dire un espace pour présenter vos projets.

1. Installation
===============

Le paquet **portfolio** est disponible dans les dépôts officiels. Il vous suffit de l'installer.

2. Configuration du module
==========================

Le module ne requiert aucune configuration.

3. Routes
=========

Le module fournit les [routes](wiki/Routes_fr) suivantes :
* **portfolio.html** : affiche la présentation du portfolio
* **portfolio-category- _nom de la catégorie_ .html** : affiche une catégorie
* **portfolio-project- _nom du projet_ .html** : affiche un projet
* **portfolio-about.html** : affiche la présentation de l'auteur

4. Utilisation
==============

Le module est gérable via l'[espace d'administration](wiki/Administration_fr).

Attention : pour l'instant, la gestion du module n'est pas complète. Vous pouvez :
* Gérer les catégories
* Gérer les projets
* Gérer les images associées aux projets/galeries
* Gérer les projets mis en avant
* Gérer les galeries d'images des projets
* Modifier le texte de la page "À propos"

Mais vous ne pouvez pas :
* Modifier les liens de la page "À propos"

Cette dernière opération se fera par modification manuelle du fichier _/db/portfolio/about_links.json_.