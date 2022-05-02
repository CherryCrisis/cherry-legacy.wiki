## Presentation : 
Le resource manager sert à gérer toutes les ressources du projet. On peut facilement ajouter de nouveaux type de ressources, le resource manager va les gérer automatiquement. Les ressources peuvent aussi être gérer en [multithread](Threadpool) avec un [système de callback](Event System) qui va être appelé lorsque la ressource à fini d'être chargé.
## Sommaire :
## Fonctionnement :
Lorsque l'on va vouloir rajouter une ressource celle-ci va être stocké dans un des resources container correspondant au type de la ressource...

```c++
class CCENGINE_API ResourceManager : public Singleton<ResourceManager>
{
private:
	std::map<std::type_index, std::unique_ptr<AResourcesContainer>> m_resources;

        //Créer la ressource et l'ajoute dans le resource container correspondant à son type
        //Si le resource container correspondant au type n'existe pas il est créé
	template<class T>
	std::shared_ptr<T> CreateResource(const char* filepath);

public:
        // Verifie si la ressource existe déjà (si verifIsExist == true)
        // Créer la ressource avec CreateResource(filepath);
	template<class T>
	std::shared_ptr<T> AddResourceRef(const char* filepath, bool verifIsExist = true);

	template<class T, typename... Args>
	std::shared_ptr<T> AddResource(const char* filepath, bool verifIsExist, Args... args);

	template<class T, typename... Args>
	void AddResourceMultiThreads(const char* filepath, bool verifIsExist,
		std::shared_ptr<CCCallback::ACallback<std::shared_ptr<T>>> callback, Args&&... args);

	//Renvoit la ressource stocker dans le resource manager voulu avec le filepath
	template<class T>
	std::shared_ptr<T> GetResource(const char* filepath);

	//Decharge toute les ressources qui ne sont pas utilisé
	void Purge();

	template<class T>
	void Remove(const char* filepath);

	template<class T, typename... Args>
	void Reload(const char* filepath, Args... args);

	template<class T>
	void Rename(const std::filesystem::path& filepath, const char* newFilepath);
};
```

```c++
std::map<std::type_index, std::unique_ptr<AResourcesContainer>> m_resources;
```
   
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