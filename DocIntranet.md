# INTRANET
## Schéma
![Capture d'écran 2023-04-27 145824](https://user-images.githubusercontent.com/57446534/234868975-8cd1fe0f-4301-4b29-8e0e-1e6408a7dfc1.png)
## Mon docker-compose : 
```
version: "3.3"
services:
  # DMZ
  web:
    build: ./DMZ/Web
    volumes:
      - ./DMZ/Web/default/index.html:/var/www/html/index.html
      - ./DMZ/Web/www.html:/var/www/www.woodytoys.be/index.html
      - ./DMZ/Web/b2b.php:/var/www/b2b.woodytoys.be/index.php
      - ./DMZ/Web/intranet.php:/var/www/intranet.woodytoys.lab/index.php
      - ./DMZ/Web/b2b.woodytoys.be.conf:/etc/apache2/sites-available/b2b.woodytoys.be.conf
      - ./DMZ/Web/www.woodytoys.be.conf:/etc/apache2/sites-available/www.woodytoys.be.conf
      - ./DMZ/Web/intranet.woodytoys.lab.conf:/etc/apache2/sites-available/intranet.woodytoys.lab.conf
    links:
      - db:database
    expose:
      - 80
      - 443
    container_name: web
    command: bash -c "docker-php-ext-install mysqli && docker-php-ext-enable mysqli && a2ensite b2b.woodytoys.be.conf && a2ensite www.woodytoys.be.conf && a2ensite intranet.woodytoys.lab.conf && service apache2 start && tail -f /dev/null"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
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
      dmz:
        ipv4_address: 10.0.0.3
    container_name: db

  # Trusted zone
  soa-interne:
    image: ubuntu/bind9
    expose:
      - 53/udp
      - 53/tcp
    volumes:
      - ./trusted-zone/DNS/named.conf:/etc/bind/named.conf
      - ./trusted-zone/DNS/db.woodytoys.be:/etc/bind/db.woodytoys.be
      - ./trusted-zone/DNS/db.woodytoys.lab:/etc/bind/db.woodytoys.lab
      - ./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
    command: named -g
    container_name: soa-interne
    networks:
      dmz:
        ipv4_address: 10.0.0.4

  # Internal network
  test:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras && apk add --no-cache curl bind-tools iputils && echo -e 'search ephec.be\nnameserver 10.0.0.4\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: test
    networks:
      dmz:
        ipv4_address: 10.0.0.9
#sh -c "apk update && apk add --no-cache curl bind-tools iputils && tail -f /dev/null"
networks:
  dmz:
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
```
Pour le lancer : sudo docker-compose up

Ce docker-compose déploie à lui tout seul 4 conteneurs docker. C'est 4 conteneurs permette d'établir un réseau intranet. 

### 1) Premier conteneur : Le Web interne.
Ce conteneur va contenir toute les ressources nécessaire pour mettre en place une page web accessible dans le réseau interne de l'entreprise.

```
 web:
    build: ./DMZ/Web
    volumes:
      - ./DMZ/Web/default/index.html:/var/www/html/index.html
      - ./DMZ/Web/www.html:/var/www/www.woodytoys.be/index.html
      - ./DMZ/Web/b2b.php:/var/www/b2b.woodytoys.be/index.php
      - ./DMZ/Web/intranet.php:/var/www/intranet.woodytoys.lab/index.php
      - ./DMZ/Web/b2b.woodytoys.be.conf:/etc/apache2/sites-available/b2b.woodytoys.be.conf
      - ./DMZ/Web/www.woodytoys.be.conf:/etc/apache2/sites-available/www.woodytoys.be.conf
      - ./DMZ/Web/intranet.woodytoys.lab.conf:/etc/apache2/sites-available/intranet.woodytoys.lab.conf
    links:
      - db:database
    expose:
      - 80
      - 443
    container_name: web
    command: bash -c "docker-php-ext-install mysqli && docker-php-ext-enable mysqli && a2ensite b2b.woodytoys.be.conf && a2ensite www.woodytoys.be.conf && a2ensite intranet.woodytoys.lab.conf && service apache2 start && tail -f /dev/null"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
```

Le conteneur se base sur le dockerfile contenu dans le directory DMZ/Web pour se construire. Et ce docker file contient : 
```
from php:7.2-apache

RUN apt update && apt upgrade -y
```

Donc l'image d'apache. 

Les volumes permettent d'avoir une persistance des données et que si le conteneur crash toutes les données ne sont pas perdues. Il y a donc 7 fichiers copiés dans le conteneur pour permettre son bon fonctionnement. 

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>page par défault sur port 80</title>
</head>
<body>
    <p>c'est donc l'index.html</p>
    
</body>
</html>
```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WoodyToys</title>
</head>
<body>
    <p>WoodyToys</p>
    
</body>
</html>
```
```
<!DOCTYPE html>

<?php
# Connexion à la base de données
$db = mysqli_connect('10.0.0.3:3306', 'b2b', 'password', 'woodytoys') or die('Erreur de connection!');
?>

<html>

<head>
  <meta charset="UTF-8">
  <title>Site Web b2b WoodyToys</title>
</head>

<body>
  <h1>Site Web b2b WoodyToys</h1>

  <?php
  $query = "SELECT * FROM test_table";
  mysqli_query($db, $query) or die(mysqli_error($db));
  $affichage = mysqli_query($db, $query);


  while ($row = mysqli_fetch_array($affichage)) {
    echo $row['id'] . ': ' . $row['test_nom'] . ' ' . $row['test_nombre'] . ' <br />';
  }

  mysqli_close($db);

  ?>
</body>

</html>
```
```
<!DOCTYPE html>

<?php
# Connexion à la base de données
$db = mysqli_connect('10.0.0.3:3306', 'intranet', 'password', 'woodytoys') or die('Erreur de connection!');
?>

<html>

<head>
  <meta charset="UTF-8">
  <title>Intranet WoodyToys</title>
</head>

<body>
  <h1>Intranet WoodyToys</h1>

  <?php
  $query = "SELECT * FROM test_table"; # Directive sql permettant de séléctionner tous les éléments de la table "test_table".
  mysqli_query($db, $query) or die(mysqli_error($db));
  $affichage = mysqli_query($db, $query);

  # Boucle permettant l'affichage en "liste" des différentes données présentes dans la base de données.
  while ($row = mysqli_fetch_array($affichage)) {
    echo $row['id'] . ': ' . $row['test_nom'] . ' ' . $row['test_nombre'] . ' <br />';
  }


  mysqli_close($db);

  ?>

</body>

</html>
```
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName b2b.woodytoys.be
	DocumentRoot /var/www/b2b.woodytoys.be/
	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName b2b.woodytoys.be
	DocumentRoot /var/www/b2b.woodytoys.be/
	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName www.woodytoys.be
	DocumentRoot /var/www/www.woodytoys.be/
	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName www.woodytoys.be
	DocumentRoot /var/www/www.woodytoys.be/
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

Voici donc les fichiers de configurations pour les pages web d'apache. Il y a donc trois pages web.
Ensuite le lien à la db, le conteneur créé juste après, pour permettre l'accès au données stockées et permettre le web dynamique.
Ce conteneur se nommera donc Web.

La ligne "command" spécifie une commande bash à exécuter lors du démarrage du conteneur. Elle installe l'extension mysqli pour PHP, active l'extension mysqli, active les hôtes virtuels Apache spécifiés dans les fichiers de configuration. Elle démarre ensuite le service Apache et suit le fichier /dev/null, ce qui empêche le conteneur de se fermer.

La dernière ligne mets le conteneur dans le réseau appelé dmz et lui fix sont adresse IP.


### 2) Le conteneur base de donnée
Ce conteneur va créer un base de donnée avec une simple table test à l'intérieur.
```
db:
    image: mysql:5.7
    #mysql -u root -p, commande pour accéder à la base de donnée
    expose:
      - 3306
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      dmz:
        ipv4_address: 10.0.0.3
    container_name: db
```
Ici on lui donne directement l'image mysql pour qu'il puisse se build dessus.
On expose le port 3306 du conteneur et on setup le mot de passe root de la bdd et on créer la bdd appelée woodytoys.
Pour rentrer des données directement à la création de de celle-ci on se base sur un ficher spécifique appelé init.sql.

voici son contenu :
```



USE woodytoys

--
-- Base de données : `woodytoys`
--

-- --------------------------------------------------------

--
-- Structure de la table `test_table`
--

CREATE TABLE `test_table` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `test_nom` varchar(255) NOT NULL,
  `test_nombre` int(11) NOT NULL,
  PRIMARY KEY (`id`)
);


CREATE USER 'b2b'@'10.0.0.2' IDENTIFIED BY 'password';
CREATE USER 'intranet'@'10.0.0.2' IDENTIFIED BY 'password';

GRANT SELECT ON woodytoys.test_table TO 'b2b'@'10.0.0.2';
GRANT SELECT,INSERT ON woodytoys.test_table TO 'intranet'@'10.0.0.2';

--
-- Déchargement des données de la table `test_table`
-- USE WOODYTOYS;
-- SHOW TABLES;
-- SELECT * FROM test_table;
-- UPDATE test_table SET test_nom = 'test_update' WHERE id = 1; (remettre comme avant : UPDATE test_table SET test_nom = 'test1' WHERE id = 1;)
-- SELECT * FROM test_table;
--

INSERT INTO `test_table` (`id`, `test_nom`, `test_nombre`) VALUES
(1, 'test1', 5),
(2, 'test2', 6),
(3, 'test3', 7);
```
C'est donc une chaine de commande sql pour : 
- selectionner la bdd woodytoys
- créer une table 
- créer des utilisateurs
- gestion de privilège
- insérer des données dans la table

Ensuite, l'ip 10.0.0.3 lui est imposée.

### 3) Troisième conteneur, le résolveur : 
```
soa-interne:
    image: ubuntu/bind9
    expose:
      - 53/udp
      - 53/tcp
    volumes:
      - ./trusted-zone/DNS/named.conf:/etc/bind/named.conf
      - ./trusted-zone/DNS/db.woodytoys.be:/etc/bind/db.woodytoys.be
      - ./trusted-zone/DNS/db.woodytoys.lab:/etc/bind/db.woodytoys.lab
      - ./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
    command: named -g
    container_name: soa-interne
    networks:
      dmz:
        ipv4_address: 10.0.0.4
```

Ce code est une configuration de conteneur Docker pour exécuter un serveur DNS BIND9 sur Ubuntu. Le serveur est configuré pour écouter sur les ports TCP et UDP 53 et est lié à plusieurs fichiers de zone pour gérer les domaines "woodytoys.be" et "woodytoys.lab" ainsi que la plage d'adresses IP "10.0.0.0/24".

Les fichiers de zone contiennent les enregistrements DNS qui permettent de résoudre les noms de domaine en adresses IP et vice versa. Le fichier de configuration principal pour BIND9 est également lié au conteneur, ce qui permet de spécifier les options de configuration globales pour le serveur DNS.

Les voici : 
```
$TTL 604800 ; 1 semaine
$ORIGIN 0.0.10.in-addr.arpa.
@ IN SOA ns.woodytoys.lab. root.woodytoys.lab. (
    2013020905 ;serial
    3600 ; refresh (1 hour)
    3000 ; retry (50 minutes)
    4619200 ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
    604800 ; minimum (1 week)
)
@ IN NS ns.woodytoys.lab.
4 IN PTR ns.woodytoys.lab.

2 IN PTR intranet.woodytoys.lab.
2 IN PTR www.woodytoys.be.
2 IN PTR b2b.woodytoys.be.
```
Ce code définit les enregistrements DNS inverses pour la plage d'adresses IP "10.0.0.0/24". Il s'agit d'une zone de recherche inversée pour les adresses IP de cette plage d'adresses. Les enregistrements PTR (pointeur) permettent de résoudre les adresses IP en noms de domaine. Le reste des enregistrements définissent le serveur de noms pour cette zone et lient des noms d'hôtes à des adresses IP.

```
$ORIGIN woodytoys.be.
$TTL	3600
@	IN	SOA	ns.woodytoys.be.   root.woodytoys.be. (

    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
	1814000     ; expire after 3 week
	86400 )    ; minimum TTL of 1 day

;Nom de serveur faisant autoriter sur le domaine woodytoys.be.
@      IN      NS      ns.woodytoys.be.


;Le nom de mon serveur assigner à son IP
ns			IN	A	192.168.0.2;

;Server Web
b2b	IN	A	10.0.0.2;
www	IN	A	10.0.0.2;

;Server Mail
mail	IN	A	10.0.0.7;
@	IN	MX	10	mail;

```
Ce code définit les enregistrements DNS pour le domaine "woodytoys.be". Il s'agit d'une zone de recherche directe pour les noms de domaine dans le domaine "woodytoys.be". Les enregistrements définissent le serveur de noms pour cette zone, ainsi que les adresses IP pour le serveur Web, le serveur de messagerie et les enregistrements MX pour les courriels (Viendront par la suite).

```
$ORIGIN woodytoys.lab.
$TTL	3600
@	IN	SOA	ns.woodytoys.lab.   root.woodytoys.lab. (
    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
	1814000     ; expire after 3 week
	86400 )    ; minimum TTL of 1 day

;Nom de serveur faisant autorité sur le domaine woodytoys.lab.
@      IN      NS      ns.woodytoys.lab.


;Le nom de mon serveur assigner à son IP
ns			IN	A	10.0.0.4;

;Server Web
intranet	IN	A	10.0.0.2;
```
Ce code définit les enregistrements DNS pour le domaine "woodytoys.lab". Il s'agit également d'une zone de recherche directe pour les noms de domaine dans le domaine "woodytoys.lab". Les enregistrements définissent le serveur de noms pour cette zone, ainsi que l'adresse IP pour le serveur Intranet.

```
options {
	directory "/var/cache/bind";
	querylog yes;

	# accepter toutes les requêtes
	listen-on { any; };
	allow-query { any; };
	listen-on-v6 { any; };

	# refuser la recursion
    recursion yes;
	# refuser tous transfert de zone
    allow-transfer { none; };
    
};

zone "woodytoys.be" {
    type master;
    file "/etc/bind/db.woodytoys.be";
};

zone "woodytoys.lab" {
    type master;
    file "/etc/bind/db.woodytoys.lab";
};

zone "0.0.10.in-addr.arpa." {
	type master;
	file "/etc/bind/db.10.0.0";
};

```
Ce code définit les options globales pour le serveur DNS BIND9. Il définit le répertoire de stockage pour les fichiers de cache, active l'enregistrement des requêtes DNS dans le journal de requêtes, configure le serveur pour écouter sur toutes les interfaces et accepte toutes les requêtes de requête DNS entrantes. Il interdit également les transferts de zones et active la récursion et il lie les zones définies précédemment aux fichiers de zone appropriés.

### 4)  Quatrième conteneur, l'utilisateur (pour tester) : 

```
  test:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras && apk add --no-cache curl bind-tools iputils && echo -e 'search ephec.be\nnameserver 10.0.0.4\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: test
    networks:
      dmz:
        ipv4_address: 10.0.0.9
```

C'est donc un conteneur basé sur l'image Alpine Linux qui contient les outils nécessaire à la bonne visualisation du fonctionnemment correcte des autre conteneur. Avec ping, lynx, curl, dig,...

Aussi il configure un serveur DNS local en écrivant un fichier "resolv.conf" avec une entrée pour le domaine "ephec.be" et un serveur DNS à utiliser avec l'adresse IP "10.0.0.4.

Important de noter encore la présence de "tail -f /dev/null" qui permet de garder le conteneur up.

### 5) Le réseau 
```
networks:
  dmz:
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
```

Tout les conteneurs cités plus haut vont être mis sur le même réseau, ici appelé dmz. Sur la plage de 254 ip disponibles du sous-réseau 10.0.0.0/24. 

# Logs
* ```sudo docker logs "nom du conteneur"```
* connecter vous au conteneur docker web (```sudo docker exec -it web /bin/bash``` et diriger vous vers ```/var/log/apache2``` puis ```cat xxx.log```.

# Troubleshooting

## DNS :
* ```named-checkconf "nom du fichier"``` : Permet de vérifier la syntaxe du fichier de zone indiqué.
* ```named-checkconf -z``` : Permet de verifier la syntaxe des fichiers de zone importé dans le named.conf.
* ```service named status``` : Permet de voir si le service tourne au niveau du conteneur Docker.
* ```dig "nom du domaine"``` : Permet de vérifier si le serveur dns est accéssible et si il renvoi les bonnes adresses IP. On peut aussi utiliser dig ```@[IP] nom du domaine"``` pour cibler le soa directement si le nom de domaine parent n'a pas encore été configurer. (La si la commande n'existe pas, elle peut être installer via le packet dnsutils)
* ```docker ps -a``` : Permet de voir les états de tous les conteneurs avec le service en train de tourner, les ports exposés et les ports ouverts à l'extérieur. Vérifier bien que l'état du conteneur soa-interne soit "UP" et que le port 53 soit exposé en tcp et udp.
* ```docker exec soa-interne ls /etc/bind``` : Pour vérifier que les fichiers de configurations sont présents dans le conteneur.

## Web : 
* ```docker ps``` : Permet de vérifier si le container web est up.
* ```docker inspect``` : Permet de lister les informations liées au Docker
* ```apachectl configtest``` : test la validité du fichier de configuration du serveur Apache.

# Commandes utiles
## Se connecter sur un conteneur :   
* ```sudo docker exec -it "nom du conteneur" /bin/bash```

## Voir les ip utilisée par chaque conteneur running : 
```sudo docker inspect -f '{{.Name}} - {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(sudo docker ps -aq)```

## Mise à jour : 
Pour apache : ```sudo apt upgrade && update apache2 ```
Pour le DNS : ```sudo apt upgrade && update bind9 ```

# Guide de maintenance      
## Nouvel utilisateur interne     
* Ajout conteneur utilisateur : 
```  
  nom_nouvel_utilisateur:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras && apk add --no-cache curl bind-tools iputils && echo -e 'search ephec.be\nnameserver 10.0.0.4\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: test
    networks:
      dmz:
        ipv4_address: 10.0.0.x 
```
* Supprimer un utilisateur : 
Il faut simplement supprimer son conteneur du docker-compose

## Modification du service DNS interne
* Ajouter un sous-domaine :                
Pour ajouter un sous-domaine à "woodytoys.lab" il suffit d'ajouter le RR (Ressource Record) au fichier de zone db.woodytoys.lab. C'est de bonne pratique de créer un record inverse dans le fichier de zone correspondant au réseaux du RR ajouter.
```
;Server Web
intranet	IN	A	10.0.0.2;
intranet2       IN      A       10.0.0.11;
```

* Supprimer un sous-domaine :                              
Il faut enlever le RR concerné du fichier de zone

* Ajouter une nouvelle zone :                   
Pour une nouveau site appelé "test" dans une zone "woodytoys.inside"
1) Créer une nouveau fichier de zone "db.woodytoys.inside" et son reverse DNS "db.10.0.0".

