## Tests Unitaires pour `TableManager`

Ce dépôt contient une série de tests unitaires pour vérifier le bon fonctionnement de la classe `TableManager`.

### Description

La classe `TableManager` gère une collection de tables et fournit des méthodes pour manipuler ces tables, telles que `addTable`, `removeTable`, `findTableWithNumber`, `to_json`, et `from_json`. Le test coverage couvre 94% de la classe. Les 6% restants sont dus aux tests sur l'affichage. Elles peuvent être effectuées avec StringIO mais comme elle ne nous est pas utile j'ai pris la décision de ne pas la tester. 

### Méthodes testées

#### `test_init`
- Vérifie si l'attribut `tables` est initialisé à vide lors de la création d'une instance de `TableManager`.
- Vérifie que l'attribut `tables` ne contient pas de contenu lors de son initialisation.

#### `test_addTable`
- Vérifie l'ajout d'une table à l'attribut `tables`.
- Vérifie les exceptions levées pour des types de données incorrects ou l'ajout d'une table existante.

#### `test_removeTable`
- Vérifie la suppression d'une table de l'attribut `tables`.
- Vérifie les exceptions levées lors de la suppression d'une table non existante.

#### `test_findTableWithNumber`
- Vérifie la recherche d'une table par son numéro.
- Vérifie les exceptions levées pour une recherche infructueuse ou un numéro incorrect.

#### `test_to_json`
- Vérifie la conversion des tables en un objet JSON.

#### `test_from_json`
- Vérifie la reconstruction d'un `TableManager` à partir de données JSON.



### Exécution des Tests

Pour exécuter ces tests, lancez `unittest.main()` depuis le fichier contenant ces tests.

***
[Lien vers les tests](https://github.com/IchikyOtsu/appMondial/blob/Wei/test/test_tableManager.py) 

[Voici le lien qui mène à la classe tableManager](https://github.com/IchikyOtsu/appMondial/blob/Wei/utils/classes/tableManager.py)
 
[Voici le lien qui mène à l'excel contenant les valeurs à tester](https://ephec-my.sharepoint.com/:x:/r/personal/he202225_students_ephec_be/_layouts/15/Doc.aspx?sourcedoc=%7B5144D39B-DA3D-406D-AFC4-77B76B465043%7D&file=excel.xlsx&action=default&mobileredirect=true)