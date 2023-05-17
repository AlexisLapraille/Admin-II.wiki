# Sécurité Web

## Biens à protéger:

### Infrastructure du serveur web:
L'infrastructure du serveur web est un bien crucial à protéger. Cela comprend les serveurs physiques (OVH pour ma part), les composants matériels, le système d'exploitation, les services réseau et les bdd. Les principales menaces qui pèsent sur l'infrastructure du serveur web sont les attaques de type DDoS, les intrusions physiques dans les centres de données, les défaillances matérielles, les erreurs de configuration et les vulnérabilités logicielles.
Dans notre cas, le conteneur docker qui contient les pages web est l'élément central à protéger en ce qui concerne le web.

### Données sensibles des utilisateurs:
Les données sensibles des utilisateurs font référence à toutes les informations personnelles identifiables collectées et traitées par le site web, telles que les noms, adresses, adresses e-mail, numéros de téléphone, informations financières, etc. Ces données sont particulièrement vulnérables aux menaces de vol, d'accès non autorisé, de divulgation, de modification ou de destruction. Les attaquants peuvent exploiter les vulnérabilités dans les applications web pour accéder aux données des utilisateurs ou utiliser des techniques d'ingénierie sociale pour obtenir des informations confidentielles.

### Réputation de l'entreprise:
La réputation de l'entreprise est un bien immatériel essentiel à protéger. Une atteinte à la réputation peut résulter d'une violation de données, d'une indisponibilité prolongée du site web, de contenus inappropriés ou offensants, de défaillances de sécurité et encore bien d'autre. Les attaques visant à compromettre la réputation de l'entreprise peuvent provenir d'acteurs malveillants, de concurrents ou même d'erreurs internes. Une mauvaise réputation peut entraîner une perte de confiance des utilisateurs, une baisse de la fréquentation du site web, une diminution des ventes et des partenariats commerciaux, et des conséquences financières et juridiques négatives.

## Vulnérabilités : 

### Faible gestion des accès et des permissions:
Une gestion inadéquate des accès et des permissions peut créer des vulnérabilités majeures dans la sécurité d'un site web. Cela peut inclure l'attribution de privilèges excessifs à certains utilisateurs, des politiques de mots de passe faibles, l'absence de rotation régulière des mots de passe, des comptes d'utilisateurs inactifs non désactivés. Ces vulnérabilités peuvent être exploitées par des attaquants pour accéder à des zones sensibles du site web, compromettre des comptes d'utilisateurs, voler des informations confidentielles ou causer des dommages au système.

### Manque de sécurité dans le code source:
Les vulnérabilités présentes dans le code source du site web peuvent être exploitées pour compromettre la sécurité du site et accéder aux données sensibles. Les erreurs de programmation telles que les failles d'injection SQL, les scripts non sécurisés, les vulnérabilités XSS (Cross-Site Scripting), les problèmes de validation des entrées, etc., peuvent permettre aux attaquants d'exécuter du code malveillant sur le serveur ou de manipuler les données du site web. Ces vulnérabilités peuvent être exploitées pour voler des données, diffuser des logiciels malveillants ou perturber le fonctionnement normal du site.

### Configuration incorrecte du serveur web:
Une configuration incorrecte du serveur web peut créer des vulnérabilités importantes. Cela peut inclure des paramètres de sécurité inappropriés, des services ou des ports ouverts inutilement, des erreurs de configuration SSL/TLS, l'absence de listes de contrôle d'accès. Ces vulnérabilités peuvent être exploitées pour lancer des attaques en brute force, accéder à des ressources restreintes, intercepter ou falsifier des communications sécurisées. Une configuration appropriée du serveur web est essentielle pour réduire les risques et protéger le site contre les attaques potentielles.

## Menaces : 

### Attaques par injection (injections SQL, XSS):
Les attaques par injection, telles que les injections SQL et XSS, sont des menaces courantes pour les sites web en général. Les injections SQL exploitent les vulnérabilités dans les requêtes SQL pour accéder, modifier ou supprimer des données dans la base de données. Les injections XSS, quant à elles, permettent l'exécution de scripts malveillants côté client, ce qui peut entraîner le vol de sessions utilisateur, la redirection vers des sites malveillants ou la modification du contenu du site. Ces attaques peuvent compromettre la confidentialité et l'intégrité des données, ainsi que la disponibilité du site.

