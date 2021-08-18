# Configurations Service Interne

## 1) Postes utilisateurs : 

Ils sont déployés via un **docker-compose.yml** et s'inspirent tous de la même image Docker, qui se trouve sur notre DockerHub : **poste_interne_user:latest**.

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/Container_docker.png">
<p/>

## 2) Entrez dans un des containers afin de tester l'envoi de mail : 

* Avant d'entrer dans un container, voici la configuration pour mutt (adresse mail de test : Directeur) : 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/configuration_mutt.png">
<p/>

--> A placer dans ```vi ~/.mutt/muttrc```

* docker exec -it [nom_du_container] bash

A l'intérieur du container : 
    * exécutez la commande **mutt**

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/Mutt_Boite_reception_Directeur.png
">
<p/>

Comme vous pouvez l'apercevoir, la connexion avec la boite mail a bien été effectuée.

* Envoyer un mail : 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/Envoi_du_mail.png">
<p/>

* Mail bien envoyé : 
<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/mail_sent.png">
<p/>


## 3) Entrez dans un des containers afin de tester notre site vitrine : 
* Entrez dans le docker, cette fois-ci le commercial n1 : ```docker exec -it Commercial1 bash```
* Ensuite exécutez la commande ```lynx http://l2-7.ephec-ti.be```
* Résultat : 

<p align="center">
   <img size 40% src="https://github.com/CrenierAmaury/Projet-Admin-II/blob/main/Image_wiki/poste_interne/lynx_site_vitrine.png">
<p/>
