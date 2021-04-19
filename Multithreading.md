Multithreading is used in two contexts - our custom job system, and in multiple manager style static-objects such as the TextureManager, SceneObjects manager, and others. Our custom job system allows for binding functions to the job system, whereby a worker thread will execute the job in a separate thread. This system uses fences to allow for synchronization with the main thread.


```c++

JobSystem::Initialize();

JobSystem::Execute([this] {InitializeGraphics(); });
JobSystem::Execute([this] {InitializeEngine(); });
	 
if (!m_gameInterface->Initialize())
{
	Debug::Error("Could not initialize game scene", __FILENAME__, __LINE__);
	return false;
}

JobSystem::WaitForCompletion();

```

[Return](https://github.com/azgame/Odeum/wiki)