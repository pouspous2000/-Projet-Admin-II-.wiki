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

C'est un serveur où seront stocké l'ensemble des informations qui sont mises à disposition des utilisateurs. Il permet d'administrer le réseau, gérer l'accès, les information et la base de données. 


# Solutions envisageables
***
Pour avoir accès aux différents services, nous devons installer et configurer les différents serveurs et mettre en place des protocoles spécifiques. 

## Liste des solutions 


pour des voir section analyse DNS (attention bien comparer l'interne et externe et voir si ce sont les mêmes besoins)

# Sources

https://erp.ooreka.fr/comprendre/serveur-erp
https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203373-dns-serveur-dns-domain-name-system-definition-traduction/
https://www.commentcamarche.net/contents/517-le-protocole-dhcp
https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/enregistrement-soa/
http://www.linux-france.org/prj/edu/archinet/systeme/ch28.html
https://erp.ooreka.fr/comprendre/marche-erp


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






