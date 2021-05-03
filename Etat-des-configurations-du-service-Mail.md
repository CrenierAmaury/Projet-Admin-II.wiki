## Base de données « Mailserver »

La base de données mail est implémenté dans un conteneur Docker et est lancé via un docker-compose.

Dans la base de données mailserver se trouve 3 tables : 
* virtual_aliases
* virtual_domains
* virtual_users

## Service Mail
### Postfix

Les fichiers de configurations disponible dans MAIL/postfix_config sont implémenté sur le vps. Le service postifx tourne sans Docker. Des tests on déjà été réalisé pour l'envoie de mail : 