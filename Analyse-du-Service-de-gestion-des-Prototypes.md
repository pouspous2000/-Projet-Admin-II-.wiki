_Editeur : Cécile Bonnet_ 


# Schéma du prototype 

## Représentation de la distribution des services sur les vps 

![Prototype](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/Capture%20d%E2%80%99e%CC%81cran%202021-03-18%20a%CC%80%2008.19.16.png)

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