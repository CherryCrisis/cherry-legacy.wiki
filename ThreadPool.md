## Présentation :
La threadpool permet d'effectuer des taches sur d'autres threads, elle est généralement utiliser pour charger des ressources en multithread.
## Sommaire :
* [Fonctionnement](#fonctionnement)
* [UML](#uml)
* [Utilisation](#utilisation)
* [Exemple d'utilisation](#exemple)
* [References](#references)
## Fonctionnement :
La threadpool posséde plusieurs thread qui vont exécuter les taches que l'utilisateur va envoyer.
La threadpool peut aussi exécuter des taches en main thread pour faciliter le passage du multithread au main thread, elle gère aussi les exceptions.

```c++
enum class EChannelTask
{
	MULTITHREAD,
	MAINTHREAD
};

class ThreadPool
{
	std::queue<std::unique_ptr<Task>>	m_multiThreadsTasks;
	std::queue<std::unique_ptr<Task>>	m_mainThreadTasks;

	//Créer une tache à partir de AFunction (équivalent de std::function)
	//Mets la tache créée dans une des deux queue en fonction channelTask
	void CreateTask(std::unique_ptr<CCFunction::AFunction>& function, EChannelTask channelTask);
};
```
## UML : <a name="uml"></a> 
![UML_threadpool](UML_threadpool.jpg)
## Utilisation :

```c++
        //Créer une tache à partir de AFunction (équivalent de std::function)
	//Mets la tache créée dans une des deux queue en fonction channelTask
	void CreateTask(std::unique_ptr<CCFunction::AFunction>& function, EChannelTask channelTask);
```
## Exemple d'utilisation :

```c++
void Bar()
{
	...
}

void Foo()
{
	ThreadPool* threadpool = ThreadPool::GetInstance();

	auto function = CCFunction::BindFunction(&Bar);
	threadpool->CreateTask(function, EChannelTask::MAINTHREAD);
}
```

[Haut-de-page](Physic Manager) - [Home](Projects/Engine%20programming/CherryCrisis/Wiki/home.md)