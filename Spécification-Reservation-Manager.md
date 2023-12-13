## ReservationManager Class
Cette page documente les méthodes et fonctionnalités de la classe **ReservationManager**, qui gère les réservations dans notre système.

Auteur : Delcroix Brice

### Ajout de Réservation
**Signature** : `addReservation(self, new_reservation)`

**Description** : Ajoute une nouvelle réservation à la liste.

**Pre** : `new_reservation` a ajouter

**Post** : La nouvelle réservation est ajoutée à la liste.

**raise** : new_reservation doit être une instance de Reservation.

La vérification `isinstance(new_reservation, Reservation)` assure que seul un objet de type `Reservation` peut être ajouté à la liste. Cela empêche l'ajout de données inappropriées ou corrompues, préservant ainsi l'intégrité des données de la liste des réservations.

***

### Suppression de Réservation
**Signature** : `removeReservation(self, reservation_to_remove)`

**Description** : Supprime une réservation de la liste.

**Pre** : `reservation_to_remove` doit être une instance de `Reservation` et doit exister dans la liste.

**Post** : La réservation spécifiée est retirée de la liste.

**Raise** : reservation_to_remove doit être une instance de Reservation 
                et faire partie de self.reservations.

La validation `isinstance(reservation_to_remove, Reservation)` et `reservation_to_remove in self.reservations` garantit que l'objet à supprimer est bien une instance de `Reservation` et qu'il est présent dans la liste. Cette double vérification protège contre les tentatives de suppression d'objets inexistants ou de types incorrects, évitant ainsi les erreurs d'exécution.

***

### Recherche de Réservation par Nom
**Signature** : `findReservationByName(self, name)`

**Description** : Trouve une réservation par son nom.

**Pre** : `name` de la réservation

**Post** : Retourne la réservation correspondant au nom donné. Sinon renvoie None.

**Raise** : name doit être une chaîne de caractères.

La vérification `isinstance(name, str)` s'assure que le paramètre fourni est une chaîne de caractères, ce qui est essentiel pour une recherche par nom. Cela évite les erreurs de type et assure que la méthode fonctionne comme prévu.

***

### Recherche de Réservation par Table
**Signature** : `findReservationByTable(self, table)`

**Description** : Trouve des réservations par numéro de table.

**Pre** : Numéro de `table`

**Post** : Retourne une liste de réservations pour la table spécifiée.

**Raise** : table doit être un entier.

La vérification `isinstance(table, int)` confirme que le numéro de table est bien un entier. Cela est crucial car la recherche est basée sur des numéros de table, et passer un type incorrect pourrait conduire à des comportements imprévus ou des erreurs.

***

### Affichage des Réservations
**Signature** : `affichage(self)`

**Description** : Affiche toutes les réservations.

**Pre** : --

**Post** : Affiche chaque réservation de la liste.

***

### Lien vers le Code Source
Pour consulter le code source de la classe ReservationManager, veuillez visiter [ce lien](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/reservationManager.py).
