# Besoins technique
Les employés de l'entreprise doivent pouvoir consulter leur courrier électronique ainsi qu'en envoyer. Ces mails doivent également être fonctionnel en déplacement ou à domicile.
 * Leurs adresse Mail : nom.prenom@wt2-7.ephec.be
 * Ex : robin@wt2-7.ephec-ti.be

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
## Comparatif (non finalisé)
## Choix, descriptif précis et justification de la solution

Nous avons choisi d’installer notre serveur mail avec Postfix, Dovecot et MySQL.
Il y’a deux partie à développer pour le service mail :
  1. Transfert de courrier
  2. Livraison du courrier
 * Postfix : (MTA, Mail Transfert Agent), c’est un agent de transfert de courrier open-source, un service utilisé pour envoyer et recevoir des courriels. Il transfère les mails de votre serveur vers d’autres serveurs, sur le protocole SMTP.
 * Dovecot : (MDA, Mail Deliver Agent), il délivre les mails de votre serveur à Outlook/Thunderbird.  C’est un serveur de messagerie IMAP et POP3 open source pour les systèmes de type Linux/UNIX.
