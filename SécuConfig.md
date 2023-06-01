# DNS
## DNSSEC
## Vidéo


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