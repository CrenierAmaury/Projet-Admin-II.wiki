### Installation du service : 

  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d

  * sudo docker exec -it db bash
  * apt-get update; apt-get install curl
  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh 
  * ./download.sh
  * rm download.sh
  * rm docker-compose.yml
  * exit

  * sudo docker exec db /bin/sh -c 'mysql -u root -ppassword mailserver < sql-scripts/db-init.sql'