```
$ORIGIN woodytoys.inside.
$TTL	3600
@	IN	SOA	ns.woodytoys.inside.   root.woodytoys.inside. (
    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
    1814000     ; expire after 3 week
    86400 )    ; minimum TTL of 1 day

@      IN      NS      ns.woodytoys.inside.
ns			IN	A	10.0.0.4;
test	IN	A	10.0.0.9;
```
```
$TTL 604800 ; 1 semaine
$ORIGIN 0.0.10.in-addr.arpa.
@ IN SOA ns.woodytoys.lab. root.woodytoys.lab. (
    2013020905 ;serial
    3600 ; refresh (1 hour)
    3000 ; retry (50 minutes)
    4619200 ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
    604800 ; minimum (1 week)
)

2 IN PTR test.woodytoys.inside.
```

2) Il faut ajouter les deux fichier à la configuration du DNS dans le fichier "named.conf"
```
zone "woodytoys.inside" {
    type master;
    file "/etc/bind/db.woodytoys.inside";
};

zone "0.0.10.in-addr.arpa." {
	type master;
	file "/etc/bind/db.10.0.0";
};
```
3) Et pour finir, ajouter la copie des deux fichiers dans les conteneurs dans le docker-compose : 
```
./trusted-zone/DNS/db.woodytoys.inside:/etc/bind/db.woodytoys.inside
./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
```
## Modification du service Web interne

