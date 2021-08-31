# Attaques
Les attaques peuvent être nombreuses et variées sur un serveur web. Il a des attaques directement liées au serveur comme du DDOS  ou une attaque de type man in the middle. Les sites web sont aussi vulnérables aux attaques de type injection Sql aux travers des formulaires intéragissant avec la base de données. Enfin, des informations sensibles mal protégées notamment sur des outils de versionning tel que git peuvent rapidement offrir une porte d'entrée à la base de données.

## Les injections
Cette attaque consiste en une injection de code via les formulaires présents sur un site web. Le code alors injecté peut forcer le serveur web à faire ce qu'il veut. L'injection peut être réalisée avec un script SQL par exemple et le serveur exécutera toutes les requêtes frauduleuses sur la base de données.
### Contre-mesure
Il est important de limiter les possibilités d'entrées dans les champs texte au minimum nécessaire pour le bon fonctionnement du site web et ne pas laisser le champ texte libre de toute vérification.

## Force brute d'authentification
Le site est attaqué directement par un essai de valeurs d'authentification via un outil spécifique. Si l'attaquant découvre un utilisateur et son mot de passe, il peut alors pénétrer l'application web.
### Contre-mesure
On peut limiter le nombre de tentative de login par utilisateur ou par IP et augmenter le délai entre chaque tentative. Un système d'authentification multi-factoriel est une excellente défence face à ce type de menace. Les droits d'accès et les privilèges doivent être correctement géré en fonction du niveau de l'utilisateur.

## Accès au fichier du serveur
Si le serveur lui même est vulnérable, un pirate pourrait accéder aux fichiers des sites web et les supprimer ou en modifier le contenu.
### Contre-mesure
Modifier les droit d'accés sur les fichiers propres aux sites web et à leur configuration via les permissions de fichiers du serveur.

## DDOS
Un pirate commandant un grand nombre de client (zombies ou bots) innonde le serveur web de requête et lorsque celui ci ne peux plus y répondre il sature et engendre une panne. Les sites web hébergés ne sont donc plus disponibles.
### Contre-mesure
Il faut protéger le serveur via un pare-feu, limiter le nombre de connexion entrante par IP et configurer correctement fail2ban.

# Solutions
## HTTPS

Https est le protocole indispensable pour sécuriser la communication entre le serveur et le client sur internet. Pour utiliser le protocole, il faut utiliser le port 443 et être en possèssion de certificats SSL valide.
Pour obtenir des certificats gratuitement, on peut utiliser Cerbot et Letsencrypt. Il faut installer Cerbot sur le serveur et ensuite générer des clés pour chaques domaines désirés. Ces clès sont ensuite intégrées aux configurations. Dans le cas de nginx, dans le fichier nginx.conf, on indique le chemin des deux fichiers letsencrypt pour chaque domaine.

Pour générer le certificat via Cerbot:
```
certonly --webroot --webroot-path=/var/www/certbot --email your-email@domain.com --agree-tos --no-eff-email -d l2-7.ephec-ti.be -d b2b.l2-7.ephec-ti.be -d www.l2-7.ephec-ti.be
```
Ensuite il faut indiquer au serveur Nginx où trouver les certificats via le fichier de configuration nginx.conf:
```
listen       443 ssl http2;
```
=> Pour l'ajout d'un serveur
```
ssl_protocols TLSv1.2  TLSv1.3 ;
ssl_certificate /etc/nginx/ssl/live/l2-2.ephec-ti.be/fullchain.pem;
ssl_certificate_key /etc/nginx/ssl/live/l2-2.ephec-ti.be/privkey.pem;
```
=> indiquer au serveur le chemin des clès SSL

## Liaison base de données

Les requêtes sur la base de données se font via un utilisateur spécifique au serveur web qui ne possède que les droits nécessaires sur la base de données concernée. La db n'est pas accepssible de l'extérieur et seul le serveur web est autorisé via l'option bind-address de la config de mysql.
Dans le container mysl on peut utiliser la commande mysql-secure-installation et suivre les instructions pour renforcer la sécurité de base.

L'utilisateur ne doit posséder que les droits minimum sur la base de données en question et dans la ligne de commande mysql on entre cette commande pour effectuer l'opération:
```
GRANT SELECT,INSERT,UPDATE ON web_db.* TO 'web_user'@'135.125.101.233';
FLUSH PRIVILEGES;
```
Le site web effectuera toutes ses requêtes à travers cette utilisateur.

## Informations sensibles

Les informations sensibles comme les hôtes, les utilisateurs et les mots de passe doivent être insérés via des variables d'environement ou directement à la main sur le serveur pour ne pas les exposer sur internet dans un outil de versionning et ces données ne doivent pas se retrouver en clair dans le code source du site web.
Dans notre cas les informations sensibles ont simplement été remplacée par des étoiles ****.

## Bind Params

Utilisation de la fonction bind_params(x, x) pour éviter l'injection SQL par l'ajout de paramètres aux scripts SQL pour ne pas influencer la procédure SQL par des informations provenant du client.
```
$stmt->bind_param("si", $nom, $prix); (dans index.php ligne 35)
```
On spécifie le type et le variables attendues.

## Bots

Configurer les options nginx permet d'éviter l'utilisation d'un formulaire par un bot présent pour spam le serveur.
```
if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
     return 403;
}
```

