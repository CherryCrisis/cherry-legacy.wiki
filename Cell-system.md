## Presentation :
Afin d'avoir un rendu répondant aux attentes d'un moteur non-euclidien, nous avons décidé de mettre à jour un système de partitionnement de l'espace vieux du siècle dernier. Ce système de cell nous permet, entre autres, de superposer plusieurs cells sur le même espace.

## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Comportement lors d'un changement de cell](#cell-change)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fonctionnement :
### *Description principale:* <a name="main-desc"></a>  
Le cell système que nous avons développé repose sur une optimisation des premiers moteurs de jeu: Dessiner à l'écran uniquement les salles dont les entrées sont visibles.  
En passant par un affichage de portail, il est facile de partitionner une scène en cellules.
Les cellules correspondent à un groupe d'entités et de portails, les cellules n'ont pas de position, ni de rotation, ni de taille. 

### *Comportement lors d'un changement de cell:* <a name="cell-change"></a>  
Lorsqu'un objet traverse un portail, il est déplacé dans la scène dans laquelle il renvoie. Les [objets physiques](Physic Manager) changent de [scène physique](Physic Manager). Les [Renderers](Rendering.md) et les [Viewers](Rendering.md) s'abonnent aux objets de la cell auxquels ils peuvent s'abonner. D'autres callbacks au niveau des Behaviours sont appelés au même moment, afin de pouvoir track l'évolution du changement de cell depuis le [Scripting](Projects/Engine%20programming/CherryCrisis/Wiki/Scripting.md).  
Un objet qui change de cellule peut appartenir à deux cellules à la fois s'il se trouve entre deux portails. Pour se faire, un objet ne se *retire jamais réellement* d'une cell, il rejoint une cellule, ou alors il l'a quitte. Si l'objet ne quitte jamais une cell, alors il lui appartient.

## UML: <a name="uml"></a>
![CellSystem](CellSystem.jpg)

## Utilisation : <a name="utilisation"></a>
L'utilisateur peut créer une nouvelle cell et y ajouter déplacer objets. Créer des portails et les liés à la cell créer afin de le traverser et de changer de cell.

## A venir : <a name="coming-next"></a>
[Sérialization](Projects/Engine%20programming/CherryCrisis/Wiki/Serialization.md) des cells créées depuis l'éditeur.

## References : <a name="references"></a>
* https://docs.panda3d.org/1.10/python/programming/render-attributes/occlusion-culling/portal-culling
* https://en.wikipedia.org/wiki/Portal_rendering

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)