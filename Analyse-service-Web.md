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
 
## Comparatif des solutions disponibles

|   Solution    |      OS        |   SOA      |  Résolveur      |  DNSSEC    |  IPv6 support    |  Prix
| ------------- | ---------------| ---------- | --------------- | ---------- | ---------------- | --------- 
|    Bind 9     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Dnsmasq     | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   PowerDNS    | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Unbound     | All            |  limité    |   oui           |  oui       |   oui            |  gratuit
| Microsoft DNS | Windows        |  oui       |   oui           |  oui       |   oui            |  payant
|   CoreDNS     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Knot        | Linux/Unix     |via Knot-DNS|via Knot-Resolver|  oui       |   oui            |  gratuit

## Choix et justification de la solution

La solution choisie est Bind (open source sous license MPL 2.0) car il comprend toutes les fonctionnalités nécessaires et répond à l'ensemble des critères. D'autres solutions, comme CoreDNS, par exemple, offrent les fonctionnalités souhaitées mais celle ci sont souvent utilisées pour offrir une solution plus légère et facile à implémenter dans un petit réseau. En plus de répondre aux besoins mentionnés, Bind (Bind9) est le logiciel DNS le plus utilisé au monde ce qui permet d'accéder à une documentation importante à travers le site officiel et les forums de discussions sur le sujet. Les mises à jour sont régulières.

Le choix à été effectué dans le soucis d'offrir la solution la plus complète et capable de gérer un réseau de grande taille. En effet, la sociètè peut être ammenée à évoluer et il faut pouvoir continuer de fournir un service de qualiter et maintenable.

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
