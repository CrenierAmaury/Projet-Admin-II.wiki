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
* nginx.conf est le fichier de configuration du serveur. Il contient des configurations pour l'ensemble du serveur et il définit les différent sites que l'on désire déployé.

Options générales:
```
client_body_buffer_size 1K;
    client_header_buffer_size 1k;
    client_max_body_size 1k;
    large_client_header_buffers 2 1k;
```

```

Définition d'un site disponible:
server {
        listen       80;
        server_name  b2b.l2-7.ephec-ti.be;
.
.
.
}
```

* ensuite dans le répertoire html on retrouve l'ensemble des fichiers des sites web avec les index comme point de départ. Dans ce cas-ci, on a index.html pour le site vitrine (www) et index.php pour le site dynamique (b2b).

# Maintenance
## Mise à jour