* Ajout d'un site web (attention ici pour apache)
Nous désirons l'appeler "www.test.woodytoys.be"

1) Créer la page Html, très basique
```
<html>
   <head>
   </head>
   <body>
       <h1> Nouveau site test </h1>
   </body>
</html>
```
2) Créer son fichier de configuration, comme nous utilisons apache c'est du virtual hosting.
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName www.test.woodytoys.be
	DocumentRoot /var/www/www.test.woodytoys.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName www.test.woodytoys.be/
	DocumentRoot /var/www/www.test.woodytoys.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
	
	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/cert.pem
	SSLCertificateKeyFile /etc/ssl/certs/cert.key
</VirtualHost>
```
3) Ajouter son Ressource Record dans le fichier de zone.

* Supprimer un site web
Il faut supprimer son fichier Htlm(ou PHP), son fichier de configuration apache (.conf) et son RR (Ressource Record) du fichier de zone DNS.

# Démo     
## Montrer que le résolveur peut contacter google.com : 
* Rentrer dans l'utilisateur test de l'intranet : ```sudo docker exec -it test sh```
* Contacter le résolveur : ```dig @10.0.0.2 (ip du résolveur interne) google.com  ```
* Réponse : 
![Capture d'écran 2023-05-16 003344](https://github.com/AlexisLapraille/Admin-II/assets/57446534/e154c13f-24c7-4bf8-b882-360471e89f68)

## Montrer l'accès au site intranet :  
* ```sudo docker exec -it test sh```
* ```lynx intranet.woodytoys.be```
* Réponse :  
![Capture d'écran 2023-05-29 224236](https://github.com/AlexisLapraille/Admin-II/assets/57446534/f634aff2-82ad-4d68-9165-e71c74cc9b1c)


## Modification donnée en db pour site dynamique : 
* ```sudo docker exec -it db sh```
* ```mysql -u root -p```
* ```USE woodytoys;```
* ```SHOW TABLES;```
* ```SELECT * FROM jouets;```                       

![Capture d'écran 2023-05-30 122450](https://github.com/AlexisLapraille/Admin-II/assets/57446534/38d770a5-22c1-4d88-869e-6a01fb8d62eb)         

* ```UPDATE jouets SET nom = 'jouet_updated' WHERE id = 1; (remettre comme avant : UPDATE jouets SET nom = 'jouet1' WHERE id = 1;)```
* ```SELECT * FROM jouets;```                  

![Capture d'écran 2023-05-30 122509](https://github.com/AlexisLapraille/Admin-II/assets/57446534/cbc72ed5-e737-4bf1-9797-9364802e22f3)           




# Erreur fréquentes (DNS):  

### Erreur d'allocation du port
![Capture d'écran 2023-05-30 112345](https://github.com/AlexisLapraille/Admin-II/assets/57446534/3babcdb7-22fd-45af-84bc-36ea9d08872c)             

Donc ```sudo lsof -i :53```  pour lister ce qui utilise le port 53.
![Capture d'écran 2023-05-30 112330](https://github.com/AlexisLapraille/Admin-II/assets/57446534/8bd394e0-9d44-4838-9298-31206f432fb1)          

C'est donc le système de résolution du vps même qui empêche l'allocation du port.
Attention ! Si vous supprimez simplement ces entrées avec ```sudo systemctl stop systemd-resolved.service``` ou avec ```kill``` vous aller perdre tout le DNS de votre VPS ! Vous ne pourrez plus installer de paquets ni résoudre aucune IP. Il faut donc faire comme suit :    

1) ```sudo nano /etc/systemd/resolved.conf```
![Capture d'écran 2023-05-30 115902](https://github.com/AlexisLapraille/Admin-II/assets/57446534/9fcbd85d-f9a4-417b-99e9-47087ee2d410)          

Ici c'est déjà fait, il faut enlever le "#" de la ligne "DNS=" et de la ligne "DNSStubListener=" puis changer la valeur de la ligne "DNS=" avec le serveur DNS que vous désirez utiliser et changer la valeur de la ligne "DNSStubListener=" en "no".              

Donc,            

```#DNS=``` est devenu ```DNS=8.8.8.8```                         

