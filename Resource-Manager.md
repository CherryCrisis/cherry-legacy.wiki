## Presentation : 
Le resource manager sert à gérer toutes les ressources du projet. On peut facilement ajouter de nouveaux type de ressources, le resource manager va les gérer automatiquement. Les ressources peuvent aussi être gérer en [multithread](Threadpool) avec un [système de callback](Event System) qui va être appelé lorsque la ressource à fini d'être chargé.
## Sommaire :
## Fonctionnement :
Lorsque l'on va vouloir rajouter une ressource celle-ci va être stocké dans un des resources container correspondant au type de la ressource.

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
On utilise cette méthode lorsque l'on veut seulement créer une référence de la ressource pour la stocker dans le ressource manager, et grâce à ça on va soit pouvoir s'occuper de charger la ressource manuellement ou la load plus tard par le resource manager avec ces deux autres méthodes  :

## References :