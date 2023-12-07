## type_cuisine_manager class

Cette page documentera les méthodes et fonctionnalités de la classe type_cuisine_manager. Ils servent à créer et gérer les différents type de cuisine que le restaurant met à disponibilité.

Auteur : Weili Zheng

### Ajout des types de cuisine

**Signature** : addCuisine(self,*reservations)

**Description** : Ajoute des types de cuisine à la liste.

**PRE** : Les réservations doivent être des objets de type TypeCuisine non présents dans la liste. 

**POST**: Ajoute les réservations à la liste des types de cuisine.

La fonction vérifie si la reservation est présente dans la liste, si elle ne l'est pas elle le rajoute dans la liste.
***


### Supprimer les types de cuisine

**Signature** : removeCuisine(self,*reservations)

**Description** : Méthode qui permet de supprimer des types de cuisines de la liste

**PRE** : Les réservations doivent être des objets de type TypeCuisine présents dans la liste   

**POST** : Supprime les réservations de la liste des types de cuisine 

Cette méthode vérifie si le type que l'on souhaite supprimer est bien dans la liste puis la supprime.

***

### Afficher la liste des types de cuisine

**Signature** : displayList(self)

**Description** : Affiche la liste des types de cuisine

**PRE** : -  

**POST** : Affiche les informations de chaque type de cuisine dans la liste

Si la liste existe, cette méthode va afficher les éléments de cette liste un à un.
***

### Trouver le type de cuisine par l'ID

**Signature** : findCuisineById(self, id)

**Description** : Recherche un type de cuisine par son identifiant

**PRE** : id doit être une chaîne de caractères correspondant à un identifiant de type de cuisine. 
 
**POST**: Renvoie le type de cuisine correspondant à l'identifiant spécifié s'il existe.

Cette méthode renvoie le type de cuisine rechercher si son id est dans la liste.
***

[Voici le lien qui mène au code](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/type_cuisine_manager.py)





 







