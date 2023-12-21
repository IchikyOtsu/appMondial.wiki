## Présentation
**Eel** est un module Python qui permet de créer des applications de bureau légères en utilisant les technologies web (HTML, CSS, et JavaScript). Il est souvent comparé à Electron, mais il est plus léger et spécifiquement conçu pour Python.

## Installation
Pour installer Eel, on a utilisé cette commande :
```bash
pip install eel
```

## Comment ça marche?
Eel expose nos fonctions Python à JavaScript et inversement. Cela vous permet de construire l'interface utilisateur de votre application en HTML/CSS, tout en gardant la logique de l'application en Python.

### Exemple simple:
1. **Créer un fichier Python (app.py):**
```python
import eel
eel.init('web')  # Dossier où se trouvent vos fichiers web

@eel.expose  # Expose cette fonction à JavaScript
def ma_fonction(x):
    return x * 3

eel.start('main.html')  # Lance l'interface utilisateur
```

2. **Créer un fichier HTML (main.html) dans un dossier 'web':**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Ma première App Eel</title>
</head>
<body>
    <h1>App avec Eel</h1>
    <script type="text/javascript">
        eel.ma_fonction(3)(function(retour){
            alert('Python a retourné: ' + retour);
        });
    </script>
</body>
</html>
```

## Cas d'utilisation
- Des applications de bureau pour des outils internes
- Des prototypes rapides d'applications
- Des outils éducatifs ou de démonstration

## Notre utilisation 
Liens de notre dossier [Web](https://github.com/IchikyOtsu/appMondial/tree/Wei/web)

Liens de notre [main.py à la ligne de l'utilisation de Eel](https://github.com/IchikyOtsu/appMondial/blob/Wei/main.py#L18)

## Ressources supplémentaires
- [Documentation officielle de Eel](https://github.com/ChrisKnott/Eel)