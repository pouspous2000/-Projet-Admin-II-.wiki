# Besoins techniques
***
L'entreprise souhaite disposer d'un service mail afin de permettre à son personnel d'envoyer et de recevoir des mails. 
Afin de mettre le service en marche, il nous faut tout d'abord créer un serveur mail. Nous aurons besoin d'un nom de domaine à partir du quel nous pourrons créer les adresses mail des différentes personnes travaillant au sein de l'entreprise. Ce nom de domaine est fournit par l'entreprise; woodytoys.be.
Les adresses électroniques de chaque personne se présenteront comme suit: nom.prenom@woodytoys.be. Il existera également des adresses génériques, un qui redirige vers la secrétaire: contact@woodytoys.be et un pour les commerciaux: b2b@woodytoys.be.

Deux protocoles devront être présents, un protocole d'envoie de courrier et un protocole de récupération ou D'accès.  
Nous utiliseront le protocole SMTP qui sert à transférer le courrier sur un serveur mail de destination. Le port 25 lui est réservé. 
Pour la récupération de courrier il existe deux protocoles: POP et IMAP. Le protocole POP (Post Office Protocol) sert à récupérer des messages électroniques depuis un serveur et les stocke en local, il utilise le port 110. Le IMAP (Internet Message Access Protocol) sert à accéder aux messages sous le port 143 pour les versions IMAP2 et IMAP4, 220 pour IAMP3 ou encore 993 pour IMAPS. 

Il faut noter que ces trois protocoles utilise le protocole de transfère TCP. 


# Solutions envisageables
***
Il nous faudra dans un premier temps créer un serveur mail, avec un accès au serveur web, qui permettra les échanges. Pour se faire plusieurs protocoles doivent être mis en place. 

## Liste des solutions 


* ## Apache James

Apache James server de courriers open source utilisant les protocoles SMTP et POP. Il permet de filtrer les messages, et de les classer. 

* ## Postfix

Postfix est un server mail permettant l'envoi de courriers en utilisant le protocole SMTP. Il a été conçu avec un système de sécurité de base. C'est un agent de transfère MTA. Il transfère les messages d'un serveur à un autre. Il a la capacité d'interroger un grand nombre de source d'informations externes. 

* ## Sendmail

Sendmail est encore un serveur mail open source qui se charge de l'envoi du courrier utilisant le protocole SMTP. Il permet de configurer des filtres. Cependant, son défaut est qu'il est remarquable par sa lenteur. Il a une autre vulnérabilité dans son analyse d'en-tête ceci permet à un utilisateur malveillant d'exécuter un code arbitraire via l'envoi d'un mail. 


* ## Exim

Avantages :

* Hautement configurable, permet la gestion de la politique de flux des courriers, permet à l’administrateur de décider qui envoie ou fait passer du courriel.
* Permet de traiter des milliers de message en même temps.

Désavantages :

* Gère mal lorsqu’il y a une longue fil d’attente car il n’a pas la gestion de cette dernière
* Ne permet pas de réceptionner des messages.
* Non compatible avec Windows 

* ## Qmail

Avantages :

* Possède des commandes simples et une bonne sécurité. 
* Il gère en native le protocole SMTP. 

Désavantages :

* Les sources sont distribuées par beaucoup de monde qui ont avait l’autorisation.
* Non compatible avec Windows
* Ne procure pas le protocole POP


* ## Zimbra

Avantages :

* Comprend un serveur de messagerie et un serveur client Web
* Possède un version open source
* Fonctionne sous Linux, Mac 
* Mysql MariaDB sont inclus
* Permet d’envoyer et de réceptionner des messages électroniques 

Désavantages :

* Non compatible avec Windows.

* ## Blue Mind

Avantages :

* Accessible via un navigateur y compris en mode déconnecté.
* Permet l’envoi et la réception de messages (SMTP/POP/IMAP)


# Choix et justification

Apache James est une bonne solution pour le serveur mail de l'entreprise. Il contient les protocoles SMTP et POP utiles à l'envoie et la réception des messages électroniques. Il permet le stockage d'une base de données. Il possède une bonne documentation qui nous guidera pour l'installation et la configuration du service via des lignes de commande.


# Sources 
https://james.apache.org
https://www.bluemind.net
https://open-source-guide.com/Solutions/Infrastructure/Messagerie-emailing-groupware/Blue-mind
https://docs.tipimail.com/fr/integrate/smtp/servers/exim/
https://cr.yp.to/qmail.html
https://ftp.traduc.org/doc-vf/gazette-linux/html/2009/158/lg158-D.html
http://www.chicoree.fr/w/Premiers_pas_avec_Apache_James
http://www.postfix.org/linuxjournal.200010/index.html
https://www.cert.ssi.gouv.fr/avis/CERTA-2003-AVI-034/

# Configuration
***

- Télécharger Apache James
- Installer Apache James
- Configurer Apache James
- Lancer le serveur
- Créer un utilisateur