```#DNSStubListener=``` est devenu ```DNSStubListener=no```           


2) N'oubliez pas de sauvegarder les modifications avec ```Ctrl+x``` puis ```y``` puis ```Enter```.             
3) Il faut créer un lien symbolique entre ```/run/systemd/resolve/resolv.conf``` et ```/etc/resolv.conf``` avec la commande : ```sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf```
4) Il faut reboot le système 
5) Vérifions avec ```sudo lsof -i :53``` si c'est bien vide, relancer votre conteneur (```sudo docker-compose up "NomDuService"```).
6) Une fois relancer vérifié à nouveau avec ```sudo lsof -i :53```
![Capture d'écran 2023-05-30 121005](https://github.com/AlexisLapraille/Admin-II/assets/57446534/98ec3a45-a390-4cd9-a167-c16f3b3f1515)          

Et voilà c'est maintenant docker qui utilise le port 53.


### Erreur de firewall
Configurer le firewall pour permettre l'accès au port 53.
Lorsque le firewall est malheureusement mal configuré, il pourrait bloquer le port 53 et donc son accès.

### Accessibilité du serveur
Une erreur fréquente est l'oubli de rendre le service bind9 accessible en ligne. Pour solutionner cette erreur il suffit d'ajouter la ligne suivante dans le fichier named.conf.options : ```listen-on port 53 { any; };```

### Erreur de configuration 
Une mauvaise configuration des fichiers de zone peuvent provoquer des erreurs. Cela fait souvent référence à des erreurs de syntaxe (l'oubli d'un ".").
Attention à l'alignement des différents éléments dans le fichier de zone. En effet, un mauvais alignement peut causer une mauvaise interprétation du service bind9 et donc causer des problèmes au niveau des réponses aux requêtes.

# Erreur fréquentes (Web) :      

### Erreur de configuration 
La majorité des erreurs rencontrées proviennent généralement d'une erreur dans les fichiers de configuration des sites, il est ainsi très important de repasser en revue certains points dans les VirtualHosts pour s'assurer de leur bonne intégration :
1) Vérifiez que le ServerName est correct
2) Vérifiez que le DocumentRoot pointe correctement sur le répertoire comprenant le code du site.
3) Vérifiez que le port est bien attribué
4) Si le service ne démarre pas sur le port, il est nécessaire de vérifier qu'aucun autre processus est actuellement en train de l'utiliser, pour ce faire nous pouvons utiliser la commande ```netstat -a``` qui liste les connexion TCP actives ainsi que les connexions TCP et UDP sur lesquelles l'ordinateur est en train d'écouter.
5) Une fois le processus trouvé, si processus en train de tourner sur ce port il y a, il suffit d'utiliser la commande ```kill numéroDuProcessus(PID)``` pour arrêter ce dernier.


