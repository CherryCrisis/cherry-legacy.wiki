## Presentation : 
L'input manager sert à gérer les inputs de l'utilisateur dans l'editor ou dans le jeu.
## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement du manager](#manager)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)

## Fonctionnement : <a name="fonctionnement"></a>
### *Description principale:* <a name="main-desc"></a> 
Les Inputs sont séparés dans différents Input Contexts.
Ils peuvent soit être appelés sous forme d'inputs simples par leur Keycode (exemple : ```Keycode::SPACE``` pour la touche espace) soit sous formes d'actions nommées.  
Ses actions ont deux types :
- inputs simples (```ActionSingle```)
- inputs doubles sur un axe (```ActionAxes```)
Chaque action peut avoir plusieurs inputs de son type.

```c++
struct InputContext
{
	std::unordered_map<Keycode, Input> m_keys;
	std::vector<Keycode> m_framePressedKeys;

	std::unordered_map<std::string, ActionAxes> m_axes;
	std::unordered_map<std::string, ActionSingle> m_buttons;

	CCMaths::Vector2 m_mouseWheel{};
	CCMaths::Vector2 m_mouseDelta{};
};
```

### *Fonctionnent du Manager :* <a name="manager"></a>
L'Input Manager a deux contexts actifs (qui peuvent être le même) sert à être mis à jour, le ```pollContext```. L'autre pour les appels, le ```fetchContext```.
Ainsi, dans le cas où le jeu est lancé mais la fenêtre de jeu n'est pas active, le context de jeu est update à chaque frame, pendant l'update du jeu, mais que seul le context de l'editor soit appelé. Cela permet par exemple, de pouvoir édité sans faire bouger la caméra du jeu lorsqu'on parcours l'inspecteur avec la souris.

Les contexts de fetching sont activés par scope :
```PushContext``` permet d'activer un context specifique jusqu'à l'appel de ```PopContext```.  Tous les appels à des Inputs ou Actions durant ce scope se feront uniquement dans ce context.

Lorsqu'une touche est appuyée, elle renvoie un [callback](Event System) au pollContext.
```c++
void InputManager::KeyCallback(GLFWwindow* window, int key, int scancode, int action, int mods)
{
	if (m_isListening)
	{
		m_listenedKey = GetKeycodeIndex((Keycode)key);
		m_isListening = false;
		return;
	}

	if (action == 2)	return;

	// action = 1 if pressed and 0 if released

	Input& input = m_pollContext->m_keys[(Keycode)key];

	input.Set(action, action, !action);

	input.m_isUpdated.Invoke(&input);

	m_pollContext->m_framePressedKeys.push_back((Keycode)key);
}
```

## UML : <a name="uml"></a>
![UML_input_manager](UML_input_manager.jpg)

## Utilisation : <a name="utilisation"></a>
Les Inputs du jeu sont customisables dans les Project Settings pour y ajouter des Actions.  
Plusieurs méthodes permettent d'utiliser les actions et les inputs :
```c++
// Retourne true si la Key est maintenue
bool GetKey(Keycode key);

// Retourne true si la Key est appuyée
bool GetKeyDown(Keycode key);

// Retourne true si la Key est relachée
bool GetKeyUp(Keycode key);


// Retourne true si l'action est maintenue
bool GetKey(const char* keyName);

// Retourne true si l'action est appuyée
bool GetKeyDown(const char* keyName);

// Retourne true si l'action est relachée
bool GetKeyUp(const char* keyName);

// Retourne la valeur de l'action entre -1 et 1
float GetAxis(const char* axisName);
	
// Retourne le delta de la Wheel, seul l'axe Y est utilisé sur les souris standard.
CCMaths::Vector2 GetMouseWheel();

// Retourne la position actuelle de la souris (par rapport à la position d'origine au lancement).
CCMaths::Vector2 GetMousePos();

// Retourne le delta de position de la souris (par rapport à la position de la frame précédente).
CCMaths::Vector2 GetMouseDelta();
```

## A venir : <a name="coming-next"></a>
Bind des fonctions sur les actions pour qu'elles soient appelées automatiquement lorsque l'action est utilisée.

[Haut-de-page](Input Manager) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)