```c++

Proc() {}

void OnNotify(GameObject& GameObject, GameEvent& Event) override
{
	if (Trigger(Event))
		Effect(GameObject, Event);
}

std::function<bool(GameEvent&)> Trigger;
std::function<void(GameObject&, GameEvent&)> Effect;

[...]

RollAction* roll = new RollAction(playerObjects[0], Dice(6));
roll->Execute();
numMoves = dieRoll = roll->GetRoll();

```

[Return](https://github.com/azgame/Odeum/wiki)