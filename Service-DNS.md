# Besoins techniques

Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web mis en ligne par la société. Le client demande aussi que les employés puissent accéder à leur adresse de courrier électronique peu importe où ces employés se trouvent. Pour répondre aux besoins du client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone tl2-7.ephec-ti.be. . Ce serveur devra être accessible depuis internet.

Pour ce faire, il faut : 
* Un serveur disposant d'une connexion à internet,
* Un logiciel DNS

# Solutions Disponibles

La solution serait de mettre en place un logiciel pouvant répondre à des requêtes DNS sur sa zone, le logiciel devra être installé sur un serveur ayant accès à internet. Ce logiciel, tournant sur le serveur web de la société, contiendra les ressources DNS pour les serveurs web, et mail de la société WoodyToys. Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...


# Comparatif
![Capture d'écran 2023-04-18 145527](https://user-images.githubusercontent.com/57446534/232784070-da513787-f287-4ae5-a495-81751689a813.png)

# Choix Final
J'ai opté pour la solution Bind. J'ai choisi bind car il propose une large gamme de fonctionnalités pour le DNS.

Le point fort de Bind par rapport à PowerDNS est qu’il est utilisée par énormément de gens. Ceci présente d’abord un avantage au niveau de la documentation et de l’aide en ligne ce qui fait une grosse différence lors d’un dépannage.
Un autre avantage est que, grâce aux nombreux utilisateurs de Bind, un but, dans le domaine de la sécurité ou autre, est très vite communiqué et résolu grâce aux mises à jour fréquentes de Bind.
Enfin, bind est un logiciel développé à long terme qui est donc mature et stable ce qui rend les bugs du logiciel Bind très rares.

# Étapes de la configuration
* Identifier les différentes machines dont le nom doit être traduit ainsi que rechercher leurs adresses IP,
* Installation d'un serveur Bind
* Création du fichier de zone pour la zone du NS,
* Communiquer la configuration pour la délégation à l'administrateur de la zone parente,
* Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53.
* Sécuriser l'accès au serveur,
* Communication à l'hébergeur de la zone parent le record ressource du serveur NS.