Using the AssImp library to load in bone data as well as the other model data to create animations. Stores 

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