## Presentation :
Le système de scripting C# embarqué dans le moteur permet aux développeurs Gameplay de programmer leurs propres comportements d'entité. Ce système repose sur l'utilisation de mono et de SWIG.

## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement des modules](#modules)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fonctionnement :
Grâce à mono et un wrapper C++ fait-maison, le moteur peut interpréter n'importe quel script C# tant qu'il sait comment interagir avec celui-ci.  
Grâce à SWIG, le développeur moteur peut facilement interfacer ses classes et ses fonctions C++, afin de pouvoir les utiliser en C#.  
A partir de là, les scripts utilisateurs peuvent interagir directement avec la scène courante ainsi que ses entités et inversement.

## Utilisation :
## Exemple d'utilisation :
## A venir :
Plus tard ce système permettra également de programmer [son propre pipeline de rendu](rendering), voir même ses propres matériaux. 

## References :
* https://www.swig.org/
* https://www.mono-project.com/docs/advanced/embedding/
* http://docs.go-mono.com

[Haut-de-page](rendering) - [Home](home)