Input manager which accesses hardware inputs through the mouse and keyboard.


```c++

if (Input::Get().isKeyPressed(KeyCode::S))
	zPlane = -0.1f;
if (Input::Get().isKeyPressed(KeyCode::W))
	zPlane = 0.1f;

[...]

if (Input::Get().isKeyPressed(Key::C))
{
	Action* move = new MoveAction(gameObjects[gameObjects.size() - 1], Vector2((rand() % 7 - 3), (rand() % 7 - 3)));
	move->Execute();
}

```

[Return](https://github.com/azgame/Odeum/wiki)