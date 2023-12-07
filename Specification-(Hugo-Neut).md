### Class Reservation

cette page wiki explique les différentes  methode de la class Reservation , cette class est la principal dans le Projet 
Auteur : Hugo Neut 
## 1. __init__
Signature: __init__(self, nom : str , telNum, numTable, dateHeure, idCuisine, pmr=0, bb=0, nbrClient =1,idRes = 1)
Description: initialisation d'une Reservation

PRE:
*     -nom : doit être un str
*     -telNum : doit être un str
*     -numTable : doit être un chiffre strictement plus grand que 0
*     -dateHeure : doit être une date sous forme "annee-mois-hour heure:minute"
*     -idCuisine : doit être une chaine de caractère qui est égal a eu , azy , af , an ou as 
*     -pmr : doit être un chiffre plus grand ou égal a 0
*     -bb : doit être un chiffre plus grand ou égal a 0
*     -nbrClient : doit être un chiffre strictement plus grand que 1 
*     -idRes : doit être un chiffre strictement plus grand que 0
POST:
    -Initialisation de la table Reservation

grace a l'utilisation des assert on aura d'office une données valide pour toutes la reservation cependant si c'est une mauvaise données , le programme s'arrête . on aurait pu utiliser try except cependant si l'initialisation de la classe prncipal est fausse , le programme pourrait ne pas aimer certaine données et donc une mauvaise reservation.

## __str__

Signature: __str__(self)
Description: Affichage de la classe

PRE : --
POST :affiche un Object de toutes les donnes de l'instance

## nom.setter

Signature : nom(self,new_nom)
Description : Modification de nom

PRE: new_nom doit être un str
POST: Initialisation d'un nouveau nom a l'instance
      

## idRes.setter

Signature : idRes(self,new_idRes)
Description : Modification de id de Reservation 

PRE: new_idRes doit être un chiffres strictement plus grand que 0
POST: Initialisation d'un nouveau idRes a l'instance

## telNum.setter

Signature : telNum(self,new_telNum)
Description : Modification du numéro de téléphone 

PRE: new_telNum doit être un str avec un + de dans ( exemple +32473672637)
POST: Initialisation d'un nouveau telNum a l'instance


## numTable.setter

Signature : numTable(self,new_numTable)
Description : Modification du numéro de table 

PRE: new_numTables doit être un chiffres strictement plus grand que 0
POST: Initialisation d'un nouveau numTable a l'instance

## nbrClient.setter

Signature : nbrClient(self,new_nbrClient)
Description : Modification du nombre de client 

PRE: new_nbrClient doit être un chiffres strictement plus grand que 1
POST: Initialisation d'un nouveau nbrClient a l'instance

## dateHeure.setter

Signature : dateHeure(self,new_dateHeure)
Description : Modification de la date et l'heure

PRE: new_dateHeure doit respecter le format "années-mois-jour heure:minute"
POST: Initialisation d'un nouveau dateHeure a l'instance

## idCuisine.setter

Signature : idCuisine(self,new_idCuisine)
Description : Modification de id de Cuisine 

PRE: new_idCuisine doit être une chaine de caractère qui est égal a eu , azy , af , an ou as
POST: Initialisation d'un nouveau idCuisine a l'instance


## pmr.setter

Signature : pmr(self,new_pmr)
Description : Modification du nombre de pmr 

PRE: new_pmr doit être un chiffre plus grand ou égale a 0
POST: Initialisation d'un nouveau pmr a l'instance

## bb.setter

Signature : bb(self,new_bb)
Description : Modification du nombre de bb

PRE: new_bb doit être un chiffre plus grand ou égale a 0
POST: Initialisation d'un nouveau bb a l'instance

`[Class Reservation ](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/reservation.py)`

