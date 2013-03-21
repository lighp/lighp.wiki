Un module du framework est un ensemble de fichiers ajoutant une fonctionnalité à celui-ci. Par exemple, un _blog_ pourrait être un module.

Un module est composé de plusieurs organes :
* les **[entités](Entities_fr)**, représentant des données (ex: un article du blog, un commentaire...)
* les **[gestionnaires](Managers_fr)**, servant à manipuler ces entités (ex: récupérer les articles du blog, modifier un article...). Ils font le lien entre le module et le [DAO](DAOs_fr).
* les **[modèles (ou _templates_)](Templates_fr)**, décrivent la façon dont les données seront affichées chez l'utilisateur. Un modèle s'apparente à un fichier HTML contenant des parties variables (ex: un paragraphe pour le contenu de l'article, un `<h1>` pour son titre...).
* les **[contrôleurs](Controllers_fr)**, cœur de l'application. Ils font le lien entre les gestionnaires et les modèles : ils se chargent d’interpréter la requête de l'utilisateur et de la traiter en dialoguant avec les gestionnaires et en envoyant les données aux modèles (ex: demander au gestionnaire la liste des articles et les envoyer aux modèles).