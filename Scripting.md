## Presentation :
Le système de scripting [C#](https://docs.microsoft.com/fr-fr/dotnet/csharp/) embarqué dans le moteur permet aux développeurs Gameplay de programmer leurs propres comportements d'entité. Ce système repose sur l'utilisation de [mono](https://www.mono-project.com/) et de [SWIG](https://www.swig.org/).  
Le framework est en version [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472).

## Sommaire :
* [Fichiers associés](#fichiers)
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Hot reload](#hotreload)
  * [Serialization](#serialization)
  * [Interactions entre objets](#interactions)
  * [Fonctionnement de l'interfacing de Behaviour](#behaviour)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fichiers associés: <a name="fichiers"></a>  
### *Interfaces SWIG:* [CherryEngine\\interface]
* Interface/*.i
### *Source CPP:* [CherryEngine\\src; CherryEngine\\include]
* Scripting/monowrapper.*   
* Component/scripted_behaviour.*   
* Scripting/csscripting_system.*   
* Scripting/csassembly.*   

## Fonctionnement : <a name="fonctionnement"></a>  
### *Description principale:* <a name="main-desc"></a>  
Grâce à [mono](https://www.mono-project.com/) et un à wrapper C++ fait-maison, le moteur peut interpréter n'importe quel script [C#](https://docs.microsoft.com/fr-fr/dotnet/csharp/) tant qu'il sait comment interagir avec celui-ci.  
Grâce à [SWIG](https://www.swig.org/), le développeur moteur peut facilement interfacer ses classes et ses fonctions C++, afin de pouvoir les utiliser en [C#](https://docs.microsoft.com/fr-fr/dotnet/csharp/).  
A partir de là, les scripts utilisateurs peuvent interagir directement avec la scène courante ainsi que ses entités et inversement.

### *Hot reload:* <a name="hotreload"></a> 
Grâce au load dynamique de la librarie C#, il est facile de recharger le scripting à la volée, d'ajouter de nouvelles variables, de nouvelles fonctions ainsi que de changer directement le type des [variables sérializées](Projects/Engine%20programming/CherryCrisis/Wiki/Serialization.md). Cela consiste à détruire la mémoire des assemblies C# et de recharger l'ensemble des données générer en C++ si un replicat existe.  
Certaines fonctions d'un script peuvent être directement appelées par celui-ci si celles-ci existent dans le moteur. Il s'agit des fonctions ``Awake``, ``Start``, ``Update``.   
Pour pouvoir mettre à jour la DLL, celle-ci ne doit pas être utilisée, hors le moteur doit pouvoir utiliser la DLL à tout moment. Le moteur doit alors créer une copie de l'assembly de son côté avant de pouvoir l'utiliser.

### *Serialization:* <a name="serialization"></a> 
Grâce à un système de properties C++ entièrement fait-maison, les valeurs créées en C# peuvent être facilement sauvegarder. Lors d'une sauvegarde les fonctions [mono](https://www.mono-project.com/) pour obtenir les valeurs d'un script sont directement appelées. Idem pour le chargement. Pour le moment, l'entiereté des variables sont [serialisées](Projects/Engine%20programming/CherryCrisis/Wiki/Serialization.md) et affichées dans l'inspector.

### *Interactions entre objets:* <a name="interactions"></a>  
A partir de petits tours dans la [reflexion C#](https://docs.microsoft.com/fr-fr/dotnet/csharp/programming-guide/concepts/reflection) il nous a été permis de développer des interactions entre scripts aisément. L'utilisateur peut facilement interagir avec un comportement que le propriétaire de son script a. Il suffit au développeur d'utiliser les fonctions ``GetComponent<T>``, ``AddComponent<T>``.

### *Fonctionnement de l'interfacing de Behaviour:* <a name="behaviour"></a>  
Grâce au [système d'évènements](Event System) implémenté dans les entités, il nous ait permis de facilement désactiver le comportement d'un ``Behaviour``. Par exemple, seuls les fonctions bindées à l'event m_OnTick seront appellées lors de l'update d'une entité.

```cpp

void ScriptedBehaviour::SetSignals()
{
	if (m_managedUpdate)
		GetHost().m_OnTick.Bind(&ScriptedBehaviour::Update, this);

	[...]

	if (m_managedCollideIn)
		GetHost().m_OnCollisionEnter.Bind(&ScriptedBehaviour::OnCollisionEnter, this);

	[...]

	if (m_managedTriggerOut)
		GetHost().m_OnTriggerExit.Bind(&ScriptedBehaviour::OnTriggerExit, this);
}

void ScriptedBehaviour::SetScriptClass(const std::string& scriptName)
{
	[...]

	if (m_managedUpdate = m_managedClass->FindMethod("Update"))
		csUpdate = m_managedUpdate->GetMemberUnmanagedThunk<void>();

	[...]

	if (m_managedCollideIn = m_managedClass->FindMethod("OnCollisionEnter"))
		csCollideIn = m_managedCollideIn->GetMemberUnmanagedThunk<void, MonoObject*>();

	[...]

	if (m_managedTriggerOut = m_managedClass->FindMethod("OnTriggerExit"))
		csTriggerOut = m_managedTriggerOut->GetMemberUnmanagedThunk<void, MonoObject*>();

	[...]
}
```

Il est également facile d'appeler des fonctions C# prenant en paramètres d'autres classes interfacées.

```cpp
void ScriptedBehaviour::OnCollisionEnter(Entity* other)
{
	mono::ManagedObject* entityInstance = m_physicEntities[other] = m_entityClass->CreateUnmanagedInstance(other, false);

	MonoException* excep = nullptr;
	csCollideIn->Invoke(m_managedInstance->RawObject(), entityInstance->RawObject(), &excep);
}
```

## UML : <a name="uml"></a>  
![Scripting](Scripting.jpg)

## Utilisation : <a name="utilisation"></a>  
L'utilisateur peut créer un script a partir du moteur et le remplir depuis la solution C# créée lors de la création du projet.

## Exemple d'utilisation : <a name="exemple"></a>  
Voici un script exemple qu'un utilisateur pourrait programmer.
```cs
namespace CCScripting
{
	public class ExempleBehaviour : Behaviour
	{
		FooBehaviour m_fooBehaviour = null;
		
		public ExempleBehaviour(System.IntPtr cPtr, bool cMemoryOwn) : base(cPtr, cMemoryOwn)
		{
		}

		void Awake() => m_fooBehaviour = GetComponent<FooBehaviour>();

		// Ce champ sera afficher dans l'inspector
		int fieldAAfficher = 6;

		// Cette property sera afficher dans l'inspector
		int propertyAAfficher{ set => fieldAAfficher = value; get => fieldAAfficher + 1; }

		void Update()
                {
            		Debug.Info(variableAAfficher);

            		m_fooBehaviour?.Foo();
		}
	}
}
```

## A venir : <a name="coming-next"></a>  
Plus tard ce système permettra également de programmer [son propre pipeline de rendu](Rendering.md), voir même ses propres matériaux. 

## References : <a name="references"></a>  
* https://docs.microsoft.com/fr-fr/dotnet/csharp/
* https://www.swig.org/
* https://www.mono-project.com/docs/advanced/embedding/
* http://docs.go-mono.com

[Haut-de-page](Rendering.md) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)