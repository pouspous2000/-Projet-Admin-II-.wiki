_Editeur : Cécile Bonnet_ 

# Schéma de l'entreprise 

## Représentation du réseau interne et externe du magasin Woody Toys

![Schéma ](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/InkedCapture%20d%E2%80%99%C3%A9cran%202021-03-15%20%C3%A0%2000.44.53_LI.jpg)

### Légende du schéma
![Légende](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Capture%20d%E2%80%99%C3%A9cran%202021-03-15%20%C3%A0%2000.11.21.png)

### Adressage IP du Schéma 
![adressage Ip](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Capture%20d%E2%80%99%C3%A9cran%202021-03-15%20%C3%A0%2000.34.59.png)

***

Pour notre réseau, nous avons choisi un réseau privé 10.0.0.0/23. 
Pour les machines (Téléphones VoIp, Ordinateurs de bureau, Serveurs) Nous avons dédié une plage d'adresse privé (10.0.0.0/24) qui sera utilisé pour attribuer des adresses fixes. Pour les personnes qui bougent comme les commerciaux qui n'ont pas de postes fixes, nous allons implémenter un serveur DHCP qui possèdera une pool d'adresse privé (10.0.1.0/24)
## Explication du schéma réseau

Le schéma est définie en 3 zones principales 

1. **DMZ (Demilitarized zone)** : C’est un sous réseau du réseau interne isolé par un firewall qui reprend les serveurs accessibles par internet et qui n’ont pas besoin d’accéder au réseau LAN directement. Par défaut, tout le flux provenant d’internet est redirigé par le serveur proxy (Il sert d’intermédiaire avec internet et permet de faciliter et de surveiller les échanges) dans la DMZ.<br> Dans le cas de notre sous réseau on y retrouve : <br>
>* **Le serveur Web** : Il stocke les fichiers qui composent un site web ainsi qu’un serveur http capable de comprendre les URL et le protocole http. (www.woodytoys.be & B2B.woodytoys.be). Il doit pouvoir être joint depuis internet. 
>* **Le SOA externe** :Il permet de joindre des services en dehors du réseau interne.
>* **Le serveur Mail** :Il transfert des messages d'un serveur mail à un autre et doit pouvoir être joint depuis internet et depuis le réseau interne.
>* **Le serveur VoIp** :Il permet de passer des appels via Internet. Il doit être joignable depuis l'intérieur du réseau et depuis l'extérieur du réseau. 
2) **Secured Zone** : La zone de sécurité est une zone réservé aux utilisateurs du réseau interne. On y retrouve les serveurs qui ne sont accessible iniquement dans le réseau interne. <br>
Dans notre sous-réseau on y retrouve : <br>
>* **Le SOA interne** :Il va permettre de joindre des services propre au réseau interne. 
>* **Le serveur ERP** : Il possède les pages du site de gestion ERP. * _La base de donnée_ : Elle contient toutes les datas des 3 sites web de la société et est protégée par le firewall qui ne laisse passer que les demandes émanant du server mail uniquement.
>* **Le serveur DHCP** : Le serveur DHCP distribue des adresses sur une ou des plages données aux composants n'ayant pas déjà une adresses Ip fixe.
>* **Le résolveur** : Le serveur résolveur va effectuer des requêtes récursives (il va communiquer avec d'autres serveurs pour trouver la reponse à la requête). 
3. **Serveur Forwarder** : Le serveur Forwarder va rediriger certaines requêtes vers un serveur définie.

# Schéma du prototype 

## Représentation de la distribution des services sur les vps 

![Prototype](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Capture%20d’écran%202021-03-15%20à%2002.00.06.png)

## Explication du Prototype 

### Répartition 

Pour la répartition des services, nous sommes partie du principe qu'une panne ne pouvait pas endommager l'ensemble du réseau. Nous avons donc séparé les services en 3 groupes. <br>
Le VPS de **Cécile** contient les services nécessaires à assurer la visibilité du site sur le web. <br>
Le VPS de **Noelle** contient les services nécessaires à assurer la communication au sein de l'entreprise. <br>
Le VPS de **Aurélien** contient le service nécessaire à l'attribution dynamique des adresses IP. Si il tombe, les conséquences seront minimes. <br>

### Sécurisation 

Pour la sécurisation de nos vps nous avons choisi d'utiliser Fail2Ban car il est la recommandation principal pour VPS sous Linux. 
Il va permettre au serveur de bloquer automatiquement les adresses IP qui tentent de forcer la connexion au serveur et de bannir celles qui ne respectent pas les règles configurés. 
Pour fonctionner, fail2ban va utiliser le firewall iptables (= iptables est un logiciel libre de l'espace utilisateur Linux grâce auquel l'administrateur système peut configurer les chaînes et règles dans le pare-feu).  
### Docker 
Chaque service sera créé en virtualisation dans un container docker à l'aide d'une image implémenté par nous même. ( 1 container/service).