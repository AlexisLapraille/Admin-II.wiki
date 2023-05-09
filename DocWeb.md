# Configuration Web et DNS Publique
## Docker-compose
```
version: "3.3"
services:
  soa-externe:
    image: ubuntu/bind9
    ports:
      - 53:53/udp
      - 53:53/tcp
    volumes:
      - ./DMZ/DNS/named.conf:/etc/bind/named.conf
      - ./DMZ/DNS/db.l2-7.ephec-ti.be:/etc/bind/db.l2-7.ephec-ti.be
      - ./DMZ/DNS/db.51.75.203:/etc/bind/db.51.75.203
    command: named -g
    container_name: soa-externe
    networks:
      dmz:
        ipv4_address: 172.16.129.2

  web:
    build: ./DMZ/Web
    volumes:
      - ./DMZ/Web/default/index.html:/var/www/html/index.html
      - ./DMZ/Web/www.html:/var/www/www.l2-7.ephec-ti.be/index.html
      - ./DMZ/Web/b2b.php:/var/www/b2b.l2-7.ephec-ti.be/index.php
      - ./DMZ/Web/intranet.php:/var/www/intranet.woodytoys.lab/index.php
      - ./DMZ/Web/b2b.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/b2b.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/www.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/www.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/intranet.woodytoys.lab.conf:/etc/apache2/sites-available/intranet.woodytoys.lab.conf
    links:
      - db:database
    ports:
      - 80:80
      - 443:443
    container_name: web
    command: bash -c "docker-php-ext-install mysqli && docker-php-ext-enable mysqli && a2ensite b2b.l2-7.ephec-ti.be.conf && a2ensite www.l2-7.ephec-ti.be.conf && a2ensite intranet.woodytoys.lab.conf && service apache2 start && tail -f /dev/null"
    networks:
      dmz:
        ipv4_address: 172.16.129.3

  db:
    image: mysql:5.7
    #mysql -u root -p
    expose:
      - 3306
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      db:
        ipv4_address: 172.16.128.2
    container_name: db


  # Trusted zone
  soa-interne:
    image: ubuntu/bind9
    expose:
      - 53/udp
      - 53/tcp
    volumes:
      - ./trusted-zone/DNS/named.conf:/etc/bind/named.conf
      - ./trusted-zone/DNS/db.l2-7.ephec-ti.be:/etc/bind/db.l2-7.ephec-ti.be
      - ./trusted-zone/DNS/db.woodytoys.lab:/etc/bind/db.woodytoys.lab
      - ./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
    command: named -g
    container_name: soa-interne
    networks:
      interne:
        ipv4_address: 172.16.130.2

  # Internal network
  atelier:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      user:
        ipv4_address: 172.16.131.2

  test:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      user:
        ipv4_address: 172.16.131.3

  compta:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      user:
        ipv4_address: 172.16.131.4
  
    direction:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      user:
        ipv4_address: 172.16.131.5


networks:
  dmz:
    ipam:
      driver: default
      config:
        - subnet: 172.16.129.0/24
  db:
    ipam:
      driver: default
      config:
        - subnet: 172.16.128/24
  inerne:
    ipam:
      driver: default
      config:
        - subnet: 172.16.130.0/24
  user:
    ipam:
      driver: default
      config:
        - subnet: 172.16.131.0/24
```
Pour le lancer : sudo docker-compose up -d

Ce docker-compose déploie à lui tout seul 8 conteneurs docker. C'est 8 conteneurs permette d'établir un réseau intranet et un réseau publique.

### 1) Premier conteneur : le dns externe.
```
  soa-externe:
    image: ubuntu/bind9
    ports:
      - 53:53/udp
      - 53:53/tcp
    volumes:
      - ./DMZ/DNS/named.conf:/etc/bind/named.conf
      - ./DMZ/DNS/db.l2-7.ephec-ti.be:/etc/bind/db.l2-7.ephec-ti.be
      - ./DMZ/DNS/db.51.75.203:/etc/bind/db.51.75.203
    command: named -g
    container_name: soa-externe
    networks:
      dmz:
        ipv4_address: 172.16.129.2
```
Cette configuration permet de déployer un serveur DNS BIND9 nommé "soa-externe" basé sur l'image ubuntu/bind9 en tant que conteneur Docker avec les fichiers de configuration et les données spécifiques montés en tant que volumes. Le conteneur est ensuite connecté au réseau dmz avec l'ip 172.16.129.2. 
Le conteneur expose les ports 53 en UDP et TCP pour permettre les connexions entrantes sur le serveur DNS. 
La commande "named -g" est exécutée au démarrage du conteneur pour démarrer le serveur DNS BIND9. 

