# Besoins techniques
***
 L'entreprise souhaite un plan d'adressage IP pour son personnel avec des postes fixes. Ces postes doivent avoir accès aux services internes et externes. 


# Solutions envisageables
***
Pour avoir accès aux différents services, nous devons mettre en place des protocoles spécifiques. 

## Liste des solutions 

* ## Un service DNS

Il va permettre de traduire les noms de domaine en adresse ip. Soit le serveur DNS répond à la requête, soit il redirige vers un autre serveur. Un fichier pour chaque zone contient l'enregistrement DNS de chaque zone. Un record SOA sera utiles pour déterminer si le serveur interrogé est bien dans la zone. 
L'entreprise souhaite un site internet accessible dans l'url du navigateur des clients. Il est donc important de mettre à disposition un service DNS. De plus des serveurs SOA internes et externes pour l'accès aux différentes zones (zone DMZ et zone interne) ainsi qu'un résolve pour la communication entre les serveurs, seront nécessaires pour répondre aux requêtes. 


* ## Un serveur DHCP

C'est un protocole réseau qui assure la configuration automatique des paramètres IP des machines en lui attribuant une adresse IP et un masque de sous-réseau. En lui adressant une plage d'adresse IP, ce dernier les distribuera sur les différentes machines ou serveurs tel que le serveur DNS.

Au sein de l'entreprise il y aura plusieurs appareils nécessitant des connexions entre elles ou sur les différents serveurs. Afin de faciliter la distribution des adresses IP, nous aurons recourt au protocole DHCP qui le fera d'une manière automatique et dynamique. 
 

* ## Un service de messagerie

Avec l'installation d'un serveur mail, le service de messagerie attribuera à chaque utilisateur son adresse de messagerie lui permettant l'envoi et la réception de son courrier électronique. 

Les employés de l'entreprise devront envoyer des mails aux clients mais également en récupérer. Un service mail avec un serveur est donc nécessaire. 

* ## Un service web

C'est un service de ressource web qui répond à des requêtes sur Internet en utilisant le protocole HTTP. Il permet donc la communication avec Internet. Il permet également l'envoi de mail et hébergent des resources sur le Web.

Un service web est nécessaire au sein de l'entreprise afin de donner accès au World Wide Web, d'envoyer des mails et d'héberger le site web de l'entreprise. 




## Choix et justification de la solution choisie
