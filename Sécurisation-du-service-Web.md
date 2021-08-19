# Attaques
Les attaques peuvent être nombreuses et variées sur un serveur web. Il a des attaques directement liées au serveur comme du DDOS  ou une attaque de type man in the middle. Les sites web sont aussi vulnérables aux attaques de type injection Sql aux travers des formulaires intéragissant avec la base de données. Enfin, des informations sensibles mal protégées notamment sur des outils de versionning tel que git peuvent rapidement offrir une porte d'entrée à la base de données.

# Solutions
## HTTPS

Https est le protocole indispensable pour sécuriser la communication entre le serveur et le client sur internet. Pour utiliser le protocole, il faut utiliser le port 443 et être en possèssion de certificats SSL valide.
Pour obtenir des certificats gratuitement, on peut utiliser Cerbot et Letsencrypt. Il faut installer Cerbot sur le serveur et ensuite générée des clés pour chaques domaines désirés. Ces clès sont ensuite intégrées aux configurations. Dans le cas de nginx, dans le fichier nginx.conf, on indique le chemin des deux fichiers letsencrypt pour chaque domaine.