named.conf
```
options {
	directory "/var/cache/bind";
	querylog yes;

	# accepter toutes les requêtes
	listen-on { any; };
	allow-query { any; };
	listen-on-v6 { any; };

	# refuser la recursion
    recursion no;
	# refuser tous transfert de zone
    allow-transfer { none; };
    
};

zone "l2-7.ephec-ti.be" {
    type master;
    file "/etc/bind/db.l2-7.ephec-ti.be";
};

zone "203.75.51.in-addr.arpa." {
	type master;
	file "/etc/bind/db.51.75.203";
};
```
* directory: Spécifie le répertoire où BIND9 stocke les fichiers de cache.
* querylog: Active l'enregistrement des requêtes DNS dans le journal (querylog).
* listen-on: Permet au serveur BIND9 d'écouter sur toutes les interfaces réseau (IPv4).
* allow-query: Autorise toutes les requêtes DNS à être traitées par le serveur BIND9.
* listen-on-v6: Permet au serveur BIND9 d'écouter sur toutes les interfaces réseau IPv6.
* recursion: Désactive la fonction de récursivité du serveur BIND9, ce qui signifie qu'il ne répondra pas aux requêtes de résolution de noms pour lesquelles il n'a pas d'autorité.
* allow-transfer: Interdit tous les transferts de zone, ce qui signifie qu'aucun serveur externe n'est autorisé à récupérer la zone du serveur BIND9.


