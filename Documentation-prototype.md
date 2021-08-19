# Maintenance des VPS

## Connexion
Pour une première connexion avec un vps sous debian, le nom d’utilisateur est debian et le password est fourni par ovh.

La connexion des VPS se fait via ssh.

* Linux - Mac Os : 
   * ```ssh utilisateur@ip_du_vps```
   * tappez ensuite le mot de passe de l'utilisateur ou le mot de passe de votre clé publique

* Sous Windows : 
   * Installer le logiciel **PUTTY**
   * Entrer l’ip fournie par ovh et le port ssh (22 par défaut)
   * La configuration peut être sauvegardée et chargée par la suite

## Mise à jour

Après s'être connecté au vps, la commande permettant de les mettre à jour est : ``` sudo apt-get update && sudo apt-get upgrade```

Gestion des utilisateurs : 
* Lister les utilisateurs
```cat /etc/passwd```
* Ajouter un utilisateur
```adduser ‘nom’```
* Supprimer un utilisateur
```userdel ‘nom’```
* Modifier le password
```passwd ‘nom’```
* Sudoers
```usermod -aG sudo ‘nom’ (permet d’ajouter un utilisateur aux sudoers)```

## Création d'un clé SSH + l'importe sur le VPS

* Linux - Mac Os : 
   * ```ssh-keygen -t rsa -b 4096```
   * ```ssh-copy-id -i ~/.ssh/id_rsa.pub utilisateur@ip_du_vps```
* Windows : étape disponible sur PUTTY

Nous préférons ici utiliser ssh-copy-id afin de copier les clés ssh. Copier/Coller manuellement contient toujours un risque.


# Déploiement des services sur les VPS

## VPS de Robin

Service déployé : 
 * Mail 
 * Base de données pour le mail

 ### Installation Service Mail + Db Mail

<details>

## Pour la base de données MySQL : 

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
 * Installer tous les paquets nécessaire : sudo apt-get update && sudo apt-get upgrade
sudo apt-get install postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql mysql-server 
 * Indiquer son nom de domaine lors de la configuration de postfix
 * Modifier les fichiers tels que déposer sur le répository GitHub : 
   * -alias-maps.cf
   * /etc/postfix/mysql-virtual-email2email.cf
 * Redémarrer le service postfix : sudo systemctl restart postfix

### <ins>**Tester Postfix**</ins/etc/postfix/main.cf
   * /etc/postfix/mysql-virtual-mailbox-domains.cf
   * /etc/postfix/mysql-virtual-mailbox-maps.cf
   * /etc/postfix/mysql-virtual>

 * sudo postmap -q example.com mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
 * sudo postmap -q email1@example.com mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf

Si tout la console renvoi **1**, la configuration est correcte

 *  sudo postmap -q alias@example.com mysql:/etc/postfix/mysql-virtual-alias-maps.cf

###  Continuer de configurer les fichiers tels que présent sur le GitHub : 
 * /etc/postfix/master.cf
 * Changer les permissions du dossier postfix :  sudo chmod -R o-rwx /etc/postfix
 * Redémarrer postfix :  sudo systemctl restart postfix
</details>


## VPS de Victor : 
* Service Interne
* Postes utilisateurs

Installation des postes utilisateurs : 

<details>

 * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Interne/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

</details>


## VPS de Amaury : 
* DNS
* Web
* ddb

Installation des postes utilisateurs : 

Création des fichiers pour les 3 services : 
* mkdir dns
* mkdir web
* mkdir ddb

Pour le DNS : 
<details>

 * curl -o donwload.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/DNS/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

</details>

Pour le Web : 
<details>

 * curl -o donwload.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/WEB/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

</details>

Pour le Db : 
<details>

 * curl -o donwload.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/DB/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

</details>

Pour finir, il est nécessaire de télécharger le docker-compose.yml via : 
* curl -o docker-compose.yml https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Prototype/serveur-web-dns/docker-compose.yml
* docker-compose up -d