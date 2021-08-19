# Organisation des configurations

Dans le container la configuration du serveur nginx se trouve dans le répertoire /etc/nginx alors que les fichiers porpres aux sites web se situent aux niveau du répertoire /usr/share/nginx/html.

```
/  
└── etc  
|    └── /nginx
|       ├── main.cf
|       ├── master.cf
|       ├── mysql-virtual-alias-maps.cf
|       ├── mysql-virtual-email2email.cf
|       ├── mysql-virtual-mailbox-domains.cf
|       └── mysql-virtual-mailbox-maps.cf
|
└── usr       
    └── share
          └── nginx
                └── html
                     └── wwww
                     |     └── TrustedHosts
                     |
                     └── b2b          
                          └── mail.private
 
```