# Analyse des failles

Lorsque le serveur mail est créer il n'y a pas encore de mesures de sécurités mises en place. Tout ce qui est contenu dans le serveur est exposé à des risques. 

## Les risques

Voici une liste des risques touchant un serveur mail:

* Hameçonnage

Un utilisateurs malveillant peut essayer de se faire passer pour quelqu'un de confiance et ainsi suite à une demande obtenir des données. 

* Les SPAM

Des utilisateurs externes peuvent envoyer des mails aux clients de l'entreprise ou encore au personnel. 

* Interception des données 

Lors des échanges des mails, des hackers peuvent intercepter les communications et détourner les données et même les modifier. 

# Contre-mesures

Afin de contrer toutes les attaques mentionnées ci-dessus, nous allons mettre en place quelques mesures de sécurité.

## Mesures

Tout d'abord des mots de passe robuste seront choisis pour toutes authentification.
Nous allons ensuite mettre en place;

* SPF (Sender Policy Framework)

C'est une configuration du DNS afin de lister tous les serveurs autorisés à envoyer des mails. Ceci empêchera les SPAMS mais également les utilisateurs malveillants à s'y introduire. 

* DKIM (DomainKeys Identified Mail)

C'est une méthode qui vérifie que les courriers envoyés n'ont pas été modifiés en cours de route. En ajoute à chaque fin de mail une signature avec une liste de clés/valeurs. 

* DMARC (Domain-based Message Authentication, Reporting, and Conformance)

Protocole qui utilise les mécanismes de SPF et DKIM pour l'authentification des données. Il empêche ainsi les hackers de se faire passer pour une tiers personne

# Configuration


# Sources

* https://www.apriorit.com/qa-blog/428-mail-server-security-testing
* https://www.axigen.com/articles/how-to-secure-mail-server_98.html
* https://vuldb.com/?type.mail_server_software

