# Man in the Middle
Il est important d'éviter qu'un utilisateur puisse intercepter les communications entre un client DNS et un serveur DNS et puisse les utiliser afin de se faire passer pour le serveur auprès du client ce qui pourrait entrainer un vol de données ou une redirection du client avec une fausse réponse à la requête DNS de départ.

Tout d'abord, il faut simplemnt protéger le serveur hébergant le DNS afin de limiter les possibilités. Pour se faire, il est recommandé d'utiliser un pare-feu, de mettre à jour tous les logiciels et de protéger les données d'accès au serveur.

Ensuite, au niveau du DNS lui même il est possible d'activer DNSSEC qui permet d'authentifier une réponse du DNS via un système de clé publique/clé privée.
Pour ce faire, bind nous permet de le faire simplement en ajoutant un paramètre dans le fichier de configuration de la zone:
```
dnssec-policy default;
```
cette directive est apparue dans les versions récentes de bind et rend les autres options de configuration du dnssec obsolètes. Il faut bien sur correctement configurer son container docker pour avoir les bonnes permissions sur le répertoire /etc/bind.

Pour vérifier la mise en place de dnssec on peut utiliser un logiciel externe comme dnssec-analyzer:

![](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/dnssec.png)

Pour la zone l2-7.ephec-ti.be tout est bon sauf au niveau du DS record qui dépend de la zone parent dont nous n'avons pas l'accès.

# DDOS, transfert, ...
Le serveur ayant le rôle de SOA, il est important d'empêcher le transfert de zone et les requêtes récurssives. On évite ainsi d'étre attaqué par un grand nombre de requêtes de ce type parfois utilisées pour une attaque ddos afin de crash le serveur DNS. Pour ce faire on modifie les options suivantes dans la configuration:
```
recursion no;
allow-transfer { none; };
```

