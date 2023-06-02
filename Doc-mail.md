
# Configuration
Les différents fichiers relatifs au service mail :

Pour Postfix (MTA) : 
```main.cf``` : le fichier de configuration principal de Postfix c'est lui qui possède le nom de domaine
```
myhostname = mail.l2-7.ephec-ti.be
mydomain = l2-7.ephec-ti.be
myorigin = $mydomain
# Accepting local mail delivery for those destinations
mydestination = $myhostname localhost.$mydomain localhost $mydomain
#home_mailbox = Maildir/
smtpd_banner = $myhostname ESMTP $mail_name

# Network from which we accept smtp connexions
mynetworks = 172.16.0.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated reject_unauth_destination
#relay_domains = $mydomain
#relayhost = $myhostname:


# SSL - Security
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
smtpd_use_tls=yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

# SASL
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_tls_security_level = may
smtpd_tls_auth_only = yes

#smtpd_milters = unix:private/opendkim unix:private/opendmarc
#non_smtpd_milters = unix:private/opendkim unix:private/opendmarc

#Log configuration
maillog_file=/var/log/postfix.log
#debug_peer_list = l2-7.ephec-ti.be
#debug_peer_level = 5
```
```master.cf``` :  le fichier qui définit les processus de gestion d'emails
```
smtp      inet  n       -       y       -       -       smtpd
submission inet n       -       n       -       -       smtpd
smtps     inet  n       -       n       -       -       smtpd
pickup    unix  n       -       y       60      1       pickup
cleanup   unix  n       -       y       -       0       cleanup
qmgr      unix  n       -       n       300     1       qmgr
tlsmgr    unix  -       -       y       1000?   1       tlsmgr
rewrite   unix  -       -       y       -       -       trivial-rewrite
bounce    unix  -       -       y       -       0       bounce
defer     unix  -       -       y       -       0       bounce
trace     unix  -       -       y       -       0       bounce
verify    unix  -       -       y       -       1       verify
flush     unix  n       -       y       1000?   0       flush
proxymap  unix  -       -       n       -       -       proxymap
proxywrite unix -       -       n       -       1       proxymap
smtp      unix  -       -       y       -       -       smtp
relay     unix  -       -       y       -       -       smtp
        -o syslog_name=postfix/$service_name
showq     unix  n       -       y       -       -       showq
error     unix  -       -       y       -       -       error
retry     unix  -       -       y       -       -       error
discard   unix  -       -       y       -       -       discard
local     unix  -       n       n       -       -       local
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       y       -       -       lmtp
anvil     unix  -       -       y       -       1       anvil
scache    unix  -       -       y       -       1       scache
postlog   unix-dgram n  -       n       -       1       postlogd
maildrop  unix  -       n       n       -       -       pipe
  flags=DRXhu user=vmail argv=/usr/bin/maildrop -d ${recipient}
uucp      unix  -       n       n       -       -       pipe
  flags=Fqhu user=uucp argv=uux -r -n -z -a$sender - $nexthop!rmail ($recipient)
ifmail    unix  -       n       n       -       -       pipe
  flags=F user=ftn argv=/usr/lib/ifmail/ifmail -r $nexthop ($recipient)
bsmtp     unix  -       n       n       -       -       pipe
  flags=Fq. user=bsmtp argv=/usr/lib/bsmtp/bsmtp -t$nexthop -f$sender $recipient
scalemail-backend unix -       n       n       -       2       pipe
  flags=R user=scalemail argv=/usr/lib/scalemail/bin/scalemail-store ${nexthop} ${user} ${extension}
mailman   unix  -       n       n       -       -       pipe
  flags=FRX user=list argv=/usr/lib/mailman/bin/postfix-to-mailman.py ${nexthop} ${user}
```

Pour Dovecot (serveur IMAP qui permet de stocker les emails) :
 
```dovecot.conf``` : le fichier de configuration principal
```

protocols = pop3 imap
passdb {
  driver = shadow
}
userdb {
  driver = passwd
}

mail_privileged_group = mail
mail_location = mbox:~/mail:INBOX=/var/mail/%u
ssl=yes
disable_plaintext_auth = no
log_path=/var/log/dovecot.log
auth_verbose = yes 
auth_verbose_passwords = yes
auth_debug = yes 
auth_debug_passwords = yes 
mail_debug = yes

```

# Modification du service
###Appliquer changement
Reload du service pour appliquer changement : ```sudo docker-compose up mail```

### Ajouter un utilisateur

Depuis dockerfile : ```RUN useradd -rm -p $(openssl passwd -1 NomUtilisateur) NomUtilisateur```

Depuis conteneur :  ```sudo docker exec -it mail /bin/bash``` puis ```adduser NomUtilisateur``` 

