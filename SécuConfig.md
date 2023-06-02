# Clés ssh
Par défaut un VPS est fourni avec seulement un mdp et un identifiant de connexion. Il est primordial de sécuriser davantage cette étape qui constitue le plus grand danger pour votre vps.
1) Générer une paire de clés ssh via puttygen          

![Capture d'écran 2023-06-01 223850](https://github.com/AlexisLapraille/Admin-II/assets/57446534/47c85330-ebc0-461b-b17e-3d23d56c1d21)          

![Capture d'écran 2023-06-01 224011](https://github.com/AlexisLapraille/Admin-II/assets/57446534/6463a2cb-6414-4f55-8e8f-6e12c02a8588)            


2) Utiliser une passphrase 
3) Les sauvegarder (Attention protégez à tout pris votre clé privée!)
4) Aller sur vps avec mdp en ssh
5) Mettez votre clé **publique** fraichement générée dans le fichier /.ssh/authorized_keys
6) Désactivé l'accès par mdp au vps      

* Dans le fichier ```/etc/ssh/sshd_config``` modifier ```PasswordAuthentication yes``` par ```PasswordAuthentication no```
* Redémarrer le serveur SSH ```sudo service sshd restart```
7) Quitter votre vps
8) Lancer putty
9) Rentrer l'addresse ip de votre vps                  

![Capture d'écran 2023-06-01 225810](https://github.com/AlexisLapraille/Admin-II/assets/57446534/4e7ac4e1-b829-42a4-bb2f-fac79473d332)         

10) Aller dans Connection -> SSH -> Auth -> Credentials
11) Renseigner le chemin d'acces a la clé privée qui correspond a la clé publique mise plus haut
12) Revenez dans Session, Save la session
13) Cliquez Load et puis Open               

![Capture d'écran 2023-06-01 230811](https://github.com/AlexisLapraille/Admin-II/assets/57446534/1c216c42-0ca1-4d77-b45d-caa9b332c997)             

14) Rentrez votre passphrase               

![Capture d'écran 2023-06-01 230922](https://github.com/AlexisLapraille/Admin-II/assets/57446534/97997956-2bf1-4688-8e78-4700d83cbd71)        

ET VOILA





# Firewall plateforme OVH
## Screen
1) nmap avant : 

![Capture d'écran 2023-06-01 130507](https://github.com/AlexisLapraille/Admin-II/assets/57446534/2538246c-d0b1-4367-b5de-613e3b449cdc)

2) régles mise en place :  

![Capture d'écran 2023-06-01 130409](https://github.com/AlexisLapraille/Admin-II/assets/57446534/d39d8d2c-5c44-4539-9c7c-02bb5cc34c1c)

3) nmap après : 

![Capture d'écran 2023-06-01 130518](https://github.com/AlexisLapraille/Admin-II/assets/57446534/15cedd34-c6b6-438c-b512-6e2c547ee6c2)

Le filtrage est donc bien opérationnel (les règles sont vouées à changées)

# DNSSEC
## Configuration
1) Dockerfile
```
FROM ubuntu:bionic
RUN apt update && apt upgrade -y
RUN apt install bind9 bind9utils -y 
RUN apt install dnsutils -y

COPY ./named.conf /etc/bind/named.conf
COPY ./db.l2-7.ephec-ti.be /etc/bind/db.l2-7.ephec-ti.be
COPY ./dnssec_key.sh /etc/bind/


RUN chmod a+x /etc/bind/dnssec_key.sh
RUN /etc/bind/dnssec_key.sh
RUN rm /etc/bind/dnssec_key.sh

CMD named -f

EXPOSE 53
```
2) mon ficher bash
```
# génération des clés pour le dnssec
cd /etc/bind/
dnssec-keygen -a NSEC3RSASHA1 -b 2048 -n ZONE l2-7.ephec-ti.be
dnssec-keygen -f KSK -a NSEC3RSASHA1 -b 4096 -n ZONE l2-7.ephec-ti.be

# inclure les clés dans le fichier de zone
for key in `ls Kl2-7.ephec-ti.be*.key`
do
echo "\$INCLUDE $key">> db.l2-7.ephec-ti.be
done

# signer la zone l2-7.ephec-ti.be et les machines à l'intérieur
dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o l2-7.ephec-ti.be -t db.l2-7.ephec-ti.be
```
## Screen
![Capture d'écran 2023-05-31 145130](https://github.com/AlexisLapraille/Admin-II/assets/57446534/141daaaa-9745-484f-9eed-a0071304a8da)
![Capture d'écran 2023-05-31 145146](https://github.com/AlexisLapraille/Admin-II/assets/57446534/a93bae7b-97f5-41d1-9f50-e3b344edd92d)

## Vidéo
1) https://youtu.be/RcUJM-n46l4
2) https://youtu.be/oJjPRK2fpYE

# DNS transfert de zone et récursivité
### Refuser les requêtes récursives
Dans ```named.conf``` ->  ```recursion no;```

### Bloquer le transfert de zone
Pour éviter qu'un autre serveur puisse répondre à des requêtes venant de cette zone il faut bloquer le transfert de zone. Bloquer le transfert de zone est fait pour éviter qu'un serveur dns malicieux essaye de rédiriger l'utilisateur vers un site insécure : 
Dans ```named.conf``` ->  ```allow-transfer { none; };```

