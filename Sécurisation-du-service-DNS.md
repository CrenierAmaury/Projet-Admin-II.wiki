# DNS cache poisoning et spoofing
L'empoisonnement DNS permet aux pirates d'acheminer un utilisateur sur un site frauduleux afin de lui voler des informations par phishing ou tenter une escroquerie. L'utilisateur ne se rend compte de rien puisqu'il rentre le bon domaine au départ mais le DNS le redirige sur la mauvaise page. Cette attaque est possible lorsqu'un cache est compromis. Le cache compromis avec de faux enregistrements peut se répercuter sur un grand nombre de clients ou de serveur DNS d'un niveau inférieur.
## Contre-mesure
Cette attaque est difficile à détecter mais peut être contrée par une diminution du TTL qui est la durée de validité d'une requête mise en cache. De plus, une mise à jour régulière du programme et la suppression régulière des caches locales permettent une meilleure prévention contre ce type d'attaque.
Surtout, la mise en place de DNSSEC rend impossible une attaque par empoisonnement du cache car les zones du domaine sont signées sur l'ensemble de la chaine.

# Attaque par amplification DNS
Cette attaque n'est pas une menace pour le DNS en lui même mais l'utilise pour augmenter la puissance d'un DDOS sur une cible. Au lieu qu'un grand nombre de client ne submerge une cible avec des requêtes, celle ci sont adressées à un service extérieur comme le DNS dans notre cas  qui répond à la victime avec un volume de trafic encore plus important. Les requêtes des clients (zombies) ont une adresse source falsifiée ce qui engendre la réponse du DNS sur la cible.
## Contre-mesure
On peut utiliser un pare-feu configuré d'une manière à détecter les attaques DDOS pour supprimè les paquets artificiels au fur et à mesure. Héberger l'architecture sur plusieurs serveurs peut aider à limiter l'attaque sur un seul serveur. Enfin, une augmentation de la bande passsante du serveur augmente l'absorption de l'attaque.
# Attaque DDOS
Comme de nombreux services le DNS est sensible aux attaques de type DDOS. Le serveur est submergé de requêtes provenant d'un grand nombre de clients infectés est le service n'arrive plus à suivre le débit des requêtes ce qui entraine une panne. Le DNS étant un service incontournable pour la navigation web, on comprend facilement que ce type d'attaque puisse empêcher d'atteindre un grand nombre de site web.
## Contre-mesure
Dupliquer les serveurs DNS pour que le service soit continu malgré la panne d'un des serveurs. Protéger le serveur hébergeant le DNS contre le DDOS via un pare-feu ou fail2ban par exemple.


# Man in the Middle
Il est important d'éviter qu'un utilisateur puisse intercepter les communications entre un client DNS et un serveur DNS et puisse les utiliser afin de se faire passer pour le serveur auprès du client ce qui pourrait entrainer un vol de données ou une redirection du client avec une fausse réponse à la requête DNS de départ.
## Contre-mesure
Tout d'abord, il faut simplemnt protéger le serveur hébergant le DNS afin de limiter les possibilités. Pour se faire, il est recommandé d'utiliser un pare-feu, de mettre à jour tous les logiciels et de protéger les données d'accès au serveur.

Ensuite, au niveau du DNS lui même il est possible d'activer DNSSEC qui permet d'authentifier une réponse du DNS via un système de clé publique/clé privée.

# Mesures mises en place
## DNSSEC
DNSSEC permet une signature cryptographique des enregistrements DNS.
Pour ce faire, bind nous permet de le faire simplement en ajoutant un paramètre dans le fichier de configuration de la zone:
```
dnssec-policy default;
```
=> Dans named.conf.options (tout le service) ou named.conf.local (pour une zone en particulier)

Cette directive est apparue dans les versions récentes de bind et rend les autres options de configuration du dnssec obsolètes. Il faut bien sur correctement configurer son container docker pour avoir les bonnes permissions sur le répertoire /etc/bind.

Pour vérifier la mise en place de dnssec on peut utiliser un logiciel externe comme dnssec-analyzer:

![](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/dnssec.png)

Pour la zone l2-7.ephec-ti.be tout est bon sauf au niveau du DS record qui dépend de la zone parent dont nous n'avons pas l'accès.

## Empêcher les récurssions et le transfert de zone (SOA)
Le serveur ayant le rôle de **SOA**, il est important d'empêcher le transfert de zone et les requêtes récurssives. On évite ainsi d'étre attaqué par un grand nombre de requêtes de ce type parfois utilisées pour une attaque ddos afin de crash le serveur DNS. Pour ce faire on modifie les options suivantes dans la configuration:
```
recursion no;
allow-transfer { none; };
```
=> Dans named.conf.options (tout le service) ou named.conf.local (pour une zone en particulier)

