# Création d'un exécutable distribuable avec PyInstaller et Eel

Pour notre projet nous avons choisi d'utiliser PyInstaller pour empaqueter notre application dans un programme pouvant être exécuté sur un ordinateur sans qu'un interpréteur Python soit installé.

## Installation

Pour installez PyInstaller on a utilisé la commande `pip3.10 install PyInstaller`.

## Utilisation d'Eel avec PyInstaller

Nous avons choisi d'utiliser Eel pour sa facilité d'utilisation et les avantages de la technologie Web. Son utilisation avec PyInstaller diffère un peu de la méthode classique. Il faut utiliser la comande via Eel comme on doit y intégrer notre dossier Web.

```shell
python -m eel [le_script_main] [le_dossier_web]
```

[Lien vers notre main exécutable (sous macOS il ne s'agit pas d'un .exe !)](https://github.com/IchikyOtsu/appMondial/tree/Wei/dist/main)
