## Liens utiles

### Liens vers la classe ReservationManager.py : 
[Cliquez ici](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/reservationManager.py)

### Liens vers l'excel des tests
[Cliquez ici](https://ephec-my.sharepoint.com/:x:/g/personal/he202194_students_ephec_be/EWbekqK-3yRDrhkiW2Lt6vcBpD5W3_WszWhLtkeer_ozEw?e=hVkzfv)

### Liens vers test_reservationManager.py
[Cliquez ici pour le fichier de test](https://github.com/IchikyOtsu/appMondial/blob/Wei/test/test_ReservationManager.py)

le test_main.py [cliquez ici](https://github.com/IchikyOtsu/appMondial/blob/Wei/test_main.py), il permet de lancer tout les fichier de test en une seule execution. Lors de mes test il me servait uniquement pour mon fichier test_ReservationManager.py.

## Bilan du premier coverage

Tout mes test n'ont pas "réussi", en essayant toute sorte de manipulation avec mes méthodes j'ai observé que certaines vérification devaient être ajoutée. Comme vérifier si une réservation n'existe pas déjà dans addReservation, etc...

Malgré tout le coverage de ReservationManager est à 96% cela indique que la majorité de votre code dans reservationManager.py est couverte par des tests unitaires.

Les pourcentages restant viennent d'une méthode que j'ai oublié de tester, affichage().

J'ai utilisé plusieurs commandes : La commande `python3 -m coverage run test_main.py` qui sert à exécuter les tests unitaires tout en collectant des données sur la couverture de code. 

`python3 -m coverage report` qui donne un court rapport de tout les test avec les Stmts (déclarations), les Miss (déclaration non utilisée) et enfin cover qui envoie le pourcentage du code executé.

`python -m coverage html` lui ce charge de faire un rapport en HTML beaucoup plus complet.

voilà le rapport : utils\classes\reservationManager.py      49      2    96%

2 donc les 4% restant sont affichage que je n'ai pas testé.
## Test de l'affichage : 
Pour tester la méthode affichage de la classe `ReservationManager`, qui est conçue pour afficher les réservations, on doit vérifier si les sorties attendues sont correctement imprimées sur la console. Cependant, tester les fonctions qui impriment sur la console peut être un peu délicat, car cela nécessite de capturer les sorties imprimées. 

j'ai donc utilisé : 
* `from unittest.mock import patch`
* `from io import StringIO`

* `@patch('sys.stdout', new_callable=StringIO)`: Je capture la sortie imprimée

* `expected_output`: Cette chaîne représente la sortie attendue lors du test.

* `assertEqual`: Je compare

## Deuxième Coverage et explications

[Liens vers la vidéo explicative](https://ephec-my.sharepoint.com/:v:/g/personal/he202194_students_ephec_be/EWS8tV7KG91MkzmcyHysaXsBP3P5ZLaXOnZ9S0W2ZbQ-kw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GVzCS2)
