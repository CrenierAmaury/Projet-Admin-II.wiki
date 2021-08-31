## 1. Menace / Risque

### Le spam / virus / vers : 
**Spam** : il s'agit en général d'envois de mail en grande quantité effectuées à des fins publicitaires. Ils représentent une grande partie du flux des emails.

### Atteintes aux flux légitimes
Ce sont des menaces telles que l'interception de message, la perte de message, l'usurpation identité, etc.

Une autre menace serait également de capturer les trames d'envoie de mail. Il sera donc nécessaire d'avoir une méthode permettant de chiffrer les mails.

## 2. Conséquence de ces menaces : 

Si un serveur de courrier se voit être mal configuré, il est possible qu'il soit utilisé comme relais afin de diffuser des virus ou des spams. De plus, celui-ci peut se trouver enregistré dans une blacklist.

## 3. Comment avons-nous fait face à ces menaces : 

### Le spam 

il s'agit ici de la réception d'email pas voulu, ces mails sont souvent envoyés en grand nombre à des fins publicitaires. Si notre serveur mail se retrouve mal configuré, il peut servir de serveur relais. Notre serveur peut donc se retrouver black listé.

Solution : **SpamAssassin** <br>
C'est une plateforme gratuite et open source qui nous permet de trouver et de filtrer les courriers électroniques indésirables. Ce logiciel est généralement utilisé avec Postfix et Dovecot.

1. Installation du service SpamAssasin

```sudo apt-get install spamassassion spamc```

2. Ensuite nous avons crée un utilisateur spamd

```sudo adduser spamd --disabled-login```

3. De plus nous avons configurer le fichier ```/etc/default/spamassassin``` comme suit

```
...

HOMEDIR="/home/spamd/"

OPTIONS="--create-prefs --max-children 5 --username spamd --helper-home-dir ${HOMEDIR} -s ${HOMEDIR}spamd.log"

PIDFILE="${HOMEDIR}spamd.pid"

...

CRON=1
```

4. De plus, il nous avons du modifier les fichiers de configurations de Postfix 

* ```sudo nano /etc/postfix/master.cf```

Ligne de code à ajouter : 

```
smtp      inet  n       -       -       -       -       smtpd
-o content_filter=spamassassin
```

```
spamassassin unix -     n       n       -       -       pipe
user=spamd argv=/usr/bin/spamc -f -e
/usr/sbin/sendmail -oi -f ${sender} ${recipient}
```


5. Pour finir il est nécessaire de démarrer spamassassin ainsi que de redémarrer postfix
* ```sudo systemctl start spamassassin```
* ```sudo systemctl enable spamassassin```
* ```sudo systemctl restart postfix```

Afin de protéger l'usurpation d'identité ou autre atteintes aux flux légitimes, il est essentiel de mettre en place une technique de chiffrement/signature : 
 * Enregistrement DKIM
 * Enregistrement DMARC
 
### DKIM 
Le MTA (Mail Transfert Agent => Postfix), se charge de signer numériquement tous les émails envoyés avec une clé privée contenue sur le serveur. Le destinataire peut alors vérifier l'intégrité du corps ainsi que les en-têtes du message grâce à la clé publique fournie par le domainkey, qui est un champ TXT contenu dans les fichiers de zone de vos DNS.

Exemple de configuration dans le fichier de zone DNS : 
```
mail._domainkey	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=**********" )  ; ----- Clé mail pour le domaine l2-7.ephec-ti.be
```

### DMARC : 
Cette spécification permet de réduire l'usage abusif des emails, tels que le spam, le phishing en ajoutant une couche supplémentaire dans le processus d'authentification des mails. Elle permet aux expéditeurs et destinataires d’améliorer et vérifier la protection du domaine contre les emails frauduleux.

Celui-ci utilise **DKIM** et **SPF** et permet d'informer les autres fournisseurs de mail des actions à entreprendre lorsqu'ils reçoivent un mail provenant de notre domaine.


<ins>Exemple</ins> : : Nous envoyons un mail depuis robin@l2-7.ephec-ti.be à un client chez Outlook. Celui-ci va utiliser **DMARC** et demander à notre serveur ce qu'il doit faire quand il reçoit un email de notre part (de notre nom de domaine). A ce niveau la, une vérification de de DKIM et SPF est d'abord effectué. Ensuite, si tout a été valide, l'email peut être envoyé.


Exemple de configuration dans le fichier de zone DNS : 
```
_dmarc          IN  TXT ("v=DMARC1;p=reject;sp=reject;pct=10;adkim=s;aspf=s;")
```

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/secu_mail2.png">
<p/>

Un autre service a été implémenté afin d'éviter l'usurpation de l’identité ainsi que le spam : 

### SPF
Il valide le courrier électronique pour empêcher les spammeurs d'envoyer des messages au nom de notre domaine.

Exemple de configuration dans le fichier de zone DNS : 
```
@               IN     TXT             "v=spf1 a mx ip4:51.210.42.26 ~all"
```

Ceci indique que seul le serveur 51.210.42.26 (mail dans notre cas) peut envoyer des emails pour ce domaine

Etat des configurations via mail-tester : 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/secu_admin1.png">
<p/>

### Source 

https://www.linode.com/docs/guides/email-with-postfix-dovecot-and-mysql/
https://www.mail-tester.com/test-4iqyv9oc0&reloaded=1