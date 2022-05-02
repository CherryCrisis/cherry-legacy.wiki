## Presentation :
Le système de rendu du moteur est un système complexe pouvant être customisable facilement. Celui-ci repose principalement sur de l'*OOP* et de la templatisation de fonctions.

## Sommaire :


## Fonctionnement :
Pour s'adapter au système de Cell, le système de rendu doit pouvoir être local par rapport aux Cells. Afin d'être implémenté facilement, celui-ci repose en 2 grandes structures principales: Une structure de *rendering pipeline* et une structure de *renderpass*.
Les renderpasses s'occupent de faire les appels graphiques fondamentaux d'une pass de rendu (draw d'une skybox, draw de l'ensemble des objets lit), elle s'occupe d'activer et paramétrer les graphical capabilities. Les rendering pipelines se chargent, quant à eux, de lier les renderpasses ensemble (ex: entre les passes de lit et de bloom). Elles peuvent également être utilisées afin d'optimiser les calls *GPU*. Ces structures 

## Utilisation :
## References :