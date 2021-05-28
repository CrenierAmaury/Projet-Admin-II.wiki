# Besoins techniques

WoodyToys désire mettre à disposition un site web vitrine (www.woodytoys.be) présentant l'entreprise et un site de type b2b (b2b.woodytoys.be) pour que les professionnels puissent voir la liste des produits disponibles à la vente et passer éventuellement commande.

Pour ce faire, il faut mettre en place un serveur web permettant la publication d'un site web statique (html, css et js) et un site dynamique (html, css, js et un backend en php) permettant d'effectuer des requêtes sur une base de données (MySql).

Donc, il faut un serveur web sécurisé hébergeant les deux sites et un serveur de base de données hébergeant les données des produits mis en vente.

# Identification et comparaison des solutions possibles

## Solutions disponible

Pour la base de données, nous avons simplement besoin d'un serveur sur lequel MySql est installé et configuré avec les données nécessaires.

Pour le serveur Web en lui même, plusieurs solutions s'offrent à nous dont voici les deux incontournables:

* Nginx: Serveur Web le plus utilisé (34% selon w3techs en 2021 avec une tendance à la hausse)
* Apache: Deuxième serveur le plus utilisé (33.4% selon w3techs en 2021 mais avec une tendance à la baisse)

Une autre solution est la création d'un serveur avec NodeJS qui permet de réaliser sois même le serveur avec du code JavaScript mais cela nous expose également à plus de possibilités d'erreur et de problèmes de performance pour des sites avec un grand nombre d'utilisateur. Cette solution est très utilisée en phase de développement mais en production la grande majorité des sites sont déployés sur des serveurs Apache ou Nginx.

## Choix et justification de la solution

Les deux technologies les plus répandues pour la création de serveur web sont Apache et Nginx. Les principales différences se font au niveau des performances lors de la gestion des requêtes et au niveau de l’utilisation des modules.

En effet, Nginx utilise nettement moins de ressources pour répondre aux requêtes et cette différence croit de manière exponentielle lorsque le nombre de requête par unité de temps augmente comme le montre le tableau suivant.

![Nginx vs Apache performance](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/performance-impact-nginx-vs-apache.png)

Pour ce qui est de la gestion des modules, Apache offre une gestion dynamique qui permet aux modules d’être installés après l’installation et le lancement du serveur alors que Nginx requiert que tous les modules soient en place avant l’installation du serveur.

Même si techniquement pour le projet une solution comme Apache voire un serveur NodeJS aurait largement suffit, nous avons décidé d’utiliser Nginx pour offrir les meilleures performances possibles en imaginant que la société WoodyToys gère un trafic important qui pourrait encore croître.

D’un point de vue popularité, les deux technologies sont autant présentes sur le marché l’une que l’autre mais la tendance est légèrement à la hausse pour Nginx alors que c’est l’inverse pour Apache.

![Nginx vs Apache popularité](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/ws-apache%2Cws-nginx.png)

## Eléments de configuration

* Installer Bind9
* Ajout du sous-domaine dans le domaine parent (délégation)
* Créer les fichiers de configurations
> * named.conf (point de départ pointant vers les autres fichiers de configuration)
> * named.conf.default-zones (zones par défaut)
> * named.conf.local (liste des zones locales)
> * named.conf.options (options pour le DNS)
> * fichier de zone (records d'une zone)
* Ajouter les records nécessaires pour chaque service
* Sécuriser le DNS
* Vérification de la configuration

## Sources

* https://www.isc.org/bind/
* https://en.wikipedia.org/wiki/Dnsmasq#:~:text=dnsmasq%20(short%20for%20DNS%20masquerade,not%20in%20the%20global%20DNS.
* https://www.nlnetlabs.nl/projects/unbound/about/
* https://www.powerdns.com/
* https://coredns.io/
* https://www.knot-dns.cz/
* https://azure.microsoft.com/en-us/services/dns/
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
