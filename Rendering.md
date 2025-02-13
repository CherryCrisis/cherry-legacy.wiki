## Presentation :
Le système de rendu du moteur est un système complexe pouvant être customisable facilement. Celui-ci repose principalement sur de l'[OOP](https://fr.wikipedia.org/wiki/Programmation_orient%C3%A9e_objet) et de la templatisation de fonctions.

## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement des modules](#modules)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fonctionnement : <a name="fonctionnement"></a>
### *Description principale:* <a name="main-desc"></a>  
Afin de s'adapter au [système de Cell](cell system), le système de rendu doit pouvoir être local par rapport aux [Cells](cell system). Afin d'être implémenté facilement, celui-ci repose en 2 grandes structures principales: Une structure de *rendering pipeline* et une structure de *renderpass*.

Les renderpasses s'occupent de faire les appels graphiques fondamentaux d'une pass de rendu (draw d'une skybox, draw de l'ensemble des objets lit), elle s'occupe d'activer et paramétrer les graphical capabilities.  
Les rendering pipelines se chargent, quant à elles, de lier les renderpasses ensemble (ex: entre les passes de lit et de bloom). Elles peuvent également être utilisées afin d'optimiser les calls *GPU*.

Ces structures doivent être utilisées par héritage, elles correspondent fondamentalement à ceci:

```c++
class ARenderPass
{
        // Programme généré automatiquement à la construction
	std::shared_ptr<ShaderProgram> m_program;
        
        // Génération du programme en fonction des inputs
	ARenderPass(const char* pipelineName, const char* vert, const char* frag);

        // Abonnement des Renderers adaptés
	template <typename RendererT>
	bool Subscribe(RendererT* toGenerate);

        // Désabonnement des Renderers déjà abonnés
	template <typename RendererT>
	void Unsubscribe(RendererT* toGenerate)m
};

class ARenderingPipeline
{
        // Ensemble des Passes déjà existantes
	std::unordered_map<std::string, ARenderPass*> m_existingRenderpasses;

	ARenderPass* GetRenderpass(const char* typeName);

	template <class SubPipelineT>
	constexpr SubPipelineT* GetSubpipeline();

	template <class SubPipelineT>
	constexpr SubPipelineT* LoadSubpipeline();

	template <class SubPipelineT, class RendererT>
	void SubscribeToPipeline(RendererT* renderer);

	template <class SubPipelineT, class RendererT>
	void UnsubscribeToPipeline(RendererT* renderer);

	virtual void Execute(Framebuffer& frambuffer, Viewer* viewer) = 0;
};
```

### *Fonctionnement des modules:* <a name="main-desc"></a>  

Afin d'être le plus maléable possible et afin de fonctionner en harmonie avec le [Cell system](cell system), les renderpasses fonctionnent grâce à un système d'abonnement. Les renderpasses et les Renderers doivent être programmés en accord. Pour être compatible à plusieurs renderpasses, un Renderer peut implémenter un pointeur de classe *GPU* vide, permettant aux renderpasses auxquelles il se souscrit de stocker n'importe quelle information qu'il génère lui-même (ex: les VAOs, les EBOs).

Les renderpasses peuvent être interprétés comme des modules de rendu, celles-ci peuvent être utilisées dans différents pipelines de rendu, mais également hors d'un système de pipeline.

Les pipelines de rendu et les passes de rendu écrivent dans le framebuffer, qui leur est entré en input, le rendu qu'ils produisent à partir des Renderers qui leur ont été fournis.

Côté Renderer, ils s'abonnent eux-mêmes aux pipelines qui se trouvent dans leur cell. Ceci se produit soit à leur création, à la création d'une portail, ou lors d'un changement de cell.

## UML : <a name="uml"></a>  
![Rendering](Projects/Engine%20programming/CherryCrisis/Wiki/uploads/2642a5389dff09218b5e6eca48041408/Rendering.jpg)

## Utilisation : <a name="utilisation"></a>
Pour être utilisé, il faut fournir au système ses trois principaux ingrédients: une classe Renderer, une classe RenderPass (qui hérite de APostProcessRenderPass, de ARenderingRenderPass ou de ARenderPass en fonction du type de rendu voulu), cette RenderPass doit être implémentée dans un RenderingPipeline mis en place à côté. Après avoir mis en place ceci, l'utilisateur est libre de mettre en place le rendu qu'il souhaite.

## Exemple d'utilisation : <a name="exemple"></a>
Voici comment un ModelRenderer s'abonnent et se désabonnent à son pipeline courant (ce pipeline courant est fourni automatiquement lorsque l'objet est ajouté à une cell)
```c++
void ModelRenderer::SubscribeToPipeline(ARenderingPipeline* pipeline)
{
	pipeline->SubscribeToPipeline<ShadowRenderPass>(this);
	pipeline->SubscribeToPipeline<BasicRenderPass>(this);
	pipeline->SubscribeToPipeline<PickingRenderPass>(this);
}

void ModelRenderer::UnsubscribeToPipeline(ARenderingPipeline* pipeline)
{
	pipeline->UnsubscribeToPipeline<ShadowRenderPass>(this);
	pipeline->UnsubscribeToPipeline<BasicRenderPass>(this);
	pipeline->UnsubscribeToPipeline<PickingRenderPass>(this);
}
```

Et voici, comment le BasicRPipeline est mis en place:
```c++
BasicRPipeline::BasicRPipeline()
{
	m_portalPass = LoadSubpipeline<PortalRenderPass>();
	m_shadowPass = LoadSubpipeline<ShadowRenderPass>();
	m_basicPass = LoadSubpipeline<BasicRenderPass>();
	m_skyboxPass = LoadSubpipeline<SkyboxRenderPass>();

	m_bloomPass = LoadSubpipeline<BloomRenderPass>();
	m_hdrPass = LoadSubpipeline<HDRRenderPass>();

	m_postprocessPass = LoadSubpipeline<BasicPostProcessRenderPass>();
}
```

## A venir : <a name="coming-next"></a>
Plus tard, à partir du [scripting C#](Projects/Engine%20programming/CherryCrisis/Wiki/Scripting.md), il sera possible de programmer en temps reel son propre systeme de rendu, ainsi que ses propres Renderers.

## References : <a name="references"></a>
* https://docs.gl/

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)