### Attaques de déni de service distribué (DDoS):
Les attaques DDoS sont une menace majeure. Elles consistent à inonde
r le site avec un trafic excessif provenant de multiples sources, dans le but de rendre le site indisponible aux utilisateurs légitimes. Les attaques DDoS peuvent épuiser les ressources du serveur, comme la bande passante, le processeur ou la mémoire, et entraîner une interruption des services. Cela peut avoir un impact significatif sur la disponibilité du site web.
![ddos-cyberguerre](https://github.com/AlexisLapraille/Admin-II/assets/57446534/dcf8d276-68d9-47e3-897a-ab30ea94278a)
(_https://www.google.com/search?q=image+ddos&sxsrf=APwXEdeF3_9Gco7TtS661xEGb2Q9pFoHmA:1684242234003&source=lnms&tbm=isch&sa=X&ved=2ahUKEwia4Mqg8_n-AhXnVqQEHQpJC1oQ_AUoAXoECAMQAw&biw=767&bih=740&dpr=1.25#imgrc=zzUwEWukCMmdSM_)

### Vol de données sensibles:
Le vol de données sensibles est une menace grave. Les attaquants peuvent exploiter les vulnérabilités du site pour accéder aux données sensibles des utilisateurs, telles que les informations personnelles, les identifiants de connexion et les données financières. Ces informations peuvent être utilisées à des fins de fraude, d'usurpation d'identité ou de compromission de la vie privée des utilisateurs. Le vol de données peut également entraîner des conséquences juridiques et réglementaires pour l'entreprise responsable du site.

### Altération du contenu du site web:
Les attaquants peuvent exploiter les vulnérabilités du site pour modifier le contenu affiché, insérer des liens malveillants et diffuser des annonces frauduleuses. Cela peut entraîner des conséquences graves comme des problèmes juridiques, une baisse du classement dans les moteurs de recherche et des dommages à la réputation de l'entreprise.


| Menace                                 | Probabilité | Impact | Estimation du risque |
|----------------------------------------|-------------|--------|----------------------|
| Attaques par injection                  | Moyenne     | Fort   | Élevé                |
| Attaques de déni de service distribué   | Moyenne     | Élevé  | Élevé                |
| Vol de données sensibles                | Moyenne     | Fort   | Élevé                |
| Altération du contenu du site web        | Faible      | Moyen  | Moyen           |

![600px-Attack_techniques](https://user-images.githubusercontent.com/57446534/236768025-ac900556-7742-4045-adc7-4a9bff951d39.png)
(_https://www.google.com/search?q=attack+techniques+october+2014&&tbm=isch&ved=2ahUKEwiyhpXr8_n-AhWLnCcCHcC6Ae0Q2-cCegQIABAA&oq=attack+techniques+october+2014&gs_lcp=CgNpbWcQA1AAWABgqAVoAHAAeACAAVmIAVmSAQExmAEAqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=1n9jZLLDGIu5nsEPwPWG6A4&bih=740&biw=767#imgrc=rFFrlqXUE6ZwtM_)
![15871](https://user-images.githubusercontent.com/57446534/236768357-244ec7e5-44a0-4161-bad1-63cc5a4bef20.jpg)
(_https://www.google.com/search?q=les+cyber+attaques+les+plus+courantes+contre+les+entreprises&sxsrf=APwXEdfgimlQmzNjktI6SQ2coDvXIYbMRA:1684242556911&source=lnms&tbm=isch&sa=X&ved=2ahUKEwj7rse69Pn-AhU7VKQEHd6iAXYQ_AUoAnoECAEQBA&biw=767&bih=740&dpr=1.25#imgrc=7c_WoVbYTDkgjM_)

## Contre Mesures : 

### Mesures pour attaques par injection
* Mettre en place une validation stricte des champs d'entrée en utilisant des filtres et des validations appropriées pour empêcher les injections SQL et XSS.
* Utiliser des requêtes préparées pour les interactions avec la base de données, ce qui permet de séparer les données des instructions SQL.
* Limiter les privilèges de la base de données pour minimiser les dommages potentiels en cas de compromission.
* Utiliser un organisme tel que Cloudflare

### Mesures pour attaques de déni de service distribué (DDoS)
* Configurer un pare-feu capable de détecter et de bloquer les attaques DDoS en filtrant le trafic malveillant.
* Utiliser des services de protection contre les DDoS fournis par des fournisseurs spécialisés pour atténuer les attaques massives.
* Mettre en place des mécanismes de mise en cache et de mise à l'échelle des ressources pour absorber et répartir la charge du trafic excessif.

### Mesure pour le vol de données sensibles
* Crypter les données sensibles en transit à l'aide de protocoles de communication sécurisés tels que HTTPS.
* Crypter les données sensibles au repos en utilisant des algorithmes de chiffrement robustes.
* Mettre en place une gestion rigoureuse des accès et des permissions en attribuant des privilèges minimum nécessaires aux utilisateurs et en utilisant des techniques telles que la séparation des tâches et la ségrégation des données.

### Mesure pour l'altération du contenu du site web
* Utiliser des mécanismes d'intégrité des données tels que les signatures numériques pour vérifier l'authenticité et l'intégrité du contenu du site web.
* Valider les données reçues du serveur pour s'assurer qu'elles n'ont pas été altérées en transit.
* Mettre en place des contrôles de version pour le code source du site web afin de détecter toute modification non autorisée.

## Maintenance à long terme:
### Menace: Attaques par injection

### Validation: 
Il est essentiel de réaliser régulièrement des audits de sécurité pour identifier les nouvelles vulnérabilités potentielles. Cela peut être effectué en interne par l'équipe de sécurité ou en faisant appel à des experts externes. Les résultats de l'audit doivent être analysés et les correctifs nécessaires appliqués pour renforcer la sécurité contre les attaques par injection.

### Monitoring: 
Une surveillance continue des journaux d'accès et des tentatives d'injection doit être mise en place. Des outils de détection des attaques par injection peuvent être utilisés pour détecter les activités suspectes. Des systèmes d'alerte peuvent être configurés pour avertir l'équipe de sécurité en cas de tentatives d'injection détectées.

### Maintenance:
Cela comprend la mise à jour régulière du serveur web, des Frameworks et des bibliothèques utilisées. Les correctifs de sécurité doivent être appliqués dès leur disponibilité pour combler les éventuelles vulnérabilités découvertes. De plus, il est important de suivre les meilleures pratiques de développement sécurisé et de formation continue pour l'équipe de développement afin de renforcer la résilience du service contre les attaques par injection.


### Menace: Attaques de déni de service distribué (DDoS)

### Validation: 
Il est recommandé de réaliser des tests de résistance pour évaluer la capacité du système à gérer les attaques DDoS. Ces tests permettent de déterminer les limites de charge acceptables et d'identifier les éventuelles faiblesses de l'infrastructure. Les résultats des tests doivent être utilisés pour améliorer la configuration du système et renforcer la protection contre les attaques DDoS.

### Monitoring: 
Un système de surveillance en temps réel doit être mis en place pour détecter les signes d'une attaque DDoS en cours. Cela peut inclure la surveillance du trafic réseau, des performances du serveur et des modèles de trafic anormaux. Des outils de détection des attaques DDoS peuvent être utilisés pour fournir des alertes en cas de détection d'une attaque.

### Maintenance: 
Pour atténuer les attaques DDoS [11], il est recommandé de mettre en place des mécanismes de mitigation tels que l'utilisation de services de protection contre les DDoS fournis par des fournisseurs spécialisés. Ces services peuvent filtrer le trafic malveillant et répartir la charge du trafic légitime pour garantir la disponibilité du service web public. La capacité de l'infrastructure doit être régulièrement évaluée et ajustée pour faire face à des niveaux de trafic élevés pendant une attaque.

# Cas particulier pour mon service Web : 
## Page Web
1) Mise en place de TLS sur ma page web : 
Ajout des lignes SSL dans le fichier de configuration apache et ajout de la redirection permanente vers le site https: 
```
<VirtualHost *:80>
	ServerAdmin he201887@students.ephec.be
	ServerName www.l2-7.ephec-ti.be
	DocumentRoot /var/www/www.l2-7.ephec-ti.be/
	Redirect permanent / https://www.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201887@students.ephec.be
	ServerName www.l2-7.ephec-ti.be
	DocumentRoot /var/www/www.l2-7.ephec-ti.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	**SSLEngine on**
	**SSLCertificateFile /etc/apache2/ssl/cert.pem**
	**SSLCertificateKeyFile /etc/apache2/ssl/cert-key.pem**
</VirtualHost>
```
Ce sont les lignes qui vont référencer le certificat ssl et sa clé.

2) générer le certificat avec certbot
3) créer le bon directory pour atteindre le certificat
4) modifier le dockerfile
5) modifier le docker-compose

## DB
1) Créé un utilisateur admin : 
```CREATE USER nom_utilisateur_admin IDENTIFIED BY 'mot_de_passe_admin';```
```GRANT ALL PRIVILEGES ON *.* TO nom_utilisateur_admin;```

