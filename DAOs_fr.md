Les _Data Access Objects_ sont des classes permettant de faire le lien entre les [gestionnaires](Managers_fr) et les systèmes de gestion de base de données (SGBD). Ces SGBD peuvent être par exemple [PDO](http://php.net/manual/fr/book.pdo.php) ou une [base de données basée sur des fichiers JSON](DAOs_JSONDB_fr).

1. Configuration
================

La liste des DAOs activés est configurée dans le fichier _/etc/core/daos.json_ :
```json
{
	"pdo":{
		"callback":["\\core\\dao\\PDOFactory","getConnexion"],
		"config": {
			"dsn": "mysql:host=localhost;dbname=lighp",
			"username": "root",
			"password": "",
			"driver_options": {}
		}
	},
	"json":{
		"callback":["\\core\\dao\\JSONDBFactory","getLocalConnexion"],
		"config":{},
		"default":true
	}
}
```
Chaque DAO comporte plusieurs éléments de configuration :
* _callback_ : la fonction de rappel qui sera appelée pour récupérer le DAO
* _config_ : la configuration du DAO, elle est spécifique en fonction de ce dernier. En effet, pour une base de données comme MySQL il faudra configurer le nom d'utilisateur, le mot de passe, etc...
* _default_ : si cette valeur est égale à `true`, c'est ce DAO qui sera utilisé par défaut

## 1.1. JSON

C'est le DAO par défaut. La base de données est stockée dans `db/`.

## 1.2. MySQL

```json
{
	"pdo":{
		"callback":["\\core\\dao\\PDOFactory","getConnexion"],
		"config": {
			"dsn": "mysql:host=localhost;dbname=lighp",
			"username": "root",
			"password": "",
			"driver_options": {}
		}
	}
}
```

## 1.3. SQLite

```json
{
	"pdo":{
		"callback":["\\core\\dao\\PDOFactory","getConnexion"],
		"config": {
			"dsn": "sqlite:/var/lib/core.db"
		}
	}
}
```