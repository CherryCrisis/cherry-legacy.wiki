## Presentation:
L'éditeur est un .exe séparé de l'engine, ce dernier étant importé en dll. Il s'occupe de gérer le contexte de fenêtrage ainsi que l'affichage des outils d'édition du jeu.
## Sommaire:
* [Fonctionnement](#fonctionnement) 
* [Utilisation](#utilisation)
* [Exemple d'Utilisation](#usage-example)
* [References](#references)
## Fonctionnement:<a name="fonctionnement"></a>  
La fonction __EditorManager__ contient tout les __panels__ de l'éditeur et permet de faire le lien entre les callback de [GLFW](https://www.glfw.org/) et l'[Input Manager](Input Manager)
```c++
//Classe Panel virtuelle 
class Panel
{
 virtual void Render() = 0;
 virtual void ContextCallback() {};
 void Toggle(bool state) { m_isOpened = state; }
 Panel(bool spawnOpened = true) : m_isOpened(spawnOpened) {}
};
```
Implementation du keyboard callback par le biais d'une lamba dans l'editeur
```c++
    glfwSetKeyCallback(window, [](GLFWwindow* w, int k, int s, int a, int m)
    {
        static_cast<EditorManager*>(glfwGetWindowUserPointer(w))->inputs->KeyCallback(w, k, s, a, m);
    });
```

Des notifications peuvent être très simplement appelées : 
 ```c++
    static void SendNotification(const char* title, ENotifType type, float displayTime = 3.f);
```
## Utilisation:<a name="utilisation"></a>  
## Exemple d'utilisation:<a name="usage-example"></a>
## References:<a name="references"></a>    

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)