Responsable : Robin castermane

Vidéo : https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/vid%C3%A9o/Admin_poste_userV3.mkv


## Base de données « Mailserver »

La base de données mail est implémentée dans un conteneur Docker et est lancé via un docker-compose.

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/Base_de_donn%C3%A9e_mail.png">
<p/>

Dans la base de données mailserver se trouve 3 tables : 
* virtual_aliases 
* virtual_domains
* virtual_users

## Service Mail
### Postfix
<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/postfix.png">
<p/>

Les fichiers de configurations disponibles dans MAIL/postfix_config sont implémentés sur le vps. Le service postifx tourne sans Docker. Des tests ont déjà été réalisé pour l'envoi de mail 

### Test Dovecot : 
<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/dovecot.png">
<p/>

Les fichiers de configurations disponibles dans MAIL/dovecot sont implémenté sur le vps. Le service dovecot tourne sans Docker. Des tests ont déjà été réalisés pour l'envoi de mail 

echo "Email body text" | sudo mail -s "Email subject line" robincastermane@gmail.com -aFrom:directeur@l2-7.ephec-ti.be

**Mail reçu**

J'ai également envoyé un mail depuis mon adresse gmail vers directeur@l2-7.ephec-ti.be : 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/reception_mail.png">
<p/>

**Mail reçu**

## OpenDKIM + OpendMarc + SPF

Champ domainkey ajouté au DNS

## Enregistrement SPF

Fonctionnel 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/note_mail.png">
<p/>
