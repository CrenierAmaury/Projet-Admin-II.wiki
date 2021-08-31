## Schéma entreprise


<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/Admin%20%20-%20Sch%C3%A9ma%20de%20l'entreprise.png">
<p/>

Explication pour le serveur **Mail** : 

Le mail est un service qui doit être disponible en externe, c'est pourquoi il est nécessaire de le mettre dans une zone DMZ.
Voici une liste des ports à ouvrir pour le service mail afin de permettre la transmission des emails.
- 25 tcp pour le protocole SMTP
- 465 pour le protocole SMTP/SSL
- 587 tcp pour le protocole SMTP/TLS
- 993 tcp pour le protocole IMAP
- 995 tcp pour le protocole POP3