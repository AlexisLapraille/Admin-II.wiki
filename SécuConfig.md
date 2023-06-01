# DNS
## DNSSEC
## Vidéo


# HTTPS
## Configuration
## Screen 
## Vidéo 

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