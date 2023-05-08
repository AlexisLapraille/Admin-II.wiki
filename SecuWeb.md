# Analyse de la sécurité
## Risques et Vulnérabilités 
- `Attaques DOS`, Denial Of Service Attack : Il y a plusieurs sortes d'attaques DOS comme la **surcharge de la structure des documents** en créant une arborescence infinie ou en créant des valeurs incorrectes, la **surcharge de la taille du document** ce qui va provoquer une consommation de mémoire trop importante, et la **replay attack** qui est basée sur un envoi de requêtes à répétition dans de petites intervalles de temps ce qui peut mener à une surcharge du service

- `SQL Injections` : Type de stratégie que les pirates peuvent utiliser pour s'approprier les codes du site web d'une victime. Le but étant d'injecter le codes SQL de la victime dans son propre flux de données, ils modifient donc les demandes SQL. Ils ne peuvent pas avoir l'accès direct à la base de données mais ils peuvent faire des requêtes sur le serveur web et serveur va donc faire des requêtes à la base de données. C'est grâce çà cela qu'ils peuvent donner de mauvaises informations au serveur web et au serveur SQL, pour enfin obtenir des informations depuis la base de données.

- `Contrôle d'accès cassé` : Le contrôle d'accès sert à gérer l'accès à certains contenus en fonction de l'utilité. Le problème est qu'il faut mettre en place un mécanisme de contrôle d'accès fiable car cela pourrait entrainer des failles de sécurité que les pirates informatiques peuvent exploiter, jusqu'à prendre en charge l'administration du site web.

- `Vol des sessions` : Le danger principal repose sur le fait que l'échange entre le client et le fournisseur ne soit pas crypté. Le risques est donc que la personne qui "écoute" peut facilement intercepter les informations et se faire passer pour le client.
- `Mauvaises configurations de sécurité` : 

Sécurité Une mauvaise configuration survient lorsque les paramètres de sécurité sont définis, mis en œuvre et conservés par défaut. Une bonne sécurité nécessite une configuration sécurisée définie et déployée pour l’application, le serveur Web, le serveur de base de données et la plate-forme. Il est également important que le logiciel soit à jour.

Mauvaise configuration du serveur ou de l’application Web entraînant diverses failles:

1. Débogage activé.
1. Autorisations de dossier incorrectes.
1. Utilisation de comptes ou de mots de passe par défaut.
1. Pages de configuration / configuration activées.

- `Utilisation de composants avec des vulnérabilités connues` : 

De nos jours, même les sites Web simples tels que les blogs personnels ont beaucoup de   dépendances .

Nous pouvons tous convenir que le fait de ne pas mettre à jour tous les logiciels du backend et du front-end d’un site Web entraînera sans aucun doute de lourdes menaces pour la sécurité, le plus tôt possible.

Par exemple, notre   rapport de site Web piraté pour 2017   a une section dédiée autour des CMS obsolètes. Ce rapport montre qu’au moment de l’infection:

3% des sites Web WordPress étaient obsolètes;
8% de Joomla!les sites Web étaient obsolètes;
3% des sites Web Drupal étaient obsolètes;
3% dessites Web Magento étaient obsolètes.
## Contre-mesures possibles
- Mettre en place un échange crypté entre client et web service (HTTPS).

- Désactiver le support HTTP TRACE (HTPP requests/responses) sur les serveurs web et supprimer la prise en charge de HTTP TRACE sur les serveurs web.

- Mécanisme de contrôle d'accès fiable.

- Mettre les informations dans un flux de données empêchant les pirates de contourner la sécurité.

- Mettre à jour régulièrement le logiciel

## Contre-mesures mise en place et justifications    
### 1. HTTPS

Le HTTPS a pour but d’empêcher l’interception de communications entre votre site et vos utilisateurs. Sans lui l’écoute de ces échanges est possible et, plus grave, les données interceptées peuvent être utilisées par des tiers à des fins non consenties. 

L'utilisation de l'HTTPS va donc être indispensable. Il va falloir générer et renouveler régulièrement le certificat SSL. Le certificat active le "https" afin d'assurer une connexion sécurisée entre le serveur web et le navigateur.

### 2. Interdire l'accès aux non-humains

L'accès au site par des entités non humaines sera interdit pour bloquer les attaques possibles. Il sera effectuer par le fichier de configuration de bind. Il renverra le code erreur au client (ici non humain).

### 3. Sécuriser les dossiers du site web

Les dossiers web seront accessibles seulement aux utilisateurs concernés. Cela renforcera la sécurité des configurations du serveur web.

### 4. Sécuriser l'accès à la base de données

Pour éviter des injections SQL, les accès à la base de données se fera par des paramètres. Cela se fera avec la fonction `bind_params`. Cette fonction permet de rajouter des paramètres à des scripts SQL. Ce qui rend l'injection SQL plus compliquée.



https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-20-04-fr

###### Les [sources](https://github.com/AlexisLapraille/projet_admin_II/wiki/Bibliographie#s%C3%A9curit%C3%A9) pour cette page.