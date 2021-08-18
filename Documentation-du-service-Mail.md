# Documentation
## 1) Modification et installation du service : 

## Pour la base de donnée MySQL : 

### Sur le VPS : 

  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/MAIL/db_mail/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

### Dans le conteneur docker : 

  * sudo docker exec -it db bash
  * apt-get update; apt-get install curl
  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/MAIL/db_mail/download.sh
  * chmod 777 download.sh 
  * ./download.sh
  * rm download.sh
  * rm docker-compose.yml
  * exit

### Sur le VPS : 

  * sudo docker exec db /bin/sh -c 'mysql -u root -ppassword mailserver < sql-scripts/db-init.sql'

## Pour le service Mail (Postfix) :

 * Avoir au préalable indiquer son MX record 
 * Installer un certificat SSL : sudo certbot certonly --standalone
 * Installer tous les paquet nécessaire : sudo apt-get update && sudo apt-get upgrade
sudo apt-get install postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql mysql-server 
 * Indiquer son nom de domaine lors de la configuration de postfix
 * Modifier les fichiers tels que déposer sur le répository GitHub : 
   * /etc/postfix/main.cf
   * /etc/postfix/mysql-virtual-mailbox-domains.cf
   * /etc/postfix/mysql-virtual-mailbox-maps.cf
   * /etc/postfix/mysql-virtual-alias-maps.cf
   * /etc/postfix/mysql-virtual-email2email.cf
 * Redémarrer le service postfix : sudo systemctl restart postfix

### <ins>**Tester Postfix**</ins>

 * sudo postmap -q example.com mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
 * sudo postmap -q email1@example.com mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf

Si tout la console renvoi **1**, la configuration est correcte

 *  sudo postmap -q alias@example.com mysql:/etc/postfix/mysql-virtual-alias-maps.cf

###  Continuer de configurer les fichiers tels que présent sur le GitHub : 
 * /etc/postfix/master.cf
 * Changer les permissions du dossier postfix :  sudo chmod -R o-rwx /etc/postfix
 * Redémarrer postfix :  sudo systemctl restart postfix

   
## 2) Documentation et organisation des fichiers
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

Les fichiers **main.cf** et **master.cf** contiennent les configurations principale de ce service. Il est possible d'y changer la clé privée, le nom de domaine, etc..

Pour ce qui est des fichers **mysql-virtual** ils permettent de récupérer les adresses mail des utilisateurs, des alias ainsi que le domaine.

### Dovecot

Le fichier **dovecot.conf** contient les protocoles utilisés tels que : 
* imap
* pop3
* lmtp

Enfin, en ce qui concerne les fichiers **10-..**, certains permettent de récupérer la clé et le certificat ssl, d'autre comme **10-master.conf** permet d'indiquer les ports utilisés pour chaque protocole, ou encore pour la gestion des groupes (postfix/dovecot).

### Openkdim et opendmarc 
Ils sont optionnel, cependant ils permettent d'avoir une meilleure sécurité quant à l'échange des mails.

## 3) Maintenance

Si des changements sont nécessaires pour un des services, il suffit de regarder les fichiers adéquat situer ci-dessous dans le schéma arborescent du système. 


Par la suite, pour relancer / stop / démarrer un service, il suffit de taper une des commandes suivante : 
```
sudo systemctl [restart|stop|start|enable] postfix
sudo systemctl [restart|stop|start|enable] dovecot
sudo systemctl [restart|stop|start|enable] openkdim
sudo systemctl [restart|stop|start|enable] opendmarc

```







 

