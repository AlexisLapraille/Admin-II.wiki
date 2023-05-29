![Schéma réseau - Admin2 (Docker)](https://github.com/AlexisLapraille/Admin-II/assets/57446534/db976b6d-85b5-411c-813f-6e6f66a63235)
[Schéma réseau - Admin2 (Docker) (1).pdf](https://github.com/AlexisLapraille/Admin-II/files/11563912/Schema.reseau.-.Admin2.Docker.1.pdf)

# Explications
Dans ce schéma docker, dans une optique de sécurité, les conteneurs sont isolés les uns des autres et regroupés dans des sous-réseaux séparés.

## Il y a 4 grandes zones :

### 1. La DMZ :
* Un conteneur mail et ses volumes, cela permet de stocker les informations des utilisateurs, ainsi que les données spécifiques au service de messagerie et de permettre la persistance des données lors de crashs ou reboot du conteneur.
* Un conteneur SOA externe, contenant les systèmes et configurations nécessaires à la mise en place du service Dns externe sur le vps.
* Un conteneur web externe, contenant les systèmes et configurations nécessaires à la mise en place du service Web et donc des pages virtuelles apache comme www.l2-7.ephec-ti.be et www.l2-7.ephec-ti.be accessible depuis l'extérieur.
### 2. La Secured Zone :
* Un conteneur erp (web interne), c'est le web interne, qui va lui faire office d'ERP, il est donc primordiale qu'il soit accessible que depuis l'intérieur de l'entreprise.
* Un conteneur SOA interne et le resolveur interne, contenant les systèmes et configurations nécessaires à la mise en place du service Dns interne sur le vps.
### 3. La zone Database :
Un conteneur hébergeant la db avec ses volumes qui vont stocker les données essentielles aux différents services et utilisateurs et de nouveau garantir la persistance des données.
### 4. La zone utilisateur (LAN):
C'est la zone qui va regrouper les différents utilisateurs de l'entreprise woodytoys, chacun hébergés sur un conteneur différent.
