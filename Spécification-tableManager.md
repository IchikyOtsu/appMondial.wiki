## Table Manager class

Cette page contiendra les spécifications des différentes méthodes contenus dans la classe tableManager. Cette classe sert à gérer les tables du restaurant.

Auteur : Weili Zheng

### Ajout de table

**Signature** : addTable(self, new_table)

**Description** : Ajoute une nouvelle table à la liste des tables.

**PRE** : new_table doit être un objet issu de la classe Table sinon une TypeError sera Raise  
 
**POST** : Ajoute la nouvelle table à la liste des tables.



***

### Supprimer une table

**Signature** : removeTable(self,table)

**Description** : Supprime une table de la liste des tables.  

**PRE** : table doit être issu de la classe table et faire partie de la liste table. 

**POST** : Supprime la table spécifiée de la liste des tables.


***

### Trouver une table par son numéro

**Signature** : findTableWithNumber(self,num)

**Description** : Recherche une table avec un numéro spécifique. 

**PRE** : num doit être un entier (int) correspondant au numéro de table à rechercher si il n'est pas entier alors une TypeError sera Raise 

**POST** : Renvoie la table correspondant au numéro spécifié s'il en existe une.

Cette méthode recherche une table sur base d'un numéro, elle vérifie si le numéro de table se trouve dans la liste et le retourne si elle existe.

***

### Afficher les tables qui existent

**Signature** : afficherTables(self)

**Description** :Affiche les informations sur les tables. 

**PRE** : -  

**POST** :Affiche les informations de chaque table dans la liste. Les informations comprennent : numéro de table, capacité, état, etc.
        

Cette méthode affiche un à un les tables contenues dans la liste.


***

**Signature** : to_json(self)

**Description** : Convertit la liste des tables en une liste de dictionnaires JSON. 

**PRE** : - 

**POST** : Retourne un dictionnaire contenant une liste de tables converties en JSON.


[Voici le lien qui mène à la classe tableManager](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/tableManager.py)


