# Attaques

Les attaques peuvent être nombreuses et variées sur un serveur web. Il a des attaques directement liées au serveur comme du DDOS  ou une attaque de type man in the middle. Les sites web sont aussi vulnérables aux attaques de type injection Sql aux travers des formulaires intéragissant avec la base de données. Enfin, des informations sensibles mal protégées notamment sur des outils de versionning tel que git peuvent rapidement offrir une porte d'entrée à la base de données.

# Solutions
## HTTPS

Https est le protocole indispensable pour sécuriser la communication entre le serveur et le client sur internet. Pour utiliser le protocole, il faut utiliser le port 443 et être en possèssion de certificats SSL valide.
Pour obtenir des certificats gratuitement, on peut utiliser Cerbot et Letsencrypt. Il faut installer Cerbot sur le serveur et ensuite générer des clés pour chaques domaines désirés. Ces clès sont ensuite intégrées aux configurations. Dans le cas de nginx, dans le fichier nginx.conf, on indique le chemin des deux fichiers letsencrypt pour chaque domaine.

## Liaison base de données

Les requêtes sur la base de données se font via un utilisateur spécifique au serveur web qui ne possède que les droits nécessaires sur la base de données concernée. La db n'est pas accepssible de l'extérieur et seul le serveur web est autorisé via l'option bind-address de la config de mysql.
Dans le container mysl on peut utiliser la commande mysql-secure-installation et suivre les instructions pour renforcer la sécurité de base.

## Informations sensibles

Les informations sensibles comme les hôtes, les utilisateurs et les mots de passe doivent être insérés via des variables d'environement ou directement à la main sur le serveur pour ne pas les exposer sur internet dans un outil de versionning et ces données ne doivent pas se retrouver en clair dans le code source du site web.

## Bots

Configurer les options nginx permet d'éviter l'utilisation d'un formulaire par un bot présent pour spam le serveur.
```
if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
     return 403;
}
```

