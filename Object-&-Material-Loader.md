Using the AssImp (Asset Importer) library, the engine can load models using a wide variety of file extensions, such as .obj, .fbx, .dae, and can load in the associated materials (.mtl) and associated textures. Objects can be loaded asynchronously and at run-time using a deferred loading scheme. 

```c++

while (!sm_unloadedObjects.empty())
{
	auto go = sm_unloadedObjects.front(); sm_unloadedObjects.pop();

	if (!go->GetModel().isLoaded)
		go->GetModel().Load(go->IsAnimation());

	sm_sceneGameObjects.push_back(go);
}

```

[Return](https://github.com/azgame/Odeum/wiki)