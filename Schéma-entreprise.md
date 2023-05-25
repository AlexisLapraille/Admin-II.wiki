# Schéma d'entreprise
![schéma réseau - Admin2](https://github.com/AlexisLapraille/Admin-II/assets/57446534/5bbe4472-83d7-410d-93f8-0dc4a7da607d)
[schéma réseau - Admin2.pdf](https://github.com/AlexisLapraille/Admin-II/files/11563602/schema.reseau.-.Admin2.pdf)


## Explication du schéma réseau : 


Nous avons 4 grandes zones,

1. La DMZ (zone démilitarisée) : C'est la zone la plus exposée de notre réseau, elle est accessible directement depuis l'extérieur. Il est primordial de ne mettre aucune données critiques dans cette zone (surtout pas la base de donnée!). Nous retrouvons dans cette zone trois service,

* Le soa externe, aussi appelé DNS publique, c'est le service DNS qui va résoudre les adresses IP des requêtes venant de l'extérieur mais aussi des requêtes allant vers l'extérieur depuis l'intérieur de l'entreprise. (essentiels pour les service mail et web publique).
* Le service mail,
* Le web externe ou web publique, 

2. Secured Zone : 
3. LAN Zone : 
4. Zone Base de Donnée : 

Il y a aussi 2 firewalls :  

1. Le premier pare-feu gère le trafic entrant provenant d'Internet. 
2. Le second s'occupe de la partie locale de l'entreprise. Cette configuration permet d'éviter de faire passer les requêtes internes par le pare-feu exposé à Internet.

D.M.Z. : zone démilitarisée, qui est un sous-réseau distinct et isolé du réseau local ainsi que d'Internet par un pare-feu. L'objectif de cette zone intermédiaire est de sécuriser le réseau interne de Woodytoys tout en étant exposée à Internet. Ce sous-réseau abrite les machines qui peuvent être accessibles depuis Internet mais qui n'ont pas besoin d'accéder au réseau local de l'entreprise. Ainsi, la zone DMZ permet de renforcer la sécurité en séparant les ressources exposées de celles du réseau local.
Trusted Zone : Zone dédiée aux serveurs internes de l'entreprise, elle est conçue pour abriter les ressources sensibles et importantes qui nécessitent un niveau élevé de confiance et de sécurité.
Zone DB : Cette zone abrite la base de données. En plaçant celle-ci dans une zone séparée, cela permet de renforcer la sécurité en isolant les données sensibles et de mettre en place des contrôles d'accès stricts.
L'ensemble des VLANs pour les employés : Ce sont les différents sous-réseaux composant l'entreprise Woodytoys.