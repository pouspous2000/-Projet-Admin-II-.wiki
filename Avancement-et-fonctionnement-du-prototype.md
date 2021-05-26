# Fonctionnement
<details>
<summary>Details</summary>

# Répartition du travail
Nous avons créer des fichiers pour les différentes tâches de chaque service, à savoir;

* Analyse
* Configuration
* Documentation
* Sécurité

Nous avons ensuite répartie de façon équitable ces tâches. Ainsi chaque membre du groupe avait au moins une analyse, une configuration, une documentation et une sécurité à faire. 

# Responsables 


<table>
    <tr>
        <td>Service</td>
        <td>Cécile Bonnet</td>
        <td>Aurélien Brille</td>
        <td>Noelle Khazoum</td>
    </tr>
    <tr>
        <td>Analyse</td>
        <td>DNS, gestion du prototype</td>
        <td>Web, VoIP</td>
        <td>Mail, Service interne</td>
    </tr>
    <tr>
        <td>Configuration</td>
        <td>Mail, VoIP</td>
        <td>DNS, service interne</td>
        <td>Web, gestion du prototype</td>
    </tr>
    <tr>
        <td>Documentation</td>
        <td>Web, VoIPP</td>
        <td>Mail, Gestion du prototype</td>
        <td>DNS, service interne</td>
    </tr>
    <tr>
        <td>Sécurité</td>
        <td>DNS, service interne</td>
        <td>Web, VoIP</td>
        <td>Mail, gestation du prototype</td>
    </tr>  
</table>

***
</details>

# Etat d'avancement 1

>Etat d'avancement pour le 28 mai
<details>
<summary>Details</summary>

# 1. Web
***

Le serveur web a été déployé dans un container Docker.</br>
Les différentes images sont publiées sur DockerHub pour pouvoir ensuite les récupérer à partir des VPS.
</br>
Les sites ne sont pas encore accessible via les noms de domaines adéquats. Nous pouvons y accéder uniquement en local. 

## l2-9.ephec-ti.be

Une fois le Dockerfile lancé, le site est accessible via http://localhost:4000. Une page HTML s'affiche correctement.

## b2b.l2-9.ephec-ti.be

Une fois le docker-compose.yml lancé, le site est accessible via http://localhost:8000. Une page écrite en php s'affiche avec le contenu sélectionné de la base de données.

> ## A faire
> Pouvoir accéder aux sites via les domaines respectives.

# 2. DNS
***

# 3. Mail
***

# 4. VoIP
***

# 5. Services internes
***
</details>



# Etat d'avancement 2

>Etat d'avancement pour la date finale
<details>
 <summary>Details</summary>

# 1. Web
***

# 2. DNS
***

# 3. Mail
***

# 4. VoIP
***

# 5. Services internes
***
</details>
</detail>