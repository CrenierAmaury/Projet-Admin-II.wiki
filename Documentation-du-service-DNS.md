# Organisation des configurations

Dans le container l'ensembles des configurations se retrouve au niveau de répertoire /etc/bind.

```
/  
└── etc  
     └── /bind
           ├── named.conf
           ├── named.conf.local
           ├── named.conf.options
           └── db.l2-7.ephec-ti.be

```

* named.conf: point d'entrée des configurations.

```
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

* named.conf.options: configurations générales du serveur dns valable pour l'ensemble des zones du serveur.

```
options {
    directory "/var/cache/bind";

    allow-query {any; };
    listen-on {any; };
    listen-on-v6 { any; };

    recursion no;
};
```

* named.conf.local: configuration par zone. Dans ce cas-ci une seule zone est présente mais il peut y en avoir plusieurs dans le fichiers.

```
zone "l2-7.ephec-ti.be" {
    type master;
    dnssec-policy default;
    file "/etc/bind/db.l2-7.ephec-ti.be";
    allow-transfer { 51.210.42.26; };
    allow-update { none; };
};
```

* db.l2-7.ephec-ti.be: fichier de zone contenant les "resource records" permettant la résolution des requêtes dns sur le domaine.

```
$ORIGIN l2-7.ephec-ti.be.
$TTL	3600
@	IN	SOA	ns.l2-7.ephec-ti.be. admin.l2-7.ephec-ti.be. (
		 	2021022295	; Serial
			   3600		; Refresh
			    600		; Retry
			1209700		; Expire
			   600 )	; Negative Cache TTL
;
@		IN     NS		       ns.l2-7.ephec-ti.be.
@               IN     MX      10      mail.l2-7.ephec-ti.be.
@               IN     TXT             "v=spf1 a mx ip4:51.210.42.26 ~all"

@               IN     A	           135.125.101.233
@               IN     AAAA            fe80::f816:3eff:fe76:b26a
ns	        IN     A	           135.125.101.233
                IN     AAAA            fe80::f816:3eff:fe76:b26a
www             IN     A               135.125.101.233
                IN     AAAA            fe80::f816:3eff:fe76:b26a
b2b             IN     A               135.125.101.233
                IN     AAAA            fe80::f816:3eff:fe76:b26a


mail            IN     A               51.210.42.26
smtp            IN     CNAME           mail
pop             IN     CNAME           mail
imap            IN     CNAME           mail

mail._domainkey	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArXBVIn+ZZywLtBuOU270flfABgS2oaGn5lMfDRUHxHe01OXAT5AGzqwT+CFZbtBUOkcOq1NzttkX0PEcRriZFj3F1QycMlfafn8wHfvwmnPsPS1WXQ9LIQP43qtDHTxiFzgc6ELHRHoqE70zX7Tmxo4oi6h5ZMBVIQsEWKdodvkjCc80Z/nVc5FWAdmJ+HYFQV1LUzaVHL4yOc"
	  "hQeDBS44PezLwPnt/gyZYG33JaTR+GPGw/Qhb6Cj/PvweyzKvrcGmieFu7JceW3VzpNCKn2fkzHmvJTkbZvJy5LFomapF6hUTcSZ2NConLtNZl8/aFD/sK87BQ3cwCbZBA2nL4iQIDAQAB" )  ; ----- DKIM key mail for l2-7.ephec-ti.be

_dmarc          IN  TXT ("v=DMARC1;p=reject;sp=reject;pct=10;adkim=s;aspf=s;")
```
 L'organisation des fichiers est simple et claire étant donné la présence d'une unique zone dans le SOA.

# Maintenance
## Mise à jour
La mise à jour d'Ubuntu et de bind se fait automatiquement au build d'une image docker via le dockerfile contenant la version ubuntu:latest et la commande apt update && apt upgrade pour les packages installés. Les instructions COPY permette de mettre les configurations à jour également. Pour ce faire un fichier download.sh est disponible pour télécharger en une fois tous les fichiers nécessaires pour un build de l'image. La dernière version de l'image est également présente sur Docker Hub sous le tag he201706/dns et est directement utilisable dans un docker-compose.

Pour mettre à jour le service DNS uniquement, il faut stopper le système et utilisé les commandes suivantes:
```
apt-get upgrade
apt-get install --only-upgrade bind9
```
Ensuite, il suffit de redémarrer le service. Si le fichier de zone à été modifié il convient d'incrémenter la valeur sérial dans le fichier de zone correspondant afin de mettre à jour les serveur s utilisant cette zone.

## Ajout d'un record ou d'une configuration
Modifier le fichier de zone en question (de.l2-7.ephec-ti.be) dans un editeur de texte sur le vps (nano, vim, ...) en y ajoutant le Ressource Record nécessaire (par exemple un RR de type A ou AAAA pour ajouter un nouveau site web). Pour une nouvelle configuration il faut modifier le fichier named.conf.options pour l'ensemble du service DNS ou alors named.conf.local pour modifier les configurations pour une zone en particulier. Ensuite build l'image en tapant la commande suivante au niveau du répertoire de travail:
```
docker build -t 'tag' .
```
L'image peut ensuite être lancée via la commande:
```
docker run -tid -p 135.125.101.233:53:53/tcp -p 135.125.101.233:53:53/udp 'tag'
```
on dans un docker-compose en spécifiant les ports "53:53/tcp" "53:53/udp".

# Troubleshooting
Si un problème survient plusieurs outils sont à disposition pour trouver l'origine du problème.

* des outils de vérification de requête comme dig et nslookup pour vérifier si le serveur est capable de répondre aux clients DNS et dans quelle mesure la réponse correspond à celle attendue.

* named-checkzone qui permet de vérifier si le fichier de zone est correctement configuré.
* la vérification des logs de bind au niveau du répertoire /var/log/bind dans le container ou les logs du container lui même via la commande docker log.
* des outils moins spécifiques permettant de vérifier l'adressage ip et l'utilisation des ports avec ipconfig et nmap.

L'utilisation d'une application externe comme mxtoolbox peut également nous renseigner sur les réponses renvoyée par notre serveur DNS.

# Erreurs fréquentes
Au niveau de la configuration du DNS, les erreurs les plus courantes sont des erreurs de synthaxe dans les fichiers de zone ou il faut être attentif à ne pas oublier des '.' et ';' indispensables à la bonne interpretation des records par le serveur. Certains points sensibles sont à vérifier en priorité:
* Le nom de la zone en haut du fichier de zone ($ORIGIN)
* Le nom de la zone au niveau du fichier named.conf.local
* L'alignement et la synthaxe des Ressourses Records dans le fichier de zone

Ensuite, il ne faut pas oublier d'exposer le port 53 en UDP et pas seulement en TCP (via le docker-compose). Le port doit biensur être autorisé par le firewall et ne pas rentrer en conflit avec un port utilisé par un conteneur Docker.

