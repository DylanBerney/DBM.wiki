# DBM 

Moodle de DBM : https://moodle.cpnv.ch/moodle/mod/page/view.php?id=42249

## Objectifs pédagogiques

### Installer et configurer le SGBD Microsoft SQL Server

- Créer une base de données et organiser le stockage des fichiers de données

- Définir les permissions et contrôles d'accès sur la base et gérer les certificats

- Automatiser et planifier des tâches d'administration courante

- Créer des plans de sauvegarde et de restauration des données

- Mettre en place des surveillances en continu de la base sur les modifications et sur ses performances

### Protocole d'installation et évaluation

- Chaque semaine un nouveau chapitre sera libérer sur moodle.
- Pour chaque chapitre vous rédigerez le rapport de réalisation du laboratoire.
- A la fin de la semaine vous déposerez dans moodle le document produit au format **PDF**

## Configurations diverses
### NAT :

- Subnet : 10.10.10.0/24
- Gateway : 10.10.10.2
- Name servers : 10.10.10.2

### Documentations :

Installations et configuration d'un SQL Server sur Ubuntu :
- https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-ver16&tabs=ubuntu2004

## 1 . Création de la machine virtuelle Ubuntu (Server SQL) et configuration de SQL
### Configurations de la VM :

- OS : Ubuntu Server 22.04
- Network : 10.10.10.10 255.255.255.0
- Name : sqlserver
- user : dylan
### Installation et configuration de SQL

Télécharger la clef public :
```
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
```

Télécharger le repository :
```
curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
```

Installation de SQL server et mise à jour du package :
```
sudo apt-get update 
sudo apt-get install -y mssql-server
```
 
Configuration du SQL :
```
sudo /opt/mssql/bin/mssql-conf setup
```
Il faut choisir la version de développement (2)

Check le statut du service :
```
systemctl status mssql-server --no-pager
```

### Installation des tools pour SQL

Chercher la clef GPG :
```
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
```

Enregistrer le repo de Microsoft :
```
curl https://packages.microsoft.com/config/ubuntu/22.04/prod.list | sudo tee /etc/apt/sources.list.d/mssql-release.list
```

Mettre a jouer les sources liste et installations des paquets de développeur :
```
sudo apt-get update
sudo apt-get install mssql-tools18 unixodbc-dev
```

Ajout d'une variable d'environnement pour faire en sorte que sqlcmd et 