### Suppression d'utilisateur
Il suffit d'effacer l'utilisateur du dockerfile.
Pour rebuild l'image sur le dockerfile modifié, :  ```sudo docker-compose up --force recreate mail```

### Mises à jour
```apt upgrade postfix && apt upgrade dovecot```


### Logs
Pour voir les logs du conteneur : ```sudo docker logs mail```
Pour voir les logs de postfix : ```sudo docker exec mail cat /var/log/postfix.log```
Pour voir les logs de dovecot : ```sudo docker exec mail cat /var/log/dovecot.log```

### Testing

```telnet mail.l2-7.ephec-ti.be 25```

```
Connected to mail.l2-7.ephec-ti.be
220 mail.l2-7.ephec-ti.be ESMTP Postfix
HELO l2-7.ephec-ti.be
250 mail.l2-7.ephec-ti.be
MAIL FROM: contact@l2-7.ephec-ti.be
250 2.1.0 Ok
RCPT TO: atelier@l2-7.ephec-ti.be
250 2.1.5 Ok
DATA
354 End data with <CR><LF>.<CR><LF>
sujet du mail      

contenu du mail

.
250 2.0.0 Ok: queued as BBEB416B61EE
QUIT
221 2.0.0 Bye
```

Utilisation de mutt, il permet l'envoi de mail et leur consultation. 
Il faut configurer un fichier /.mutt/muttrc pour l'authentification.
Le voici
```
set imap_user = USERNAME@l2-7.ephec-ti.be
set imap_pass = PASSWORD

set spoolfile = +INBOX   
set header_cache = ~/.cache/mutt        
```

