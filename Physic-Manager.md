## Présentation : 
Le systeme physique du moteur est une implementation des bases de la librairie de Nvidia PhysX.  
Le Physic Manager fait le lien entre le moteur et la librairie.
## Sommaire :
1. [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement du manager](#manager)
2. [Utilisation](#utilisation)
3. [Exemple d'utilisation](#exemple)
4. [A venir](#coming-next)
5. [References](#references)

## Fonctionnement : <a name="fonctionnement"></a>
### *Description principale:* <a name="main-desc"></a>  
Afin de s'adapter au système de Cell, les physiques doivent être calculées relativement à chaque cell et aux entités qui s'y trouvent.  Le système de physique utilise donc le système de pxScene de PhysX permettant de séparer les composant physx de chaque entités et de séparer automatiquement les collisions.

### *Fonctionnent du Manager :* <a name="manager"></a> 
L'utilisation de physX est caché derrière une interface afin que l'utilisateur n'est pas besoin d'interagir directement avec la librairie.  
Lorsqu'une Behaviour de physique est ajouté à une entité, elle s'enregistre automatiquement auprès de Physic Manager avec la fonction ```Register``` de son type dans un PhysicActor.  
Le comportement est similaire pour lorsqu'une Cell est ajoutée.
```c++
class CCENGINE_API PhysicManager : public Singleton<PhysicManager>
{
private:
	std::vector<PhysicActor*> m_physicActors;
	std::vector<PhysicScene*> m_scenes;

public:
	void Register(Rigidbody* rigidbody);
	void Register(Collider* collider);

	void Unregister(Rigidbody* rigidbody);
	void Unregister(Collider* collider);

	void Register(Cell* cell);
	void Unregister(Cell* cell);
}
```
La suppression est également automatique avec la fonction ```Unregister```.

Pour les Behaviours, l'enregistrement vérifie l'existance d'un PhysicActor pour l'entité à laquelle elles appartiennent afin d'évité la création de plusieurs pxActor par la suite (actor de la librairie PhysX).
```c++
void PhysicManager::Register(Rigidbody* rigidbody)
{
	PhysicActor& actor = FindOrCreateActor(rigidbody->GetHost());
	
	rigidbody->m_physicActor = &actor;
	actor.AddRigidbody(rigidbody, m_isPlaying);
}

PhysicActor& PhysicManager::FindOrCreateActor(Entity& owningEntity)
{
	for (auto& actor : m_physicActors)
	{
		if (actor->m_owner == &owningEntity)
			return *actor;
	}

	m_physicActors.push_back(new PhysicActor());
	PhysicActor& newActor = *m_physicActors.back();
	newActor.m_owner = &owningEntity;

	if (m_isPlaying)
		newActor.CreatePxActor();

	// Le PhysicActor s'enregistre dans la PhysicScene de la Cell de son entité
	newActor.m_owner->m_cell->AddEntityToPhysicScene(newActor.m_owner);

	return newActor;
}
```

Lorsque le jeu est lancé, le Physic Manager crée un pxActor pour chaque PhysicActor puis une pxScene pour chaque PhysicScene.
```c++
void PhysicManager::Launch()
{
	for (auto& actor : m_physicActors)
		actor->CreatePxActor();

	for (auto& scene : m_scenes)
		scene->CreatePxScene();
}
```

De même, les éléments de PhysX sont détruits lorque le jeu est arrêté. Cela permet de limité les appels inutils à la librairie, lorsqu'aucune physique n'est simulée.
```c++
void PhysicManager::Stop()
{
	for (auto& actor : m_physicActors)
		actor->DestroyPxActor();

	for (auto& scene : m_scenes)
		scene->DestroyPxScene();
}
```

Il y a donc une correspondance :  
Cell -> PhysicScene -> pxScene, la PhysicScene étant l'interface entre la Cell et la pxScene
Entité -> PhysicActor -> pxActor, permettant que seul les entités ayant des Behaviour de physique  soit géré par le Physic Manager.

Les Behaviour physique sont ainsi la seul chose avec laquelle l'utilisateur doit intéragir.

## Utilisation :


## References :