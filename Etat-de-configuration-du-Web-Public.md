# Dossiers de configuration Apache2

## sites-available

sites-available est un dossier qui contient des fichiers de configuration des différents sites disponibles Pour chaque site il faut un fichier avec comme extension .conf. Dans notre cas nous avons gardé comme nom celui du fichier par défaut à savoir 000-default.conf dont nous avons modifié le contenu. 

### 000-default.conf

Dans ce fichier nous pouvons retrouver les lignes suivantes;
```shell
<VirtualHost *:4000>
   ServerName localhost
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



