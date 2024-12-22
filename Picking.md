## Présentation:
L'édition de scène est primordial dans la création d'un jeu. Le picking permet de sélectionner des entités de manière naïve en cliquant sur le rendu graphique d'un objet.
## Sommaire :
* [Fichiers associés](#fichiers)
* [Fonctionnement](#fonctionnement) 
* [Utilisation](#utilisation)
* [Exemple d'Utilisation](#usage-example)
* [References](#references)

## Fichiers associés: <a name="fichiers"></a>  
### *Source CPP Engine:* [CherryEngine\\src\\panels; CherryEngine\\include\\panels]
* Picking/pickinger.*   
* Picking/picking_renderpass.*   
### *Source CPP Editeur:* [CherryEditor\\src; CherryEngine\\include]
* scene_displayer.cpp -> ligne 163   
## Fonctionnement:<a name="fonctionnement"></a>
Le picking inclus dans le moteur marche par __passe de rendu__. Tout les objets sont rendus a l'écran avec un id converti en couleur. Une fois le framebuffer rendu, on peut connaitre l'objet rendu à une position (x,y) grâce à la couleur affichée, qui se traduit par l'id de l'objet en question.
```c++
// Transformation des ID en couleur
CCMaths::Vector3 RGB(uint32_t ID)
{
	CCMaths::Vector3 Res = {};
	Res.b = ((Color & 0x00ff0000) >> 16) / 255.f;
	Res.g = ((Color & 0x0000ff00) >> 8) / 255.f;
	Res.r = ((Color & 0x000000ff) >> 0) / 255.f;
	return Res;
}

// Transformation des couleurs en ID
uint32_t ColorToID(unsigned char color[3]) 
{
		return 
		color[0] +
		color[1] * 256 +
		color[2] * 256 * 256;
}
```
```c++
// Lecture du buffer pour en extraire la couleur/ID
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
unsigned char data[3];
glReadPixels((int)x, (int)y, 1, 1, GL_RGB, GL_UNSIGNED_BYTE, data);
```
## Utilisation:<a name="utilisation"></a>
Le picking est disponible à partir de la classe statique __Pickinger__.
Il faut toutefois porter une attention a la place du framebuffer sur l'écran :
Par exemple le rendu de scène de l'éditeur ne commence pas en (0,0), ce qui est le cas des coordonnées souris et un changement de référentiel doit être appliqué.
```c++
class Pickinger 
{
   static Entity* GetEntity(float x, float y);
   static Entity* GetEntity(const CCMaths::Vector2& position);
}
```
#### Picking framebuffer 
___
![Picking framebuffer](picking.PNG)

## Exemple d'utilisation:<a name="usage-example"></a>
Internalement, nous utilisons le picking afin de sélectionner les objets dans la scène par le biais suivant : 
```c++
CCMaths::Vector2 mousePos  = InputManager::GetInstance()->GetMousePos();
ImVec2 bufferPos = ImGui::GetWindowContentRegionMin();
// Changement de référentiel 
CCMaths::Vector2 mousebufferPos = { mousePos.x - (ImGui::GetWindowPos().x + bufferPos.x), mousePos.y - (ImGui::GetWindowPos().y + bufferPos.y)};
Entity* e = Pickinger::GetEntity(mousebufferPos);
```
## References:<a name="references"></a>

- http://www.opengl-tutorial.org/fr/miscellaneous/clicking-on-objects/picking-with-an-opengl-hack/

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)