# HTTPS
## Configuration
* ```apt update```
* ```apt install python3 python3-venv libaugeas0```
* ```apt-get remove certbot```
* ```python3 -m venv /opt/certbot/```
* ```source /opt/certbot/bin/activate```
* ```pip install --upgrade pip```
* ```pip install certbot certbot-apache```
* ```ln -s /opt/certbot/bin/certbot /usr/bin/certbot```
* ```rm sites-enabled/b2b.l2-7.ephec-ti.be.conf sites-enabled/www.l2-7.ephec-ti.be.conf```
* ```cp sites-available/b2b.l2-7.ephec-ti.be.conf sites-enabled/```
* ```cp sites-available/www.l2-7.ephec-ti.be.conf sites-enabled/```
* ```certbot --apache```

## Screen 

1) www : 
![Capture d'écran 2023-06-01 121654](https://github.com/AlexisLapraille/Admin-II/assets/57446534/698e9223-e323-4e7b-a7df-a02043087347)
![Capture d'écran 2023-06-01 121714](https://github.com/AlexisLapraille/Admin-II/assets/57446534/9673dafd-8387-45a0-b400-562e7e4e16d3)

2) b2b : 
![Capture d'écran 2023-06-01 121813](https://github.com/AlexisLapraille/Admin-II/assets/57446534/ed0fd624-cb59-4ffc-a367-83b4b019785c)
![Capture d'écran 2023-06-01 121824](https://github.com/AlexisLapraille/Admin-II/assets/57446534/9ac098ac-ac9a-4c64-8b2c-a61cd809d781)

## Vidéo 
https://youtu.be/pY6LGnIwlvY

# Accès DB
## Configuration
* la connexion en tant que root à la db depuis le container web doit être refusée mais autorisé l'utilisateur admin.
* Il faut se connecter au container de la db.
* Modifier le user root afin de n'autoriser qu'une connexion en localhost, cela permettra de refuser tout autre connexion par exemple, celle depuis le container web ALTER USER 'root'@'localhost' IDENTIFIED BY 'mysqlb2b.

# Fail2Ban 
## Configuration
* Se rendre sur le VPS.
* Installer Fail2Ban ```sudo apt-get install fail2ban```
* ```systemctl status fail2ban``` pour voir le status de fail2ban
* ```systemctl enable fail2ban``` pour un lancement automatique de fail2ban
* ```systemctl start fail2ban``` pour lancer fail2ban
* Le fichier de configuration de trouve dans /etc/fail2ban/jail.conf
* Surveiller le status : sudo ```fail2ban-client status```

# Firewall (UFW)
## Configuration
* Se rendre dans le VPS
* Installer UFW ```sudo apt-get install ufw```
* Vérifier le status avec ```sudo ufw status```
* Activer UFW avec ```sudo ufw enable```
* Afficher les règles avec ```sudo ufw status verbose```
* On autorise le traffic sortant avec ```sudo ufw default allow outgoing``` et on interdit le traffic entrant avec ```sudo ufw default deny incoming```
* On autorise le port 22 en TCP et UDP pour SSH ```sudo ufw allow 22```
* On autorise le port 443 pour HTTPS avec ```sudo ufw allow 443```
* On autorise le port HTTP 80 avec ```sudo ufw allow 80```
* On n'autorise pas le port 3306 de la db MySQl avec ```sudo ufw deny 3306```
* Ne pas oublier de réactiver les règles avec ```sudo ufw enable```


# Sécurisation DB
## Utilisateur spécifique pour le serveur web
Pour augmenter la sécurité au niveau de la base de données, le serveur web disposera uniquement des droits dont il a besoin. Ces droits seront limités à uniquement la ou les bases de données dont il a besoin ainsi que les action qu'il a besoin de faire.

Pour ce faire, il faut d'abord créer un utilisateur avec MySQL spécifiquement pour le site web :  
```
mysql> CREATE USER 'b2b'@'172.16.0.3' IDENTIFIED BY '';
mysql> GRANT SELECT,INSERT,UPDATE ON example_database.* TO 'b2b'@'172.16.0.3';
mysql> FLUSH PRIVILEGES;
```
Ensuite, il faut configurer le site web à n'utiliser que cet utilisateur pour accéder à la base de données (principalement dans la page php du site)

```
$hostname='172.16.0.10';
$user = "b2b";
$password = "password";
$database = "example_database";
$table = "produit";
```

### Mots de Passe
Pour éviter d'exposer le mot de passe de la base de données sur github, au lieu de mettre le mot de passe directement dans le fichier b2b.php on l'extrait d'un fichier mysql.ini. Ce fichier ne sera bien évidemment pas push sur le GitHub, mais sera simplement écrit directement sur le serveur. De cette façon, l'interpréteur php va extraire le mot de passe de se fichier et le mot de passe ne sera ni accessible depuis GitHub, ni accessible lorsque, en cas d'erreur le serveur commence à publier des fichier php.

```
// parse mysql.ini for creditials
$mysql_config = parse_ini_file('mysql.ini');
//mysql credentials
$mysql_host = $mysql_config['host'];
$mysql_username = $mysql_config['username'];
$mysql_password = $mysql_config['password'];
$mysql_database = $mysql_config['database'];
```

# Routage interne entre sous-réseau docker 
* Le routage se fait via un fichier bash de commande iptable
* ```sudo chmod+x "fichier_bash.sh"```
* ```sudo bash "fichier_bash.sh"```
* ```check : sudo iptables -L -n```