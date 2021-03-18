# Besoins techniques
***

## Description 

Le client aimerait que son entreprise ait un service téléphonie basé sur la téléphonie sur IP suivant le plan d'adressage disponible également sur le Wiki.
Les besoins sont les suivants ;

* Accessible en VoIP depuis Internet pour que les clients puisque les contacter via contact@woodytoys.be. Ces appelles doivent aboutir au poste de la secrétaire. Les employés comprennent ;

* Les employées doivent pouvoir communiquer ensemble, qu'ils soient dans l'entreprise ou à l'extérieur pour un déplacement ;
     * Les ouvriers disposent d'un poste de téléphonie IP dans l'atelier et dans le hangar pour joindre les autres départements internes
     * La secrétaire dispose d'un PC équipé d'un softphone pour contacter n'importe qui 
     * Le service comptable est réparti dans 2 bureaux. Ils possèdent un seul numéro unique qui permet de joindre le premier comptable disponible. De plus chaque bureau possède un numéro spécifique. Ils peuvent joindre tout le monde en interne/externe à l'exception du directeur
     * Les commerciaux sont dans un même bureau et peuvent joindre tout le monde en interne sauf le directeur. Lorsqu'ils sont en déplacement ils disposent d'un smartphone pour les contacts
     * La direction possède un numéro qui peut joindre tous les postes internes et l'extérieur. Ce numéro ne peut être joint que via la secrétaire

* Les employés disposent d'une boîte vocale

## Tâches Techniques 

* Implémenter le serveur VOIP
* Protéger le serveur avec un firewall
* Définir un Dialplan pour l'entreprise interne
* Configurer un voicemail pour chaque compartiment
* Réaliser les différentes connexions entre les compartiments selon les demandes du client
* Autoriser les appels des commerciaux depuis l'extérieur vers l'intérieur de l'entreprise
* Autoriser les appels externes vers certains compartiments internes en configurant le SOA externe

***

## Liste des solutions possibles

![ASTERIS_LOGO](https://assets.goodfirms.co/software/general/asterisk.png)

* Asterisk ;

Le plus connu dans le domaine du VoIP open source, considéré comme le standard. Utilisé à travers le monde entier, Asterisk continue d'évoluer chaque année.
Asterisk va de pair avec PBX (interface graphique) qui inclut un menu avec une voix interactive, distribution automatique des appels, appels en conférences et le voicemail classique. Asterisk sait transformer tous les ordinateurs en un serveur de communication. Compatible avec la plupart des systèmes d'opérations. Attention que la GUI de Asterisk ne sera pas utilisée dans le cadre de ce projet.

![SIPXCOM_LOGO](https://assets.goodfirms.co/software/general/sipxcom.png)

* Sipxcom ;

Le plus grand compétiteur de Asterisk, SIPFoundry a commencé en 2004 et offre globalement les mêmes solutions qu'Asterisk.
La grosse différence est que SIP n'est pas entièrement gratuit et open source, son budget commence à 495€/mois pour une utilisation professionnelle de 100 utilisateurs.

![ELASTIX_LOGO](https://zadarma.com/v2/img/integrations/elastix-ico.png)

* Elastix ;

Basé sur la plateforme Asterisk, Elastix offre un serveur de communication open source incluant une interface graphique, un service mail, fax et un fonction de collaboration. C'est un gros plus sur le marché entrepreneurial. L'outil est entièrement gratuit pour l'usage personnel ou commercial.
Son but est de regrouper les meilleures caractéristiques d'Asterisk en une interface facile à utiliser  


## Choix et justification de la solution

### Pourquoi Asterisk ?

Nous avons choisi de travail avec Asterix sans son interface graphique car en plus d'être le plus répandu dans le monde, Asterisk permet le télétravail, ce qui permettra aux commerciaux en déplacement de toujours être capable de contacter l'entreprise depuis l'extérieur grâce à un portable ou un smartphone. 
Astérisk possède également des coûts très avantageux sur la vision globale. Les communications inter-sites sont gratuites et le boitier classique (qui est payant) est désormais remplacé par un logiciel directement implémenté sur le serveur et qui est entièrement gratuit.
La maintenance est aussi beaucoup plus facile avec Asterisk, car la maintenance téléphonique est remplacée par de la maintenance informatique, beaucoup plus facile pour nous a gérer (et efficace!). L'administration est donc centralisée. 
La téléphonie sur IP ne nécessite plus non plus de câblage spécifique, tout repose sur le réseau informatique de l'entreprise.

### Comparatif avec les autres solutions

Peu de comparatif existe entre les différentes solutions proposées mais globalement, Asterisk + freePBX est la meilleurs alternative car il possède moins de vulnérabilités du côté de la sécurité. De plus, bien qu'elle ne sera pas utilisée, son interface graphique est la mieux réalisée. FreePBX est régulièrement mis à jour et possède une communauté beaucoup plus développée.
Elastix semble également avoir une limitation qui est de 8 appels SIM gratuits pour 25 utilisateurs mais ce chiffre tend à changer des les mois (années?) qui suivent.
Une grosse différence avec SIPFoundry est la différence de prix non négligeable (gratuit pour Asterisk et à partir de 500€/mois pour SIPF).

## Dialplan

* Atelier : 10
* Hanger : 20
* Secrétariat : 30
* Comptabilité 1 : 40
* Comptabilité 2 : 41
* Comptabilité 1 || 2 : 42
* Commerciaux : 50
* Commerciaux en déplacement : 51
* Direction : 99
* Voicemail : 66

# Configuration du service
***

- [X] Posséder un VPS et travailler sur Linux (Ubuntu)

- [ ] Installer un pare-feu

- [ ] Installer Asterisk sur le VPS qui hébergera le serveur VoIP

- [ ] Configurer Asterisk dans le fichier de config etc/asterisk/sip.conf

- [ ] Configurer les différents utilisateurs de la ligne dans le fichier de config etc/asterisk/users.conf

- [ ] Configurer le Dialplan dans le fichier de config etc/asterisk/extensions.conf

- [ ] Configurer les boîtes vocales dans le fichier de config etc/asterisk/voicemail.conf

- [ ] Configurer la langue par défaut en français

- [ ] Attribuez les numéros IP de chaque lignes pour chaque utilisateurs avec leurs limitations

- [ ] Sécurisez le serveur VoIP

- [ ] Créer une image Docker de la configuration globale

## Sources

_https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/_

_http://wapiti.enic.fr/commun/ens/peda/options/ST/RIO/pub/exposes/exposesrio2009-ttnfa2010/riem-hayot/index.htm_

_https://wikimemoires.net/2011/03/etude-comparative-des-plateformes-voip-et-asterisk/_

_https://community.spiceworks.com/topic/605537-freepbx-vs-elastix_

_https://doc.ubuntu-fr.org/asterisk_

//ne pas utiliser la GUI de astersik, séparer les config en 3 points différents. définir le Dualplan (plan de numérotation de chaque)


