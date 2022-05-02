## Presentation :
La __Serialization__ est un terme qui définit le passage de la *data* (variables, états du programme) de la RAM au disque dur et inversement, ce qui permet la sauvegarde de ces dernières une fois le programme ou l'ordinateur éteint. La norme YAML est utilisée dans ce projet par le biais de la librairie [YAML-CPP](https://github.com/jbeder/yaml-cpp).
## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Serialization](#serializer)
  * [Metadatas](#metadata)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [Scène Sérialisée](#serialized-scn)
* [References](#references)

## Fonctionnement :
La librairie [YAML-CPP](https://github.com/jbeder/yaml-cpp) fournie une classe 'node', qui représente un réseau d'informations (variables templatisées). Cette classe peut etre envoyée dans un ofstream afin d'écrire ce réseau. Le moteur propose une classe __Serializer__ statique, qui wrap la sauvegarde et chargement des différentes parties du moteur. Ce réseau d'information est représenté dans les différentes classes sérialisées par des *properties* et des *fields* regroupées dans une classe __Metadata__. 

### Serializer <a name="serializer"></a>  
---
```c++
        // Save scene
	static bool SerializeScene(Scene* scene, const char* filepath ="");
	// Load scene
	static bool UnserializeScene(std::shared_ptr<Scene> scene, const char* filepath="");

	//Save editor user things 
	static bool SerializeEditor(const char* filepath="");
	//Load editor user things 
	static bool UnserializeEditor(const char* filepath = "");


	//Save game related info for build
	static bool SerializeGame(const char* filepath);
	//Load game related info for build
	static bool UnserializeGame(const char* filepath);
```

### Metadatas <a name="metadata"></a>  
---
```c++
std::unordered_map<std::string, Field> m_fields;
std::unordered_map<std::string, CCProperty::IClearProperty*> m_properties;

	template <typename CastT, typename RefT>
	void SetField(const char* fieldName, RefT& ref);

	void SetProperty(const char* fieldName, CCProperty::IClearProperty* prop);
```
## Utilisation : <a name="utilistation"></a>  
(cf. prochain chapitre)
## Exemple d'utilisation : <a name="exemple"></a>  
### Serializer <a name="serializer-usage"></a>  
```c++
 if (IM->GetKeyDown("Save"))
    SceneManager::SaveCurrentScene();
```
### Metadatas <a name="metadata-usage"></a>
Référencement d'une variable en tant que propriété à serialiser 

cpp:
```c++
void CapsuleCollider::PopulateMetadatas()
{
   m_metadatas.SetProperty("Enabled", &isEnabled);
}

```
hpp:
```c++
using Vector3Property = CCProperty::ConstRefProperty<BoxCollider, CCMaths::Vector3>;

Vector3Property editableScale{ this, &BoxCollider::SetScale, &BoxCollider::GetScale };
```

Déclaration d'un field 
```c++
void CameraComponent::PopulateMetadatas()
{
	m_metadatas.SetField<float>("aspect", m_camera.aspect);
}
```
## Exemple de scène serialisée : <a name="serialized-scn"></a>  
```yaml
entities:
  4245071128:
    name: Light
  1141188403:
    name: Camera
components:
  1630027800:
    type: LightComponent
    ambient: 1.000000/1.000000/1.000000
    diffuse: 1.000000/1.000000/1.000000
    specular: 1.000000/1.000000/1.000000
    attenuation: 1.000000/0.000000/0.000000
    isPoint: true
    m_owner: 4245071128
  517230441:
    type: Transform
    m_owner: 1141188403
    position: 0.000000/0.000000/0.000000
    rotation: 0.000000/0.000000/0.000000
    scale: 1.000000/1.000000/1.000000
    parent: ~
  977345729:
    type: CameraComponent
    aspect: 1.50622404
    fovY: 1.04719758
    near: 0.00999999978
    far: 200
    transform: ~
    m_owner: 1141188403
```
## References : <a name="references"></a>  
- https://github.com/jbeder/yaml-cpp