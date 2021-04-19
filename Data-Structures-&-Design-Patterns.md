```c++

Proc() {}

void OnNotify(GameObject& GameObject, GameEvent& Event) override
{
	if (Trigger(Event))
		Effect(GameObject, Event);
}

std::function<bool(GameEvent&)> Trigger;
std::function<void(GameObject&, GameEvent&)> Effect;

```

[Return](https://github.com/azgame/Odeum/wiki)