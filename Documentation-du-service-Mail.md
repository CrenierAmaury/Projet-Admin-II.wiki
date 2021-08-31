  
## 1) Documentation et organisation des fichiers
```
/  
└── etc  
    ├── /postfix
    |       ├── main.cf
    |       ├── master.cf
    |       ├── mysql-virtual-alias-maps.cf
    |       ├── mysql-virtual-email2email.cf
    |       ├── mysql-virtual-mailbox-domains.cf
    |       └── mysql-virtual-mailbox-maps.cf
    |
    ├── /dovecot
    |        ├── dovecot.conf
    |        ├── dovecot-sql.conf.ext
    |        └── /conf.d
    |               ├── 10-auth.conf
    |               ├── 10-mail.conf
    |               ├── 10-master.conf
    |               ├── 10-ssl.conf
    |               └── auth-sql.conf.ext
    |
    ├── openkdim.conf
    ├── /openkdim
    |        ├── KeyTable
    |        ├── SigningTable
    |        ├── TrustedHosts
    |        ├── opendkim.conf
    |        └── /l2-7.ephec-ti.be
    |               ├── mail.private
    |               └── mail.txt
    |
    └── opendmarc.conf

```
## Explication du choix de ces fichiers
### Postfix
En ce qui concerne le service mail, nous avons essayé de l'implémenter sur Docker dans un premier temps. Malheureusement, se fût sans succès. C'est pourquoi nous l'avons directement installé sur un de nos VPS. 

Les fichiers **main.cf** et **master.cf** contiennent les configurations principales de ce service. Il est possible d'y changer la clé privée, le nom de domaine, etc..

Pour ce qui est des fichers **mysql-virtual** ils permettent de récupérer les adresses mail des utilisateurs, des alias ainsi que le domaine.

### Dovecot

Le fichier **dovecot.conf** contient les protocoles utilisés tels que : 
* imap
* pop3
* lmtp

Enfin, en ce qui concerne les fichiers **10-..**, certains permettent de récupérer la clé et le certificat ssl, d'autre comme **10-master.conf** permet d'indiquer les ports utilisés pour chaque protocole, ou encore pour la gestion des groupes (postfix/dovecot).

### Openkdim et opendmarc 
Ils sont optionnels, cependant ils permettent d'avoir une meilleure sécurité quant à l'échange des mails.

## 2) Maintenance

Si des changements sont nécessaires pour un des services, il suffit de regarder les fichiers adéquat situer ci-dessus dans le schéma arborescent du système. 

**Prérequis** : 

Il est nécessaire de se mettre en root afin de pouvoir mettre à jour le service désiré.

### Postfix  

Afin de mettre à jour le service Postfix, entrez les commandes suivantes : 

* ```systemctl stop postfix``` -> cette commande permet de stopper le service Postfix
* ```apt-get install --only-upgrade postfix``` -> permet uniquement de mettre à jour le service Postfix
* ```systemctl start postfix``` -> celle-ci permet de démarrer le service Postfix

### Dovecot 

Afin de mettre à jour le service Dovecot, entrez les commandes suivantes : 

* ```systemctl stop dovecot``` -> cette commande permet de stopper le service Dovecot
* ```apt-get install --only-upgrade dovecot``` -> permet uniquement de mettre à jour le service Dovecot
* ```systemctl start dovecot``` -> celle-ci permet de démarrer le service Dovecot



## 3) Troobleshooting

### Logs

Tous les logs concernant le service mail peuvent être trouvés dans le fichier ```/var/log/mail.log```. **Postfix** enregistre tous les échecs et succès dans ce même fichier.

En ce qui concerne la lecture des logs pour le service **Dovecot**, ceux-ci seront disponible via la chemin ```/var/log/dovecot.log```.

Dans l'exemple pour **Postfix**, il est possible de lire les logs via la commande **cat**, comme ceci : 
* ```cat /var/log/mail.log```


## 4) Erreurs fréquentes

* Dans un premier temps, une première erreur fréquente porte sur la syntaxe des configurations. Si les fichiers de configurations ont été changés, il est important de vérifier que chaque fin de ligne est suivie d'un ```;``` et que chaque accolade ouverte soit fermé par la suite. Nous pouvons également parler des commentaires ou des espaces qui sont écrit au mauvais endroit.
* Vérifier également que les ports nécessaire au relay et au retrait des mails soient bien ouvert.
* Il y'a un risque que le service ne reçoit plus de mail entrant si la mailbox est remplie


## Sources

* https://www.linode.com/docs/guides/troubleshooting-problems-with-postfix-dovecot-and-mysql/
* https://doc.dovecot.org/configuration_manual/quick_configuration/
* https://postfix.traduc.org/index.php/OVERVIEW.html
* http://www.postfix.org/DEBUG_README.html

 

