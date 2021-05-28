_Editeur : Cécile Bonnet_ 


# Schéma du prototype 

## Représentation de la distribution des services sur les vps 

![Prototype VPS1](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/Sch%C3%A9ma_Prototype_VPS_Aur%C3%A9.png)
![Prototype VPS2](https://github.com/pouspous2000/-Projet-Admin-II-/blob/main/Document_Wiki/VPS_C%C3%A9cile.png)

## Explication du Prototype 

### Répartition 

Le VPS de **Aurélien** contient les services du réseau interne de la SECURE ZONE ainsi que la représentation des utilisateurs du LAN. <br>
Le VPS de **Noelle** ne contient pas de services. Il sera utilisé pour faire des tests.<br>
Le VPS de **Cécile** contient les service du réseau externe, la DMZ. <br>
Les services ont été répartient sur les vps selon leur zone d'appartenance. Le fait de ne pas séparer le LAN Utilisateur de la Secur Zone permet d'effectuer des tests en interne (ex : Mail, VOIP..) en interne sans devoir passer par des étapes supplémentaires qui s'éloigneraient de l'implémentation réelle dans un réseau d'entreprise. 

### Sécurisation 

Pour la sécurisation de nos vps nous avons choisi d'utiliser Fail2Ban car il est la recommandation principal pour VPS sous Linux. 
Il va permettre au serveur de bloquer automatiquement les adresses IP qui tentent de forcer la connexion au serveur et de bannir celles qui ne respectent pas les règles configurés. 
Pour fonctionner, fail2ban va utiliser le firewall iptables (= iptables est un logiciel libre de l'espace utilisateur Linux grâce auquel l'administrateur système peut configurer les chaînes et règles dans le pare-feu).  
### Containerisation
Chaque service sera créé en virtualisation dans un container docker à l'aide d'une image implémenté par nous même. ( 1 container/service).

## Les services peuvent ils être sortis des containers docker pour être directement implémenté dans un réseau d'entreprise ? 
Oui dans l'ensemble, car le container Docker peut être configuré de la même manière que l'environnement à partir duquel le service va être déployé. De plus, la containerisation par opposition à la virtualisation fournit les outils nécessaire pour découper les applications en blocs appelés images ce qui va facilité le déploiement en permettant de configurer des bouts de l'applications sans pour autant devoir désactiver le reste. 
Dans un premier temps, nous avions mis les utilisateurs dans un Vps différent des services interne et externe mais cela nécessitait des requêtes supplémentaires pour qu'elles soit considéré comme des requêtes internes. Par conséquent pour se rapprocher au maximum des configuration d'un réseau d'entreprise, nous les avons déplacé dans le même vps que les services interne.  
<br> 
Dans l'ensemble, les configurations sont identiques les plus gros changement seront dans le nombre de postes implémentés (pour la voIp) ainsi que dans les adresses à joindre pour l'ensemble des services interne. (Sauf en cas de succès d'implémentation du DHCP dans ce cas les adresses seront les mêmes). Pour le DNS, les fichiers de zones devront être un peu modifié.    

 
# Sources 

https://www.redhat.com/fr/topics/containers/what-is-docker<br>
https://xataz.developpez.com/tutoriels/utilisation-docker/<br>
https://www.lemagit.fr/conseil/Quelles-sont-les-differences-entre-la-virtualisation-de-reseau-et-labstraction-du-reseau#:~:text=La%20virtualisation%20interne%20du%20r%C3%A9seau,existent%20dans%20un%20seul%20syst%C3%A8me.<br>
https://docs.ovh.com/fr/vps/conseils-securisation-vps/<br>
https://mtxserv.com/fr/article/12845/scuriser-son-vps-avec-fail2ban<br>
https://www.lebigdata.fr/docker-definition<br>