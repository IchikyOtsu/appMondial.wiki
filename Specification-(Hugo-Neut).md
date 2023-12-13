### Class Reservation

cette page wiki explique les différentes  methode de la class Reservation , cette class est la principal dans le Projet 
Auteur : Hugo Neut 
## 1. __init__
Signature: __init__(self, nom : str , telNum, numTable, dateHeure, idCuisine, pmr=0, bb=0, nbrClient =1,idRes = 1)

Description: initialisation d'une Reservation

PRE :
* le nom doit être une chaine de caractère
* le numéro de téléphone (telNum) doit être une chaine de caractère
* le numéro de Table doit être un chiffre strictement plus grand que 0
* l'identification du type cuisine doit être égale a eu , azy , af , an , VIP ou as
* pmr doit être un chiffre plus grand ou égale a 0
* bb doit être un chiffre plus grand ou égale a 0
* le nombre de Client doit être un chiffre plus grand ou égal a 1
* l'identification de la Reservation doit être un strictement plus grand que 0

POST : création d'une nouvelle instance Reservation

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
* raise TypeError si new_id_res n'est pas un chiffre
* raise ValueError si new_id_res n'est pas un chiffre strictement plus grand que 0

## telNum.setter

Signature : telNum(self,new_telNum)

Description : 
* modification du numéro de téléphone de l'instance
* raise TypeError si le numero de téléphone n'est pas une chaine de caractère 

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
* raise TypeError si le numéro de table n'est pas un chiffre
* raise ValueError si le numéro de table n'est pas un chiffre strictement plus grand que 0

## nbrClient.setter

Signature : nbrClient(self,new_nbrClient)

Description : Modification du nombre de client 

PRE: --

POST: 
* modification du nombre de client de l'instance
* raise TypeError si le nombre de client n'est pas un chiffre
* raise ValueError si le nombre de client n'est pas un chiffre plus grand ou égal a 1

## idCuisine.setter

Signature : idCuisine(self,new_idCuisine)

Description : Modification de id de Cuisine 

PRE: --

POST:
* modification de l'identification du type de cuisine de l'instance
* raise TypeError si l' identification du type de cusine n'est pas une chaine de caractère
* raise ValueError si l'id du type de cuisine n'est pas égal a eu, azy, af, VIP, an ou as


## pmr.setter

Signature : pmr(self,new_pmr)

Description : Modification du nombre de pmr 

PRE: --

POST: 
* modification du nombre de pmr de l'instance
* raise TypeError si le nombre de pmr n'est pas un chiffre
* raise ValueError si le nombre de pmr n'est pas un chiffre plus grand ou égal à 0

## bb.setter

Signature : bb(self,new_bb)

Description : Modification du nombre de bb

PRE: --

POST:  
* modification du nombre de bb de l'instance
* raise TypeError si le nombre de bb n'est pas un chiffre
* raise ValueError si le nombre de bb n'est pas un chiffre plus grand ou égal à 0


