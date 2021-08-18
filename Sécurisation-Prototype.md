# Sécurisation Prototype

## Base
* apt-get update
* apt-get upgrade
* Modifier le password root
* Ajouter un utilisateur avec des droits limités pour l’accès distant
* Supprimer l’utilisateur debian
* Ajouter un utilisateur sudoer pour (nom : vvandens, password : ***)

 ## SSH
* Modifier le port d’écoute ssh et empêcher l’accès root à distance
** nano /etc/ssh/sshd_config (modifier les lignes port et PermitRootLogin)
** /etc/init.d/ssh restart

## Fail2ban
** apt-get install fail2ban
** cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup (crée un backup de la config)
** nano /etc/fail2ban/jail.conf (modifier la config selon les besoins)
** /etc/init.d/fail2ban restart

## Pare-feu Linux
** Iptables -L (liste les règles existantes)

## UFW
Permet de garder uniquement les ports ouverts.

* sudo apt-get install ufw
* Permettre le transmission de paquet tcp sur le port 80 : 
    * sudo ufw allow 80/tcp
    * sudo ufw allow http/tcp


