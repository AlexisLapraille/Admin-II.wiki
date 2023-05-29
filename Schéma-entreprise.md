# Schéma d'entreprise
![schéma réseau - Admin2](https://github.com/AlexisLapraille/Admin-II/assets/57446534/5bbe4472-83d7-410d-93f8-0dc4a7da607d)
[schéma réseau - Admin2.pdf](https://github.com/AlexisLapraille/Admin-II/files/11563602/schema.reseau.-.Admin2.pdf)


## Explication du schéma réseau : 


Nous avons 4 grandes zones,

1. La DMZ (zone démilitarisée) : C'est la zone la plus exposée de notre réseau, elle est accessible directement depuis l'extérieur. Il est primordial de ne mettre aucune données critiques dans cette zone (surtout pas la base de donnée!). Nous retrouvons dans cette zone trois service,

* Le soa externe, aussi appelé DNS publique, c'est le service DNS qui va résoudre les adresses IP des requêtes venant de l'extérieur mais aussi des requêtes allant vers l'extérieur depuis l'intérieur de l'entreprise. (essentiels pour les service mail et web publique).
* Le service mail, C'est lui qui est en charge du transfert des messages d'un serveur mail à un autre et doit pouvoir être joignable depuis l'extérieur (internet) et depuis le réseau intranet. L'échange d'emails au sein de l'entreprise passe directement par lui.
* Le web externe ou web publique, C'est un serveur web qui va stocker les fichiers qui composent les sites web de l'entreprise, c'est aussi un serveur http capable de comprendre le système d'URLs ainsi que le protocole http. Nos sites porteront les noms suivant, b2b.l2-7.ephec-ti.be (site de vendeur à vendeur) et www.l2-7.ephec-ti.be (le site vitrine).

2. Secured Zone : C'est la zone dédiée aux composants critiques de l'entreprise, toutes les données sensibles de celle-ci y sont stockées:

* Le resolveur et le soa interne, qui vont faire office d'aiguillage en interne pour que les différents services puissent se joindre et fonctionner correctement.
* Le web interne, qui va lui faire office d'ERP, il est donc primordiale qu'il soit accessible que depuis l'intérieur de l'entreprise.

3. LAN Zone : C'est la zone réservée aux utilisateurs
4. Zone Base de Donnée : C'est une zone a part entière pour préserver au maximum la sécurité des données en isolant celle-ci et en mettant en place un système d'accès très strict.

Il y a aussi 2 firewalls :  

1. Le premier pare-feu gère le trafic entrant provenant d'Internet. 
2. Le second s'occupe de la partie locale de l'entreprise. Cette configuration permet d'éviter de faire passer les requêtes internes par le pare-feu exposé à Internet.
