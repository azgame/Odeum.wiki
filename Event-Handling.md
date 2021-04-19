Support for events such as application events, window events, and input events. Events will filter through the system layers in the engine, being received by any listening system, and being removed when “handled” by an appropriate system.


```c++

EventDispatcher dispatcher(e);
dispatcher.Dispatch<WindowCloseEvent>(BIND_EVENT_FN(OdeumEngine::Close));
dispatcher.Dispatch<WindowResizeEvent>(BIND_EVENT_FN(OdeumEngine::Resize));

for (auto system : m_systemStack)
{
	if (e.handled)
		break;
	system->HandleEvent(e);
}

```

[Return](https://github.com/azgame/Odeum/wiki)