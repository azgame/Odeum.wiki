Support for compute passes for features such as particles. Asynchronous buffer reading and writing, atomic GPU counters, and compute shaders are supported, allowing for engine systems to be scaled using GPU threads. Allows for buffers used in compute pass to be transferred to render pass to render compute results.

```c++

// Set to spawn pso
	// Set spawn buffer as srv for reading
	// Number of spawn threads is how fast we should be spawning new particles each second. numSpawnThreads will determine how many
	//	batches of 64 particles we will spawn this frame, up to kMaxParticles.
	Compute.SetPipelineState(ParticleManager::Get().GetParticleSpawnPSO());
	Compute.SetDynamicConstantBufferView(2, sizeof(ParticleLaunchingData), &m_properties.lauchingData);
	Compute.SetDynamicDescriptor(4, 0, m_spawnStateBuffer.ShaderResourceView());
	UINT numSpawnThreads = std::max((UINT)1, (UINT)(m_properties.lauchingData.spawnRate * deltaTime));
	Compute.Dispatch((numSpawnThreads + 63) / 64, 1, 1);

	// Set to finding dispatch args pso
	// Goal here is to write the number of particles (divided by 64) to the dispatch args buffer so that when we update our particles,
	//	we run the appropriate number of thread groups (in the compute shader it is multiplied by 64, so 64 threads per group, totaling # of particles)
	Compute.SetPipelineState(ParticleManager::Get().GetParticleDispatchIndArgsPSO());
	Compute.TransitionResource(m_dispatchArgsBuffer, D3D12_RESOURCE_STATE_UNORDERED_ACCESS);
	Compute.TransitionResource(m_particleBuffer[m_currentParticleBuffer], D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE);
	Compute.SetDynamicDescriptor(4, 0, m_particleBuffer[m_currentParticleBuffer].GetCounterSRV(Compute));
	Compute.SetDynamicDescriptor(3, 1, m_dispatchArgsBuffer.UnorderedAccessView());
	Compute.Dispatch(1, 1, 1);

```

[Return](https://github.com/azgame/Odeum/wiki)