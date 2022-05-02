## Presentation : 
L'input manager sert à gérer les inputs de l'utilisateur dans l'editor ou dans le jeu. On peut facilement ajouter de nouvelles actions soit en key unique soit en axes.
## Sommaire :
## Fonctionnement :
Les Inputs sont séparés dans différents Input Contexts. Lorsqu'une touche est appuyée, elle renvoie un [callback](Event System) selon le context update actif. Cela permet pour une même touche d'avoir une utilisation différente selon le context dans lequel elle est utilisée, par exemple en editor ou in-game.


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