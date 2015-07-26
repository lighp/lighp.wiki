Cette page contient quelques notes sur le développement de Lighp.

# Serveur de développement

Vous pouvez utiliser le serveur de développement de PHP pour éviter d'avoir à configurer un serveur web :

```bash
php -t public -S localhost:8000 public/router.php
```

Vous pouvez ensuite accéder à Lighp en accédant à l'URL [http://localhost:8000](http://localhost:8000).

# Envoi des modifications sur Git

Si possible, utiliser un dépôt de développement : soit le dépot principal `lighp/lighp`, soit un dépôt secondaire (par exemple `lighp/lighp-blog`). Ne pas envoyer directement de modifications sur les dépôts de paquets (comme `lighp/module-blog`) sinon le dépôt de développement ne sera plus à jour.

Pour mettre à jour un paquet en envoyant les modifications sur un dépôt principal, il suffit de préciser le paquet en question dans le message de commit. Par exemple : `Adds an awesome feature to the blog [updates module-blog]`. Un hook se chargera d'appliquer le commit au dépôt du paquet.

Si une modification a été apportée à un dépôt de paquet, il est possible de mettre à jour le dépôt de développement en éxécutant `COMPOSER_LIGHP_FORCE_OVERWRITE=true composer update`.