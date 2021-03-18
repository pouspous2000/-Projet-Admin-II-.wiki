# Besoins Techniques

"_S'assurer que les postes puissent bénéficier d’un accès aux services internes et **externes**_" => La solution est d'implémenter un DNS externe qui devra traiter avec la zone public afin de relayer dans le réseau interne les adresses nécessaires pour joindre l'extérieure du réseau. Dans le même temps un DNS interne ne sera chargé que de connaitre les adresses du réseau interne (voir  [Services Internes](https://github.com/pouspous2000/-Projet-Admin-II-/wiki/Analyse-Service-interne)).
 
# Solutions Envisageables

<details>
<summary> Bind9 </summary>

### Introduction. 
Bind9 est une implémentation du protocole DNS qui a été développé uniquement pour des systèmes de type UNIX. C'est le serveur le plus utilisé d'internet. Il fournit des services de résolution de nom en démon et contient un utilitaire d'administration. 

### Avantages 
* Il est Open Source.
* Il reconnait par défaut les adresses IpV4 mais peut être configuré en IpV6.
* Il possède une grosse communauté ce qui génère une grosse documentation et des réponses rapides aux questions. 
* Il peut être configuré comme serveur Résolveur ou Autoritaire. 

### Inconvénients 
* Il est reconnu pour avoir eu des failles de sécurités par le passé (qui ont été comblés avec une no). 
* Il gère mal la gestion des vues. 
</details>

<details>
<summary> PowerDNS </summary>

### Introduction 
PowerDNS est un serveur libre de nom de domaine. Il permet de gérer des bases de données PostgreSQL ou MySQL. Il possède une interface d'administration qui n'est accessible qu'aux utilisateurs ayant les droits. Il est disponible pour les serveurs UNIX. 

### Avantages 
* Il est Open Sources. 
* Il peut être configuré comme serveur Cache par défaut mais peut aussi être configuré comme Résolveur ou comme serveur Autoritaire. 
* Il a un est facilement configurable pour de petites installations. 
* Il est très sécurisé. 
* Il fournit des statistiques sur les opérations ce que permet de facilement repérer les problèmes. 

### Inconvénients 
* Il possède une communauté moins importante ce qui fait qu'il ait moins de documentation. 
</details>

<details>
<summary> DjbDNS </summary>

### Introduction 
DjbDNS est un une implémentation du protocole DNS qui a été créé suite à la faille de sécurité de BIND. 

### Avantages 
* Il est plus facile à configurer que Bind.
* Il est plus sécurisé que Bind. 

### Inconvénients
* Il a une syntaxes dans ses fichiers de zone différentes des autres UNIX. 
</details>

<details>
<summary> MaraDNS </summary>

### Introduction 
MaraDNS est une implémentation de système de noms de domaine. Il peut être configuré comme un serveur cache, récursif ou autoritaire.

### Avantages
* Il est gratuit et Open Source.
* Il est très léger et portable.
* Il est  sécurisé. 
* Il est facile d'utilisation. 

### Inconvénients 
* Il ne possède assez peu de fonctionnement par rapport aux autres implémentations DNS. 
* Il faut le redémarrer pour actualiser les ressources reccords. 
</details>

<details>
<summary> Unbound </summary>

### Introduction 

### Avantages 
* Il a un code qui a été rigoureusement vérifié. 
* Il est disponible entre autre sur UNIX.
* Il est simple pour un LAN de petite taille. 
* Il utilise des clefs d'authentification en local. 
### Inconvénients
* Il ne crypte pas les données. 

</details>

# Choix et Justification 

Après réflexion, notre choix s'est porté sur Bind9. Pourquoi ? D'abord car c'est l'implémentation qui offre le plus de fonctionnalité (gestion IpV6, prend en charge toutes les configurations DNS de base, est pris en charge par la plupart des OS). Ensuite car il a au fil des années rassemblé une large communauté qui permet d'avoir accès à une large documentation sur le sujet. Et finalement parce que Bind est une référence en matière de service DNS. 
Les inconvénients restent minimes puisque les problèmes de sécurité ont été comblé avec la version Bind9 qui est une réécriture complète et la gestion des vues ne sera pas utilisé lors de ce projet. 


# Configuration 
1. Installer le serveur DNS Bind. 
2. Déclarer les zones (correspondant au domaine externe) gérés sur ce serveur DNS.
3. Créer un fichier pour chaque zone déclaré: 
   * Ressource Record Name Serveur. 
   * Ressource Record Site Web Public. 
   * Ressource Record Mail Exchanger.
   * Ressource Record SRV.
4. Déclaration du sous-domaine au domaine parent (délégation)
5. Vérification du fonctionnement. 
 
# Sources

http://www.iro.umontreal.ca/~kropf/ift-6052/notes/DNS/index.html<br>
https://serverfault.com/questions/32683/djbdns-vs-bind<br>
https://notamax.be/creer-un-serveur-dns-avec-bind9/<br>
http://web.mit.edu/rhel-doc/4/RH-DOCS/rhel-rg-fr-4/ch-bind.html<br>
https://forum.ubuntu-fr.org/viewtopic.php?id=1990484<br>
https://maradns.samiam.org/dns_software.html<br>
https://doc.powerdns.com/<br>
https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/<br>
http://sdz.tdct.org/sdz/apprenez-le-fonctionnement-des-reseaux-tcp-ip.html<br>
https://maradns.samiam.org/<br>
http://linuxmafia.com/faq/Network_Other/dns-servers.html#maradns<br>
https://doc.ubuntu-fr.org/unbound<br>
http://wiki.openip.fr/doku.php<br>
https://fr.wikibooks.org/wiki/S%C3%A9curit%C3%A9_des_syst%C3%A8mes_informatiques/S%C3%A9curit%C3%A9_informatique/DNS_avec_BIND_9<br>
https://specialties.bayt.com/fr/specialties/q/303010/what-is-the-dns-forwarder/<br>
https://fr.wikipedia.org/wiki/BIND<br>
https://desgeeksetdeslettres.com/web/powerdns<br>
https://linuxfr.org/news/un-nouveau-serveur-dns-libre-powerdns<br>
https://www.nlnetlabs.nl/projects/unbound/about/<br>
https://maradns.samiam.org/summary.html#funding<br>
http://linuxmafia.com/faq/Network_Other/dns-servers.html#maradns<br>
https://en.wikipedia.org/wiki/MaraDNS<br>
https://www.titanhq.fr/alternatives-opendns-filtrage-web/#:~:text=Inconv%C3%A9nients%20d'OpenDNS&text=L'autre%20inconv%C3%A9nient%20de%20l,consulter%20des%20sites%20%C3%A0%20risque.<br>
https://fr.wikipedia.org/wiki/OpenDNS<br>
https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/<br>
https://doc.ubuntu-fr.org/pdns<br>
https://www.informatiweb-pro.net/admin-systeme/linux/debian-ubuntu-configurer-un-serveur-dns-bind.html<br>

_Editeur : Cécile Bonnet_