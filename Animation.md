Using the AssImp library to load in bone data on top of the other model information. Each bone is stored and contains a transform and all of its children bones. The loaded animation cycles through each bone and modifies the bone's transform in order to create a pose for the model. This happens each frame which creates a very smooth looking animation that is loaded in from a file (i.e. .dae).

```c++

void RenderComponent::Update(float deltaTime)
{
	for (int i = 0; i < m_model.kNumAnims; i++)
	{
		if (m_poses.size() == 0)
		{
			m_poses.resize(m_model.kNumAnims);
		}

		if (m_poses[i].size() == 0)
			m_poses[i].resize(m_model.m_animations[i].m_boneCount, Matrix4(kIdentity)); // use this for no animation

		if (isAnimation && totalTime > 1.0)
		{
			// maybe change this --------------------------------------------------------------- vv was m_gameObject->GetTransform()
			Animator::GetPose(m_model.m_animations[i], m_model.m_skeletons[i], totalTime, m_poses[i], Matrix4(kIdentity), globalInverseTransform);
		}
	}

	totalTime += deltaTime;
}

```

[Return](https://github.com/azgame/Odeum/wiki)