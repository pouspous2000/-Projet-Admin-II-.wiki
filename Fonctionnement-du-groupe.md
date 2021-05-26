# Répartition du travail
Nous avons créer des fichiers pour les différentes tâches de chaque service, à savoir;

* Analyse
* Configuration
* Documentation
* Sécurité

Nous avons ensuite répartie de façon équitable ces tâches. Ainsi chaque membre du groupe avait au moins une analyse, une configuration, une documentation et une sécurité à faire. 

***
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

# Méthode de travail

## Docker

Chaque membre du groupe travail sur ses configuration à partir d'un dockerfile. Les images créer pour différents services se trouvent sur <a href="https://hub.docker.com/repository/docker/nokh9/woodyserver">DockerHub</a>. Une fois toutes les images créer, elles seront récupérées sur les VPS.

## VPS

Les services n'ont pas encore été déployés sur les VPS. 