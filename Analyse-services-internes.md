# Besoins techniques

Les postes de l'entreprise WoodyToys aimerait obtenir un accès aux services internes et externes. Voici ce dont il est nécessaire pour répondre à ces besoins : 
* Un résolveur DNS
* Zone DNS interne 
* Intranet
* Postes utilisateurs


## Descriptif des solutions possibles et comparatifs

<ins>**DNS interne**</ins>: Résolveur + SOA interne

Comparaison pour le [DNS](https://github.com/CrenierAmaury/Projet-Admin-II/wiki/Analyse-service-DNS)

<ins>**Serveur Web**</ins>:

Comparaison pour le serveur [Web](https://github.com/CrenierAmaury/Projet-Admin-II/wiki/Analyse-service-Web)

<ins>**Base de données**</ins>: MySql

## Choix, descriptif précis et justification de la solution

 * Nous avons choisi d’installer notre serveur DNS interne avec **Bind9**.

   * Ce logiciel permet à la fois d'être un résolveur DNS ainsi qu'un SOA. 
   * C'est un des logiciels les plus utilisés pour la configuration d'un DNS. 
   * Il est reconnu comme étant très stable. Sa grande communauté permet d'avoir beaucoup de documentation.
   * Notre équipe se sent également plus à l'aise avec ce logiciel étant donné que nous avons déjà travaillé à de nombreuse reprise avec celui-ci.

 * Nous avons choisi d'installer notre serveur Web interne avec **Nginx**.

C'est un service d'hébergement web Open source. Il est le serveur web le plus utilisé. 

 * Pour notre base de données, nous avons choisi de l'installer avec **MySQL**

Voir [Schéma](https://github.com/CrenierAmaury/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

## Éléments de configuration : 
* DNS (accessible seulement en interne) : 
  * Installer Bind9
  * Implémenter et configurer Bind en tant que résolveur et SOA interne
  * Création du fichier de named.conf.local pour ajouter le chemin du fichier de zone 
  * Référencés tous les services dans la zone interne du DNS
* Serveur Web : 
  * Site web accessible en interne (simple index.html)
  * Utilisation de la base de données MySQL
* Postes Utilisateurs : 
  * Créer des postes utilisateurs via une machine ubuntu afin de pouvoir tester/communiquer avec les différents logiciels
  * Configurer le fichier **resolv.conf**, celui-ci permet d'indiquer au pc l'ip du resolveur. nameserver avec l'adresse ip du resolveur




