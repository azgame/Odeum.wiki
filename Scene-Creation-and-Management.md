Scenes can be implemented from the abstract Scene interface, allowing for them to be attached to the game interface. Scenes can initialize GameObjects and any custom objects and can apply logic to any object. Scenes do not need to manage the lifetime of GameObjects and do not need to update GameObjects, as they are managed by a hidden scene objects manager.


```c++

Test t = new Test();

```

[Return](https://github.com/azgame/Odeum/wiki)