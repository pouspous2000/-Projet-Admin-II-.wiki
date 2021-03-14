_Editeur : Cécile Bonnet_

# Besoins Techniques 


# Solutions Envisageable

* ## Bind9 

### Introduction. 
Bind9 est une implémentation du protocole DNS qui a été développé uniquement pour des systèmes de type UNIX. C'est le serveur le plus utilisé d'internet. Il fournit des services de résolution de noms à l'aide d'un démon et contient un utilitaire d'administration. 

### Avantages 
* Il est Open Source.
* Il reconnais par défaut les adresses IpV4 mais peut être configuré en IpV6.
* Il possède une grosse communauté ce qui génère une grosse documentation et des réponses rapides aux questions. 
* Il peut être configuré comme serveur Résolveur ou Autoritaire. 

### Inconvénients 
* Il est reconnu pour avoir eu des failles de sécurités par le passé qui ont été comblés. 
* Il gère mal la gestion des vues. 

* ## PowerDNS 

### Introduction 
PowerDNS est un serveur libre de nom de domaine. Il permet de gérer des bases de données PostgreSQL ou MySQL. Il possède une interface d'administration qui n'est accessible qu'aux utilisateurs ayant les droits. Disponible pour les serveurs UNIX. 

### Avantages 
* Il est Open Sources. 
* Il peut être configuré comme serveur Résolveur ou Autoritaire. 
* Il a un est facilement configurable pour de petites installations. 
* Il est très sécurisé. 
* Il fournit des statistiques sur les opérations ce que permet de facilement repérer les problèmes. 

### Inconvénients 
* Il possède une communauté moins importante ce qui fait qu'il ai moins de documentation. 

## DjbDNS 

### Introduction 
DjbDNS est un une implémentation du protocole DNS qui a été créé suite à la faille de sécurité de BIND. 

### Avantages 
* Il est plus facile à configurer que Bind.
* Il est plus sécurisé que Bind. 

### Inconvénients
* Il a une syntaxes dans ses fichiers de zones différents des autres UNIX. 

## MaraDNS 

### Introduction 
MaraDNS est une implémentation de système de noms de domaine open source. Il peut être configuré qui agit comme un serveur cache, récursif ou autoritaire.

### Anvantages
* Il est gratuit et Open Source.
* Il est très léger et portable.
* Il est  sécurisé. 
* Il est facile d'utilisation. 

### Inconvénients 
* Il ne possède assez peu de fonctionnement par rapport aux autres implémentations DNS. 
* Il faut le redémarrer pour actualiser les ressources reccords. 

## Unbound 

### Introduction 

### Avantages 
* Il a un code qui a été rigoureusement vérifié. 
* Il est disponible entre autre sur UNIX.
* Il est simple pour un LAN de petite taille. 
* Il utilise des clefs d'authentification en local. 
### Inconvénients

* Il ne crypte pas les données. 

 
  
