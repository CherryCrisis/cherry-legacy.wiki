## Présentation:
L'édition de scène est primordial dans la création d'un jeu. Le picking permet de sélectionner des entités de manière naïve en cliquant sur le rendu graphique d'un objet.
## Sommaire :
* [Fonctionnement](#fonctionnement) 
* [Utilisation](#utilisation)
* [Exemple d'Utilisation](#usage-example)
* [References](#references)
## Fonctionnement:<a name="fonctionnement"></a>
Le picking inclus dans le moteur marche par __passe de rendu__. Tout les objets sont rendus a l'écran avec un id converti en couleur. Une fois le framebuffer rendu, on peut connaitre l'objet rendu à une position (x,y) grâce à la couleur affichée, qui se traduit par l'id de l'objet en question.
## Utilisation:<a name="utilisation"></a>
Le picking est disponible à partir de la classe statique __Pickinger__.
```c++
class Pickinger 
{
   static Entity* GetEntity(float x, float y);
   static Entity* GetEntity(const CCMaths::Vector2& position);
}
```
#### Picking framebuffer 
___
![Picking framebuffer](uploads/e31127db0e7144c72b480e8662017ec8/picking.PNG)

## Exemple d'utilisation:<a name="usage-example"></a>
Le picking est très utile pour sélectionner un objet dans la scène 
## References:<a name="references"></a>