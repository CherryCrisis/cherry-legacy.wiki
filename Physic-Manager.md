## Présentation : 
Le systeme physique du moteur est une implementation des bases de la librairie de Nvidia PhysX.  
Le Physic Manager fait le lien entre le moteur et la librairie.
## Sommaire :
* [Fichiers associés](#fichiers)
* [Fonctionnement](#fonctionnement)
  * [Description principale](#main-desc)
  * [Fonctionnement du manager](#manager)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [A venir](#coming-next)
* [References](#references)

## Fichiers associés: <a name="fichiers"></a>
### *Source CPP:* [CherryEngine\\src; CherryEngine\\include]
(Filtre: [PhysX])
* physic_manager.*   
* physic_actor.*   
* physic_scene.*

(Filtre: [Component])
* collider.*
* box_collider.*
* capsule_collider.*
* sphere_collider.*
* rigidbody.*
* character_controller.*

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

Les callbacks de collision et de trigger sont également implémentés par PhysicActor par surcouche des fonctions PhysX :
```c++
void PhysicScene::onContact(const physx::PxContactPairHeader& pairHeader, const physx::PxContactPair* pairs, physx::PxU32 nbPairs)
{
	for (physx::PxU32 i = 0; i < nbPairs; i++)
	{
		const physx::PxContactPair& cp = pairs[i];
			
		PhysicActor* actor1 = reinterpret_cast<PhysicActor*>(pairHeader.actors[0]->userData);
		PhysicActor* actor2 = reinterpret_cast<PhysicActor*>(pairHeader.actors[1]->userData);

		if (cp.events & physx::PxPairFlag::eNOTIFY_TOUCH_PERSISTS)
		{
			actor1->m_owner->OnCollisionStay(actor2->m_owner);
			actor2->m_owner->OnCollisionStay(actor1->m_owner);
			continue;
		}

		if (cp.events & physx::PxPairFlag::eNOTIFY_TOUCH_FOUND)
		{
			actor1->m_owner->OnCollisionEnter(actor2->m_owner);
			actor2->m_owner->OnCollisionEnter(actor1->m_owner);
			continue;
		}
		
		if (cp.events & physx::PxPairFlag::eNOTIFY_TOUCH_LOST)
		{
			actor1->m_owner->OnCollisionExit(actor2->m_owner);
			actor2->m_owner->OnCollisionExit(actor1->m_owner);
		}
	}
}
```
Trois types de callbacks pour les collisions :
- ```CollisionEnter``` au début du contact.
- ```CollisionStay``` tant que le contact est maintenue.
- ```CollisionExit``` à la fin du contact.

```c++
void PhysicScene::onTrigger(physx::PxTriggerPair* pairs, physx::PxU32 count)
{
	for (physx::PxU32 i = 0; i < count; i++)
	{
		const physx::PxTriggerPair& cp = pairs[i];

		PhysicActor* actor1 = reinterpret_cast<PhysicActor*>(pairs[i].triggerActor->userData);
		PhysicActor* actor2 = reinterpret_cast<PhysicActor*>(pairs[i].otherActor->userData);

		if (cp.status & physx::PxPairFlag::eNOTIFY_TOUCH_FOUND)
			actor1->m_owner->OnTriggerEnter(actor2->m_owner);

		if (cp.status & physx::PxPairFlag::eNOTIFY_TOUCH_LOST)
			actor1->m_owner->OnTriggerExit(actor2->m_owner);
	}
}
```
Deux types de callbacks pour les triggers :
- ```TriggerEnter``` au début du contact.
- ```TriggerExit``` à la fin du contact.

## UML : <a name="uml"></a>
![UML_physic_manager](Projects/Engine%20programming/CherryCrisis/Wiki/uploads/2bc86daeced3a5396b772187dcf36ba7/UML_physic_manager.jpg)

## Utilisation : <a name="utilisation"></a>
Les Behaviours physiques sont ajoutables dans l'inspecteur des entités.

## A venir : <a name="coming-next"></a>
Plus tard, les appels des allbacks de collision pourront être fait directement depuis le scripting. Les callbacks enveront également le résultat complet de la collision (autre acteur, vecteurs d'incidence et de normal, etc...) au lieu de seulement l'autre entité.  
D'autres fonctions utiles tel que les raycasts seront également ajoutées.  
Le callback de ```CollisionStay``` sera sûrement retirée pour des raisons de performances lors de la communication C++/C#, l'option devra donc être implémenté directement par l'utilisateur dans ses scripts.

## References : <a name="references"></a>
* https://github.com/NVIDIAGameWorks/PhysX
* https://gameworksdocs.nvidia.com/PhysX/4.1/documentation/physxguide/Index.html

[Haut-de-page](Physic Manager) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)