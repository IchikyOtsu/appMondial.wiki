## Table Manager class

Cette page contiendra les spécifications des différentes méthodes contenus dans la classe table. Cette classe sert à initialiser les tables.

Auteur : Gaetan Leplae

### initiation

**Signature** : __init__(self,numTable,capaciteTable,idService)

**Description** :initialisation de la classe Table

**PRE** : pre: numTable == int and numTable > 0
             capaciteTable == 2 ,4 ,15 and int
             idService == str and idService == VIP, basic
      
**POST** : post: initialisation de l'instance Table


***

### STR

**Signature** : __str__(self):

**Description** : affichage du dictionnaire de initialisation de Table

**PRE** : --
**POST** : retourne le dictionnaire de initialisation de Table


***

### Retourne le numero de  table

**Signature** :@property numTable(self):

**Description** :retourne l'id de table

**PRE** : --
**POST** : --

***

### Modifier id de table

**Signature** : @numTable.setter numTable(self, new_numTable):

**Description** : modifie l'id de la table

**PRE** : new_numTable == int and new_numTable > 0
**POST** : ajouter une nouvelle table a l'instance


***
### Capacité table

**Signature** : @property capaciteTable(self):

**Description** : retourne la capacité de la table

**PRE** : new_numTable == int and new_numTable > 0
**POST** : ajouter une nouvelle table a l'instance


***
### modifier capacité table

**Signature** : @capaciteTable.setter capaciteTable(self, new_capaciteTable)

**Description** : modifie le nombre de personne a une table spécifique

**PRE** : new_capaciteTable == 2 ,4 ,15 and int
**POST** : ajouter un noouveau nombre de personnne a une table dans l'instance
***
Lien vers le code de la classe Table [ici](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/table.py)