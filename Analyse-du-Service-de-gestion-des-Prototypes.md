_Editeur : Cécile Bonnet_ 


# Schéma du prototype 

## Représentation de la distribution des services sur les vps 

![Prototype](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/Capture%20d%E2%80%99e%CC%81cran%202021-03-18%20a%CC%80%2008.19.16.png)

## Explication du Prototype 

### Répartition 

Le VPS de **Cécile** contient les services du réseau interne. <br>
Le VPS de **Noelle** contient les post utilisateurs qui seront utilisés pour tester les services.<br>
Le VPS de **Aurélien** contient le service du réseau externe. <br>
La répartition sur les différents VPS à été fait sur un .. de proximité pour les zones contenants les serveurs et la base de donné. Le dernier Vps a été déployé sur le 3ème vps pour pouvoir tester à la fois sur le réseau interne et le réseau externe ainsi que pour uniformiser la répartition.  

### Sécurisation 

Pour la sécurisation de nos vps nous avons choisi d'utiliser Fail2Ban car il est la recommandation principal pour VPS sous Linux. 
Il va permettre au serveur de bloquer automatiquement les adresses IP qui tentent de forcer la connexion au serveur et de bannir celles qui ne respectent pas les règles configurés. 
Pour fonctionner, fail2ban va utiliser le firewall iptables (= iptables est un logiciel libre de l'espace utilisateur Linux grâce auquel l'administrateur système peut configurer les chaînes et règles dans le pare-feu).  
### Containerisation
Chaque service sera créé en virtualisation dans un container docker à l'aide d'une image implémenté par nous même. ( 1 container/service).

## Les services peuvent ils être sortis des containers docker pour être directement implémenté dans un réseau d'entreprise ? 
Oui, car le container Docker peut être configuré de la même manière que l'environnement à partir duquel le service va être déployé. De plus, la containerisation par opposition à la virtualisation fournit les outils nécessaire pour découper les applications en blocs appelés images ce qui va facilité le déploiement en permettant de configurer des bouts de l'applications sans pour autant devoir désactiver le reste. 

# Sources 

https://www.redhat.com/fr/topics/containers/what-is-docker<br>
https://xataz.developpez.com/tutoriels/utilisation-docker/<br>
https://www.lemagit.fr/conseil/Quelles-sont-les-differences-entre-la-virtualisation-de-reseau-et-labstraction-du-reseau#:~:text=La%20virtualisation%20interne%20du%20r%C3%A9seau,existent%20dans%20un%20seul%20syst%C3%A8me.<br>
https://docs.ovh.com/fr/vps/conseils-securisation-vps/<br>
https://mtxserv.com/fr/article/12845/scuriser-son-vps-avec-fail2ban<br>
https://www.lebigdata.fr/docker-definition<br>