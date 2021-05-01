### Installation du service : 

  * curl -o download.sh https://raw.githubusercontent.com/CrenierAmaury/Projet-Admin-II/main/Service%20Mail/db%20mail/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * docker-compose up -d
  * docker exec -i db mysql -umailuser --password=”user1234” mailserver < sql-scripts/db-init.sql
