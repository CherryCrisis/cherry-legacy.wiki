## Présentation : 
Le resource manager sert à gérer toutes les ressources du projet. On peut facilement ajouter de nouveaux type de ressources, le resource manager va les gérer automatiquement. Les ressources peuvent aussi être gérer en [multithread](ThreadPool.md) avec un [système de callback](Event System) qui va être appelé lorsque la ressource à fini d'être chargé.
## Sommaire :
* [Fichiers associés](#fichiers)
* [Fonctionnement](#fonctionnement)
  * [Resource](#resource)
  * [Resource Manager](#resource-manager)
* [UML](#uml)
* [Utilisation](#utilisation)
  * [Charger une ressource](#méthodes)
  * [Création d'une class ressource](#class-resource)
* [Exemple d'utilisation](#exemple)
  * [Charger une ressource](#chargement-ressource)
  * [Charger une ressource en multithread](#chargement-ressource-multi)
  * [Autre exemple](#autre-exemple)

## Fichiers associés: <a name="fichiers"></a>  
### *Source CPP:* [CherryEngine\\src; CherryEngine\\include]
(Filtre: [Resource])
* resource_manager.*  
* resource_container.* 
* resource.*   

## Fonctionnement : <a name="fonctionnement"></a>
### *Resource:* <a name="resource"></a> 
   Les ressources (mesh, texture, shader, ...) sont dérivé d'une classe Resource<T> qui elle même est dérivé de AResource pour permettre une meilleurs gestion par le resource manager.
   Resource<T> posséde des events (OnLoaded, OnPreReloaded, OnReloaded, OnDeleted) auquel tout le monde peut s'abonner.

```c++
enum class EResourceState
{
	EMPTY,
	LOADING,
	LOADED,
	DESTROYED,
};

class CCENGINE_API AResource
{
	...

		//Correspond au statut de la ressource
		std::atomic<EResourceState> m_resourceState;

	//Correspond au chemin du fichier où ce trouve la ressource
	std::filesystem::path m_filepath;

	virtual void Delete() = 0;

	...
};

template<class T>
class Resource : public AResource
{
	...

		Event<std::shared_ptr<T>> m_OnLoaded{};
	Event<std::shared_ptr<T>> m_OnPreReloaded{};
	Event<std::shared_ptr<T>> m_OnReloaded{};
	Event<> m_OnDeleted{};

	void DeleteResource();

	//Appel l'event m_OnPreReloaded 
	//Reload la resource
	//Appel l'event m_OnReloaded 
	template<typename... Args>
	static void ReloadResource(std::shared_ptr<T> resource, Args... args);

	...
};
```
Exemple d'une class resource :
```c++
class MyResource : public Resource<MyResource>
{
	...
		MyResource(const char* filepath) : Resource(filepath) {}

	//Cette fonction est appelé par le ressource manager lorsqu'il charge la ressource
	static Load(std::shared_ptr<ResourceExemple> resource, ...);

	void Delete() override;
	void Reload();
	...
};
```

### *Resource Manager :* <a name="resource-manager"></a>  

Lorsque l'on va vouloir rajouter une ressource celle-ci va être stocké en fonction de son type pour une meilleurs optimisation et eviter les casts.  
 On peut donc avec le resource manager : charger, décharger, recharger, renommer une resource.

```c++
class ResourceManager : public Singleton<ResourceManager>
{
private:
	std::map<std::type_index, std::unique_ptr<AResourcesContainer>> m_resources;

	//Créer la ressource et l'ajoute dans le resource container correspondant à son type
	//Si le resource container correspondant au type n'existe pas il est créé
	template<class T>
	std::shared_ptr<T> CreateResource(const char* filepath);

	template<class T, typename... Args>
	void ResourceManager::AddResourceWithCallback(std::shared_ptr<T> resource,
		std::shared_ptr<CCCallback::AWrapCallback> wrappedCallback, Args... args);

public:
	// Verifie si la ressource existe déjà (si verifIsExist == true)
	// Créer la ressource avec CreateResource(filepath);
	template<class T>
	std::shared_ptr<T> AddResourceRef(const char* filepath, bool verifIsExist = true);

	//Créer la ressource avec AddResourceRef()
	//Load la ressource si elle ne l'est pas déjà
	//args : ce sont les argument de la fonction static Load(shared_ptr<T>, ...) de la resource
	template<class T, typename... Args>
	std::shared_ptr<T> AddResource(const char* filepath, bool verifIsExist, Args... args);

	//Créer la ressource avec AddResourceRef()
	//Ajoute la fonction AddResourceWithCallback(...) dans la threadpool
	//args : ce sont les argument de la fonction static Load(shared_ptr<T>, ...) de la resource
	//callback correspond a la fonction qui sera appelé par l'event OnLoaded
	template<class T, typename... Args>
	std::shared<T> AddResourceMultiThreads(const char* filepath, bool verifIsExist,
		std::shared_ptr<CCCallback::ACallback<std::shared_ptr<T>>> callback, Args&&... args);

	//Renvoit la ressource stocker dans le resource manager voulu avec le filepath
	template<class T>
	std::shared_ptr<T> GetResource(const char* filepath);

	//Decharge toute les ressources qui ne sont pas utilisé
	void Purge();

	//Decharge la ressource qui correspond au filepath
	template<class T>
	void Remove(const char* filepath);

	//Reload la ressource qui correspond au filepath
	template<class T, typename... Args>
	void Reload(const char* filepath, Args... args);

	//Rename la ressource qui correspond au filepath par newFilepath
	template<class T>
	void Rename(const std::filesystem::path& filepath, const char* newFilepath);
};
```
## UML : <a name="uml"></a> 
![UML_resource_manager](UML_resource_manager.jpg)
## Utilisation : <a name="utilisation"></a>  

### *Charger une ressource :* <a name="methodes"></a>  
Il y a trois méthodes pour charger une ressource.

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
    Cette méthode est la plus souvent utilisé elle sert tout simplement à créer la ressource et à la 
   load.

- AddResourceMultiThreads :
    ```c++
    template<class T, typename... Args>
    void AddResourceMultiThreads(const char* filepath, bool verifIsExist,
	std::shared_ptr<CCCallback::ACallback<std::shared_ptr<T>>> callback, Args&&... args);
    ```
    Cette méthode créer la ressource et la charge en multithread lorsque la ressource est charger l'event OnLoaded est appelé par le ressource manager sur la thread principale

### *Création d'une class Ressource :* <a name="class-resource"></a> 

   ```c++
	class MyResource : public Resource<MyResource >
	{
		... 
		MyResource(const char* filepath) : Resource(filepath) {}
		
		//Cette fonction est appelé par le ressource manager lorsqu'il charge la ressource
		static Load(std::shared_ptr<ResourceExemple> resource, ...);

		void Delete() override;
		void Reload();
		...
	};
   ```

## Exemple d'utilisation : <a name="exemple"></a> 

### *Charger une ressource :* <a name="chargement-ressource"></a> 
   ```c++
	void Foo()
	{
		ResourceManager* resourceManager = ResourceManager::GetInstance();
	
		std::shared_ptr<MyResource> myResource = resourceManager->AddResource<MyResource>("Assets/myResource.obj", true);
	}

   ```

### *Charger une ressource en multithread:* <a name="chargement-ressource-multi"></a> 
   ```c++
	void Bar(std::shared_ptr<MyResource> myResource)
	{
		...
	}

	void Foo()
	{
		ResourceManager* resourceManager = ResourceManager::GetInstance();
	
		auto callback = CCCallback::BindCallback(&Bar);
		std::shared_ptr<MyResource> myResource = resourceManager->AddResourceMultiThreads<Model>("Assets/MyResource.obj", true, callback);
	}
   ```

### *Autre exemple :* <a name="autre-exemple"></a> 
   ```c++
	void Foo()
	{
		ResourceManager* resourceManager = ResourceManager::GetInstance();
	
		if (std::shared_ptr<MyResource> myResource = resourceManager->GetResource<MyResource>("Assets/model.obj"))
		{
			if (myResource->GetResourceState() == EResourceState::LOADED)
			{
				Bar();
			}
		}
	}
   ```

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)