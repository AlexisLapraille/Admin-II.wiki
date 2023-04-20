# Analyse
## Besoins techniques
Le projet nécessite un hébergement cloud afin de pouvoir proposer ses différents services à distance. De plus, cet hébergement cloud devra être flexible afin de migrer facilement en cas de changement de fournisseur (éviter le Vendor Lock-in).
Ce service proposera donc un accès sécurisé, grâce au protocole HTTPS, aux différentes fonctionnalités logées dans les containers Docker.


## Caas ou VPS ?

### Caas ?
Les conteneurs en tant que service (CaaS) sont un service cloud qui permet la gestion et le déploiement des applications au moyen d'une abstraction basée sur les conteneurs. Il est possible de déployer le CaaS sur site ou dans un cloud.

Le fournisseur met à disposition le framework, ou la plateforme d'orchestration, qui permet de déployer et gérer les conteneurs. C'est cette orchestration qui permet l'automatisation des fonctions informatiques clés.

Le CaaS aide surtout les développeurs à créer des applications conteneurisées plus sécurisées et évolutives. Les utilisateurs peuvent acheter uniquement les ressources nécessaires (capacités de planification, équilibrage de charge, etc.), et ainsi économiser et gagner en efficacité.

Les conteneurs créent des environnements cohérents dans lesquels vous pouvez développer et fournir rapidement des applications qui s'exécutent partout.

### VPS ?
Un VPS, de l’anglais virtual private server, en français serveur dédié virtuel ou plus simplement serveur virtuel, est un modèle répandu d’hébergement qui fait partie de la catégorie de service IaaS (Infrastructure as a Service) délivré par les nombreux fournisseurs d’accès Internet. On peut définir un VPS comme une machine virtuelle (en anglais virtual machine, VM en abrégé), qui emploie les ressources d’un serveur physique et offre aux utilisateurs les mêmes fonctionnalités qu’un serveur dédié classique. Ainsi un VPS représente le même concept qu’un VDS (en anglais virtual dedicated server).


### Le versus

#### Caractéristiques :

Un VPS est une machine virtuelle créée sur un serveur physique partagé, qui est dédiée à l'hébergement d'applications web. Le serveur VPS peut être configuré pour répondre aux besoins spécifiques de l'application, et l'utilisateur a un accès complet à la machine virtuelle pour installer des logiciels, configurer les paramètres du serveur, etc.
CaaS, d'autre part, est un modèle d'hébergement basé sur le cloud où le contenu d'une application est stocké dans un référentiel centralisé, accessible via une API. L'application elle-même est hébergée sur des serveurs tiers, qui sont gérés par le fournisseur CaaS.

Avantages : 
Les VPS offrent une grande flexibilité en termes de personnalisation et de configuration du serveur pour répondre aux besoins spécifiques de l'application. L'utilisateur a un accès complet à la machine virtuelle et peut configurer le serveur comme il le souhaite.
CaaS offre une grande facilité de déploiement et de gestion de l'application, car l'utilisateur n'a pas besoin de gérer l'infrastructure sous-jacente. Tout est géré par le fournisseur CaaS, y compris la gestion de l'application, les mises à jour de sécurité, les sauvegardes, etc.

Inconvénients :
Les VPS sont plus difficiles à gérer et à maintenir que CaaS, car l'utilisateur est responsable de la configuration et de la gestion du serveur. Cela peut nécessiter des compétences techniques avancées.
CaaS peut être plus coûteux que VPS, car le fournisseur CaaS gère l'infrastructure sous-jacente et facture des frais pour cela. De plus, les options de personnalisation peuvent être limitées avec CaaS.
Conclusion :

En fin de compte, le choix entre un VPS et CaaS dépendra des besoins spécifiques de l'application et de l'expérience technique de l'utilisateur. Si l'utilisateur a les compétences techniques nécessaires pour configurer et gérer un serveur, et a besoin d'une grande flexibilité dans la personnalisation de l'application, un VPS peut être la meilleure option. Si l'utilisateur préfère une solution de déploiement facile à gérer, avec une grande fiabilité et une maintenance automatisée, CaaS peut être une meilleure option.

![Capture d'écran 2023-04-18 142755](https://user-images.githubusercontent.com/57446534/232777268-8fedfb09-fd06-4c28-b34c-47639080f0b0.png)

### VPS provider
![Capture d'écran 2023-04-18 143043](https://user-images.githubusercontent.com/57446534/232778016-f0876ab5-b0a2-4f28-b3b0-da837c2e6899.png)

Ses forces : 
* Des prix imbattables
* Multitude d’offres et de types d’hébergements
* Réactivité du service client
* Uptime irréprochable
* Datacenter en France (Paris)
* Nom de domaine et certificat SSL offerts
* Excellentes vitesses

Ses faiblesses : 
* Quelques erreurs de traduction au niveau de l’interface d’administration
* Pas de support client via téléphone

![Capture d'écran 2023-04-18 143052](https://user-images.githubusercontent.com/57446534/232778023-6e572454-f57d-46b0-a1dd-6e85e11970cb.png)
Ses forces : 
* Support client réactif et joignable par téléphone
* Excellents temps de chargement et vitesses
* Très bonne offre d’hébergement gratuit
* Création/Configuration de site assistée (pour WordPress, Joomla, Drupal, PrestaShop,…)
* Option AutoPeakPower sur l’hébergement HybridCloud
* Garantie satisfait ou remboursé de 14 jours

Ses faiblesses : 
* Pas les tarifs les moins chers
* Deux types d’hébergement web disponibles

![Capture d'écran 2023-04-18 143059](https://user-images.githubusercontent.com/57446534/232778025-4fac5ea0-0430-49ad-a4ef-d46d269d2bda.png)
![Capture d'écran 2023-04-18 143106](https://user-images.githubusercontent.com/57446534/232778027-f0f274b6-445a-4c1e-ad6c-aa68199ab3d5.png)
![Capture d'écran 2023-04-18 143113](https://user-images.githubusercontent.com/57446534/232778029-cbdfca58-4470-4239-8f47-4ef5373fc467.png)
### Caas provider


#### Source : 
- https://www.ionos.fr/digitalguide/serveur/know-how/caas-comparaison-des-offres-de-container-as-a-service/
- https://www.redhat.com/fr/topics/cloud-computing/what-is-caas
- https://www.ionos.fr/digitalguide/serveur/know-how/quest-ce-quun-vps-virtual-private-server/
- https://www.redhat.com/en/topics/cloud-computing/iaas-vs-paas-vs-saas?sc_cid=7013a000002pgRPAAY
- https://www.presse-citron.net/hebergeur/vps/#:~:text=Si%20vous%20%C3%AAtes%20%C3%A0%20la,entre%20performances%20et%20prix%20bas.











