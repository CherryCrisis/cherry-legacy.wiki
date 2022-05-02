## Présentation : 
Le systeme physique du moteur est une implementation des bases de la librairie de Nvidia PhysX.  
Le Physic Manager fait le lien entre le moteur et la librairie.
## Sommaire :
1. [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement du manager](#manager)
2. [Utilisation](#utilisation)
3. [Exemple d'utilisation](#exemple)
4. [A venir](#coming-next)
5. [References](#references)

## Fonctionnement : <a name="fonctionnement"></a>
### *Description principale:* <a name="main-desc"></a>  
Afin de s'adapter au système de Cell, les physiques doivent être calculées relativement à chaque cell et aux entités qui s'y trouvent.  Le système de physique utilise donc le système de pxScene de PhysX permettant de séparer les composant physx de chaque entités et de séparer automatiquement les collisions.

### *Fonctionnent du Manager :* <a name="manager"></a> 
L'utilisation de physX est caché derrière une interface afin que l'utilisateur n'est pas besoin d'interagir directement avec la librairie. Ainsi lorsqu'une Behaviour de physique est ajouté à une entité, elle s'enregistre automatiquement auprès de Physic Manager créant un PhysicActor avec la fonction ```Register``` de son type.  
Lorsqu'une Cell est ajouté, elle s'enregistre automatiquement créant une PhysicScene avec la fonction ```Register```.
```c++
class CCENGINE_API PhysicManager : public Singleton<PhysicManager>
{
private:
	std::vector<PhysicActor*> m_physicActors;
	std::vector<PhysicScene*> m_scenes;

public:
	void Register(Rigidbody* rigidbody);
	void Register(Collider* collider);

	void Unregister(Rigidbody* rigidbody);
	void Unregister(Collider* collider);

	void Register(Cell* cell);
	void Unregister(Cell* cell);
}
```
La suppression est également automatique avec la fonction ```Unregister```.

Lorsque le jeu est lancé, le Physic Manager crée un actor physic (pxActor) par entité ayant enregistré au moins une Behaviour physique puis crée une pxScene par Cell enregistrée.
```c++
void PhysicManager::Launch()
{
	for (auto& actor : m_physicActors)
		actor->CreatePxActor();

	for (auto& scene : m_scenes)
		scene->CreatePxScene();
}
```

De même, les éléments de PhysX sont détruits lorque le jeu est arrêté. Cela permet de limité les appels inutils à la librairie, lorsqu'aucune physique n'est simulée.
```c++
void PhysicManager::Stop()
{
	for (auto& actor : m_physicActors)
		actor->DestroyPxActor();

	for (auto& scene : m_scenes)
		scene->DestroyPxScene();
}
```

Ces pxActor sont ensuite liés aux pxScene selon à quelle Cell appartient leur entité lors de la création des pxScene.

Les Behaviour physique sont ainsi la seul chose avec laquelle l'utilisateur doit intéragir.

## Utilisation :
Il y a trois méthodes différente :

- AddResourceRef : 

    ```c++
    template<class T>
    std::shared_ptr<T> AddResourceRef(const char* filepath, bool verifIsExist = true);
    ```
    On utilise cette méthode lorsque l'on veut seulement créer uneréférence de la ressource pour 
la stocker dans le ressource manager, et grâce à ça on va soit pouvoir s'occuper de charger la 
ressource manuellement ou la load plus tard par le resource manager avec les deux autres 
méthodes.

- AddResource :
    ```c++
    template<class T, typename... Args>
    std::shared_ptr<T> AddResource(const char* filepath, bool verifIsExist, Args... args);
    ```
    Cette méthode est la plus souvent utilisé elle sert tout simple à créer la ressource et à la 
   load.

- AddResourceMultiThreads :
    ```c++
    template<class T, typename... Args>
    void AddResourceMultiThreads(const char* filepath, bool verifIsExist,
	std::shared_ptr<CCCallback::ACallback<std::shared_ptr<T>>> callback, Args&&... args);
    ```
    Cette méthode fait un AddResource mais en multithread. 
   



## References :