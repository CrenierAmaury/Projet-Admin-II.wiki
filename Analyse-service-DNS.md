# Besoins techniques

L’entreprise à besoin mettre en place différents services accessibles depuis un réseau externe:

* Un site vitrine sur le domaine www.woodytoys.be
* Un site pour professionnel sur le domaine b2b.woodytoys.be
* Un accès au service mail
* Un accès au service de voip

Pour répondre à cela nous devons mettre en place un DNS externe (SOA) contenant tous les fichiers de zone nécessaires pour accéder aux sous domaines mentionnés.

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

Il existe énomément de solutions disponibles sur le marché pour mettre en place un serveur DNS.

Techniquement, il faut pouvoir mettre en place un SOA (Start Of Authority) et un résolveur.

Le DNS doit à minima pouvoir être installé sur un système d'exploitation de type Unix avec une préférence pour un support complet de toutes les platformes.

Le DNSSEC (Domain Name System Security Extensions) doit être disponible ainsi que le support d'adresse IPv6.

Enfin, une solution gratuite est souhaitable pour l'entreprise et indispensable pour le prototype mis en place.
 
## Comparatif

|   Solution    |      OS        |   SOA      |  Résolveur      |  DNSSEC    |  IPv6 support    |  Prix
| ------------- | ---------------| ---------- | --------------- | ---------- | ---------------- | --------- 
|    Bind 9     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Dnsmasq     | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   PowerDNS    | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Unbound     | All            |  limité    |   oui           |  oui       |   oui            |  gratuit
| Microsoft DNS | Windows        |  oui       |   oui           |  oui       |   oui            |  payant
|   CoreDNS     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Knot        | Linux/Unix     |via Knot-DNS|via Knot-Resolver|  oui       |   oui            |  gratuit

## Choix, descriptif précis et justification de la solution

## Eléments de configuration

