Un module est un ensemble de fichiers ajoutant une fonctionnalité au framework. Par exemple, un blog ou une page de contact pourraient être un module.

1. Composition
==============

Un module est composé de plusieurs organes :
* les **[entités](Entities_fr)**, représentant des données (ex: un article du blog, un commentaire...)
* les **[gestionnaires](Managers_fr)**, servant à manipuler ces entités (ex: récupérer les billets du blog, modifier un billet...). Ils font le lien entre le module et le [DAO](DAOs_fr).
* les **[modèles (ou _templates_)](Templates_fr)**, décrivent la façon dont les données seront affichées chez l'utilisateur. Un modèle s'apparente à un fichier HTML contenant des parties variables (ex: un paragraphe pour le contenu du billet du blog, un `<h1>` pour son titre...).
* les **[contrôleurs](Controllers_fr)**, cœur de l'application. Ils font le lien entre les gestionnaires et les modèles : ils se chargent d’interpréter la requête de l'utilisateur et de la traiter en dialoguant avec les gestionnaires et en envoyant les données aux modèles (ex: demander au gestionnaire la liste des billets du blog et les envoyer aux modèles).

2. Décomposition
================

Un module peut être décomposé en plusieurs **actions**, chacune correspondant à une page du site.

Par exemple, lorsque le visiteur accédera à l'URL `/billet-lighp-un-super-framework.html`, le framework devra comprendre que le visiteur demande à afficher le billet _Lighp, un super framework !_. Pour cela :

1. Les **routes** vont faire correspondre l'URL demandée à l'action `showEntry`, en mettant de côté le nom du billet demandé, à savoir _lighp-un-super-framework_.
2. Le **contrôleur** va être appelé, en demandant l'action `showEntry`. Il va demander au gestionnaire du blog de récupérer l'article _lighp-un-super-framework_.
4. Le **gestionnaire** va formuler la requête auprès du **DAO**, qui va lui retourner les données brutes. Le gestionnaire pourra alors en créer une **entité**.
5. Le contrôleur ayant récupéré cette entité, il va la fourni à la _template_ qui gère l'affichage de la page pour l'action `showEntry`.
6. La _template_ affichera le billet du blog, en plaçant les données de l'entité dans un modèle HTML.