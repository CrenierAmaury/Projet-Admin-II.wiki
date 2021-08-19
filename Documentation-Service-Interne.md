# Guide de maintenance

## Postes utilisateurs

```
/  
└── etc  
    └── /postes_utilisateurs
           ├── Dockerfile
           ├── docker-compose.yml
           └── resolv.conf
```

## SOA 

```
/  
└── etc  
    └── /bind
           ├── name.conf
           ├── name.conf.local
           ├── name.conf.options
           └── woodytoys.intern
```

## Resolveur

```
/  
└── etc  
    └── /bind
           ├── name.conf
           ├── name.conf.local
           └── name.conf.options
```


Chaque service interne a été déployé via Docker, la maintenance y est donc plus facile.
