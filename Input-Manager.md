## Presentation : 
L'input manager sert à gérer les inputs de l'utilisateur dans l'editor ou dans le jeu.
## Sommaire :
## Fonctionnement :
Les Inputs sont séparés dans différents Input Contexts. Lorsqu'une touche est appuyée, elle renvoie un [callback](Event System) au le context à update. Cela permet pour une même touche d'avoir une utilisation différente selon le context dans lequel elle est utilisée, par exemple en editor ou in-game.
Les contexts sont activés par scope :
```c++ PushContext``` permet d'activer un context specifique jusqu'à l'appel de ```c++ PopContext```. Tous les appels a des Inputs durant ce scope se feront uniquement dans ce context.

Un context contient des Actions qui peuvent être soit des clés simples, soit des Axes (Une key positive et une négative). Une actions peut avoir plusieurs clés ou axes:

## Utilisation :
Les Inputs du jeu sont customisables dans les Project Settings pour y ajouter des Actions.
Plusieurs méthodes permettent d'utiliser les actions :
```c++

## References :