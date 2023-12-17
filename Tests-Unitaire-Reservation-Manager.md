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

Le pourcentage restant viennent d'une méthode que j'ai oublié de tester, affichage().