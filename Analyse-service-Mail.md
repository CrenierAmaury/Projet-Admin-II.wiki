# Besoins technique
Les employés de l'entreprise doivent pouvoir consulter leur courrier électronique ainsi qu'en envoyer. Ces mails doivent également être fonctionnel en déplacement ou à domicile (accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise). 
 * Leurs adresse Mail : nom.prenom@woodytoys.ephec.be
 * Ex : b2b@woodytoys.ephec-ti.be et contact@woodytoys.ephec-ti.be

Il est nécessaire de donc mettre en place une infrastructure mail contenant : 
 * un serveur SMTP 
 * ainsi qu'un second serveur POP/IMAP 

L'utilisation des protocoles SMTP servent pour l'envoi de mail, IMAP pour la consultation de mail et enfin POP3 pour le téléchargements des mails.
Il sera également nécessaire de pouvoir attribuer des adresses mails au employés de l'entreprise.
 * Ex : robin@wt2-7.ephec-ti.be


# Identification et comparaison des solutions possibles
<ins>**Les 2 protocoles utilisés</ins> :**
 * SMTP : envoyer et recevoir les mails sur les serveurs
 * POP/IMAP : récupérer les mails sur le serveur afin de les lires

## Descriptif des solutions possibles
Pour la partie <ins>**SMTP**</ins> du service mail, plusieurs serveurs peuvent être utilisé : 
 * Exim : Basé au départ sur smail, il a largement évolué pour devenir l'un des MTA les plus flexibles et robustes. Les con
 * Postfix : est un serveur de messagerie électronique et un logiciel libre. Il peut être utilisé sur les système d'exploitation Linux et macOs. Il a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail
 * MDaemon : est une application de serveur de messagerie avec des fonctions de groupware pour Microsoft Windows

Pour la partie <ins>**POP/IMAP**</ins> du service mail, plusieurs serveurs peuvent être utilisé : 
 * Dovecot : est un serveur IMAP et POP3 open source pour les systèmes d'exploitation de type Unix. Il est rapide, simple à mettre en place, ne nécessite aucune administration particulière et utilise très peu de mémoire.
 * Zimbra : détenue et développée par Zimbra, c'est une suite de logiciels de collaboration, qui comprend un serveur de messagerie et un client Web.
 * MDaemon : est une application de serveur de messagerie avec des fonctions de groupware pour Microsoft Windows. Il prend en charge plusieurs protocoles côté client, notamment IMAP , POP3 et SMTP.

## Comparatif 
|   Solution    | Système d'exploitation | Fonctionnalité                 | License                  |
| ------------- | ---------------------- | ------------------------------ | ------------------------ |
|    Exim       | Linux/Unix + Mac Os    | SMTP + SSL + TLS               | Open Source              |
|   Postfix     | Linux/Unix + Mac Os    | SMTP + SSL + TLS               | Propriétaire software    |
|   MDaemon     |       Windows          | SMTP + POP3 + IMAP + SSL + TLS | Open Source              |
|   Dovecot     | Linux/Unix + Mac Os    | IMAP + POP3 + TLS  + SSL       | Open Source              |
|   Zimbra      |  Linux/Unix + Mac Os   | SMTP + POP3 + IMAP + SSL + TLS | Open Source/Propriétaire |

## Choix, descriptif précis et justification de la solution

Nous avons choisi d’installer notre serveur mail avec Postfix, Dovecot et MySQL.
Il y’a deux partie à développer pour le service mail :
  1. Transfert de courrier
  2. Livraison du courrier

<ins>**Postfix**</ins>: (MTA, Mail Transfert Agent), c’est un agent de transfert de courrier open-source, un service utilisé pour envoyer et recevoir des courriels. Il transfère les mails de votre serveur vers d’autres serveurs, sur le protocole SMTP.
 * Il est très complet et possède également une documentation très riche sur internet.
 * Un des agents de transfert le plus utilisé et reconnu comme étant stable.
 * Implémentation possible sur Linux (Debian)

<ins>**Dovecot**</ins>: (MDA, Mail Deliver Agent), il délivre les mails de votre serveur à Outlook/Thunderbird.  C’est un serveur de messagerie IMAP et POP3 open source pour les systèmes de type Linux/UNIX.
 * Il est très souvent utilisé avec postfix et est compatible avec celui-ci.
 * Il est simple à mettre en place et ne demande que très peu de mémoire.
 * Il est également possible de l'implémenter sur Linux (Debian)

## Éléments de configuration : 
 * Installer postfix et dovecot
 * installation de la db mysql dans un conteneur docker
 * Envoyer et recevoir des mails en local
 * Ajouter un mx record + pouvoir communiquer avec le serveur maître
 * Attribuer un mail pour chaque employés + contact
 * Ajouter le nom de domaine pour le service mail
 * Vérifier l'envoie de mail vers l'extérieur

(Bonus)
 * Chiffrement mail + anti-spam

## Sources : 
 * [Comparaison mail serveur](https://en.wikipedia.org/wiki/Comparison_of_mail_servers) 
