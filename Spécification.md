## ReservationManager Class
Cette page documente les méthodes et fonctionnalités de la classe **ReservationManager**, qui gère les réservations dans notre système.

Auteur : Delcroix Brice

### Ajout de Réservation
**Signature** : addReservation(self, addRes)

**Description** : Ajoute une nouvelle réservation à la liste.

**Pre** : addRes doit être une instance de Reservation.

**Post** : La nouvelle réservation est ajoutée à la liste.

 La vérification isinstance(addRes, Reservation) assure que seul un objet de type Reservation peut être ajouté à la liste. Cela empêche l'ajout de données inappropriées ou corrompues, préservant ainsi l'intégrité des données de la liste des réservations.

***

### Suppression de Réservation
**Signature** : removeReservation(self, rmvRes)

**Description** : Supprime une réservation de la liste.

**Pre** : rmvRes doit être une instance de Reservation et doit exister dans la liste.

**Post** : La réservation spécifiée est retirée de la liste.

 La validation isinstance(rmvRes, Reservation) and rmvRes in self.reservations garantit que l'objet à supprimer est bien une instance de Reservation et qu'il est présent dans la liste. Cette double vérification protège contre les tentatives de suppression d'objets inexistants ou de types incorrects, évitant ainsi les erreurs d'exécution.

***

### Recherche de Réservation par Nom
**Signature** : findReservationByName(self, nom)

**Description** : Trouve une réservation par son nom.

**Pre** : nom doit être une chaîne de caractères.

**Post** : Retourne la réservation correspondant au nom donné.

 La vérification isinstance(nom, str) s'assure que le paramètre fourni est une chaîne de caractères, ce qui est essentiel pour une recherche par nom. Cela évite les erreurs de type et assure que la méthode fonctionne comme prévu.

***

### Recherche de Réservation par Table
**Signature** : findReservationByTable(self, table)

**Description** : Trouve des réservations par numéro de table.

**Pre** : table doit être un entier.

**Post** : Retourne une liste de réservations pour la table spécifiée.

 La vérification isinstance(table, int) confirme que le numéro de table est bien un entier. Cela est crucial car la recherche est basée sur des numéros de table, et passer un type incorrect pourrait conduire à des comportements imprévus ou des erreurs.

***

### Affichage des Réservations
**Signature** : affichage(self)

**Description** : Affiche toutes les réservations.

**Pre** : --

**Post** : Affiche chaque réservation de la liste.

***

### Lien vers le Code Source
Pour consulter le code source de la classe ReservationManager, veuillez visiter [ce lien](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/reservationManager.py).
































