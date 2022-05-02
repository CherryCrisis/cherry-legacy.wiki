## Presentation : 
Le resource manager sert à gérer toutes les ressources du projet. On peut facilement ajouter de nouveaux type de ressources, le resource manager va les gérer automatiquement. Les ressources peuvent aussi être gérer en [multithread](Threadpool) avec un [système de callback](Event System) qui va être appelé lorsque la ressource à fini d'être chargé.
## Sommaire :
## Fonctionnement :
Lorsque l'on va vouloir rajouter une ressource celle-ci va être stocké dans un des resources container correspondant au type de la ressource.

```c++
std::map<std::type_index, std::unique_ptr<AResourcesContainer>> m_resources;
```
   
## Utilisation :
## References :