### Class Reservation

cette page wiki explique les différentes  méthode de la class Reservation , cette class est la principal du Projet 

Auteur : Hugo Neut 
## 1. __init__
Signature: __init__(self, nom : str , telNum, numTable, dateHeure, idCuisine, pmr=0, bb=0, nbrClient =1,idRes = 1)

Description: initialisation d'une Reservation

PRE :--

POST : création d'une nouvelle instance Reservation 
* raise TypeError si le nom n'est pas une chaine de caractère
* raise TypeError si le numéro de téléphone n'est pas une chaine de caractère
* raise ValueError si le numéro de table n'est pas uun chiifre strictement plus grand que 0
* raise ValueError si l'id du type de cuisine n'est pas égale a eu,azy,af,an,as ou VIP
* raise ValueError si le nombre de pmr n'est pas un chiffre plus grand ou égal a 0
* raise ValueError si le nombre de bb n'est pas un chiffre plus grand ou égal a 0
* raise ValueError si le nombre de Client n'est pas un chiffre strictement plus grand que 0
* raise ValueError si l'id de reservation n'est pas un chiffre plus grand ou égale a 0


## __str__

Signature: __str__(self)

Description: Affichage de la classe

PRE : --

POST :retourne une representation textuel de la reservation

## nom.setter

Signature : nom(self,new_nom)

Description : Modification de nom

PRE: --

POST: 
* modification du nom de l'instance
* raise TypeError si le new_nom n'est pas une chaine de caractère
      

## idRes.setter

Signature : idRes(self,new_idRes)

Description : Modification de id de Reservation 

PRE: --

POST:
* modification de l'id de Reservation de l'instance
* raise ValueError si new_id_res n'est pas un chiffre strictement plus grand que 0

## telNum.setter

Signature : telNum(self,new_telNum)

Description : modification du numéro de téléphone 
 

PRE: --

POST: 
* modification du numéro de téléphone de l'instance
* raise TypeError si le numero de téléphone n'est pas une chaine de caractère


## numTable.setter

Signature : numTable(self,new_numTable)

Description : Modification du numéro de table 

PRE: --

POST: 
* modification du numéro de table de l'instance
* raise ValueError si le numéro de table n'est pas un chiffre strictement plus grand que 0

## nbrClient.setter

Signature : nbrClient(self,new_nbrClient)

Description : Modification du nombre de client 

PRE: --

POST: 
* modification du nombre de client de l'instance
* raise ValueError si le nombre de client n'est pas un chiffre plus grand ou égal a 1

## idCuisine.setter

Signature : idCuisine(self,new_idCuisine)

Description : Modification de id de Cuisine 

PRE: --

POST:
* modification de l'identification du type de cuisine de l'instance
* raise ValueError si l'id du type de cuisine n'est pas égal a eu, azy, af, VIP, an ou as


## pmr.setter

Signature : pmr(self,new_pmr)

Description : Modification du nombre de pmr 

PRE: --

POST: 
* modification du nombre de pmr de l'instance
* raise ValueError si le nombre de pmr n'est pas un chiffre plus grand ou égal à 0

## bb.setter

Signature : bb(self,new_bb)

Description : Modification du nombre de bb

PRE: --

POST:  
* modification du nombre de bb de l'instance
* raise ValueError si le nombre de bb n'est pas un chiffre plus grand ou égal à 0


[class Reservation](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/reservation.py)


