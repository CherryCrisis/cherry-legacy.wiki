## Présentation : 
Le resource manager sert à gérer toutes les ressources du projet. On peut facilement ajouter de nouveaux type de ressources, le resource manager va les gérer automatiquement. Les ressources peuvent aussi être gérer en [multithread](Threadpool) avec un [système de callback](Event System) qui va être appelé lorsque la ressource à fini d'être chargé.
## Sommaire :
## Fonctionnement :
- Resource :
   Les ressources (mesh, texture, shader, ...) sont dérivé d'une classe Resource<T> qui elle même est dérivé de AResource pour permettre une meilleurs gestion par le resource manager.
   Resource<T> posséde des events (OnLoaded, OnPreReloaded, OnReloaded, OnDeleted) auquel tout le monde peut s'abonner.
   
   ```c++
   class CCENGINE_API AResource
   {
   protected:
   	   std::atomic<EResourceState> m_resourceState;

	   virtual void Delete() {};

   public:
	   std::filesystem::path m_filepath;

	  AResource(const std::filesystem::path& filepath)
		  : m_filepath(filepath)
	  {
		  m_resourceState.store(EResourceState::EMPTY);
	}

	virtual ~AResource() = default;

	void SetFilepath(const char* filepath) { m_filepath = filepath; }
	std::string GetFilepath() { return m_filepath.string(); }
	std::filesystem::path* GetFilesystemPath() { return &m_filepath; }

	EResourceState GetResourceState() { return m_resourceState.load(); }
	void SetResourceState(EResourceState resourceState) { m_resourceState.store(resourceState); }


};
   ```

- Resource Manager :  
Lorsque l'on va vouloir rajouter une ressource celle-ci va être stocké dans un des resources container correspondant au type de la ressource.

```c++
class CCENGINE_API ResourceManager : public Singleton<ResourceManager>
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
	template<class T, typename... Args>
	std::shared_ptr<T> AddResource(const char* filepath, bool verifIsExist, Args... args);

        //Créer la ressource avec AddResourceRef()
        //Ajoute la fonction AddResourceWithCallback(...) dans la threadpool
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