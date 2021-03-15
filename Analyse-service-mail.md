# Besoins techniques
***

L'entreprise souhaite disposer d'un service mail afin de permettre à son personnel d'envoyer et de recevoir des mails. 
Elle possède le nom de domaine woodytoys.be. L'adresse mail de chaque personne se présentera comme suite; nom.prenom@woodytoys.be.
Elle souhaite également avoir des adresses mails génériques: 
— contact@woodytoys.be, redirigée chez la secrétaire
— b2b@woodytoys.be, redirigée sur les commerciaux.

# Solutions envisageables
***
Il nous faudra dans un premier temps créer un serveur mail, avec un accès au serveur web, qui permettra les échanges. Pour se faire plusieurs protocoles doivent être mis en place. 

## Liste des solutions 


* ## Apache James

Avantage:

* Open source
* Contient les protocoles SMTP (protocole de communication) et POP3 (protocole de récupération de messagerie). C’est    un serveur qui possède la fonctionnalité d’envoyer et de recevoir des messages électronique. 
* Permet aux utilisateurs d’écrire ou de coder leur mails avec des bases de données.
* Compatible avec Linux, Mac OS et Windows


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

# Configuration
***

- Télécharger Apache James
- Installer Apache James
- Configurer Apache James
- Lancer le serveur
- Créer un utilisateur