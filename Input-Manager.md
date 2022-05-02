## Presentation : 
L'input manager sert à gérer les inputs de l'utilisateur dans l'editor ou dans le jeu.
## Sommaire :
## Fonctionnement :
Les Inputs sont séparés dans différents Input Contexts. Lorsqu'une touche est appuyée, elle renvoie un [callback](Event System) au le context à update. Cela permet pour une même touche d'avoir une utilisation différente selon le context dans lequel elle est utilisée, par exemple en editor ou in-game.
Les contexts sont activés par scope :
```PushContext``` permet d'activer un context specifique jusqu'à l'appel de ```PopContext```. Tous les appels a des Inputs durant ce scope se feront uniquement dans ce context.

Un context contient des Actions qui peuvent être soit des clés simples, soit des Axes (Une key positive et une négative). Une actions peut avoir plusieurs clés ou axes:

## Utilisation :
Les Inputs du jeu sont customisables dans les Project Settings pour y ajouter des Actions.
Plusieurs méthodes permettent d'utiliser les actions et les inputs :
```c++
bool GetKey(Keycode key);                // Retourne true si la Key est maintenue
bool GetKeyDown(Keycode key);            // Retourne true si la Key est appuyée
bool GetKeyUp(Keycode key);              // Retourne true si la Key est relachée
	
bool GetKey(const char* keyName);        // Retourne true si l'action est maintenue
bool GetKeyDown(const char* keyName);    // Retourne true si l'action est appuyée
bool GetKeyUp(const char* keyName);      // Retourne true si l'action est relachée
	
float GetAxis(const char* axisName);     // Retourne la valeur de l'action entre -1 et 1
	
CCMaths::Vector2 GetMouseWheel();        // Retourne le delta de la Wheel, seul l'axe Y est utilisé sur les souris standard.
CCMaths::Vector2 GetMousePos();          // Retourne la position actuelle de la souris (par rapport à la position d'origine au lancement)
CCMaths::Vector2 GetMouseDelta();        // Retourne le delta de position de la souris (par rapport à la position de la frame précédente)
```

## A venir:
Bind des fonctions sur les actions pour qu'elles soient appelé automatiquement lorsque l'action est utilisée.

## References :