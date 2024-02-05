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
- A la fin de la semaine vous déposerez dans Moodle le document produit au format **PDF**

## Configurations diverses
### NAT :

```
Subnet : 10.10.10.0/24
Gateway : 10.10.10.2
Name servers : 10.10.10.2
```
### SQL_AD :

```
OS : Windows Server 2022 
Nom : SQL_AD
IP : 10.10.10.11
Masque de sous-réseau : 255.255.255.0
GW : 10.10.10.2
Server DNS : localhost
Server secondaire : 10.10.10.2
Domaine : DBM.local
Services :
- AD DS
- DNS
```

Installer SQL Server Management Studio sur le server Windows 2022 :
- https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16

### Documentations :

Installations et configuration d'un SQL Server sur Ubuntu :
- https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-ver16&tabs=ubuntu2004
Restauration de la base de donnée AdventureWorks2022 (Onglet T-SQL) :
- https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=tsql

## 1 . Création de la machine virtuelle Ubuntu (Server SQL) et configuration de SQL
### Configurations de la VM :

- OS : Ubuntu Server 22.04
- Network : 10.10.10.10 255.255.255.0
- Name server : 10.10.10.11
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

### Installation des tools pour SQL et connexion à la base de donnée en local

Chercher la clef GPG :
```
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
```

Enregistrer le repo de Microsoft :
```
curl https://packages.microsoft.com/config/ubuntu/22.04/prod.list | sudo tee /etc/apt/sources.list.d/mssql-release.list
```

Mettre a jouer les sources liste et installations des paquets de développeur et installer les bons tools :
```
sudo apt-get update
sudo apt-get install mssql-tools18 unixodbc-dev
sudo apt install sqlcmd
echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc
```

Test de connexion à la base de donnée en local :
```
sqlcmd -S localhost -U SA
```

### Restaurer une base de donnée de test 


Télécharger le .bak d'adventureWorks2022 :
```
sudo wget https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak
```

Créer le dossier backup 
```
sudo mkdir /var/opt/mssql/backup
```

Déplacer le .bak dans le dossier backup

```
sudo mv AdventureWorks2022.bak /var/opt/mssql/backup
```

Rentrer dans MSSQL en local avec votre mot de passe
```
sqlcmd -S localhost -U SA
```

Restoration de la base de donnée AdventureWorks2022
```
USE [master];
GO 
RESTORE DATABASE [AdventureWorks2022] 
FROM DISK = '/var/opt/mssql/backup/AdventureWorks2022.bak' 
WITH 
MOVE 'AdventureWorks2022' TO '/var/opt/mssql/data/AdventureWorks2022.mdf', 
MOVE 'AdventureWorks2022_log' TO '/var/opt/mssql/data/AdventureWorks2022_log.ldf', 
FILE = 1, 
NOUNLOAD, 
STATS = 5; 
GO
```

Credential de connexion :
```
User : SA
Mot de passe : Passw0rd avec deux dollars au lieu des s
```
### Intégrer le serveur Ubuntu dans le domaine

Faire attention a ce que le Server DNS du serveur Ubuntu soit l'IP de l'AD

Installer les paquets realmd :

```
sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
```

Découvrir le domaine :

```
realm discover DBM.local
```


Joindre le domaine :
```
sudo realm join DBM.local
```
Il faut ensuite rentrer le mot de passe de l'administrateur du domaine.
Si vous avez un Windows server en français il faut créer un compte Administrator et le mettre dans les Admins du domaine.

# SQL studio
## Créer une base de donne dans SQL studio
### En interface graphique 
![Creation base de donnée](assets/createdatabase1.png)

Laisser les config par défaut :
![Creation base de donnée](assets/createdatabase2.png)

### Avec un script :

Script de création de base de donnée :
```
# Give permissions to user to the folder /tsql
chmod 777 /tsql

#Create database
USE MASTER
GO
CREATE DATABASE TSQL
ON PRIMARY
(	NAME = TSQL_DATA,
	FILENAME = '/tsql/TSQL.mdf',
	SIZE = 10MB,
	MAXSIZE = 40MB,
	FILEGROWTH = 10 %)
LOG ON
(	NAME = TSQL_log,
	FILENAME = '/tsql/TSQL_log.ldf',
	SIZE = 2MB,
	MAXSIZE = 10MB,
	FILEGROWTH = 2MB)
Go
```

## Définir un groupe de fichier pour un base de donnée :
### En interface graphique 
![Definir un groupe de fichier](assets/createdatabase3.png)


![Definir un groupe de fichier](assets/createdatabase4.png)

### Avec un script :
```
ALTER DATABASE TSQL
ADD FILEGROUP TPTSQL;
GO
```

## Ajout d'un fichier dans une base de donnée :
### En interface graphique 
![Ajout un fichier1](assets/createdatabase5.png)

![Ajout un fichier2](assets/createdatabase6.png)

### Avec un script :
```
ALTER DATABASE TSQL
ADD FILE
(
	NAME = TSQL_2,
	FILENAME = '/tsql/TSQL_2.mdf',
	SIZE = 10MB,
    MAXSIZE = 20MB,
    FILEGROWTH = 2MB
)
TO FILEGROUP TPTSQL;
GO

```

## Ajout d'un fichier log 
### En interface graphique :
![Ajout un fichier2](assets/createdatabase7.png)

### Avec un script :
```
ALTER DATABASE TSQL
ADD FILE
(
	NAME = TSQL_log2,
	FILENAME = '/tsql/TSQL_log2.mdf',
	SIZE = 10MB,
    MAXSIZE = 20MB,
    FILEGROWTH = 2MB
)
GO

```

## Modifier un fichier de données
### En interface graphique :
![Ajout un fichier2](assets/createdatabase8.png)
### Avec un script :
```

```