Attention au zones qui définissent les zones de surveur DNS !
* zone "l2-7.ephec-ti.be": Cette section indique que le serveur BIND9 agit en tant que serveur maître pour la zone "l2-7.ephec-ti.be" et le fichier de zone correspondant est "/etc/bind/db.l2-7.ephec-ti.be".
* zone "203.75.51.in-addr.arpa.": Cette section indique que le serveur BIND9 agit en tant que serveur maître pour la zone "203.75.51.in-addr.arpa." (qui correspond à la résolution inverse de l'adresse IP) et le fichier de zone correspondant est "/etc/bind/db.51.75.203".

Fichier de zone
```
$ORIGIN l2-7.ephec-ti.be.
$TTL	3600
@	IN	SOA	ns.l2-7.ephec-ti.be.   root.l2-7.ephec-ti.be. (

    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
	1814000     ; expire after 3 week
	86400 )    ; minimum TTL of 1 day

;Nom de serveur faisant autoriter sur le domaine l2-7.ephec-ti.be.
@      IN      NS      ns.l2-7.ephec-ti.be.


;Le nom de mon serveur assigner à son IP
ns			IN	A	51.75.203.15;

;Server Web
b2b	IN	A	51.75.203.15;
www	IN	A	51.75.203.15;

;Server Mail
mail	IN	A	51.75.203.15;
@	IN	MX	10	mail;
```
* **$ORIGIN l2-7.ephec-ti.be.:** Cette directive définit l'origine (base) pour les noms de domaine spécifiés dans ce fichier de zone.
* **$TTL 3600:** Cette directive spécifie la durée de vie (TTL) par défaut pour les enregistrements dans cette zone (3600 secondes ou 1 heure).
* ** @ IN SOA :** Cette entrée déclare le début de la zone de recherche et définit les informations sur le responsable de cette zone. Les valeurs spécifiées incluent le nom du serveur primaire, l'adresse e-mail du responsable, ainsi que des paramètres de sérialisation, de rafraîchissement, de réessai, d'expiration et de TTL minimum.
* **@ IN NS ns.l2-7.ephec-ti.be.:** Cette entrée déclare le name server primaire pour cette zone.
* **ns IN A 51.75.203.15:** Cette entrée définit l'enregistrement A pour le nom de serveur "ns", associant l'adresse IP 51.75.203.15.
* **b2b IN A 51.75.203.15:** Cette entrée définit l'enregistrement A pour le serveur web "b2b", associant également l'adresse IP 51.75.203.15.
* **www IN A 51.75.203.15:** Cette entrée définit l'enregistrement A pour le sous-domaine "www", associant également l'adresse IP 51.75.203.15.
* **mail IN A 51.75.203.15:** Cette entrée définit l'enregistrement A pour le serveur de messagerie "mail", associant également l'adresse IP 51.75.203.15.
* **@ IN MX 10 mail:** Cette entrée spécifie que les e-mails destinés à ce domaine doivent être envoyés au serveur de messagerie "mail". Le nombre 10 représente la priorité du serveur de messagerie.


Reverse dns
```
$TTL 604800 ; 1 semaine
$ORIGIN 203.75.51.in-addr.arpa.
@ IN SOA ns.woodytoys.lab. root.woodytoys.lab. (
    2013020905 ;serial
    3600 ; refresh (1 hour)
    3000 ; retry (50 minutes)
    4619200 ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
    604800 ; minimum (1 week)
)
@ IN NS ns.woodytoys.lab.

165 IN PTR intranet.woodytoys.lab.
165 IN PTR www.l2-7.ephec-ti.be.
165 IN PTR b2b.l2-7.ephec-ti.be.
```
* **$TTL 604800:** Cette directive spécifie la durée de vie (TTL) par défaut pour les enregistrements dans cette zone inverse (604800 secondes ou 1 semaine).
* **$ORIGIN 203.75.51.in-addr.arpa.:** Cette directive définit la base pour les noms de domaine inversés spécifiés dans ce fichier de zone.
* **@ IN SOA ** Cette entrée déclare le début de la zone de recherche inverse et définit les informations sur le responsable de cette zone.
* **@ IN NS ns.woodytoys.lab.:** Cette entrée déclare le name server primaire pour cette zone inverse.
* **165 IN PTR intranet.woodytoys.lab.:** Cette entrée inverse associe l'adresse IP inversée 165.51.75.203 à l'enregistrement de nom de domaine "intranet.woodytoys.lab.".
* **165 IN PTR www.l2-7.ephec-ti.be.:** Cette entrée inverse associe l'adresse IP inversée 165.51.75.203 à l'enregistrement de nom de domaine "www.l2-7.ephec-ti.be".
* **165 IN PTR b2b.l2-7.ephec-ti.be.:** Cette entrée inverse associe l'adresse IP inversée 165.51.75.203 à l'enregistrement de nom de domaine "b2b.l2-7.ephec-ti.be.".

ATTENTION ! La délégation est primordiale pour le bon fonctionnement de la résolution, le domaine ephec-ti.be doit être au courant de l'existence de votre résolveur. Pour se faire il faut que le responsable du domaine ajoute les lignes suivante dans son ficher de zone : 
```
l2-7                        IN      A                                                     ns.l2-7.ephec-ti.be
ns.l2-7                   IN      A                                                     51.75.203.15
```

Pour le tester : 
Nous pouvons utiliser le registar OVH qui gère la zone ephec-ti.be et ses résolveurs : 
* dns110.ovh.net
* ns110.ovh.net

Donc pour vérifier la délégation du sous-domaine l2-7 nous pouvons utiliser la requête dig suivante :
``` 
dig @dns110.ovh.net -t NS l2-7.ephec-ti.be ou dig @ns110.ovh.net -t NS l2-7.ephec-ti.be
```

### 2) Deuxième conteneur : le web publique.
```
  web:
    build: ./DMZ/Web
    volumes:
      - ./DMZ/Web/default/index.html:/var/www/html/index.html
      - ./DMZ/Web/www.html:/var/www/www.l2-7.ephec-ti.be/index.html
      - ./DMZ/Web/b2b.php:/var/www/b2b.l2-7.ephec-ti.be/index.php
      - ./DMZ/Web/intranet.php:/var/www/intranet.woodytoys.lab/index.php
      - ./DMZ/Web/b2b.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/b2b.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/www.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/www.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/intranet.woodytoys.lab.conf:/etc/apache2/sites-available/intranet.woodytoys.lab.conf
    links:
      - db:database
    ports:
      - 80:80
      - 443:443
    container_name: web
    command: bash -c "docker-php-ext-install mysqli && docker-php-ext-enable mysqli && a2ensite b2b.l2-7.ephec-ti.be.conf && a2ensite www.l2-7.ephec-ti.be.conf && a2ensite intranet.woodytoys.lab.conf && service apache2 start && tail -f /dev/null"
    networks:
      dmz:
        ipv4_address: 172.16.129.3
```
Le build est basé sur le dockerfile :  
```
from php:7.2-apache

RUN apt update && apt upgrade -y
```
On ouvre donc les ports 80 et 443 et on les maps sur les ports 80 et 443 de l'hôte. On lie le conteneur à la db et on mets le conteneur dans le réseau dmz avec l'ip 172.16.129.3.
La ligne "command" spécifie la commande à exécuter lorsque le conteneur démarre. Ici, il installe le module mysqli pour PHP, active les sites Apache correspondants aux fichiers de configuration, démarre le service Apache et reste en cours d'exécution pour empêcher le conteneur de se terminer.

Le cœur de du container si situe dans les volumes : 

index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IP woodytoys</title>
</head>
<body>
    <p>accessible que via ip </p>
    
</body>
</html>
```
C'est la page web par défaut seulement accessible vie l'ip du vps.

www.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>www WoodyToys</title>
</head>
<body>
    <p>accessible que via <a href='www.l2-7.ephec-ti.be'>site www</a> et pour le b2b <a href='b2b.l2-7.ephec-ti.be'>site b2b</a></p>
</body>
</html>
```
```
<!DOCTYPE html>

<?php
# Connexion à la base de données
$db = mysqli_connect('10.2.0.2:3306', 'b2b', 'password', 'woodytoys') or die('Erreur de connection!');
?>

<html>

<head>
  <meta charset="UTF-8">
  <title>B2B woodytoys</title>
</head>

<body>
  <h1>BIENVENUE SUR LE SITE B2B DE WOODYTOYS LETS GOOOOO (<a href='www.l2-7.ephec-ti.be'>site www de woodytoys</a>)</h1>

  <table>
    <thead>
      <tr>
        <th>Nom</th>
        <th>Prix</th>
        <th>Quantité</th>
      </tr>
    </thead>
    <tbody>
      <?php
      $query = "SELECT * FROM jouets";
      mysqli_query($db, $query) or die(mysqli_error($db));
      $affichage = mysqli_query($db, $query);

      while ($row = mysqli_fetch_array($affichage)) {
        echo '<tr>';
        echo '<td>' . $row['nom'] . ' | ' . '</td>';
        echo '<td>' . $row['prix'] . ' € ' . ' | ' . '</td>';
        echo '<td>' . $row['quantité'] . ' | ' . '</td>';
        echo '</tr>';
      }

      mysqli_close($db);

      ?>
    </tbody>
  </table>

</body>

</html>
```
```
<!DOCTYPE html>

<?php
# Connexion à la base de données
$db = mysqli_connect('172.16.129.3:3306', 'b2b', 'password', 'woodytoys') or die('Erreur de connection!');
?>

<html>

<head>
  <meta charset="UTF-8">
  <title>Intranet WoodyToys</title>
</head>

<body>
  <h1>Intranet WoodyToys</h1>

  <?php
  $query = "SELECT * FROM jouets";
  mysqli_query($db, $query) or die(mysqli_error($db));
  $affichage = mysqli_query($db, $query);

  while ($row = mysqli_fetch_array($affichage)) {
    echo $row['id'] . ': ' . $row['nom'] . ' ' . $row['prix'] . ' ' . $row['quantité'] . '<br />';
  }

  mysqli_close($db);

  ?>
</body>

</html>
```
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName b2b.l2-7.ephec-ti.be
	#Redirect permanent / https://b2b.l2-7.ephec-ti.be
	DocumentRoot /var/www/b2b.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName b2b.l2-7.ephec-ti.be
	DocumentRoot /var/www/b2b.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName intranet.woodytoys.lab
	DocumentRoot /var/www/intranet.woodytoys.lab/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName intranet.woodytoys.lab
	DocumentRoot /var/www/intranet.woodytoys.lab/

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName www.l2-7.ephec-ti.be
	DocumentRoot /var/www/www.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName www.l2-7.ephec-ti.be
	DocumentRoot /var/www/www.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```


### 3) Troisième conteneur : la db.
Voir wiki intranet - https://github.com/AlexisLapraille/Admin-II/wiki/DocIntranet
Attention cependant au changment d'ip.
### 4) Quatrième conteneur : le résolveur interne.
Voir wiki intranet - https://github.com/AlexisLapraille/Admin-II/wiki/DocIntranet
Attention cependant au changment d'ip.
### 5) Cinquième à Huitième conteneurs : les utilisateurs.
