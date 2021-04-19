Multithreading is used in two contexts - our custom job system, and in multiple manager style static-objects such as the TextureManager, SceneObjects manager, and others. Our custom job system allows for binding functions to the job system, whereby a worker thread will execute the job in a separate thread. This system uses fences to allow for synchronization with the main thread.


```c++

Test t = new Test();

```

[Return](https://github.com/azgame/Odeum/wiki)