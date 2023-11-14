* Reservation - Table :
1. Relation : Association (une réservation est associée à une table).
2. Cardinalité : 1:N (une table peut être associée à plusieurs réservations à différents moments).

* ReservationManager - Reservation :
1. Relation : Agrégation (le gestionnaire de réservation contient des réservations).
2. Cardinalité : 1:N (un gestionnaire peut gérer plusieurs réservations).

* TableManager - Table : 
1. Relation : Agrégation (le gestionnaire de tables contient des tables).
2. Cardinalité : 1:N (un gestionnaire peut gérer plusieurs tables).

* Reservation - TypeCuisine :
1. Relation : Association (une réservation peut inclure un type de cuisine préféré).
2.  Cardinalité : 1:1 (chaque réservation est pour un type de cuisine spécifique).

* Table - TypeService :
1. Relation : Association (une table est associée à un type de service, comme VIP ou standard).
2. Cardinalité : 1:1 (chaque table a un type de service spécifique).