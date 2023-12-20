## Tests Unitaires pour `TableManager`

Ce dépôt contient une série de tests unitaires pour vérifier le bon fonctionnement de la classe `TableManager`.

### Description

La classe `TableManager` gère une collection de tables et fournit des méthodes pour manipuler ces tables, telles que `addTable`, `removeTable`, `findTableWithNumber`, `to_json`, et `from_json`.

### Méthodes testées

#### `test_init`
- Vérifie si l'attribut `tables` est initialisé vide lors de la création d'une instance de `TableManager`.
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

<!-- #### `test_afficher_table` (Commenté)
- Vérifie l'affichage des tables dans la sortie standard.
- Utilise `StringIO` pour capturer la sortie et vérifier si elle correspond à la sortie attendue. -->

### Exécution des Tests

Pour exécuter ces tests, lancez `unittest.main()` depuis le fichier contenant ces tests.
