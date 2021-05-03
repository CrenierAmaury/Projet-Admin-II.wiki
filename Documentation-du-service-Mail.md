## Installation du service : 

### Sur le VPS : 

  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d
### Dans le conteneur docker : 

  * sudo docker exec -it db bash
  * apt-get update; apt-get install curl
  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh 
  * ./download.sh
  * rm download.sh
  * rm docker-compose.yml
  * exit

### Sur le VPS : 

  * sudo docker exec db /bin/sh -c 'mysql -u root -ppassword mailserver < sql-scripts/db-init.sql'
