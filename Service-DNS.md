# Besoins techniques

Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web mises en ligne par la société. Le client demande aussi que les employés puissent accéder à leur adresse de courrier électronique peu importe où ces employés se trouvent. Pour répondre aux besoins du client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone tl2-2.ephec-ti.be. . Ce serveur devra être accessible depuis internet.

Pour ce faire, il faut : 
* Un serveur disposant d'une connection à internet,
* Un logiciel DNS

# Solutions Disponibles

La solution serait de mettre en place un logiciel pouvant répondre à des requêtes DNS sur sa zone, le logiciel devra être installé sur un serveur ayant accès à internet. Ce logiciel, tournant sur le serveur web de la société, contiendra les ressources DNS pour les serveurs web, mail et VoIP de la société WoodyToys. Plusieurs logiciel pour le DNS sont disponibles : Bind, PowerDNS, djbDNS, ...

![Capture d'écran 2023-04-18 145527](https://user-images.githubusercontent.com/57446534/232784070-da513787-f287-4ae5-a495-81751689a813.png)