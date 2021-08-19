# Organisation des configurations

Dans le container la configuration du serveur nginx se trouve dans le répertoire /etc/nginx alors que les fichiers porpres aux sites web se situent aux niveau du répertoire /usr/share/nginx/html.

```
/  
└── etc  
|    └── /nginx
|       └── nginx.conf
|
└── usr       
    └── share
          └── nginx
                └── html
                     └── wwww
                     |     └── index.html
                     |
                     └── b2b          
                          └── index.php
 
```

