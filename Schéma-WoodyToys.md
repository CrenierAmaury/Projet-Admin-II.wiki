## Schéma entreprise


<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/Admin%20%20-%20Sch%C3%A9ma%20de%20l'entreprise.png">
<p/>

### Explication pour le serveur **Mail** : 

Le mail est un service qui doit être disponible en externe, c'est pourquoi il est nécessaire de le mettre dans une zone DMZ.
Voici une liste des ports à ouvrir pour le service mail afin de permettre la transmission des emails.
- 25 tcp pour le protocole SMTP
- 465 pour le protocole SMTP/SSL
- 587 tcp pour le protocole SMTP/TLS
- 993 tcp pour le protocole IMAP
- 995 tcp pour le protocole POP3

### Explication pour le serveur **DNS** : 

Le SOA externe est placé dans la DMZ car il doit être accessible depuis l'extérieur pour permettre l'utilisation des sites web vitrine et b2b ainsi que du service mail et voip. 

Le SOA interne est par contre situé dans la trusted zone afin de n'être accessible que par les postes internes et non depuis l'extérieur.

Le service bind utilise le port 53 en TCP et UDP.

### Explication pour le serveur **WEB** : 

Le serveur web est en DMZ pour permettre un accès depuis l'extérieur aux services permettant l'affichage d'une page vitrine et d'une page b2b.

La DB et le service web interne (pour l'intranet) sont situés en trusted zone étant donné que l'accès extérieur n'est pas requis et qu'il est donc important de protéger l'accès par un pare-feu en les placant dans la zone trusted.

Les ports utilisés sont:
- 80: http
- 443: https
- 3306: mysql (DB)
