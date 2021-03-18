# Besoins techniques
***

### Description

Le client souhaiterait 3 sites web différents. A savoir que pour chacun de ces sites, une code source a déjà été écrit ;

* **Outil ERP web**
 
Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce progiciel 
doit uniquement être accessible sur le réseau interne de l'entreprise. (Concerne les services internes)

* **Site web vitrine de leurs produits (www.woodytoys.be)**

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site est uniquement statique et dispose d'un code préexistant en HTML/CSS.

* **Site de vente en ligne B2B (b2b.woodytoys.be)**

Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et possède également un code préexistant en PHP/MySQL

### Tâches Techniques

1. Implémenter un serveur web
1. Mettre en place un base de données MySQL pour chaque site
1. Implémenter un outil qui pourra faire le rendu des sites en PHP sur le serveur
1. Déployer le site www.woodytoys.be
1. Déployer le site b2b.woodytoys.be
1. Installer un proxy inverse pour une meilleure sécurité et une meilleure gestion de la mémoire cache du serveur web

# Solutions envisageables
***

## Liste des solutions 

![NGINX_LOGO](https://www.webdevelopersnotes.com/hosting/nginx-web-server-logo.gif) 

* NGINX ;

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource. 



![APACHE_LOGO](https://www.webdevelopersnotes.com/hosting/apache-web-server-logo.gif)

* APACHE Web Server ;
 
 
Le plus populaire et open source serveur web dans le monde. Développé par Apache Software Foundation. Le serveur web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web serveur. 

![HTTPD_LOGO](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/httpd.png)

* Lighttpd Web Server

Lighttpd Web Server est gratuit et opensource qui est spécifiquement utile pour les applications qui nécessitent une grande rapidité.
C'est un serveur très économique en ressources. Utilisé nativement sous Linux/Unix mais peut aussi être installé sous Windows.

## Choix et justifications de la solution choisie

### Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre serveur web car premièrement c'est le serveur web le plus utilisé dans le monde, son potentiel n'est donc plus à démontrer. Mais ce n'est pas tout, Apache est avant tout open source, même dans le domaine commerciale ce qui réduira grandement le coût du développement. Apache se dit aussi très stable et fiable et qui déploie régulièrement des mises à jours et des correctifs de sécurité. Il fonctionne tout aussi bien sur Windows que sur Unix (nous sommes sous Unix dans notre cas). Et dernière chose, Apache Web Server possède une très grande communauté, il n'est donc pas difficile de trouver de la documentation / de l'aide sur ce que l'on veut.
Malgré tous ces points positifs Apache a quelques désavantages (qui n'auront que très peu d'impacts sur le projet). Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème. Et enfin, Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème. 
Enfin, Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui devra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.

### Comparatif avec les autres solutions 

* NGINX aurait été mieux adapté pour un grand trafic sur le site web, car il ne rencontre pas de soucis lorsqu'il est face a un trafic élevé. De plus l’architecture de NGINX est basée sur les évènements et ne créée donc pas un nouveau processus pour chaque requête ce qui permet une répartition des requêtes beaucoup plus efficace. Mais Apache Web Server sait se différencier sur sa configuration simple, ses nombreux modules et son environnement convivial.

* Lighttpd Web Serveur est très rapide et consomme peut de ressources mais ce n'est pas essentiel dans le cadre de ce projet. Il supporte les applications en PHP. C'est un serveur web très populaire, simple, facile à utiliser et performant. 
Utile aussi lorsqu'il y a beaucoup de connexions et permet de grande performances pour les applications web. Mais au vu du trafic qu'il y aura sur 
les deux sites, il n'est pas nécessaire de se focaliser autant sur la vitesse.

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

- [ ] Limiter l'accès au domaine b2b aux revendeurs

- [ ] Installer un proxy inverse sous Apache afin de sécuriser le serveur web des menaces externes

# Sources

_https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html_

_http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html_

_https://fr.wikipedia.org/wiki/Serveur_web_

_https://www.webdevelopersnotes.com/web-servers-list_

_https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache_

_https://www.tecmint.com/best-open-source-web-servers/_