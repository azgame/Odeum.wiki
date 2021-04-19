Allows for easy adding and removing of components from GameObjects. GameObjects initialize added components and manage their lifetime. Components can reference parent GameObject and thereby reference other attached components. 


```c++

GameObject* player = new GameObject();

player->AddComponent<Rigidbody>();
player->GetComponent<Rigidbody>()->SetPosition(Vector4(kZero));
player->AddComponent<RenderComponent>();
player->GetComponent<RenderComponent>()->LoadModelFromFile("Engine/Resources/Models/Pig.obj");
player->GetComponent<RenderComponent>()->SetColour(Colour(0.0, 0.0, 1.0, 0.2));
player->AddComponent<BoxCollider>();
player->AddComponent<PlayerEffectsComponent>();
player->AddComponent<StatComponent>();
player->AddComponent<InventoryComponent>();
player->SetTag("Player1");

```

[Return](https://github.com/azgame/Odeum/wiki)