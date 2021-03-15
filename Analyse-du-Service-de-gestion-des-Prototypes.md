_Editeur : Cécile Bonnet_ 

# Schéma de l'entreprise 

## Représentation du réseau interne et externe du magasin Woody Toys

![Schéma ](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Capture%20d’écran%202021-03-15%20à%2000.44.53.png)

### Légende du schéma

### Adressage IP du Schéma 

## Explication du schéma réseau

Le schéma est définie en 3 zones principales 

1.**DMZ (Demilitarized zone)** : C’est un sous réseau du réseau interne isolé par un firewall qui reprend les serveurs accessibles par internet et qui n’ont pas besoin d’accéder au réseau LAN directement. Par défaut, tout le flux provenant d’internet est redirigé par le serveur proxy (Il sert d’intermédiaire avec internet et permet de faciliter et de surveiller les échanges) dans la DMZ. Dans le cas de notre sous réseau on y retrouve : <br>
* _Le serveur Web_ : Il stocke les fichiers qui composent un site web ainsi qu’un serveur http capable de comprendre les URL et le protocole http. (www.woodytoys.be & B2B.woodytoys.be). Il doit pouvoir être joint depuis internet. 
* _Le SOA externe_ :Il permet de joindre des services en dehors du réseau interne.
* _Le serveur Mail_ :Il transfert des messages d'un serveur mail à un autre et doit pouvoir être joint depuis internet et depuis le réseau interne. 
* _Le serveur VoIp_ :Il permet de passer des appels via Internet. Il doit être joignable depuis l'intérieur du réseau et depuis l'extérieur du réseau. 
2) **Secured Zone** : La zone de sécurité est une zone réservé aux utilisateurs du réseau interne. On y retrouve les serveurs qui ne sont accessible iniquement dans le réseau interne. Dans notre sous-réseau on y retrouve : 
* _Le SOA interne_ :Il va permettre de joindre des services propre au réseau interne. 
* _Le serveur ERP : Il possède les pages du site de gestion ERP. * _La base de donnée_ : Elle contient toutes les datas des 3 sites web de la société et est protégée par le firewall qui ne laisse passer que les demandes émanant du server mail uniquement.
* _Le serveur DHCP_ :  


