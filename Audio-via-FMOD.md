Utilizing FMOD for 3D-positional audio. Supports multiple channels allowing for easy management of multiple sound files.


```c++

AudioTestScene::AudioTestScene()
{
	go1 = new GameObject();
	go1->AddComponent<Rigidbody>();
	go1->GetComponent<Rigidbody>()->SetPosition(Vector4(-5.0f, 0.0f, 0.0f, 1.0f)); // will use position for 3D audio

	//setup audiohandler
	AudioHandler::GetInstance()->Initialize();
	go1->AddComponent<AudioSource>();
	go1->GetComponent<AudioSource>()->Initialize("TextCoin.wav");
}

void AudioTestScene::Update(const float deltaTime_)
{
	if(Input::Get().isKeyPressed(Key::Space))
	{
		go1->GetComponent<AudioSource>()->PlaySound();
	}

}
```

[Return](https://github.com/azgame/Odeum/wiki)