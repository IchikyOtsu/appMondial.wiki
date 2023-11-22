1. Restaurant : Cette classe est au cœur de notre système. Chaque instance de Restaurant peut contenir plusieurs Etage, illustrant la structure physique du restaurant. Les méthodes incluent la gestion des étages (ajout, suppression, etc.).

2. Etage : Représente un étage dans le restaurant, chaque étage étant lié à un TypeService unique. Cette association indique le type de service (par exemple, standard ou VIP) fourni sur cet étage. Dans le contexte du client il s'agit du Rooftop et de l'étage principal mais il sera possible d'ajouter ou de supprimer les étages.

3. TypeService et TypeCuisine : Ces classes fournissent des informations sur les services offerts et les types de cuisine disponibles. Ils sont associés respectivement avec Etage et Reservation, indiquant le type de service pour chaque étage et le type de cuisine pour chaque réservation.

4. Table : Liée à TypeService, chaque table appartient à un type de service spécifique.

5. Reservation : Chaque réservation est associée à une Table et un TypeCuisine, indiquant où et avec quel type de cuisine la réservation est faite.

6. ReservationManager, TableManager, TypeServicesManager, typeCuisineManager : Ces classes d'agrégation gèrent les ensembles de Reservation et de Table, fournissant des fonctionnalités pour leur manipulation globale.

7. Il y aura une classe à part qui gèrera l'initialisation des Managers et qui s'occupera de gérer la sauvegarde de l'ensemble des données.

![d](https://github.com/IchikyOtsu/appMondial/blob/b2c7b2c3250550afb9162a6d00ef76c6428039b7/DiagrammeUML.drawio.png)

Diagramme d'architecture : 
1. Interface Utilisateur (GUI) :
Permet aux utilisateurs d'interagir avec le système, de créer et gérer des réservations.

2. Gestion des Réservations :
Traite les demandes de l'interface utilisateur, gère la logique métier.

3. Système de Stockage (Data) : Stocke et récupère les données de réservation et d'autres informations.

![](https://github.com/IchikyOtsu/appMondial/blob/382f22244ef6ef40934fff9bb77d4a5824d0526e/architecture.drawio%20(1).png)