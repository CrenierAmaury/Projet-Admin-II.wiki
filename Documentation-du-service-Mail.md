  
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

Si des changements sont nécessaires pour un des services, il suffit de regarder les fichiers adéquat situer ci-dessous dans le schéma arborescent du système. 


Par la suite, pour relancer / stop / démarrer un service, il suffit de taper une des commandes suivante : 
```
sudo systemctl [restart|stop|start|enable] postfix
sudo systemctl [restart|stop|start|enable] dovecot
sudo systemctl [restart|stop|start|enable] openkdim
sudo systemctl [restart|stop|start|enable] opendmarc

```







 

