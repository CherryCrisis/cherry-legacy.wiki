## Presentation :
La __Serialization__ est un terme qui définit le passage de la *data* (variables, etats du programme) de la RAM au disque dur et inversement, ce qui permet la sauvegarde de ces dernières une fois le programme ou l'ordinateur éteint. La norme YAML est utilisée dans ce projet par le biais de la librairie [YAML-CPP](https://github.com/jbeder/yaml-cpp).
## Sommaire :
* [Fonctionnement](#fonctionnement)
  * [Serialization](#serializer)
  * [Metadatas](#metadata)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fonctionnement :
La librairie [YAML-CPP](https://github.com/jbeder/yaml-cpp) fournie une classe 'node', qui représente un réseau d'informations (variables templatisées). Cette classe peut etre envoyée dans un ofstream afin d'écrire ce réseau. Le moteur propose une classe __Serializer__ statique, qui wrap la sauvegarde et chargement des différentes parties du moteur. Ce réseau d'information est représenté dans les différentes classes sérialisées par des properties et des fields regroupées dans une classe Metadata. 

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

## Exemple d'utilisation : <a name="exemple"></a>  
### Serializer <a name="serializer-usage"></a>  
### Metadatas <a name="metadata-usage"></a>
## A venir : <a name="coming-next"></a>  

## References : <a name="references"></a>  