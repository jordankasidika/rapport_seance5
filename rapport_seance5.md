
- **Nom :** ONY KASIDIKA Jordan
## Administration Système

## 3.	Une capture d'écran du résultat de la commande sudo docker ps 

![RESEAU DU COMM](file:///C:/Users/Hp/Desktop/TP%20-%20ADM%20RES/RESEAU%20DU%20COMM.jpg)


## Explication
Nous n'avons pas exposé le port **5432:5432** du service **base-donnees** afin de renforcer la sécurité de l'application. Grâce au réseau interne créé automatiquement par Docker Compose, seule l'application **api-web** peut communiquer avec le conteneur PostgreSQL. Cette configuration empêche les accès directs depuis le réseau extérieur et réduit les risques d'attaques contre la base de données.
