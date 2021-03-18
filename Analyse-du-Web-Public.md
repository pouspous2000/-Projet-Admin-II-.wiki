# Besoins techniques
***

### Description

Le client souhaiterait 3 sites web différents. A savoir que pour chacun de ces sites, une code sources à déjà été écrit ;

* **Outil ERP web**
 
Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce progiciel 
doit uniquement être accessible sur le réseau interne de l'entreprise.

* **Site web vitrine de leurs produits (www.woodytoys.be)**

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site est uniquement statique et dispose d'un code préexistant en HTML/CSS.

* **Site de vente en ligne B2B (b2b.woodytoys.be)**

Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et possède également un code préexistant en PHP/MySQL

### Tâches Techniques

# Solutions envisageables
***

## Liste des solutions 

![NGINX_LOGO](https://www.webdevelopersnotes.com/hosting/nginx-web-server-logo.gif) 

* NGINX ;

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource. 



![APACHE_LOGO](https://www.webdevelopersnotes.com/hosting/apache-web-server-logo.gif)

* APACHE Web Server ;
 
 
Le plus populaire et open source serveur web dans le monde. Developpé par Apache Software Foundation. Le server web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web server. 



![TOMCAT_LOGO](https://www.webdevelopersnotes.com/hosting/apache-tomcat.gif)

* APACHE Tomcat ;

Apache Tomcat a été développé pour supporté des servlets (classe Java) et des scripts JSP (JavaServer Pages). Il peut toujours servir de serveur autonome. Souvent utilisé avec Apache HTTP web server ou tout autre webserver. C'est un serveur open source et tourne sous différents systèmes d'opérations

## Choix et justification de la solution choisie

### Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre server web car premièrement c'est le serveur web le plus utilisé dans le monde, son potentiel n'est donc plus à démontrer. Mais ce n'est pas tout, Apache est avant tout open source, même dans le domaine commerciale ce qui réduira grandement le coût du développement. Apache se dit aussi très stable et fiable et qui déploye régulièrement des mise à jours et des correctifs de sécurité. Il fonctionne tout aussi bien sur Windows que sur Unix (nous sommes sous Unix dans notre cas). Et dernière chose, Apache Web Server possède un très grande communauté, il n'est donc pas difficile de trouver de la documentation/ de l'aide sur ce que l'on veut.
Malgré tous ces points positifs Apache à quelques désavantages (qui n'auront que très peu d'impact sur le projet). Il rencontre quelques soucis lors d'un traffic très élevé sur le site web, mais dans notre cas, le traffic ne sera pas aussi important que pour générer un tel problème. Et enfin, Apache possède tellements d'options de configurations que cela pourrait mener à des failles dans la sécurité. 

### Comparatif avec les autres solutions 

* NGINX aurait été miex adapté pour un grand traffic sur le site web, car il ne rencontre pas de soucis lorsqu'il est face a un traffic élevé. De plus l'architectue de NGINX est basée sur les évènements et ne crée donc pas un nouveau processus pour chaque requête ce qui permet un répartition des requêtes beaucoup plus efficaces. Mais Apache Web Server sait se différencier sur sa configuration simple, ses nombreux modules et son environnement convivial.

* Tomcat a été spécifiquement conçu pour les applications en Java, comme ici nous utiliseront du PHP pour les pages dynamiques, il n'y avait pas beaucoup d'intérêts de l'utiliser, même si il est tout à fait compatible avec les autres langages. Il est donc moins efficace que AWS dans autre chose que JAVA. Il est également moins configurable que ses 2 autres rivaux.

# Configuration
***

- [x] Travailler sur Linux (Ubuntu)

- [X] Posséder un VPS

- [ ] Installer un pare-feu

- [ ] Installation de APACHE sur le vps du serveur Web

- [ ] Sécurisation du serveur web

- [ ] Installation de PHP sur le vps

- [ ] Connecter la base de données MySQL au vps 

- [ ] Lier le domaine de chaque site déjà existant au serveur web

- [ ] Implémenter le server ERP web uniquement pour les utilisateurs internes à l'entreprise

- [ ] Limiter l'accès au domain b2b aux revendeurs

- [ ] Autoriser l'accès au site vitrine à tout le monde

- [ ] Autoriser l'accès au serveur web depuis Internet
# Sources

_https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html_

_http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html_

_https://fr.wikipedia.org/wiki/Serveur_web_

_https://www.webdevelopersnotes.com/web-servers-list_

_https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache_


//mieux définir les besoins techniques , changer TOMCAT par un plus efficace. Parler du reverse proxy, lequel ?