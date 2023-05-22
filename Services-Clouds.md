# Analyse
## Besoins techniques
Le projet nécessite un hébergement cloud afin d'être accessible à distance. De plus, cet hébergement cloud devra être flexible et permettre une migration facile en cas de changement de fournisseur (éviter le Vendor Lock-in).
Ce service proposera donc un accès sécurisé et donc la mise en place de toutes les fonctionnalités nécessaire pour éviter les failles de sécurité.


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
https://user-images.githubusercontent.com/57446534/232777268-8fedfb09-fd06-4c28-b34c-47639080f0b0.png

### VPS provider
![Capture d'écran 2023-04-18 143043](https://user-images.githubusercontent.com/57446534/232778016-f0876ab5-b0a2-4f28-b3b0-da837c2e6899.png)[6]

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
Ses forces : [6]
* Support client réactif et joignable par téléphone
* Excellents temps de chargement et vitesses
* Très bonne offre d’hébergement gratuit
* Création/Configuration de site assistée (pour WordPress, Joomla, Drupal, PrestaShop,…)
* Option AutoPeakPower sur l’hébergement HybridCloud
* Garantie satisfait ou remboursé de 14 jours

Ses faiblesses : 
* Pas les tarifs les moins chers
* Deux types d’hébergement web disponibles

Et bien d'autre.

## Caas provider: [1]
Voici les meilleurs fournisseurs de services CaaS (Container as a Service) :

### 1) AWS Container Service
Amazon ECS est considéré comme l'un des services de conteneurs les plus fiables et sécurisés lancé en 2015. C'est un service de conteneur entièrement géré adapté aux applications critiques et aux données sensibles.

Principales fonctionnalités
- L'option serverless : ECS utilise AWS Fargate pour fournir ceci. Ainsi, les utilisateurs n'ont pas besoin de gérer les tâches liées au serveur ou à l'infrastructure en utilisant cette option.
- Le service de conteneurs AWS est très fiable grâce à ses 77 zones de disponibilité réparties dans 24 régions différentes.
- Le traitement par lots : Pour de meilleures performances, vous pouvez exécuter des charges de travail parallèles. AWS Batch vous le permet.

### 2) Google Container Engine
Google Cloud Engine est considéré comme l'une des meilleures options pour déployer et exécuter vos applications en termes de fournisseurs de services CaaS. Il vous permet d'exécuter facilement vos applications à l'aide de cette solution de conteneur en tant que service, de manière fiable à partir d'un seul environnement informatique.

Principales fonctionnalités
- Un mode Autopilot : Laissez Google gérer toutes les tâches liées au serveur et à l'infrastructure sous-jacente. Vous n'avez pas à vous soucier des tâches liées à l'infrastructure. Au lieu de cela, vous pouvez vous concentrer sur la programmation pendant que Google maximise l'efficacité opérationnelle et les performances.
- Une scalabilité automatique : Le moteur de conteneur Google s'adapte automatiquement en fonction de l'utilisation du CPU ou des métriques personnalisées. Il analyse en continu l'utilisation du CPU et de la mémoire et les ajuste en réponse pour maintenir de meilleures performances.
- Un tableau de bord intégré : Google Container Engine propose un tableau de bord permettant de visualiser, gérer et supprimer des ressources dans les clusters.

### 3) IBM Kubernetes Service
IBM Kubernetes Service est l'une des meilleures plateformes de conteneurs en tant que service où vous pouvez déployer et gérer votre application sur des clusters distribués. 

Principales fonctionnalités
- La journalisation et le monitoring : IBM Kubernetes Service fournit un service de journalisation et de surveillance pour suivre les performances des clusters et des conteneurs.
- Des conteneurs auto-guérissants : Avec cette plateforme CaaS, vous pouvez configurer un cluster Kubernetes personnalisé qui s'adapte automatiquement. Il se rétablit également automatiquement selon les politiques définies.
- Des clusters sécurisés : Les clusters fournis par cette plateforme CaaS sont sécurisés grâce à l'isolement des ressources de calcul.

# Comparaison des Caas provider 
# Critère de sélection

| Critère                                                       | Amazon EC2 Container Service (ECS) | Google Container Engine (GKE) | Microsoft Azure Container Service (ACS) | IONOS Container Cluster |
|---------------------------------------------------------------|-----------------------------------|-------------------------------|-----------------------------------------|-------------------------|
| General Availability (GA)                                      | Avril 2015                        | Août 2015                    | Avril 2016                              | Janvier 2018            |
| Base technique (performance)                                   | Instances EC2                     | Nouds et clusters de Google Compute Engine (GCE) | Machines virtuelles et groupes d’échelles pour les machines virtuelles | VM de la plateforme IONOS laaS |
| Mémoire des objets                                             | Amazon S3 (Simple Storage Service) | Google Cloud Storage         | Blob Storage                            | Non                     |
| Outil standard pour l'orchestration                            | Outil de gestion propriétaire     | Kubernetes                   | Outils open source au choix :           | Kubernetes              |
|                                                                 |                                   |                               | - Mesosphere DC/OS                     |                         |
|                                                                 |                                   |                               | - Docker Swarm                          |                         |
|                                                                 |                                   |                               | - Kubernetes                            |                         |
| Administration de la plateforme de conteneurs                  | ECS-GUI et CLI                    | Gestion de clusters via Google Cloud | Gestion des conteneurs via le tableau de bord de Kubernetes | Gestion des clusters via Azure | Gestion des conteneurs via Docker-Tools | Via IONOS Cloud Panel |
| Formats de conteneurs pour les systèmes de production          | Docker-Container                  | Docker-Container             | Docker-Container                        | Docker Container         |
| Fonctions réseau                                               | Un Overlay-Networking via libnetwork n’est pas pris en charge | Réseau basé sur Kubernetes | Overlay-Networking via libnetwork et Container Network Model (CNM) | Réseau sur la base de Kubernetes |
| Intégration avec des systèmes de stockage externes             | Assistance Docker-Volume (avec des pilotes limités) | Kubernetes Persistent Volume | Docker Volume Driver via Azure File Storage | Kubernetes Cloud Backup |
| Registry                                                       | Docker Registry                   | Amazon EC2 Container Registry | Docker Registry                         | Google Container Registry | Docker Registry          | Azure Container Registry | Docker Registry         |
| Gestion des identités et des accès                             | Oui                               | Oui                           | Oui                                     | Non                     |
| Prise en charge Cloud hybride                                  | Non                               | Oui                           | Oui                                     | Oui                     |
| Enregistrement et surveillance                                 | Oui                               | Oui                           | Oui                                     | Oui                     |
| Mise à l'échelle automatique                                   | Oui                               | Oui                           | Oui                                     | Oui                     |
| Intégration avec d'autres services Cloud                       | Elastic Load Balancing            | Elastic Block Store           | Virtual Private Cloud                   | AWS IAM                 |
|                                                                 | AWS CloudTrail                    | AWS CloudFormation            | Cloud IAM                               | Stackdriver Monitoring   |
|                                                                 |                                   |                               | Stackdriver Logging                     | Stackdriver Logging      |
|                                                                 |                                   |                               | Container Builder                       | Container Builder        |
|                                                                 |                                   |                               | Azure-Portal                            | Azure-Portal            |
|                                                                 |                                   |                               | Azure Resource Manager (ARM)            | Azure Resource Manager (ARM) |
|                                                                 |                                   |                               | Azure Active Directory                  | Azure Active Directory   |
|                                                                 |                                   |                               | Azure Stack                             | Azure Stack              |
|                                                                


# Comment choisir ?
Et bien, pour être honnête, plusieurs solutions semblent tout à fait viables. Cependant, au cours du projet, de nombreux problèmes sont survenus pour les groupes utilisant Azure, une solution CaaS. Que ce soit en raison d'une adresse IP publique instable ou de l'ouverture compromise de certains ports.

Pour ma part, j'ai opté pour la solution VPS, qui me permet de gérer en profondeur et d'interagir directement avec le système d'exploitation, ce qui me permet d'y voir plus clair. J'ai d'ailleurs eu l'occasion par le passé de configurer un VPS.

Plus précisément, j'ai choisi un VPS OVH qui, en termes de tarification, est tout à fait abordable. Le rapport qualité-prix est très bon. Je paie actuellement 4,99€ par mois pour un VPS avec 4 Go de RAM et 40 Go d'espace disque.


#### Source : 
- [1] Jessica Clark, https://blog.back4app.com/caas-providers/, ?/?/?, consulté le 20/05/2023
- [2] ?. ?, Container-as-a-Service : comparaison des offres CaaS, https://www.ionos.fr/digitalguide/serveur/know-how/caas-comparaison-des-offres-de-container-as-a-service/, 24/06/2019, consulté le 20/05/2023
- [3] https://www.redhat.com/fr/topics/cloud-computing/what-is-caas
- [4] https://www.ionos.fr/digitalguide/serveur/know-how/quest-ce-quun-vps-virtual-private-server/
- [5] https://www.redhat.com/en/topics/cloud-computing/iaas-vs-paas-vs-saas?sc_cid=7013a000002pgRPAAY
- [6] ?. ?, Hébergement VPS : quel est le meilleur choix ? (2023), https://www.presse-citron.net/hebergeur/vps/#:~:text=Si%20vous%20%C3%AAtes%20%C3%A0%20la,entre%20performances%20et%20prix%20bas, ?/?/?, consulté le 20/05/2023