```sudo docker ps -a```
![Capture d'écran 2023-06-02 130937](https://github.com/AlexisLapraille/Admin-II/assets/57446534/e4af56f7-fcf5-410d-8156-1919e8d6acea)


### Postfix
```postconf``` : Pour afficher la configuration actuelle de postfix
```postfix check``` : Pour vérifier l'état de la configuration de postfix
```service postfix status``` : Permet de voir si le service tourne correctement au niveau du conteneur docker
```sudo docker exec mail ls /etc/postfix``` : Permet de vérifier l'intégrité des fichiers de configurations

### Dovecot
```doveconf``` : idem que postfix
```doveconf 1>/dev/null && echo $?``` : idem que postfix
```service dovecot status``` : idem que postfix
```sudo docker exec mail ls /etc/dovecot``` : idem que postfix

# Pour défense examen :  
N'ayant pas réussi à faire fonctionner entièrement le service mail, je ne peux donc pas preouver le bon fonctionnement de dkim, dmarc et spf.
Je vais ici détailler théoriquement l'installation de deux de ces sécurités comme démandé lors du dernier TP.

## DKIM
(Je me base sur OpenDkim)

### Configuration OpenKIM
* ajout d'spf dans le fichier de zone dns : ```@ IN TXT "v=spf1 ip4:51.75.203.15 ~all```
* ```sudo apt-get update```
* ```sudo apt-get dist-upgrade```
* ```sudo apt-get install opendkim opendkim-tools```
* ```sudo nano /etc/opendkim.conf```
* remplacer chaque "example.com" par "mail.l2-7.ephec-ti.be"
```
AutoRestart             Yes
AutoRestartRate         10/1h
UMask                   002
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes
Canonicalization        relaxed/simple
ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable
Mode                    sv
PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256
UserID                  opendkim:opendkim
Socket                  inet:12301@localhost
```
* ```sudo nano /etc/default/opendkim```
* ```SOCKET="inet:12301@localhost"```
* ```sudo nano /etc/postfix/main.cf```
```
milter_protocol = 2
milter_default_action = accept
```
```
smtpd_milters = unix:/spamass/spamass.sock, inet:localhost:12301
non_smtpd_milters = unix:/spamass/spamass.sock, inet:localhost:12301
```
```
smtpd_milters = inet:localhost:12301
non_smtpd_milters = inet:localhost:12301
```
* ```sudo mkdir /etc/opendkim```
* ```sudo mkdir /etc/opendkim/keys```
* ```sudo nano /etc/opendkim/TrustedHosts```
```
127.0.0.1
localhost
192.168.0.1/24

*.mail.l2-7.ephec-ti.be

#*.mail.l2-7.ephec-ti.be
#*.mail.l2-7.ephec-ti.be
```
* ```sudo nano /etc/opendkim/KeyTable```
```
mail._domainkey.mail.l2-7.ephec-ti.be mail.l2-7.ephec-ti.be:mail:/etc/opendkim/keys/mail.l2-7.ephec-ti.be/mail.private

#mail._domainkey.example.net example.net:mail:/etc/opendkim/keys/example.net/mail.private
#mail._domainkey.example.org example.org:mail:/etc/opendkim/keys/example.org/mail.private
```
* ```sudo nano /etc/opendkim/SigningTable```
```
*@mail.l2-7.ephec-ti.be mail._domainkey.mail.l2-7.ephec-ti.be

#*@example.net mail._domainkey.example.net
#*@example.org mail._domainkey.example.org
```
### Générer les clés
* ```cd /etc/opendkim/keys```
* ```sudo mkdir mail.l2-7.ephec-ti.be```
* ```cd mail.l2-7.ephec-ti.be```
* ```sudo opendkim-genkey -s mail -d mail.l2-7.ephec-ti.be```
* ```sudo chown opendkim:opendkim mail.private```

### Ajouter la clé publique au domaine DNS
* ```sudo nano -$ mail.txt```
* ```mail._domainkey IN TXT "v=DKIM1; k=rsa; p="clé publique" ; ----- DKIM key mail for mail.l2-7.ephec-ti.be```

* A copier dans la zone dns :  
```
Name: mail._domainkey.example.com.

Text: "v=DKIM1; k=rsa; p="clé publique"
```
* ```sudo service postfix restart```
* ```sudo service opendkim restart```

# DMARC

### Ajouter dans fichier de zone DNS 
```
;DMARC 
_dmarc TXT ( "v=DMARC1;p=quarantine;sp=quarantine;pct=100;adkim=r;aspf=r;fo=1;ri=86400;rua=mailto:dmarc@l2-7.ephec-ti.be;ruf=mailto:dmarc@l2-7.ephec-ti.be;rf=afrf" )
```
### Questions sur DMARC

**De quoi a-t-on besoin pour mettre en place DMARC ?**               

Si vous avez décidé de mettre en place un enregistrement DMARC, certaines conditions préalables doivent être remplies avant de passer à la mise en œuvre.

Vous devez avoir accès à votre console de gestion DNS
Assurez-vous de reconnaître tous vos expéditeurs de courriel autorisés
Publier un enregistrement SPF et/ou DKIM dans votre DNS

**Pouvez-vous configurer DMARC sans DKIM ou SPF ?**            

Non. Vous devez configurer l'un ou l'autre pour vous assurer que vos e-mails sont authentifiés. Vous pouvez choisir de configurer les deux, ce qui est l'approche recommandée pour une sécurité maximale, mais cela est totalement facultatif.

**A quoi sert l'installation de DMARC ?**                 

Une configuration DMARC peut être utile dans les situations suivantes :

Pour s'assurer que seuls les expéditeurs autorisés sont habilités à envoyer des e-mails au nom de votre domaine
Pour prévenir les attaques de phishing et d'usurpation de domaine direct par courrier électronique
Pour savoir qui envoie des e-mails en votre nom
Pour empêcher les messages indésirables d'atteindre vos destinataires
Améliorer l'efficacité des courriers électroniques légitimes

**Dois-je configurer DMARC ?**               

Lorsque vous demandez aux experts du secteur "Dois-je activer DMARC ?" la plupart répondent "Oui, vous devriez". La raison en est évidente si l'on considère la recrudescence des attaques de phishing et d'usurpation d'identité dans le cyberespace, ainsi que la quantité de données et d'informations qui sont perdues à cause de ces attaques. Les statistiques suscitent la peur en nous, nous amenant à nous demander quelle organisation sera la prochaine cible des escrocs.

90 % des attaques de phishing utilisent le courrier électronique comme vecteur, ce qui rend l'authentification du courrier électronique indispensable. Cela met instantanément DMARC au premier plan. La patience et la cohérence dans la configuration de DMARC peuvent réduire considérablement les attaques par usurpation.

Configuration manuelle de DMARC
Voici un exemple de la façon de configurer manuellement votre configuration DMARC :

Exemple d'enregistrement DMARC :

```v=DMARC1 ; p=rejet ; adkim=s ; aspf=s ; rua=mailto:mymail@domain.com ; ruf=mailto:mymail@domain.com ; pct=100 ; fo=0 ;```

Remarque : Au début de votre parcours d'authentification des e-mails, vous pouvez maintenir votre politique DMARC (p) à none au lieu de reject, pour surveiller votre flux d'e-mails et résoudre les problèmes avant de passer à une politique stricte.

**Quel est le meilleur paramètre DMARC ?**                   

Bien que le paramètre DMARC approprié dépende du degré d'application que vous souhaitez (la rigueur avec laquelle vous voulez que les destinataires traitent les courriels qui échouent à DMARC), le meilleur paramètre si vous voulez une protection maximale contre les attaques est p=reject (où p est le mécanisme utilisé pour spécifier votre politique d'enregistrement).

**Dois-je régler DMARC sur rejet ?**                 

Vous devez vous assurer que votre enregistrement DNS est correctement configuré, et que vos fournisseurs tiers sont alignés, avant de tirer parti d'une politique de rejet. Sinon, la livraison d'e-mails légitimes pourrait être bloquée.

