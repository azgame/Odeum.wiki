Scenes can be implemented from the abstract Scene interface, allowing for them to be attached to the game interface. Scenes can initialize GameObjects and any custom objects and can apply logic to any object. Scenes do not need to manage the lifetime of GameObjects and do not need to update GameObjects, as they are managed by a hidden scene objects manager.


```c++

if (m_currentSceneNum != OdeumEngine::Get().GetCurrentScene())
{
	BuildScene();
}

m_currentScene->Update(deltaTime_);

SceneGraph::Get()->LoadGraphicsObjects(); // loads any objects currently requesting loading
SceneObjects::Get()->UpdateObjects(deltaTime_);

[...]

m_currentScene->Unload();
SAFE_DELETE(m_currentScene);

ASSERT(OdeumEngine::Get().GetCurrentScene() >= 0, "Current Scene index set to a negative number!");

SceneObjects::Get()->UnloadCurrentScene();

m_currentSceneNum = OdeumEngine::Get().GetCurrentScene();
SceneObjects::Get()->SetCurrentScene(m_currentSceneNum);

```

[Return](https://github.com/azgame/Odeum/wiki)