2) Créer des utilisateurs limités en terme de privilège (seulement sélection) : 
```CREATE USER nom_utilisateur_limite IDENTIFIED BY 'mot_de_passe_limite';```
```GRANT SELECT ON nom_base_de_donnees.* TO nom_utilisateur_limite;```

## Quels sont les risques résiduels ?
* Les risques liés aux erreurs humaines
* Les failles de sécurité des fournisseurs extérieur
* Les attaques qui exploitent des vulnérabilités inconnues et non corrigées
* Les catastrophes naturelles
* Les actes de malveillance/délinquance internes aux sociétés

Sources : 
* [1] ?. ?, Intégrer la sécurité des applications web dans la démarche de développement, https://yeswedev.bzh/blog/integrer-la-securite-des-applications-web-dans-la-demarche-de-developpement, ?/?/?, consulté le 5/5/2023
* [2] ?. ?, Pourquoi la sécurité des serveurs est-elle essentielle ?, https://www.paessler.com/fr/server-security?gad=1, ?/?/?, consulté le 5/5/2023
* [3] ?. ?, Comment sécuriser un serveur ?, https://www.codeur.com/blog/securiser-serveur/, 16 novembre 2022, consulté le 5/5/2023
* [4] ?. ?, Sécuriser votre serveur web en 10 étapes, https://lean.fr/securiser-votre-serveur-web-en-10-etapes-42481.html, ?/?/?, consulté le 5/5/2023
* [5] ?. ?, Comment sécuriser un serveur ?, https://www.vaadata.com/blog/fr/comment-securiser-un-serveur/, 19 juillet 2022, consulté le 5/5/2023
* [6] ?. ?, Comment renforcer la sécurité de vos applications web pour contrer les attaques les plus courantes ?, https://www.vaadata.com/blog/fr/comment-renforcer-la-securite-de-vos-applications-web-pour-contrer-les-attaques-les-plus-courantes/, 1 février 2021, consulté le 5/5/2023
* [7] P-L. Lussan, Les 10 types de cyberattaques les plus courants, https://blog.netwrix.fr/2018/07/04/les-10-types-de-cyberattaques-les-plus-courants/, 17 octobre 2022, consulté le 5/5/2023
* [8] N. Lacourte, Les bases essentielles sur la protection des applications web, https://www.nxo.eu/expertises/les-bases-essentielles-sur-la-protection-des-applications-web/, 23 septembre 2023, consulté le 5/5/2023
* [9] ?. ?, Comment sécuriser un site Internet ? Conseils d’experts, https://www.journaldugeek.com/hebergeur/faq/securiser-site-internet/, ?/?/?, consulté le 5/5/2023
* [10] A. Jacques, Le piratage de sites web : motivations des pirates,
conséquences pour les entreprises, https://www.securiteinfo.com/attaques/hacking/piratage_sites_web.shtml, ?/?/?, consulté le 5/5/2023
* [11] ?. ?, Les attaques DDoS : Le déni de service, https://www.malekal.com/les-attaques-ddos-deni-service/, 16 janvier 2023, consulté le 5/5/2023 (hyper intéressant !!) 
* [12] ?. ?, Requêtes préparées et procédures stockées, https://www.php.net/manual/fr/pdo.prepared-statements.php, ?/?/?, consulté le 5/5/2023
* [13] ?. ?, 11 conseils pour faire la maintenance de votre serveur, https://www.codeur.com/blog/reussir-maintenance-serveur/, 16 janvier 2023, consulté le 5/5/2023