# Installation du service : 

## Pour la base de donnée MySQL : 

### Sur le VPS : 

  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

### Dans le conteneur docker : 

  * sudo docker exec -it db bash
  * apt-get update; apt-get install curl
  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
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
 * Installer tout les paquet nécessaire : sudo apt-get update && sudo apt-get upgrade
sudo apt-get install postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql mysql-server 
 * Indiquer son nom de domaine lors de la configuration de postfix
 * Modifier les fichiers tel que déposer sur le répository GitHub : 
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

   
## Pour le service Mail (Dovecot) :

###  Configurer les fichiers tels que présent sur le GitHub : 

 * /etc/dovecot/dovecot.conf
 * /etc/dovecot/conf.d/10-mail.conf
 * 
 * 
 * 
 * 

   







 

