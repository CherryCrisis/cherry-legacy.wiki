## Présentation :
L'Event System est très utilisé dans le moteur pour faire beaucoup de chose, pour savoir si une ressource chargé en multithread a fini de chargé, lorsque la position d'un objet à changé...
## Sommaire :
* [Fichiers associés](#fichiers)
* [Fonctionnement](#fonctionnement)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [References](#references)

## Fichiers associés: <a name="fichiers"></a>
### *Source CPP:* [CherryEngine\\src; CherryEngine\\include]
(Filtre: [Core])
* event.*   
* callback.*   


## Fonctionnement :
Un event peut être invoqué pour qu'il appel tout les callback d'une liste qu'il a et qui est rempli au préalable par l'utilisateur.
L'event peut avoir des arguments que l'on va devoir donner à l'invoquation de l'event.

```c++
template<class... Args>
class Event
{
    std::set<std::shared_ptr<CCCallback::ACallback<Args...>>> m_callbacks;

    //Abonne une fonction membre
    template<typename T>
    void Bind(void (T::* func)(Args... type), T* member);

    //Abonne une fonction non membre
    void Bind(void (*func)(Args... type));

    //Désabonne une fonction
    template<typename T>
    void Unbind(void (T::* func)(Args... type), T* member);

    //Désabonne une fonction non membre
    void Unbind(void (*func)(Args... type));

    //Invoque tout les callbacks de la liste m_callbacks avec les arguments donné
    void Invoke(Args&&... args);
    
    //Désabonne tout les callbacks
    void Reset();
};
```
## UML : <a name="uml"></a> 
![UML_event](UML_event.jpg)
## Utilisation :

```c++
    //Abonne une fonction membre
    template<typename T>
    void Bind(void (T::* func)(Args... type), T* member);

    //Abonne une fonction non membre
    void Bind(void (*func)(Args... type));

    //Désabonne une fonction
    template<typename T>
    void Unbind(void (T::* func)(Args... type), T* member);

    //Désabonne une fonction non membre
    void Unbind(void (*func)(Args... type));

    //Invoque tout les callbacks de la liste m_callbacks avec les arguments donné
    void Invoke(Args&&... args);
    
    //Désabonne tout les callbacks
    void Reset();
```
## Exemple d'utilisation :

```c++
void Bar(float myFloat)
{
	std::cout << std::format("myFloat = {}", myFloat) << std::endl;
}

void Foo()
{
	Event<float> m_OnEvent;

	m_OnEvent.Bind(&Bar);
	m_OnEvent.Invoke(5);

	m_OnEvent.Unbind(&Bar);
}
```

[Haut-de-page](Physic Manager) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)