### Erreur liée à la base de données
En cas d'échec de connexion et/ou d'échanges à la base de données lors de la mise en place de la page b2b, de multiples outils s'offrent à nous pour débugger les différents bugs éventuels dans le fichier php.

* Assurez-vous que vos conteneurs sont bien running et qu'ils possèdent tous une ip.
![Capture d'écran 2023-05-30 113825](https://github.com/AlexisLapraille/Admin-II/assets/57446534/4247f5b5-610b-403e-9367-50c455386920)

* Assurez-vous que la gestion d'erreurs PHP est activée en modifiant la configuration de votre serveur ou en utilisant la fonction error_reporting() dans votre fichier PHP. Cela affichera les erreurs PHP qui pourraient vous donner des indices sur la cause du problème.

* Logs d'erreur : Consultez les logs d'erreur du serveur web (par exemple, les logs Apache ou Nginx) pour rechercher des erreurs spécifiques liées à la base de données. Ces logs peuvent fournir des informations précieuses sur les problèmes de connexion ou d'exécution de requêtes.

* Afficher les requêtes SQL : Utilisez des fonctions de débogage pour afficher les requêtes SQL exécutées dans votre fichier PHP. Vous pouvez utiliser des outils comme echo ou var_dump pour afficher les requêtes SQL et vérifier si elles sont correctement formées.

* Tester la connexion à la base de données : Vérifiez les paramètres de connexion à la base de données tels que le nom d'utilisateur, le mot de passe, le nom de la base de données, etc. Vous pouvez également essayer de vous connecter à la base de données à l'aide d'un autre outil, tel que phpMyAdmin, pour vous assurer que les informations de connexion sont correctes.

* Gestion des erreurs : Utilisez des mécanismes de gestion des erreurs dans votre code PHP pour capturer les exceptions ou les erreurs liées à la base de données. Vous pouvez utiliser les blocs try-catch pour attraper les exceptions et afficher des messages d'erreur personnalisés.

* Vérifier les privilèges d'accès : Assurez-vous que l'utilisateur utilisé pour se connecter à la base de données dispose des privilèges nécessaires pour exécuter les opérations demandées. Parfois, des problèmes peuvent survenir si l'utilisateur n'a pas les autorisations appropriées.

* Assurez-vous que cette ligne est bien configurée dans votre fichier PHP.
![Capture d'écran 2023-05-30 113855](https://github.com/AlexisLapraille/Admin-II/assets/57446534/53e70b53-2fc2-46b6-b4cf-5de2d4dcfeae)


### Erreur liée à un site non activé       
En cas de non affichage de nos sites une fois le serveur démarré, il est important de bien vérifier que le site est bien activé ! Pour ce faire, nous pouvons utiliser la commande ```a2ensite "NomDufichierConfigDuSite"``` ici www.l2-7.ephec-ti.be.conf dans le répertoire /etc/apache2/sites-available de apache.
Réponse:
![Capture d'écran 2023-05-30 115006](https://github.com/AlexisLapraille/Admin-II/assets/57446534/eac9a677-2e65-4026-a5a5-5b62e58b2f8f)            

Si la réponse obtenue est celle-ci, le site est correctement activé.

Vidéo preuve (au cas ou) :  
1) site web b2b publique dynamique :  https://youtu.be/O0Q0JqSnYEw
2) site web erp interne dynamique : https://youtu.be/62WD1C_axIo




