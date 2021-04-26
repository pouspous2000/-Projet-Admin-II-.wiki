# Besoins techniques
***
Afin d'assurer toutes les fonctionnalités permettant le bon fonctionnement de l'entreprise il faut déployer un bon service interne. Ce service fournira des services séparés dont chacun aura sa tâche à réaliser. Ces services sont:

* ### Un service DNS

Il va permettre de traduire les noms de domaine en adresse ip. Soit le serveur DNS répond à la requête, soit il redirige vers un autre serveur. Un fichier pour chaque zone contient l'enregistrement DNS de chaque zone. Un record SOA interne qui sera utiles pour déterminer si le serveur interrogé est bien dans la zone. 
L'entreprise souhaite un site internet accessible dans l'url du navigateur des clients. Il est donc important de mettre à disposition un service DNS. De plus des serveurs SOA internes et externes pour l'accès aux différentes zones (zone DMZ et zone interne) ainsi qu'un résolve pour la communication entre les serveurs, seront nécessaires pour répondre aux requêtes. 

(DNS afin de traduire les noms domaine afin d'établir les connexions vers les autres serveurs. Ce serveurs ont des fichiers zones. Les enregistrement SOA sont la base du serveur DNS. Un SOA interne est utiles pour les zone du service interne.)

* ### Un serveur DHCP

C'est un protocole réseau qui assure la configuration automatique des paramètres IP des machines en lui attribuant une adresse IP et un masque de sous-réseau. En lui adressant une plage d'adresse IP, ce dernier les distribuera sur les différentes machines ou serveurs tel que le serveur DNS.

Au sein de l'entreprise il y aura plusieurs appareils nécessitant des connexions entre elles ou sur les différents serveurs. Afin de faciliter la distribution des adresses IP, nous aurons recourt au protocole DHCP qui le fera d'une manière automatique et dynamique. 
 

* ### Un service de messagerie

Avec l'installation d'un serveur mail, le service de messagerie attribuera à chaque utilisateur son adresse de messagerie lui permettant l'envoi et la réception de son courrier électronique. 

Les employés de l'entreprise devront envoyer des mails aux clients mais également en récupérer. Un service mail avec un serveur est donc nécessaire. 

Voir la section service mail pour plus de détails. (utilisateurs doivent avoir une adresse client du service mail qui est en externe).

* ### Un Serveur ERP

C'est un serveur où seront stocké l'ensemble des informations qui sont mises à disposition des utilisateurs. Il permet d'administrer le réseau, gérer l'accès, les information et la base de données. Il permet également le partage de données entre les différents comptes du réseau interne. C'est un outil essentiel au sein d'une entreprise car il permet une communication facile entre les utilisateurs et les clients.


# Solutions envisageables
***
Pour avoir accès aux différents services, nous devons installer et configurer les différents serveurs et mettre en place des protocoles spécifiques. 

## Liste des solutions 


* # DNS

Pour le DNS public nous avons choisi comme solution BIND9. Il existe une configuration pour un serveur DNS interne dans BIND9. C'est pourquoi nous opterons pour la même solution que le DNS public. Pour plus d'information sur le DNS public vous pouvez vous référez <a href ="https://github.com/pouspous2000/-Projet-Admin-II-/wiki/Analyse-du-DNS-Public">ici</a>.

* # DHCP

* ISC DHCPD

Est un serveur DHCP qui tourne en daemon. Il permet de configurer des adresse IPv4 et IPv6.ISC DHCP est open source. 

* Kea DHCP

Kea est un serveur DHCP open source. Il possède des démons séparés pour les IPv4, IPv6, mais également pour le service DNS. Il permet de faire ou refaire des configurations à l'aide d'API REST. Il également possible d'intégrer au serveur un système déjà existant. Il peut gérer de grandes plages d'adressage. 


* Choix

Nous choisirons Kea DHCP qui est une nouvelle implémentation de ISC DHCP. Il couvre tous nos besoins. Comme il prend également en charge les services DNS avec BIND9 qui est notre choix des serveurs DNS, nous opterons pour cette solution.

* # Mail

Le serveur mail est implémenté dans le système externe, nous n'avons pas besoin d'un nouveau serveur mail en interne, il suffit de créer des clients pour le service interne. Vous trouverez plus d'informations sur le service mail <a href ="https://github.com/pouspous2000/-Projet-Admin-II-/wiki/Analyse-service-mail">ici</a>.

* # ERP

* ERP5 

dire que le rep a besoin de service web pour le confirmer il faut php soit fonctionnel et mysql
le choix d'ers est déjà fournit par l'entreprise. 

C'est un logiciel open source écrit en Python qui permet de créer un service ERP unifié. Il permet de suivre l'évolution de l'entreprise et inclus un système de facturation et comptabilité.  

* Apache OfBiz

Logiciel ERP, il permet de suivre en sécurité l'évolution de l'entreprise. Souvent utilisé pour des moyennes à grandes entreprises. Un achat de fonctionnalité plus avancées est inclus. 

* OpenBravo

Logiciel ERP open source. Il inclus la gestion des finances, la gestion des clients, la gestion des stockes, les achats et des informations sur les ventes. Les utilisateurs ont la possibilité de configurer des paramètres notamment sur les moyens de paiements, les clients, les ventes, etc. Il permet de définir les produits d'entré et de sortit. C'est un logiciel recommander pour le secteur de fabrication ou de distribution. 

* Choix

OpenBravo est partiellement gratuit, malgré qu'il soit un logiciel assez complet pour l'entreprise nous ne le choisirons pas. Il en va de même pour Apache OfBiz. En effet nous visons sur la longévité de l'entreprise, c'est pourquoi nous opterons pour le logiciel simple et gratuit ERP5 qui intègre les fonctionnalités essentiels. 



# Sources

<br>https://erp.ooreka.fr/comprendre/serveur-erp
<br>https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203373-dns-serveur-dns-domain-name-system-definition-traduction/
<br>https://www.commentcamarche.net/contents/517-le-protocole-dhcp
<br>https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/enregistrement-soa/
<br>http://www.linux-france.org/prj/edu/archinet/systeme/ch28.html
<br>https://erp.ooreka.fr/comprendre/marche-erp
<br>https://www.isc.org/dhcp/
<br>https://doc.ubuntu-fr.org/isc-dhcp-server
<br>https://www.lafabriquedunet.fr/blog/comparatif-logiciels-erp/#ancre3
<br>https://www.erp5.com
<br>https://ofbiz.apache.org/#

# Configuration

- Définir une plage d'adresse ip privés et publics et les distribuer entre les différents utilisateurs et machines. 
- DNS:
 * Installer le serveur DNS 
 * Configurer les fichier zone file et zone name du serveur DNS

- DHCP:
 * Installer un serveur DHCP 
 * Configurer le serveur DHCP à l'aide du fichier dhcpd.conf
 * Créer un fichier d'inscription pour le DHCP
 * Activer le serveur
 * Ajouter les clients

- Mail:
 * Configurer les envoies et réceptions des mails.

- ERP:
 * Installer et configurer un ERP






