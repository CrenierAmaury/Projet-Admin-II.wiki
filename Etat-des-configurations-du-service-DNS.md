# Fonctionnalités
Le serveur dns est complètement configuré et testé.
* Un dockerfile permet la création d'une image de bind9 installée sur la dernère version d'Ubuntu. Les fichiers de configuration sont directement copiés via le dockerfile et le service dns est démarré en même temps que le container. L'image montée est disponible sur Docker Hub et utilisable dans un docker compose directement.
* Le fichier named.conf est le point d'entrée des configurations et il redirige vers la configurtion locale et les options. Il ne contient donc que des chemin de fichiers de configuration.
* le fichier named.conf.options contient la configuration générale du service comme les permissions de requêtes, le chemin du répertoire de travail, les directives de récursion, ...
* le fichier named.conf.local contient la configuration des zones locales avec principalement le chemin vers le fichier de zone de la zone concernée.
* le fichier db.l2-7.ephec-ti.be qui contient les RR (Resource Records) de la zone permettant de répondre aux requête DNS. Tous les RR ont été ajoutés à l'exception de la VOIP car ils n'ont pas été fournis par l'étudiant concerné.
*Le DNS fonctionne également en ipV6 avec l'ajout des options dans la configuration et des RR de type AAAA dans le fichier de zone.

# Vérification du domaine sur nslookup.io

### Record A et AAAA

![](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/nslookup1.png)

### SOA

![](https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Images/nslookup2.png)