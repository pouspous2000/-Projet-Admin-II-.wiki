<a href="https://github.com/pouspous2000/-Projet-Admin-II-/tree/main/server-web/site-vitrine">fichiers configuration ici</a>

<details>
<summary>Site vitrine</summary>
</br>

 # Dockerfile

Dans le répertoire courant du server web soit dans server-web/site-vitrine lancez les commandes suivantes. Le docker build construira une image à partir du Dockerfile qui se trouve dans le même répertoire. 

```shell
# docker build -t woodyserver .
# docker run --name woody -p 4000:80 -t -i woodyserver
```

Pour l'instant le container se lance sur le port 4000. Lors de la sécurité on lancera sur https et donc on changera le port en 443.

Le site s'affiche pour l'instant sur http://localhost:4000

# Dossiers de configuration Apache2

## sites-available

sites-available est un dossier qui contient des fichiers de configuration des différents sites disponibles Pour chaque site il faut un fichier avec comme extension .conf. Dans notre cas nous avons gardé comme nom celui du fichier par défaut à savoir 000-default.conf dont nous avons modifié le contenu. 

### 000-default.conf

Dans ce fichier nous pouvons retrouver les lignes suivantes;
```shell
<VirtualHost *:4000>
   ServerName l2-9.ephec-ti.be
   ServerAlias www.l2-9.ephec-ti.be
   ServerAdmin kh.noelle@gmail.com
   DocumentRoot /var/www/html

   <Directory "/var/www/html">
      Options +FollowSymLinks
      AllowOverride All
      Require all granted
   </Directory>

</VirtualHost>
```


On déclare l'hôte virtuel. Il doit répondre aux requêtes de toutes les adresses IP sur le port 4000 ici.


```shell
<VirtualHost *:4000>
```

L'hote virtuel sera seulement appelé par ce nom de domaine et son alias.

```shell
ServerName l2-9.ephec-ti.be
ServerAlias www.l2-9.ephec-ti.be
```

Précise le chemin des répertories utilisés pour l'hôte virtuel.

```shell
DocumentRoot /var/www/html
```

## sites-enabled

C'est le dossier qui contient les fichiers de configuration des sites accessible.
Pour rendre un site accessible il faut le préciser à partir de son fichier de configuration. Il suffit de lancer la commande;

```shell
a2ensite 000-default.conf
```


## var/www/html

C'est dans ce dossier que se trouve le fichier HTML qui sera appelé. En effet Apache cherche par défaut un fichier index.html dans var/www/html grâce au chemin passé en configuration. 

</details>

<details>
<summary>Site b2b</summary>

# php
Le dossier php contient les pages php, le fichier de configuration pour apache et le Dockerfile qui créera l'image 

## Dockerfile

Le dockerfile sert a créer une image pour php avec l'extension mysql. Il ne faut pas le lancer, le lancement se fera via le docker-compose.

## b2b.conf

Pour l'instant le serveur est lancé en localhost car il faut encore configurer les adresses IP.

```shell
ServerName localhost
ServerAlias b2b.l2-9.ephec-ti.be
```

# Docker-compose

Afin de lancer php, mysql et apache2 en même nous avons besoin d'utiliser docker-compose.

## docker-compose.yml

Le fichier permet de définir les services utilisés ainsi que les volumes, les dépendances et les fichiers. 
Le fichier de configuration d'apache2, 000-default.conf reste inchangé pour le moment
Afin de le lancer il suffit de taper la commande suivante. 

```shell
# docker-compose up
```

S'il y a des modifications apportées à la base de données il faudra apporter le nouveau volume mysql au docker-compose. Pour cela il faut entrer les commandes suivantes:

```shell
# docker-compose down
```
et ensuite refaire

```shell
# docker-compose up
```

Pour l'instant le site est accessible via http://localhost:8000

