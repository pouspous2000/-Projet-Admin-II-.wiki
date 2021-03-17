# Schéma de l'entreprise 

## Représentation du réseau interne et externe du magasin Woody Toys

![Schéma ](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/Capture%20d%E2%80%99e%CC%81cran%202021-03-16%20a%CC%80%2010.25.36.png)

### Adressage IP du Schéma 
* Réseau Interne 172.16.0.0/24 <br>
* Réseau Externe 10.0.0.0/16 :<br>
  * Trusted Zone 10.0.0.0/24 <br>
  * LAN 10.1.0.0/16 : <br> 
    * Direction 10.1.0.0/24 <br>
    * Secretaria 10.1.1.0/24 <br>
    * Commerciaux  10.1.2.0/24 <br>
    * Atelier 10.1.3.0/24 <br>
    * Hangar 10.1.4.0/24 <br>
    * Comptabilité 10.1.5.0/24 <br>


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
